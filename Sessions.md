# Sessions

A session is a unit of work: one object that owns the OPFs a piece of business code needs, keeps **one object instance per database row** (an identity map), can **queue the writes** until a `Flush` (a dirty-checked unit of work), and carries the transaction they run in.

## What a session is

`TdSQLdbSession` is the SQLdb specialization of `TdGSession<TConnection>`:

```pascal
uses
  dOpf, dSQLdbBroker, dOpfSession;

type
  // one alias per entity class - the typed entry point of the session
  TPersonOpf = specialize TdGSQLdbSessionOpf<TPerson>;

var
  Sess: TdSQLdbSession;
  Opf: TPersonOpf;
begin
  Sess := TdSQLdbSession.Create(Con);
  try
    Opf := TPersonOpf.Create(Sess);        // cached by entity class
    Sess.StartTransaction;
    try
      Opf.Entity.Name := 'Waldir';
      Opf.Add;                             // INSERT INTO person (name) VALUES (:name)
      Sess.Commit;
    except
      Sess.Rollback;
      raise;
    end;
  finally
    Sess.Free;                             // frees every OPF it handed out
  end;
end;
```

The session is created over a connection it does **not** own — free it when the unit of work ends, the connection lives on for the next one. The transaction calls (`StartTransaction`, `Commit`, `Rollback`, `InTransaction`, `RunInTransaction`) delegate to the connection, so the model of [[Connection & transactions|Connection-and-transactions]] applies unchanged: the write above needs its `StartTransaction` as anywhere else under the strict default.

| Member | Meaning |
|---|---|
| `Connection` | the connection the session runs on |
| `IdentityMap` | the identity map, `TdIdentityMap` |
| `WorkQueue` | the deferred-write queue, as the OPFs see it |
| `Deferred` | while `True`, the session OPFs queue their writes instead of running SQL |
| `PendingCount` | how many entities the queue holds, memberships included |
| `FindOpf(AClass)` | the cached OPF of a class, or `nil` |
| `Track`, `Insert`, `Update`, `Delete` | the deferred writes |
| `Flush`, `Apply` | replay the queue / replay and commit |

## One OPF per entity class per session

A session OPF is an ordinary entity OPF (`TdGSQLdbEntityOpf<T>`) wired to the session: its constructor hands it the identity map and the work queue, registers it with the session as **the** OPF of its entity class, and takes the table name from the class-to-table registry — `RegisterEntityTable(TPerson, 'person')` decides it, or the class name without its first letter (`TPerson` → `person`) when the class is not registered.

```pascal
type
  TPersonOpf = specialize TdGSQLdbSessionOpf<TPerson>;                         // plain entities
  TPersonOpf = specialize TdGSQLdbRelationalSessionOpf<TPerson>;               // TdRelationalEntity: with the relation loaders
```

- A second `TPersonOpf.Create(Sess)` over the same session raises ``EdOpf: Class "TPerson" already has a session OPF.`` — everything routes through the cached instance (`Sess.FindOpf(TPerson)` returns it).
- Two sessions over one connection keep their own OPFs and their own instances: a row loaded through both is two distinct objects.
- The session is the only owner of its OPFs. Freeing one early is allowed — the cache drops it and its queued work with it; the entity instances stay with the session.
- The relational flavour `TdGSQLdbRelationalSessionOpf<T>` does for `TdRelationalEntity` what `TdGRelationalEntityOpf` does outside a session: `LoadRelation`, `LoadWith` and the rest work inside the unit of work.

## The identity map

Whatever loads a row through a session OPF — `List`, `Find`, the relation loaders, `LoadWith` — resolves to **one live instance per row per session**, and refreshes its state from the fresh query: *the row wins the state, the map wins the identity*.

```mermaid
sequenceDiagram
    autonumber
    participant App as Your code
    participant OPF as Session OPF
    participant Map as Identity map
    participant DB as Database
    App->>OPF: List(People)
    OPF->>DB: select id, name from person
    OPF->>Map: track each new row by its key
    App->>OPF: List(People) again
    OPF->>DB: select id, name from person
    OPF->>Map: key known: hand out the tracked instance
    Note over Map: the instance is refilled from the row, not recreated
    App->>OPF: Remove (row 2)
    OPF->>Map: evict the lookup entry (the instance stays alive)
    App->>OPF: Sess.Rollback
    OPF->>Map: the row is back: its entry is back, the same instance again
```

The rules, each one verified against an in-memory SQLite database:

- **Lists stop owning their items.** A list a session OPF fills comes back with `FreeObjects = False`; freeing the list never frees the instances — the session does. Never free a tracked instance yourself, and do not keep references past the session.
- **`Add` tracks the inserted row right away** as a stub the first load refills, so later loads resolve to one instance — unless the key is unknown (an insert that omitted the key and a broker that cannot report it): nothing is tracked then.
- **`Remove` evicts the lookup entry.** A later load creates a fresh instance; the removed one stays alive until the session ends, so references handed out before remain valid.
- **A rollback brings the row back — and its entry.** After `Remove` inside a transaction and `Sess.Rollback`, the row resolves to the instance tracked before the delete again.
- **A reload refreshes.** Loading the same row a second time hands out the same object with the state of the new query.
- **The single-entity `Get`/`Find` fill the object you pass**, as everywhere else, and keep the tracked instance in sync from the same row; the passed object remains yours.
- The map is keyed by entity class and the framed primary-key tuple of the row (`Sess.IdentityMap.FindInstance(TPerson, '1:1')` is the instance of the row with `id = 1`; `TrackedCount(TPerson)` tells how many are tracked). Rows without a key load as fresh instances each time.
- To-many children of a relation load are tracked; `HasOne`/`BelongsTo` targets are not — the entity owns them.

Outside a session nothing of this exists: an OPF over a bare connection creates a fresh instance for every load and its lists own them.

## Deferred writes: `Flush` and `Apply`

By default a session OPF writes immediately, like any OPF. Set `Deferred := True` and its `Add`, `Modify` and `Remove` calls queue the work instead of running SQL; `Flush` replays the queue. Loads are never deferred.

```pascal
Sess := TdSQLdbSession.Create(Con);
try
  Sess.Deferred := True;                   // opt-in: from here on Add/Modify/Remove queue
  Opf := TPersonOpf.Create(Sess);

  Sess.StartTransaction;
  try
    Opf.Entity.Name := 'Waldir';
    Opf.Add;                                 // queued, no SQL yet

    People := TPersonOpf.TEntities.Create;
    try
      Opf.List(People);                      // loads are not deferred: 0 rows, the insert has not run
      Sess.Flush;                            // the INSERT runs here, and sets the key

      Opf.List(People);                      // 1 row now, a non-owning list
      Sess.Track(People[0]);                 // dirty-check membership: snapshot NOW
      People[0].Name := 'Changed';           // the next flush writes exactly this delta
      Sess.Flush;                            // UPDATE person SET name = 'Changed' WHERE id = 1
      Sess.Flush;                            // nothing changed: no statement
      Sess.Commit;                           // or Sess.Apply = Flush + Commit
    finally
      People.Free;                           // non-owning, the session keeps the instances
    end;
  except
    Sess.Rollback;
    raise;
  end;
finally
  Sess.Free;                               // unflushed work dies with the session
end;
```

A run of exactly this shape over an empty table produced two statements in all — `INSERT INTO person (name) VALUES ('Waldir')` at the first `Flush` and `UPDATE person SET name = 'Changed' WHERE id = 1` at the second. After the queued `Add`, `PendingCount` was 1 and the list the `List` returned was empty; after the first `Flush` the entity had its key and the row was there; the third `Flush` ran nothing.

### Registering work by hand

The session offers the four registrations directly, for any object whose class has a session OPF:

| Call | Queues |
|---|---|
| `Sess.Track(E)` | a dirty-check membership: a snapshot of the published values is taken **now**, and `Flush` writes an `UPDATE` only if the values differ from it |
| `Sess.Insert(E)` | an `INSERT` |
| `Sess.Update(E)` | an `UPDATE` |
| `Sess.Delete(E)` | a `DELETE` |

**Register first, then edit.** What changes after a `Track` is the dirt the flush writes; an unchanged entity produces no statement at all.

One entry per entity: a repeated `Track` adds nothing, an explicit operation replaces a pending one, `Delete` of a still-unwritten insert drops the entry. The class must have its session OPF by registration time — ``EdOpf: The session has no OPF for class "TStranger" - create the class's session OPF before registering its entities.`` — and a `nil` entity is refused: `EdOpf: Track: the entity is not assigned.`

### What a flush does

```mermaid
flowchart LR
    Q["The queue"] --> P1
    subgraph P1["Phase 1: inserts"]
        I["every queued INSERT<br/>in enqueue order"]
    end
    P1 --> P2
    subgraph P2["Phase 2: dirty check"]
        D["every membership whose values<br/>differ from its snapshot"]
    end
    P2 --> P3
    subgraph P3["Phase 3: deletes"]
        X["every queued DELETE<br/>in enqueue order"]
    end
```

- Each phase keeps the enqueue order, so foreign-key dependencies between queued writes hold: a parent queued before its child inserts first, a child queued before its parent deletes first.
- **The write events fire at `Flush`**, when the write really happens: `OnUpdating` before each statement, `OnUpdated` after it.
- `Flush` runs no transaction management of its own. Under the strict default it is refused with the usual `EdQuery` until a transaction is open — the queue stays intact for the retry.
- A failure aborts the flush and what did not run yet stays queued. The failing entry depends on whether its statement ran: not run (`OnUpdating` raised, the database refused it) — it stays queued and a retry runs it; run and then failed (`OnUpdated` raised, the key read-back failed) — the write counts as done and is never repeated.
- Entities that a write event newly queues run at the next `Flush`. A property an `OnUpdated` handler changes is **not** written by the statement that fired it; the next dirty check writes it.
- `Apply` is `Flush` + `Commit`. Flushing nothing with no transaction active is an explicit error: `EdOpf: Apply: nothing to commit - the flush wrote nothing and no transaction is active.`
- Calling `Rollback`, `Apply`, `Flush` or `RunInTransaction` from inside a write event of its own flush is refused: `EdOpf: The session cannot run a transaction scope from inside a write event of its own flush.`

### Rollback and the queue

- **`Sess.Rollback` clears the queue without writing** (verified: `PendingCount` went from 1 to 0 and a later `Flush` ran nothing). It also brings deleted rows back with their identity-map entries.
- **A scope that rolls back keeps the queue instead.** Whatever its body flushed wrote into the transaction the rollback undid, so those statements are pending again and a retry replays them. Verified: a scope whose body flushed an `INSERT` and then raised left `PendingCount = 1` and no row; the next scope inserted the row. Work the scope never flushed is untouched.
- A commit through the connection directly is final all the same: nothing of it comes back at a later rollback. Rolling back through the connection directly is not reconciled — the rows come back, their identity-map entries and queued statements do not. Use the session's `Rollback` or its scopes.

## Transaction scopes

`Sess.RunInTransaction(@AMethod)` is the connection's scope with the session's journals following the outcome — a rolled-back scope restores the evicted entries and re-queues its flushed statements, a committed one retires them:

| When the scope begins | The scope | On success | On error |
|---|---|---|---|
| no transaction | starts one | commits | rolls back, re-queues what it flushed |
| an implicit transaction (a read before it) | adopts it | commits | rolls back |
| an explicit one (`Sess.StartTransaction` or an outer scope) | joins it | leaves it open for its owner | rolls the whole transaction back |

Verified: a scope with no outer transaction committed its writes; a failing one rolled them back and re-raised the exception; a nested scope joined the outer transaction and the outer `Rollback` undid its write too.

## The ownership contract

| Object | Owner |
|---|---|
| Session OPFs | the session — freed with it |
| Every tracked instance | the session's identity map — freed with it, never by a list |
| The lists a session OPF fills | you — the list object only |
| An OPF's `Entity` | the OPF |
| The connection | you — the session never frees it |
| Unflushed queued work | dies with the session, like the writes of an uncommitted transaction |
| Queued entity instances | the session — do not free an entity that is still queued |

## A dead session

A connection destroyed before its session is noticed through a free notification: the cached OPFs are dropped and every later call on the session raises ``EdOpf: The session connection has been destroyed: the session is dead.`` A dead session answers, it does not touch a dangling connection. An OPF created the old way over the connection (`Topf.Create(Con, 'person')`) is not affected by a session at all — it keeps working after the session is freed.
