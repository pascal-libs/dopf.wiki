# API — `dSQLdbBroker`

Unit `brokers/dsqldbbroker.pas`: the SQLdb back end — the two brokers over fcl-db's `TSQLConnector`/`TSQLQuery`, and every SQLdb specialization a program uses. Uses `dOpf, dOpfSession, dOpfRelations, dOpfTableRegistry, dOpfMigrator, Classes, SysUtils, SQLdb, DB`.

The driver unit (`sqlite3conn`, `pqconnection`, …) has to be in the `uses` clause of the program for SQLdb to know the driver.

## `TdSQLdbConnectionBroker`

Descends from `TdConnectionBroker`. Its constructor creates a `TSQLConnector` with one `TSQLTransaction` and sets the connector's `KeepConnection := True`. Every connection transition — `Connect`, `Disconnect`, the `Connected` property and the destructor — runs under a process-wide lock: fcl-db loads and releases the client libraries through unsynchronised global state.

| Member | SQLdb call behind it |
|---|---|
| `procedure Connect` · `procedure Disconnect` | `Connected := True` / `False` |
| `procedure StartTransaction` | connects on demand, then `Transaction.StartTransaction` |
| `procedure Commit` · `CommitRetaining` · `Rollback` · `RollbackRetaining` | the transaction's calls of the same names |
| `function InTransaction: Boolean` | `Transaction.Active` |
| `property Connection: TObject` | the `TSQLConnector` |
| `property Transaction: TObject` | its `TSQLTransaction` |
| `Database` ↔ `DatabaseName`, `Driver` and `ConnectorType` ↔ `ConnectorType`, `Host` ↔ `HostName`, `User` ↔ `UserName`, `Password` ↔ `Password`, `Port` ↔ the connector parameter `port` | the settings |

## `TdSQLdbQueryBroker`

Descends from `TdQueryBroker`. Its constructor creates a `TSQLQuery`; `SetConnection` hands it the connector's database and transaction.

| Member | SQLdb call behind it |
|---|---|
| `procedure Apply` | when a transaction is active: `ApplyUpdates(0)` if the query is modified, then `Commit`; on failure `Rollback` and re-raise |
| `procedure ApplyRetaining` | the same with `CommitRetaining` |
| `procedure Undo` · `UndoRetaining` | when active: `CancelUpdates` if modified, then `Rollback` / `RollbackRetaining` |
| `procedure Commit` · `Rollback` | `Commit` (on failure `Rollback` and re-raise) / `Rollback`, when active |
| `procedure ApplyUpdates` · `CancelUpdates` | `ApplyUpdates(0)` / `CancelUpdates` |
| `procedure Open` · `Execute` · `SetActive` | connect on demand, then `Open` / `ExecSQL` / `Active := AValue` |
| `Append`, `Insert`, `Edit`, `Cancel`, `Delete`, `Close`, `Refresh`, `First`, `Prior`, `Next`, `Last`, `Post`, `Locate`, `GetBookmark`, `GotoBookmark` | the query's calls of the same names |
| `RowsAffected` · `Count` · `IsEmpty` · `BOF` · `EOF` · `Modified` · `State` · `Position` | `RowsAffected` · `RecordCount` · `IsEmpty` · `BOF` · `EOF` · `Modified` · `State` · `RecNo` |
| `Param(AName)` · `Field(AName)` · `FieldDef(AName)` | `Params.ParamByName` · `Fields.FieldByName` · `FieldDefs.Find` |
| `class function LastInsertIdSql(const AConnectorType: string): string` | by keyword in the connector type: `select last_insert_rowid()` (\*sqlite\*), `select LAST_INSERT_ID()` (\*mysql\*, \*mariadb\*), `select lastval()` (\*postgres\*), `''` otherwise |
| `function GetLastInsertId: Int64` | runs that statement on the same connection and transaction; 0 when the type has no statement or `lastval()` raises because no sequence was touched |
| `class procedure CheckLimitClauseSupported(const AConnectorType: string)` | `EdQuery` for a connector outside the four keywords above |
| `function LimitClause(const ACount, AOffset: Integer): string` | the standard clause, after `CheckLimitClauseSupported`; `EdQuery: LimitClause requires an assigned connection.` without a connection |

## The specializations

Everything below is declared in this unit; each one is a one-line alias of a generic of the core.

```pascal
TdSQLdbConnector = class(specialize TdGConnection<TdSQLdbConnectionBroker, TdLogger>);

TdSQLdbQuery = class(specialize TdGQuery<TdSQLdbQueryBroker, TdSQLdbConnector>);
generic TdGSQLdbEntityQuery<T1, T2> = class(specialize TdGEntityQuery<TdSQLdbQueryBroker, T1, T2>);

generic TdGSQLdbOpf<T: TObject> = class(specialize TdGOpf<TdSQLdbConnector, TdSQLdbQuery, T>);
generic TdGSQLdbEntityOpf<T: TObject> = class(specialize TdGEntityOpf<TdSQLdbConnector, TdSQLdbQuery, T>);

TdSQLdbSession = specialize TdGSession<TdSQLdbConnector>;
TdSQLdbMigrator = specialize TdGMigrator<TdSQLdbConnector, TdSQLdbQuery>;

generic TdGSQLdbSessionOpf<T: TObject> = class(specialize TdGEntityOpf<TdSQLdbConnector, TdSQLdbQuery, T>)
public
  constructor Create(ASession: TdSQLdbSession); reintroduce;
end;

generic TdGSQLdbRelationalSessionOpf<T: TdRelationalEntity> = class(specialize TdGRelationalEntityOpf<TdSQLdbConnector, TdSQLdbQuery, T>)
public
  constructor Create(ASession: TdSQLdbSession); reintroduce;
end;
```

The two session OPFs take the table name from `TdTableRegistry`, receive the session's identity map and work queue, and register themselves with the session as the OPF of their entity class; a second one for the same class raises `EdOpf`. See [[Sessions]].

## Where the generics come from

| Generic | Declared in | Documented under |
|---|---|---|
| `TdGConnection`, `TdGQuery`, `TdGEntityQuery`, `TdGOpf`, `TdGEntityOpf`, `TdLogger` | `dOpf` | [API — dOpf](/pascal-libs/dopf/wiki/API-dOpf) |
| `TdGSession` | `dOpfSession` | [API — dOpfSession](/pascal-libs/dopf/wiki/API-dOpfSession) |
| `TdGRelationalOpf`, `TdGRelationalEntityOpf`, `TdRelationalEntity` | `dOpfRelations` | [API — dOpfRelations](/pascal-libs/dopf/wiki/API-dOpfRelations) |
| `TdGMigrator` | `dOpfMigrator` | [API — dOpfMigrator](/pascal-libs/dopf/wiki/API-dOpfMigrator) |
