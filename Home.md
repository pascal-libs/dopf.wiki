# dOPF

**Sleek, intuitive and fast object persistence (OPF / ORM) for Free Pascal / Lazarus.**

dOPF maps plain Pascal objects — classes with *published* properties — to the rows of a database table and writes the SQL for you: `INSERT`, `UPDATE`, `DELETE`, a `SELECT` by primary key, typed criteria with bound parameters. It runs on top of FCL-DB, the database layer of Free Pascal (it talks to the server through the SQLdb framework's `TSQLConnector` and `TSQLQuery`), so every database SQLdb can connect to is a candidate.

```pascal
opf.Entity.Name := 'Waldir';
opf.Add;                  // INSERT INTO person (name) VALUES (:name)
WriteLn(opf.Entity.Id);   // the key the database generated, read back into the entity
```

No attributes, no mapping files, no base class to inherit: the published properties of your class *are* the columns, and one generic class specialized over that class is the whole data access layer.

## What you get

| | |
|---|---|
| **CRUD from published properties** | `Add`, `Modify`, `Remove`, `Get` generate their statement from the entity's published properties and bind every value as a parameter. Generated keys are read back into the entity. See [Entities & mapping](/pascal-libs/dopf/wiki/Entities-and-mapping) and [CRUD](/pascal-libs/dopf/wiki/CRUD). |
| **Typed criteria** | `TdCriteria.Create.Eq('name', 'Waldir').OrderBy('id', False)` renders `WHERE name = :d_c0 ORDER BY id desc`. Field names are vetted, values are bound — there is no string to escape. See [Querying](/pascal-libs/dopf/wiki/Querying). |
| **Relations** | `HasOne`, `HasMany`, `BelongsTo`, `BelongsToMany` declared in the entity's `ConfigureRelations`, with lazy loading, batch loading (`IN (...)`, chunked) and eager loading (`LEFT JOIN`). See [Relations](/pascal-libs/dopf/wiki/Relations). |
| **Sessions** | One object instance per database row (an identity map), a unit of work with a dirty check, deferred writes and transaction scopes. See [Sessions](/pascal-libs/dopf/wiki/Sessions). |
| **Strict transactions** | Since 4.0 a write outside an explicit transaction raises `EdQuery` instead of running uncommitted or being dropped silently. See [Connection & transactions](/pascal-libs/dopf/wiki/Connection-and-transactions). |
| **SQL builders, DDL, migrations** | Standalone `SELECT`/`INSERT`/`UPDATE`/`DELETE` builders, a `CREATE TABLE` builder that reads the entity and speaks the SQLite, PostgreSQL and MySQL dialects, a versioned migrator and a schema diff. See [SQL builders](/pascal-libs/dopf/wiki/SQL-builders) and [DDL & migrations](/pascal-libs/dopf/wiki/DDL-and-migrations). |
| **Nullable columns** | `TdNullableInt`, `TdNullableStr` and the like keep `NULL` apart from a real `0` or empty string. See [Entities & mapping](/pascal-libs/dopf/wiki/Entities-and-mapping). |
| **Logging** | Every statement and transaction call can be logged to a file and to an event of your own. See [Logging](/pascal-libs/dopf/wiki/Logging). |
| **Pluggable back end** | The core knows nothing about SQLdb: a pair of broker classes adapts it, and you can write your own. See [Custom brokers](/pascal-libs/dopf/wiki/Custom-brokers). |

## How the pieces fit

```mermaid
flowchart TB
    E["Your entity class<br/>published properties = columns"]
    subgraph SP["Specialize over the entity class"]
        A["TdGSQLdbEntityOpf<br/>CRUD with an Entity"]
        R["TdGSQLdbRelationalEntityOpf<br/>relations"]
        S["TdGSQLdbSessionOpf<br/>unit of work of a session"]
        M["TdSQLdbMigrator<br/>migrations, schema diff"]
    end
    subgraph CORE["Generic core (core/)"]
        O["TdGOpf, TdGEntityOpf"]
        REL["TdGRelationalOpf"]
        SES["TdGSession"]
        MIG["TdGMigrator"]
        Q["TdGQuery"]
        C["TdGConnection"]
        U["dSqlBuilder, dUtils, dNullable"]
    end
    BRK["Brokers<br/>TdConnectionBroker, TdQueryBroker"]
    SQLDB["SQLdb broker (brokers/dsqldbbroker.pas)<br/>TSQLConnector, TSQLQuery"]
    DB[("Database")]
    E --- SP
    A --> O
    R --> REL
    REL --> O
    S --> SES
    M --> MIG
    O --> Q
    REL --> Q
    SES --> O
    MIG --> Q
    O --- U
    Q --> C
    C --> BRK
    Q --> BRK
    BRK --> SQLDB
    SQLDB --> DB
```

The names above are the SQLdb specializations you use in a program; everything generic behind them is described in [[Architecture]].

## Which databases are supported

The statements dOPF writes are plain SQL with named parameters (`:name`), so the CRUD paths do not depend on a particular server. Three servers have dedicated support in the code — SQLite, PostgreSQL and MySQL/MariaDB:

| Feature | SQLite | PostgreSQL | MySQL / MariaDB | any other SQLdb connector |
|---|---|---|---|---|
| CRUD, criteria | yes | yes | yes | plain SQL, nothing server-specific |
| Key read-back after `Add` | `select last_insert_rowid()` | `select lastval()` | `select LAST_INSERT_ID()` | not reported, the key stays as it was |
| `Limit` / `Offset` of a criteria | yes | yes | yes | raises `EdQuery` |
| `CREATE TABLE` rendering | SQLite dialect | PostgreSQL dialect | MySQL dialect | not offered |
| Migrator, schema diff | yes | yes | yes | raises `EdMigrator` |

The automated test suite runs against in-memory SQLite databases; the PostgreSQL and MySQL branches are covered by comparing the generated SQL, not by a live server.

## Where to go

| Page | What it covers |
|---|---|
| [Getting started](/pascal-libs/dopf/wiki/Getting-started) | Installing the package and writing the first program |
| [Architecture](/pascal-libs/dopf/wiki/Architecture) | Units, layers, ownership, how a statement travels |
| [Connection & transactions](/pascal-libs/dopf/wiki/Connection-and-transactions) | Connecting, transactions, the strict mode |
| [Logging](/pascal-libs/dopf/wiki/Logging) | The built-in logger |
| [Entities & mapping](/pascal-libs/dopf/wiki/Entities-and-mapping) | Entity classes, property-to-column mapping, nullable values, `UseUtf8` |
| [CRUD](/pascal-libs/dopf/wiki/CRUD) | `Add`, `Modify`, `Remove`, `Get`, write events |
| [Querying](/pascal-libs/dopf/wiki/Querying) | Lists, criteria, raw SQL through `Search` |
| [Relations](/pascal-libs/dopf/wiki/Relations) | Declaring and loading relations |
| [Sessions](/pascal-libs/dopf/wiki/Sessions) | Identity map, deferred writes, transaction scopes |
| [SQL builders](/pascal-libs/dopf/wiki/SQL-builders) | Statement builders used stand-alone |
| [DDL & migrations](/pascal-libs/dopf/wiki/DDL-and-migrations) | `CREATE TABLE` from an entity, versioned migrations, schema diff |
| [Custom brokers](/pascal-libs/dopf/wiki/Custom-brokers) | Adapting dOPF to another database API |
| [API reference](/pascal-libs/dopf/wiki/API-Reference) | One page per unit |
| [Testing & demos](/pascal-libs/dopf/wiki/Testing-and-demos) | Running the tests, the demo programs |
| [FAQ](/pascal-libs/dopf/wiki/FAQ) | Common questions |
| [Versioning & releases](/pascal-libs/dopf/wiki/Versioning-and-releases) | Version numbers, releases, OPM publication |

## Project facts

- Current version: **4.1.5.1** (see [[Versioning & releases|Versioning-and-releases]]).
- License: GNU LGPL 2.1 with a static-linking exception — you may link dOPF with independent modules and distribute the resulting executable under terms of your choice (`LICENSE.txt` in the repository).
- Pure FCL: the library uses no LCL and works in console programs, services and GUI applications alike.
- Copyright (C) 2014 Silvio Clecio; contributors are listed in `CONTRIBUTORS.txt`.
