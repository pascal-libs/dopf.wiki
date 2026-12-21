# Architecture

This page is the map of the library: which unit holds what, how the generic core and the SQLdb back end fit together, who frees whom, and how a statement travels from an `Add` call to the database.

## Units

| Unit | Folder | Contents |
|---|---|---|
| `dClasses` | `core/` | `EdException`, the root of every exception dOPF raises; `TdObject` and `TdComponent`, the base classes of its objects and components |
| `dNullable` | `core/` | the nullable value wrappers (`TdNullableValue`, `TdNullableInt`, …) |
| `dUtils` | `core/` | the RTTI mapping — fields ↔ properties ↔ parameters — plus column kinds, dialect helpers, identity keys and value snapshots |
| `dSqlBuilder` | `core/` | the table descriptor `TdGTable`, the `SELECT`/`INSERT`/`UPDATE`/`DELETE` builders, the DDL records and `TdCreateTableSql`, and the criteria API (`TdCriteria`) |
| `dOpfTableRegistry` | `core/` | the entity-class → table-name registry |
| `dOpf` | `core/` | the logger, the abstract brokers, the connection, the query and the OPF classes |
| `dOpfSession` | `core/` | the identity map, the unit of work and the session |
| `dOpfMigrator` | `core/` | the versioned migrator and the schema diff |
| `dOpfRelations` | `core/` | relation declarations, the class metadata registry and the relational OPF |
| `dSQLdbBroker` | `brokers/` | the SQLdb brokers and every SQLdb specialization |

The package `dOpfRT` (`packages/dopfrt.lpk`) compiles all ten; `core/` and `brokers/` are its search paths.

How they use each other (an arrow means *uses*; a dashed arrow means *uses in the implementation section only*):

```mermaid
flowchart TB
    CLS["dClasses"]
    NUL["dNullable"]
    UTL["dUtils"]
    SQL["dSqlBuilder"]
    REG["dOpfTableRegistry"]
    OPF["dOpf"]
    SES["dOpfSession"]
    MIG["dOpfMigrator"]
    REL["dOpfRelations"]
    SQLDB["dSQLdbBroker"]
    UTL --> CLS
    UTL -.-> NUL
    SQL --> UTL
    SQL --> CLS
    REG --> CLS
    OPF --> UTL
    OPF --> SQL
    OPF --> CLS
    SES --> OPF
    SES --> CLS
    SES -.-> UTL
    MIG --> SQL
    MIG --> UTL
    MIG --> CLS
    REL --> OPF
    REL --> SQL
    REL --> UTL
    REL --> CLS
    REL -.-> REG
    SQLDB --> OPF
    SQLDB --> SES
    SQLDB --> REL
    SQLDB --> MIG
    SQLDB --> REG
```

There is no cycle through interface sections: the session and the relations sit *on top of* the OPF and talk to it through two small interfaces (`IdOpfIdentityMap`, `IdOpfWorkQueue`), so `dOpf` never needs them.

## The generic core and the brokers

The core never names a database API. It is written as generic classes that take the database-specific parts as parameters:

| Generic | Takes | Role |
|---|---|---|
| `TdGConnection<TBroker, TLogger>` | a connection broker, a logger | transactions and connection life cycle, with the logging and the strict-transaction bookkeeping |
| `TdGQuery<TQueryBroker, TConnection>` | a query broker, the connection class | one statement: `SQL`, `Params`, `Fields`, `Open`, `Execute`, transaction calls, with the guards |
| `TdGOpf<TConn, TQuery; TEntity>` | the two above and the entity class | the persistence operations: `Get`, `Find`, `List`, `Search`, `Add`, `Modify`, `Remove` |
| `TdGEntityOpf<TConn, TQuery; TEntity>` | same | the same operations working on an `Entity` the OPF owns |
| `TdGRelationalOpf<…>`, `TdGRelationalEntityOpf<…>` | same | the OPF plus relation loading |
| `TdGSession<TConnection>` | the connection | identity map, unit of work, transaction scopes |
| `TdGMigrator<TConn, TQuery>` | both | migrations and schema diff |

A **broker** is the adapter: `TdConnectionBroker` and `TdQueryBroker` are abstract classes whose every method raises `EdNotImplemented`. A back end fills them in. The SQLdb back end is `brokers/dsqldbbroker.pas`: its brokers wrap a `TSQLConnector` with a `TSQLTransaction`, and a `TSQLQuery`.

Everything a program writes is a **specialization alias**. These are the SQLdb ones, all declared in `dSQLdbBroker`:

| Alias | Expands to |
|---|---|
| `TdSQLdbConnector` | `TdGConnection<TdSQLdbConnectionBroker, TdLogger>` |
| `TdSQLdbQuery` | `TdGQuery<TdSQLdbQueryBroker, TdSQLdbConnector>` |
| `TdGSQLdbEntityQuery<TConn, TEnt>` | `TdGEntityQuery<TdSQLdbQueryBroker, TConn, TEnt>` |
| `TdGSQLdbOpf<T>` | `TdGOpf<TdSQLdbConnector, TdSQLdbQuery, T>` |
| `TdGSQLdbEntityOpf<T>` | `TdGEntityOpf<TdSQLdbConnector, TdSQLdbQuery, T>` |
| `TdGSQLdbSessionOpf<T>` | `TdGEntityOpf<…>` wired to a session |
| `TdGSQLdbRelationalSessionOpf<T>` | `TdGRelationalEntityOpf<…>` wired to a session |
| `TdSQLdbSession` | `TdGSession<TdSQLdbConnector>` |
| `TdSQLdbMigrator` | `TdGMigrator<TdSQLdbConnector, TdSQLdbQuery>` |

The relational OPF outside a session has no alias of its own: specialize it directly, as in

```pascal
TPersonOpf = specialize TdGRelationalEntityOpf<TdSQLdbConnector, TdSQLdbQuery, TPerson>;
```

## Two flavours of OPF

`TdGOpf` is the lower-level flavour: the entity is an argument of every call.

```pascal
Person.Name := 'Waldir';
Opf.Add(Person);
if Opf.Get(Person) then ...
```

`TdGEntityOpf` descends from it and owns one entity, `Entity`, that the calls work on instead — `Opf.Entity.Name := 'Waldir'; Opf.Add;`. The entity-level calls are plain wrappers: `Opf.Add` is `inherited Add(FEntity, AIgnorePrimaryKeys)`. The relational and session flavours are built on `TdGEntityOpf`, so they have an `Entity` too. `demos/opf/normal` runs the first flavour, `demos/opf/entity` the second.

The same split runs through the query class: `TdGQuery` fills and reads the object you pass (`GetFields(AEntity)`, `SetParams(AEntity)`), `TdGEntityQuery` adds an `Entity` of its own.

## How a write travels

`Opf.Add` for the `TPerson` of the [[Getting-started|first program]], in the default strict mode:

```mermaid
sequenceDiagram
    autonumber
    participant App as Your code
    participant OPF as TdGOpf
    participant B as TdGInsertBuilder
    participant Q as TdGQuery
    participant BR as TdSQLdbQueryBroker
    App->>OPF: Add(Entity)
    OPF->>OPF: CheckEntity
    OPF->>OPF: OnUpdating(Entity)
    OPF->>B: Build(Table) — cached per table version
    B-->>OPF: INSERT INTO person (name) VALUES (:name)
    OPF->>Q: SQL.Text := statement
    OPF->>Q: SetParams(Entity)
    Q->>Q: CheckExplicitTransaction
    Q->>BR: Execute → ExecSQL
    OPF->>Q: GetLastInsertId
    Q-->>OPF: 1 (select last_insert_rowid())
    OPF->>OPF: Entity.Id := 1
    OPF->>OPF: OnUpdated(Entity)
```

Step by step:

1. `CheckEntity` refuses `nil` and the bare `TObject`.
2. `OnUpdating` fires — before anything is written. A handler may validate and raise; nothing has been touched at this point.
3. The statement text comes from the insert builder, once per table configuration: the SQL is cached and rebuilt only when the table's version changes (a renamed or re-keyed table, a changed field filter), when `AIgnorePrimaryKeys` differs or when `FieldQuote` differs.
4. The entity's published values are bound to the parameters by name (`:name` ← `Name`).
5. The query checks that an explicit transaction is open — this is where a write without `StartTransaction` fails — and runs the statement. The broker's `Execute` is `TSQLQuery.ExecSQL`.
6. Because the key was omitted, the generated key is read back with a second statement on the same connection and transaction and stored in the entity's first primary key property (`select last_insert_rowid()` on SQLite). A composite key receives only its first column this way; a broker that cannot report a key answers 0 and the property keeps its value.
7. `OnUpdated` fires — after the statement. `UpdateKind` tells the handler which of the three operations ran (`ukAdd`, `ukModify`, `ukRemove`).

`Modify` and `Remove` follow the same steps with `UPDATE person SET name = :name WHERE id = :id` and `DELETE FROM person WHERE id = :id`, and without the key read-back. Nothing is buffered: each call is exactly one statement, executed at once.

Under a session with `Deferred = True`, step 1 is followed by a detour — the work is queued and steps 2–7 run at the next `Flush` — see [[Sessions]].

## How a read travels

`Opf.Get` builds the condition from the table's primary keys (`id = :id`), sets `select id, name from person where id = :id`, binds **every** published property of the entity by name (only the key parameters exist in the statement; the others are ignored), opens the query and, when a row came back, fills the entity from the current row.

`Opf.Find(People, Crit)` goes through the criteria builder: `TdCriteriaBuilder.BuildWhere` renders `WHERE …` with the values as parameters named `d_c0`, `d_c1`, …, `BuildOrderBy` renders `ORDER BY …`, a `Limit` becomes `LIMIT n OFFSET m`, and then every row of the result becomes one entity in the list.

A field fills a property when **the field's name equals the property's name** (case-insensitively, as `TFields.FindField` and `GetPropInfo` look them up); a field without a property is skipped, a property without a field keeps its value. This is why a raw `SELECT *` works in `Search` and why an alias in raw SQL can feed a property of another name.

Hmm — the last sentence ("an alias in raw SQL can feed a property of another name") — true by the matching rule (field name = property name), so `select surname as name` fills `Name`. It's a logical consequence; verified? Not explicitly, but it's a direct consequence of `FindField(PI^.Name)`. I'll keep it but maybe verify in a quick scratch test later if cheap. Actually let me verify quickly later along with other checks (a tiny test program). I'll note to remove the sentence if not verified by the time of finalizing. Let me keep a "to verify" list:
 (a) raw SQL alias feeds a property (`select 'X' as name`) through Search.

## Ownership

| Object | Created like this | Freed by |
|---|---|---|
| Connection `TdSQLdbConnector` | `Create(nil)` | you. It frees its broker and its logger. |
| Query `TdSQLdbQuery` | `Create(Con)` or `Create(nil, Con)` | you (no owner). It frees its broker. |
| OPF | `Create(Con, 'person')` | the connection — the first argument is the component owner |
| OPF | `Create(nil, Con, 'person')` | you (or the session, for a session OPF) |
| OPF's query and table | — | the OPF |
| `Entity` of an entity-level OPF | — | the OPF |
| Entities in a `TEntities` list | loaded by `List`, `Find`, `Search` | the list (`TFPGObjectList` owns its items by default) |
| Entities loaded by a **session** OPF | — | the session, not the list — the list is switched to non-owning |
| Related entities (`Orders` of a person) | loaded by `LoadRelation` | the entity that owns the relation |
| Session OPFs and tracked instances | — | the session |

## Ground rules

- **Published properties are the columns.** There is no other mapping channel — no attributes, no fluent configuration. What does not fit goes through `IgnoredFields` / `WatchedFields` on the OPF's `Table`.
- **Identifiers are vetted where they are bound to a name.** Criteria field names, the table and key columns of relation declarations and the identifiers of the DDL records are checked with one function, `dIsPlainIdentifier` — a letter or underscore first, then letters, digits and underscores — and a value with a space, a dot or a quote is refused before any SQL runs. Table names are the exception: they reach the SQL unquoted and unvetted, so a bad one fails at the server (see [[Entities-and-mapping|Entities & mapping]]).
- **Values are parameters.** A value never becomes part of an SQL string. The log shows it inline for readability only.
- **A write needs an explicit transaction** (`StrictTransactions`, the default since 4.0).
- **One failure type per layer**, all descending from `EdException`: `EdOpf` (persistence operations, relations, sessions), `EdQuery` (the query guards and the SQLdb query broker), `EdConnection` (connection checks), `EdSqlBuilder` and `EdTable` (builders, criteria, table descriptor), `EdMigrator` (migrations and schema diff), `EdNotImplemented` (an abstract broker method that was not overridden). Errors raised by the database itself come through unchanged (on SQLdb: `ESQLDatabaseError`).
