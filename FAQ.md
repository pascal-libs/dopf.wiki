# FAQ

Short answers to the questions that come up first, each with a link to the page that goes into detail. Every message quoted here was produced by a program run against the sources; every statement of behaviour was checked the same way.

## Transactions and errors

**A write raises `EdQuery: "Query.Execute" requires an explicit transaction (Connection.StrictTransactions is enabled). Use Connection.StartTransaction ... Apply or Connection.RunInTransaction.`**

Since dOPF 4.0 `StrictTransactions` is on by default: `Add`, `Modify`, `Remove` and `Query.Execute` run only inside a transaction **you** opened. Bracket them with `Con.StartTransaction` … `Con.Commit`, or wrap them in `Con.RunInTransaction`. `Con.StrictTransactions := False` restores the dOPF 3 behaviour of writes inside any transaction. — [[Connection & transactions|Connection-and-transactions]]

**`Opf.Apply` (or `Opf.Commit`, `Opf.Rollback`, `Opf.Discard`) raises `"Query.Apply" requires an active transaction`.**

These four commit or roll back *through the query*, and under the strict default that needs an active transaction. Open one first — or leave the transaction to the connection, whose `Commit` and `Rollback` without a transaction are silent no-ops. — [[CRUD]]

**`StartTransaction` raises `EdConnection: StartTransaction: a transaction is already active.`**

You are already inside a transaction you opened yourself — or inside the callback of a `RunInTransaction` scope, which runs inside its own. A transaction SQLdb opened implicitly (a read before) does **not** cause this: `StartTransaction` adopts it. Keep to one transaction per unit of work; a nested scope joins the outer one. — [[Connection & transactions|Connection-and-transactions]]

**A statement failed with `ESQLDatabaseError`. What now?**

The database's own exception comes through dOPF unchanged. The transaction stays open after it: catch it, roll back, and decide. A failing `RunInTransaction` scope rolls back for you and re-raises. — [[Connection & transactions|Connection-and-transactions]]

**`Search` refuses my statement: `"Query.Open" received the write statement "delete..." …`**

`Search` reads through `Open`, and `Open` refuses a statement that starts with a write verb. A `DELETE`, `UPDATE` or DDL goes through `Query.Execute` — inside a transaction. — [[Querying]]

**What exceptions does dOPF raise?**

All of them descend from `EdException`, one class per layer: `EdConnection`, `EdQuery`, `EdOpf`, `EdSqlBuilder`, `EdTable`, `EdMigrator`, `EdNotImplemented`. A program can catch the dOPF errors with one handler and let the driver's pass. — [[API reference|API-Reference]]

## Entities and mapping

**Every published property becomes a column — also my event property, and the `INSERT` fails.**

There is no "not a column" attribute. Keep everything that is not a column out of the `published` section, or list it in `Opf.Table.IgnoredFields`. The `CREATE TABLE` builder refuses such a property by name: `EdSqlBuilder: Property "OnThing" has no column type mapping.` — [[Entities & mapping|Entities-and-mapping]]

**How do I store `NULL`?**

With a nullable wrapper property — `TdNullableInt`, `TdNullableStr`, `TdNullableDateTime`, … — created by the entity and exposed through a lazy getter. `HasValue = False` is `NULL`; a real `0` stays `0`. The mapping never creates a wrapper: a `nil` wrapper is left alone on a read, whatever the column holds. — [[Entities & mapping|Entities-and-mapping]]

**`Modify` overwrote columns I never set.**

`Modify` writes every mapped property. An entity that was not loaded from the row carries defaults in the properties you did not touch, and they are what gets written. Load first (`Get`), or restrict the write with `Opf.Table.WatchedFields`. — [[Entities & mapping|Entities-and-mapping]], [[CRUD]]

**A column is named like a reserved word (`Order`, `Group`).**

Set `Opf.FieldQuote := '"'` (`` ` `` on MySQL): the column names of the statements and of the criteria come out quoted, `"id" = :id`. — [[Entities & mapping|Entities-and-mapping]]

**Can I address a table in another schema, `myschema.person`?**

Not as a feature. The table name is lower-cased and goes into every statement unquoted and unresolved; whether the server takes `schema.table` is up to the server, and on SQLite it fails (`ESQLDatabaseError: TSQLite3Connection : no such table: myschema.person`). The DDL builder refuses such a name outright — ``EdSqlBuilder: Table name must be a plain identifier: "my table".`` Use the connection's active schema instead. — [[Entities & mapping|Entities-and-mapping]]

**Why is `Id` still 0 after `Add`?**

The generated key is read back only when dOPF may leave the key out of the `INSERT` — the default `AIgnorePrimaryKeys = True` — and only into an integer key property. `Add(False)` inserts the key you chose and reads nothing back; a string key is yours to assign; a composite key receives the first column only; a connector that cannot report the key leaves it as it was. — [[CRUD]]

**How do I validate before a write?**

In the `OnUpdating` event — its `Sender` is the entity — or by overriding the virtual `DoUpdating`. A raising handler stops the write before any statement runs. — [[CRUD]]

**Non-ASCII strings come back garbled.**

Set `Opf.UseUtf8 := True`: the entity's string properties then carry UTF-8, and dOPF converts at the dataset boundary. The dataset side stays in the system code page, so a character that code page cannot represent does not survive the round trip. — [[Entities & mapping|Entities-and-mapping]]

## Reading

**`Find` returned `False`, and my entity holds stale values.**

By design: when no row comes back, the entity is left exactly as it was. Check the result before using the values. — [[Querying]]

**`Opf.List(People, nil)` does not compile.**

On the entity-level OPF `nil` is ambiguous between the criteria and the raw-SQL overload. `Opf.List(People)` is the full select; `Opf.List(People, TdCriteria(nil))` says the same at length. On the plain OPF `Find(APerson, People, nil)` is fine. — [[Querying]]

**My list holds the rows of the previous query too.**

A load appends to the list; it is never cleared first. Call `People.Clear` before loading again (outside a session the list owns its items). — [[Querying]]

**Which object does a load fill?**

`Find` and `Search` fill `Entity` from the **first** row, the entity-level `List(People, AParams, ASql)` from the **last** one (pass `False` as the last argument to keep `Entity` out), and `List(People, ACriteria)` not at all. — [[Querying]]

**A join, a `UNION`, a projection, a subquery — how do I express that?**

The criteria API covers `WHERE`, `ORDER BY` and paging only. Anything else is raw SQL through `Search`; its parameters bind from the entity's and a params object's published properties by name, and a column alias decides which property a column feeds. — [[Querying]]

**Criteria paging raises `EdQuery: Criteria pagination is not supported for connector type "…" - use Search with an explicit SQL statement.`**

`Limit` renders `LIMIT n OFFSET m`, which SQLite, PostgreSQL and MySQL understand. For any other SQLdb connector write the paging into a `Search` statement. — [[Querying]]

## Relations and sessions

**Does `SaveWithRelations` save the related objects? Does `DeleteWithCascade` delete them?**

No — neither is implemented. `SaveWithRelations` writes the main entity only; `DeleteWithCascade` (plain relational OPF only) removes the main row only. Save the children with their own OPFs inside one transaction, and let the database cascade through `ON DELETE CASCADE` — which the link tables of a `BelongsToMany` get from the DDL builder. — [[Relations]], [[DDL & migrations|DDL-and-migrations]]

**`LoadWith` raises `EdOpf: Relation "Tags" cannot be eager-joined: load it with LoadRelationForList.`**

Eager loading joins `HasMany` and `HasOne` relations only. A `BelongsTo` loads lazily, a `BelongsToMany` in a batch. — [[Relations]]

**The same row is two different objects.**

Outside a session every load creates a fresh instance. One instance per row is what a **session** gives you: load through a session OPF (`TdGSQLdbSessionOpf<T>`) and its identity map hands out the same object for the same key. — [[Sessions]]

**`EdOpf: Class "TPerson" already has a session OPF.`**

A session has one OPF per entity class. The first `TPersonOpf.Create(Sess)` registers it; take it back with `Sess.FindOpf(TPerson)` instead of creating a second. — [[Sessions]]

**`Opf.Add` through a session OPF runs the `INSERT` at once — I expected deferred writes.**

Deferral is opt-in: `Sess.Deferred := True` makes `Add`, `Modify` and `Remove` queue until `Sess.Flush`. — [[Sessions]]

**`Sess.Apply` raises `EdOpf: Apply: nothing to commit - the flush wrote nothing and no transaction is active.`**

The queue was empty and no transaction was open, so there was nothing to apply. With work queued and no transaction, the usual strict-mode `EdQuery` comes first — open the transaction, then flush. — [[Sessions]]

**Do session lists free their items?**

No. A list a session OPF fills has `FreeObjects = False`; the session owns the tracked instances and frees them when it ends. Free the list, never the items. — [[Sessions]]

## Schema

**Does dOPF create my tables?**

Yes, in three ways: a `CREATE TABLE` rendered from the entity class in the SQLite, PostgreSQL or MySQL dialect; a versioned migrator for hand-written statements; and a schema diff (`EnsureSchema`) that creates missing tables and adds missing columns. — [[DDL & migrations|DDL-and-migrations]]

**`EnsureSchema` raises `EdMigrator: Column "Word" of table "tags" is declared "TEXT" in the database but "INTEGER" in the definition: SQLite cannot alter a column type.`**

The diff never alters a column type — it creates what is missing and refuses a column whose declared type reads differently. Migrate such a column by hand; once the database and the definition agree, the diff runs again. — [[DDL & migrations|DDL-and-migrations]]

**`MigrateUp` raises `"MigrateUp" must not run inside an explicit transaction …`**

Every migration commits its own transaction, so a failure stays with the one migration. Do not wrap `MigrateUp` or `MigrateDown` in a transaction. — [[DDL & migrations|DDL-and-migrations]]

**`EdMigrator: DDL and migrations support SQLite, PostgreSQL and MySQL only (connector type "firebird").`**

The DDL, the migrator and the schema diff speak these three dialects. CRUD and criteria work with any SQLdb connector. — [[DDL & migrations|DDL-and-migrations]]

**What does an added column look like?**

`ALTER TABLE persons ADD COLUMN email TEXT` — bare, without `NOT NULL`, which SQLite and PostgreSQL refuse on a non-empty table without a default. The rows written before read it as `NULL`. — [[DDL & migrations|DDL-and-migrations]]

## The library

**Which databases are supported?**

Every database SQLdb can connect to, for the statements dOPF writes is plain SQL with named parameters. Server-specific code exists for SQLite, PostgreSQL and MySQL/MariaDB: the key read-back, the `CREATE TABLE` dialects, the migrator and the schema diff. See the table on the [[Home]] page.

**Are PostgreSQL and MySQL tested?**

Not against a live server. The suite runs on in-memory SQLite; the PostgreSQL and MySQL branches are pinned by comparing the generated SQL and by catalog doubles. — [[Testing & demos|Testing-and-demos]]

**Does dOPF need Lazarus or the LCL?**

No. It uses FCL only — `DB`, `SQLdb`, `Classes`, `SysUtils`, `FGL`, `TypInfo`, `Contnrs`, `Variants` — and the package `dOpfRT` requires nothing but `FCL`. It works in console programs, services and GUI applications alike. — [[Getting started|Getting-started]]

**Is it thread-safe?**

Only in three places. A process-wide lock serialises the connect and disconnect transitions of all SQLdb connectors, the logger writes under its own lock, and the build of the relation metadata is serialised. A connection with its queries and OPFs is not synchronised: give each thread its own connection. — [[Connection & transactions|Connection-and-transactions]], [[Logging]]

**Can dOPF run on another database API than SQLdb?**

Yes. The core is generic over two abstract broker classes, a connection broker and a query broker; `dSQLdbBroker` is one adapter over them and you can write your own. — [[Custom brokers|Custom-brokers]], [[API — dOpf|API-dOpf]]

**How do I see the SQL that runs?**

Turn the logger on: `Con.Logger.Active := True` and `Con.Logger.FileName := 'OUTPUT.LOG'`. Every statement and transaction call is written to the file — one per day, `OUTPUT_20261221.LOG`: the logger inserts the date between the name and the extension — with the parameter values inline for readability; `OnLogging` routes the same lines to your own code. — [[Logging]]

**Who frees what?**

A query created with `Create(Con)` has no owner; an OPF created with `Create(Con, 'person')` dies with the connection; a list owns its items outside a session; a session owns its OPFs and its tracked instances; the connection is yours. The whole table: [[Architecture]].

**What is not implemented?**

`SaveWithRelations` does not save related entities and `DeleteWithCascade` does not cascade (both are marked `TODO` in the source). The schema diff creates what is missing and never changes or renames what is there. Migrations carry no parameters and are not meant to run from several processes at once. — [[Relations]], [[DDL & migrations|DDL-and-migrations]]
