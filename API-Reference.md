# API reference

One page per unit, with the declarations as the source has them and a line on what each member does. The pages describe the behaviour; this is the place to look a name up.

| Unit | Folder | Page |
|---|---|---|
| `dOpf` | `core/` | [dOpf — exceptions, logger, brokers, connection, query, OPF](/pascal-libs/dopf/wiki/API-dOpf) |
| `dSQLdbBroker` | `brokers/` | [dSQLdbBroker — the SQLdb back end and its specializations](/pascal-libs/dopf/wiki/API-dSQLdbBroker) |
| `dSqlBuilder` | `core/` | [dSqlBuilder — table descriptor, statement builders, DDL records, criteria](/pascal-libs/dopf/wiki/API-dSqlBuilder) |
| `dOpfRelations` | `core/` | [dOpfRelations — relation declarations, metadata, relational OPF](/pascal-libs/dopf/wiki/API-dOpfRelations) |
| `dOpfSession` | `core/` | [dOpfSession — identity map, unit of work, session](/pascal-libs/dopf/wiki/API-dOpfSession) |
| `dOpfMigrator` | `core/` | [dOpfMigrator — migrations, DDL, schema diff](/pascal-libs/dopf/wiki/API-dOpfMigrator) |
| `dUtils`, `dNullable`, `dOpfTableRegistry`, `dClasses` | `core/` | [dUtils & the small units — mapping, nullable wrappers, table registry, base classes](/pascal-libs/dopf/wiki/API-dUtils) |

`packages/dopfrt.pas` registers nothing and declares nothing: it exists to pull the ten units into the package `dOpfRT`.

## Conventions

- **Exceptions.** Every exception dOPF raises descends from `EdException` (`dClasses`); each layer has its own class — `EdNotImplemented`, `EdConnection`, `EdQuery`, `EdOpf` (`dOpf`), `EdTable`, `EdSqlBuilder` (`dSqlBuilder`), `EdMigrator` (`dOpfMigrator`). A `nil` argument reaches the mapping routines of `dUtils` as a plain `EdException`. Errors of the database itself come through unchanged.
- **Generics.** The core is generic; the SQLdb aliases (`TdSQLdbConnector`, `TdSQLdbQuery`, `TdGSQLdbOpf<T>`, …) are one-line specializations of it, all declared in `dSQLdbBroker`.
- **`virtual`** marks what a descendant may override. The brokers are abstract by convention: every method raises `EdNotImplemented` until an adapter overrides it, except the constructors and two defaults of the query broker (`GetLastInsertId` = 0, `LimitClause` = the standard clause).
- **Identifiers.** Every name that reaches the SQL unquoted is vetted by one function, `dIsPlainIdentifier` (letters, digits and underscores, a letter or an underscore first) — except the table name of the OPF's own statements.
- **Transactions.** `StrictTransactions` is on by default; a write needs an explicit transaction. The guard messages are listed under [[Connection & transactions|Connection-and-transactions]].
