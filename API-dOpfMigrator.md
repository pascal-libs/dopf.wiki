# API — `dOpfMigrator`

Unit `core/dOpfMigrator.pas`: the versioned migrator, the single-statement DDL and the schema diff. Uses `dSqlBuilder, dUtils, dClasses, FGL, SysUtils, Classes`.

Exception: `EdMigrator`. See [[DDL & migrations|DDL-and-migrations]] for the behaviour.

## `TdMigration`

One registered migration. Descends from `TdObject`.

| Member | Meaning |
|---|---|
| `constructor Create(ANumber: Integer; const AName: string; AUp: TStrings; ADown: TStrings)` | copies the operator lists — the caller may change or free its objects afterwards |
| `destructor Destroy` | |
| `function HasDown: Boolean` | `True` when the down list carries at least one operator |
| `property Number: Integer` · `Name: string` | |

`TdMigrationList = specialize TFPGObjectList<TdMigration>` and `TdVersionNumbers = specialize TFPGList<Integer>` are the named specializations the migrator uses.

## `TdGMigrator<T1, T2>`

`T1` is the connection class, `T2` the query class. Descends from `TdComponent`; the connection is the component owner, the migrator dies with it. `TdSQLdbMigrator` is the SQLdb specialization.

The class functions must be called through a specialization — `TdSQLdbMigrator.VersionTableDdl(…)`, not `TdGMigrator.…`.

### Instance members

| Member | Meaning |
|---|---|
| `constructor Create(AConnection: T1); reintroduce` · `destructor Destroy` | |
| `procedure RegisterMigration(ANumber: Integer; const AName: string; AUp: TStrings; ADown: TStrings = nil)` | keeps the list sorted by number; refuses a number already registered and one below 1 |
| `procedure MigrateUp` | applies every registered migration the version table does not list, ascending |
| `procedure MigrateDown(const AToVersion: Integer)` | undoes the applied migrations above the target, descending; the whole range is vetted first |
| `procedure ExecuteDdl(const ASql: string)` | one DDL statement under the migrator's own transaction; a blank statement is refused |
| `procedure EnsureSchema(const ATables: array of TdTableDef; const AFieldQuote: String = '')` | the schema diff, executed |
| `function PlanSchema(const ATables: array of TdTableDef; const AFieldQuote: String = ''): TStringList` | the same diff as a list of statements, the caller frees it |
| `property Connection: T1` | |
| `property VersionTableName: string` | default `schema_version`; only a plain identifier is taken, anything else is refused with `EdMigrator` and the name in force stays |
| `property UseUtf8: Boolean` | the codec of the underlying query |

### Class members

| Member | Meaning |
|---|---|
| `class procedure CheckDialectSupported(const AConnectorType: string)` | `EdMigrator` for every connector type but SQLite, PostgreSQL and MySQL (classified by substring) |
| `class function VersionTableExistsSql(const ADialect: TdSqlDialect): string` | the `SELECT` that answers the version table's presence |
| `class function TableExistsSql(const ADialect: TdSqlDialect): string` | the presence look of a table for the schema diff |
| `class function TableColumnsSql(const ADialect: TdSqlDialect; const ATableName: string): string` | the statement that reads a table's columns |
| `class function VersionTableDdl(const ADialect: TdSqlDialect; const ATableName: string): string` | the `CREATE TABLE` of the version table |
| `class function QuotedIdentifier(const AName: string; const ADialect: TdSqlDialect): string` | double quotes on SQLite and PostgreSQL, backticks on MySQL |

### The SQL behind the class functions

As a run printed it for the three dialects:

| | SQLite | PostgreSQL | MySQL |
|---|---|---|---|
| version table DDL | `CREATE TABLE IF NOT EXISTS "schema_version" (version INTEGER PRIMARY KEY, name TEXT NOT NULL)` | the same shape | ``CREATE TABLE IF NOT EXISTS `schema_version` (version INT PRIMARY KEY, name TEXT NOT NULL)`` |
| version table look | `SELECT name FROM sqlite_master WHERE type = 'table' AND name = :version_table` | `SELECT table_name FROM information_schema.tables WHERE table_name = :version_table AND table_schema = current_schema() AND table_type = 'BASE TABLE'` | the same with `DATABASE()` instead of `current_schema()` |
| table look | the version table look with `:table_name` | the same | the same |
| columns | `PRAGMA table_info(person)` | `SELECT column_name, data_type FROM information_schema.columns WHERE table_name = :table_name AND table_schema = current_schema() ORDER BY ordinal_position` | the same with `DATABASE()` |

Inside a migration, each operator runs as written (no parameters), then the version row is written — an `INSERT` on the way up, a `DELETE` on the way down — and the transaction commits. The applied versions are read with `SELECT version FROM <quoted table> ORDER BY version`.

### The machinery of the diff

Private class functions, listed for reference only — a program cannot call them:

| Member | Meaning |
|---|---|
| `class function AffinityClassOf(const AWord: string): string` | the SQLite affinity rules applied to a declared word — `INTEGER`, `TEXT`, `BLOB`, `REAL` or `NUMERIC` |
| `class function IsDateFamilyWord(const AWord: string): Boolean` | the words that start with `DATE` or `TIME` |
| `class function SameDeclaredType(const ADeclared, AWanted: string; const ADialect: TdSqlDialect): Boolean` | whether a database column reads like the definition's type — the affinity classes, the date/time family, and MySQL's `BOOLEAN`/`TINYINT` |
