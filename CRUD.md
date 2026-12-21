# CRUD

The four persistence operations of an OPF and what each of them sends to the database. The statements below are the ones dOPF generated for the `TPerson` of the [[Getting-started|first program]] (properties `Id`, `Name`), captured from its log.

## The writes

| Call | Statement |
|---|---|
| `Opf.Add` | `INSERT INTO person (name) VALUES (:name)` |
| `Opf.Add(False)` | `INSERT INTO person (id, name) VALUES (:id, :name)` |
| `Opf.Modify` | `UPDATE person SET name = :name WHERE id = :id` |
| `Opf.Remove` | `DELETE FROM person WHERE id = :id` |
| `Opf.Remove(False)` | `DELETE FROM person WHERE id = :id and name = :name` |
| `Opf.Empty` | `delete from person` |

On the plain `TdGOpf` flavour every call takes the entity as its first argument — `Opf.Add(Person)`, `Opf.Modify(Person)` — with the same statements. `demos/opf/normal` runs that flavour, `demos/opf/entity` and the README example the entity flavour.

**`Add`** inserts one row from the published properties. With the default `AIgnorePrimaryKeys = True` the key column is left out, so the database generates it; dOPF then reads the generated key back into the entity's first primary key property — `Opf.Entity.Id` holds it when `Add` returns. Pass `False` to insert a key you chose yourself (a UUID, a composite key, a fixed number): the key column joins the statement and nothing is read back.

**`Modify`** updates the row addressed by the primary key with every mapped property. With a composite key the condition lists every key column: `WHERE id = :id and name = :name`. `AIgnorePrimaryKeys = False` adds the key columns to the `SET` clause as well.

**`Remove`** deletes the row addressed by the primary key. With `AIgnoreProperties = False` every mapped property joins the condition, not only the keys.

**`Empty`** deletes every row of the table with one bare statement: no write events, no condition.

## Rules every write follows

- **A transaction must be open.** `StrictTransactions` is on by default since 4.0; an `Add` outside a transaction raises `EdQuery` and executes nothing:

  ```
  "Query.Execute" requires an explicit transaction (Connection.StrictTransactions is enabled). Use Connection.StartTransaction ... Apply or Connection.RunInTransaction.
  ```

  Open one with `Con.StartTransaction` … `Con.Commit`, or wrap the writes in `Con.RunInTransaction`. Details in [[Connection-and-transactions|Connection & transactions]].
- **The statement runs at once.** `Add` is exactly one `INSERT`, executed when the call is made. Nothing is buffered until a commit — a commit ends the transaction, it does not flush work. (A session in deferred mode is the one exception: it queues the writes and replays them at `Flush`, see [[Sessions]].)
- **Every value is a bound parameter.** `:name` takes `Entity.Name` through `TParam.AsString`; a value never becomes part of the SQL text.
- **The entity is checked first.** `nil` raises `EdOpf: Entity must not be nil.`; an OPF over `TObject` itself raises `EdOpf: Entity must not be TObject directly.`
- **An error of the database comes through unchanged** — on SQLdb an `ESQLDatabaseError`, for example `TSQLite3Connection : UNIQUE constraint failed: person.id` — and leaves the transaction open. The caller decides whether to roll back.

## A unit of work

```pascal
Con.StartTransaction;
try
  Opf.Entity.Name := 'Waldir';
  Opf.Add;                                   // INSERT INTO person (name) VALUES (:name)
  WaldirId := Opf.Entity.Id;

  Opf.Entity.Id := WaldirId;
  Opf.Entity.Name := 'Waldir Paim';
  Opf.Modify;                                // UPDATE person SET name = :name WHERE id = :id

  Opf.Entity.Name := 'Anonymous';
  Opf.Add;                                   // a second INSERT, a new generated key
  Opf.Remove;                                // DELETE FROM person WHERE id = :id

  Con.Commit;
except
  Con.Rollback;
  raise;
end;
```

`Opf.Entity` is one object reused for every call: set the key, set the values, call. `Commit` makes all statements permanent together, `Rollback` undoes all of them — also the ones that already ran.

The OPF has four shortcuts for the transaction, which go through its query:

| Call | Effect |
|---|---|
| `Opf.Apply` | commits the active transaction |
| `Opf.Commit` | commits the active transaction |
| `Opf.Rollback` | rolls the active transaction back |
| `Opf.Discard` | same as `Opf.Rollback` |

All four need an active transaction under the strict default; without one `Opf.Apply` raises ``EdQuery: "Query.Apply" requires an active transaction. Use Connection.StartTransaction ... Query.Apply or Connection.RunInTransaction.``

## The write events

`OnUpdating` and `OnUpdated` are `TNotifyEvent`s — method pointers, so the handler is a method of one of your objects — whose `Sender` is the entity being written. `OnUpdating` fires before the statement, `OnUpdated` after it, for `Add`, `Modify` and `Remove` alike; `Opf.UpdateKind` tells which operation is running — `ukAdd`, `ukModify`, `ukRemove`. (`Empty` fires neither.)

```pascal
procedure TMyForm.PersonUpdating(Sender: TObject);
begin
  if Trim(TPerson(Sender).Name) = '' then
    raise EdOpf.Create('A person needs a name.');
end;

Opf.OnUpdating := @PersonUpdating;
```

What a raising handler does was verified:

- **`OnUpdating` raises** — nothing is written, no statement runs, the exception reaches the caller. This is the place to validate.
- **`OnUpdated` raises** — the row is already written (or gone); the exception reaches the caller and the transaction is still open: roll back if the row must not stay.

Instead of events, a descendant can override the virtual `DoUpdating` and `DoUpdated`. `demos/opf/validate` does it this way:

```pascal
TPersonOpf = class(specialize TdGSQLdbEntityOpf<TPerson>)
protected
  procedure DoUpdating(AEntity: TPerson); override;
end;

procedure TPersonOpf.DoUpdating(AEntity: TPerson);
begin
  case UpdateKind of
    ukAdd, ukModify: AEntity.Validate;
  end;
end;
```

## Reading one row: `Get`

```pascal
Opf.Entity.Id := WaldirId;
if Opf.Get then
  WriteLn(Opf.Entity.Id, ', ', Opf.Entity.Name);   // select id, name from person where id = :id
```

`Get` selects by the entity's primary key and fills the entity from the row. It returns `True` when a row came back; when none did it returns `False` and **leaves the entity as it was** — check the result before using the values. A read needs no explicit transaction (SQLdb opens one implicitly for the select).

The other read paths — lists, criteria, raw SQL — are in [[Querying]].

## Two flavours, one entity

The entity-level `TdGEntityOpf` keeps the entity-as-argument calls of its ancestor as overloads, so one OPF can serve several objects:

```pascal
Other := TPerson.Create;
Other.Name := 'Anonymous';
Opf.Add(Other);        // the inherited Add(AEntity, AIgnorePrimaryKeys = True)
```
