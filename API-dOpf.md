# API — `dOpf`

Unit `core/dOpf.pas`: the logger, the abstract brokers, the connection, the query and the OPF classes. Uses `dClasses, dSqlBuilder, dUtils, Classes, SysUtils, DB, FGL`.

The signatures are the ones of the source. "virtual" marks what a descendant may override; a member without it is static.

## Exceptions

| Class | Raised by |
|---|---|
| `EdNotImplemented` | a broker method that was not overridden: `Not implemented.` |
| `EdConnection` | the connection checks: `Invalid broker class: "%s".`, `Broker not assigned.`, `Invalid logger class: "%s".`, `StartTransaction: a transaction is already active.`, `RunInTransaction: the procedure is not assigned.` |
| `EdQuery` | the query checks: `Invalid broker class: "%s".`, `Broker not assigned.`, `Invalid connection class: "%s".`, and the strict-transaction guards |
| `EdOpf` | the OPF operations, and the relations and sessions built on them |

All four descend from `EdException` (`dClasses`). See [[Connection & transactions|Connection-and-transactions]] for the guard messages.

## Simple types

```pascal
TdOpfUpdateKind = (ukAdd, ukModify, ukRemove);                 // the operation of a running write, Opf.UpdateKind
TdTransactionProc = procedure of object;                       // the body of a RunInTransaction scope
TdLogType = (ltTransaction, ltSQL, ltConnection, ltErrors, ltCustom);
TdLogFilter = set of TdLogType;
TdLoggingEvent = procedure(const AType: TdLogType; const AMsg: string) of object;
```

## `TdLogger`

Descends from `TdObject`. See [[Logging]].

| Member | Meaning |
|---|---|
| `constructor Create(const AFileName: TFileName)` | the base file name; `''` writes nothing |
| `destructor Destroy` | frees the stream |
| `procedure Log(const AType: TdLogType; AMsg: string)` | writes one line when active and the kind passes the filter, then fires `OnLogging` |
| `procedure LogFmt(const AType: TdLogType; const AMsg: string; const AArgs: array of const)` | `Log` with `Format` |
| `property Active: Boolean` (published) | default `False` |
| `property Directory: string` (published) | the folder; the current directory when empty |
| `property Filter: TdLogFilter` (published) | default `[ltTransaction, ltSQL, ltCustom]` |
| `property FileName: TFileName` (published) | the date is inserted before the extension: `OUTPUT.LOG` → `OUTPUT_20261221.LOG` |
| `property Overwrite: Boolean` (published) | `False` appends, `True` recreates |
| `property OnLogging: TdLoggingEvent` (published) | every line that passed the filter, with its stamp |

## `TdConnectionBroker`

Descends from `TdObject`. Abstract by convention: every method below raises `EdNotImplemented` except the constructor.

| Member | Meaning |
|---|---|
| `constructor Create; virtual` | |
| `procedure Connect; virtual` · `procedure Disconnect; virtual` | the connection life cycle |
| `procedure StartTransaction; virtual` · `Commit` · `CommitRetaining` · `Rollback` · `RollbackRetaining` | the transaction calls |
| `function InTransaction: Boolean; virtual` | whether a transaction is active |
| `property Connection: TObject read GetConnection` | the native connection object |
| `property Transaction: TObject read GetTransaction` | the native transaction object |
| `property Connected: Boolean read GetConnected write SetConnected` | |
| `property Driver, Database, User, Password, Host: string` (published) | the settings, a virtual getter and setter each (`GetDriver`/`SetDriver`, …) |
| `property Port: Integer` (published) | |
| `property ConnectorType: string` (published) | |

## `TdGConnection<T1, T2>`

`T1` is the connection broker, `T2` the logger; both are checked in the constructor (`T1` must inherit `TdConnectionBroker`, `T2` `TdLogger`). Descends from `TdComponent`.

| Member | Meaning |
|---|---|
| `constructor Create(AOwner: TComponent); override` | creates `T1.Create` and `T2.Create('')`; `StrictTransactions` is `True` |
| `destructor Destroy` | frees the broker and the logger |
| `procedure Connect` · `procedure Disconnect` | through the broker, with logging |
| `procedure StartTransaction` | starts a transaction, or adopts one the driver started implicitly |
| `procedure Commit` · `procedure CommitIfActive` · `procedure CommitRetaining` | |
| `procedure Rollback` · `procedure RollbackRetaining` | |
| `function InTransaction: Boolean` | the broker's answer |
| `procedure NoteTransactionState` | takes note of the state (the queries call it around their statements) |
| `function TransactionsEnded: Integer` | how many transactions ended as far as the connection saw |
| `procedure RunInTransaction(AProc: TdTransactionProc)` | a scope: commit on success, rollback on error |
| `property Broker: T1` · `property Logger: T2` | |
| `property Connected: Boolean` | |
| `property StrictTransactions: Boolean` | default `True` |
| `property ExplicitTransaction: Boolean` | `True` from `StartTransaction`/`RunInTransaction` until that transaction ends |
| `property Driver, Database, User, Password, Host: string` (published) · `Port: Integer` · `ConnectorType: string` | forwarded to the broker |
| `procedure CheckBrokerClass; virtual` · `procedure CheckBroker; virtual` · `procedure CheckLoggerClass; virtual` (protected) | the constructor's checks |

## `TdQueryBroker`

Descends from `TdObject`. Abstract by convention; the two members with a real default are marked.

| Member | Meaning |
|---|---|
| `constructor Create; virtual` | |
| `procedure ApplyUpdates; virtual` · `CancelUpdates` · `Apply` · `ApplyRetaining` · `Undo` · `UndoRetaining` · `Commit` · `Rollback` | the cached-update and transaction calls |
| `procedure Append; virtual` · `Insert` · `Edit` · `Cancel` · `Delete` · `Post` | the dataset edits |
| `procedure Open; virtual` · `Close` · `Refresh` · `First` · `Prior` · `Next` · `Last` | the cursor |
| `procedure Execute; virtual` | a statement that returns no cursor |
| `function RowsAffected: Int64; virtual` | |
| `function GetLastInsertId: Int64; virtual` | **real default:** 0, no generated key |
| `function LimitClause(const ACount, AOffset: Integer): string; virtual` | **real default:** `LIMIT n` and ` OFFSET m` when the offset is positive |
| `function Locate(const AKeyFields: string; const AKeyValues: Variant; const AOptions: TLocateOptions = []): Boolean; virtual` | |
| `function Param(const AName: string): TParam; virtual` · `Field(const AName: string): TField` · `FieldDef(const AName: string): TFieldDef` | lookup by name |
| `function Count: Int64; virtual` · `IsEmpty: Boolean` | |
| `function GetBookmark: TBookmark; virtual` · `procedure GotoBookmark(ABookmark: TBookmark); virtual` | |
| `property BOF, EOF: Boolean` · `Bookmark` · `Modified: Boolean` · `Position: Int64` | |
| `property Active: Boolean` · `SQL: TStrings` · `Fields: TFields` · `Params: TParams` · `State: TDataSetState` · `DataSet: TDataSet` · `FieldDefs: TFieldDefs` · `DataSource: TDataSource` · `Connection: TObject` · `UseUtf8: Boolean` (published) | a virtual getter and setter each (`GetSQL`, `GetParams`, `GetFields`, `SetConnection`, `GetConnection`, `GetUseUtf8`, `SetUseUtf8`, …) |

## `TdGQuery<T1, T2>`

`T1` is the query broker, `T2` the connection class. Descends from `TdComponent`.

| Member | Meaning |
|---|---|
| `constructor Create(AOwner: TComponent); override` | the owner is also the connection |
| `constructor Create(AOwner, AConnection: TComponent); reintroduce; virtual; overload` | owner and connection apart; the one the OPF builds its query through |
| `destructor Destroy` | frees the broker |
| `procedure GetFields(AEntity: TObject)` · `SetFields(AEntity: TObject)` | copy the current row to the object / the object to the row |
| `procedure GetParams(AEntity: TObject)` · `SetParams(AEntity: TObject)` | copy the parameters to the object / the object to the parameters |
| `procedure ApplyUpdates` · `CancelUpdates` · `Apply` · `ApplyRetaining` · `Undo` · `UndoRetaining` · `Commit` · `Rollback` | the broker's calls behind the transaction guards |
| `procedure Append` · `Insert` · `Edit` · `Cancel` · `Delete` · `Post` · `Open` · `Close` · `Refresh` · `First` · `Prior` · `Next` · `Last` | |
| `procedure Execute` | runs the statement behind the explicit-transaction guard |
| `function RowsAffected: Int64` · `GetLastInsertId: Int64` | |
| `function Locate(const AKeyFields: string; const AKeyValues: Variant; const AOptions: TLocateOptions = []): Boolean` | |
| `function Param(const AName: string): TParam` · `Field(const AName: string): TField` · `FieldDef(const AName: string): TFieldDef` | |
| `function Count: Int64` · `IsEmpty: Boolean` · `GetBookmark: TBookmark` · `procedure GotoBookmark(ABookmark: TBookmark)` | |
| `procedure AddSql(const ASql: string)` | appends a line to `SQL` |
| `property Connection: T2` · `Broker: T1` | |
| `property SQL: TStrings` · `Fields: TFields` · `FieldDefs: TFieldDefs` · `Params: TParams` | |
| `property BOF, EOF: Boolean` · `Bookmark: TBookmark` · `Modified: Boolean` · `State: TDataSetState` · `Active: Boolean` | |
| `property DataSet: TDataSet` · `DataSource: TDataSource` · `Position: Int64` · `UseUtf8: Boolean` | |
| `function CheckTransaction(const AMethod: string; ARequireExplicit: Boolean = False): Boolean; virtual` (protected) | the guard of the transaction calls |
| `procedure CheckExplicitTransaction(const AMethod: string); virtual` · `CheckReadonlyStatement(const AMethod: string); virtual` · `CheckConnection; virtual` · `CheckBrokerClass; virtual` · `CheckBroker; virtual` (protected) | the guards of the writes and of `Open` |

## `TdGEntityQuery<T1, T2, T3>`

Descends from `TdGQuery<T1, T2>` and owns one entity of the class `T3`.

| Member | Meaning |
|---|---|
| `constructor Create(AOwner: TComponent); override` · `constructor Create(AOwner, AConnection: TComponent); overload; override` | build the entity through `CreateEntity` |
| `destructor Destroy` | frees the entity through `FreeEntity` |
| `procedure GetFields` · `SetFields` · `GetParams` · `SetParams` | the parameter-less forms, for `Entity` |
| `property Entity: T3` | |
| `function CreateEntity: T3; virtual` · `procedure FreeEntity; virtual` (protected) | `T3.Create` / free it |

## `IdOpfIdentityMap`

The contract behind the session's instance cache; the OPFs see it through this interface.

```pascal
function FindInstance(AClass: TClass; const AKey: string): TObject;
procedure TrackInstance(AClass: TClass; const AKey: string; AInstance: TObject);
procedure TrackUnidentified(AInstance: TObject);
procedure EvictInstance(AClass: TClass; const AKey: string; AEpoch: Integer);
function TrackedCount(AClass: TClass): Integer;
```

A key is the framed primary-key tuple of a row (`dFrameKeyComponent`); an empty key means the row has no identity. `TrackInstance` raises `EdOpf` when the key is already tracked.

## `IdOpfWorkQueue`, `TdWorkExec`, `IdOpfWorkTarget`

The deferred-write queue behind the session's unit of work, and the executor factory the session reads.

```pascal
TdWorkExec = procedure(AEntity: TObject; AFlag: Boolean) of object;

IdOpfWorkQueue = interface
  function GetDeferred: Boolean;
  procedure EnqueueTrack(AEntity: TObject; AClass: TClass; AUpdateExec: TdWorkExec; AOwner: TObject);
  procedure EnqueueInsert(AEntity: TObject; AClass: TClass; AIgnorePK: Boolean; AExec: TdWorkExec; AOwner: TObject);
  procedure EnqueueUpdate(AEntity: TObject; AClass: TClass; AIgnorePK: Boolean; AExec: TdWorkExec; AOwner: TObject);
  procedure EnqueueDelete(AEntity: TObject; AClass: TClass; AIgnoreProps: Boolean; AExec: TdWorkExec; AOwner: TObject);
  procedure DropEntriesOf(AOwner: TObject);
end;

IdOpfWorkTarget = interface
  function InsertExecutor: TdWorkExec;
  function UpdateExecutor: TdWorkExec;
  function DeleteExecutor: TdWorkExec;
  function TakeFailure(out AMsg: string; out AApplied: Boolean): TClass;
  function WrittenSnapshot: string;
  function StatementEpoch: Integer;
end;
```

## `TdGOpf<T1, T2; T3: TObject>`

`T1` the connection class, `T2` the query class, `T3` the entity class. Descends from `TdComponent` and implements `IdOpfWorkTarget`. See [[CRUD]] and [[Querying]].

Nested types: `TTable = specialize TdGTable<T3>`, `TSelectBuilder`, `TInsertBuilder`, `TUpdateBuilder`, `TDeleteBuilder`, `TEntities = specialize TFPGObjectList<T3>`.

| Member | Meaning |
|---|---|
| `constructor Create(AConnection: T1; const ATableName: string); reintroduce; virtual; overload` | the connection is the owner: the OPF dies with it |
| `constructor Create(AOwner: TComponent; AConnection: T1; const ATableName: string); reintroduce; virtual; overload` | owner and connection apart |
| `destructor Destroy` | frees the query and the table |
| `procedure GetFieldNames(out AFieldNames: string); virtual` | the column list, `id, name` |
| `procedure GetConditions(out APairs: string; const AIgnoreProperties: Boolean = True); virtual` · `function GetConditions(const AIgnoreProperties: Boolean = True): string; virtual` | the key condition, `id = :id` |
| `procedure SetSql(const ASql: string); virtual` · `procedure SetParams(AEntity: TObject); virtual` · `procedure GetFields(AEntity: TObject); virtual` | the mapping calls |
| `function Get(AEntity: T3; const AFillingObjectFilter: Boolean = True): Boolean; virtual` | the row by key |
| `function Find(AEntity: T3; ACriteria: TdCriteria; const AFillingObjectFilter: Boolean = True): Boolean; overload; virtual` | |
| `function Find(AEntity: T3; AEntities: TEntities; ACriteria: TdCriteria; const AFillingObjectFilter: Boolean = True): Boolean; overload; virtual` | |
| `function Search(AEntity: T3; AEntities: TEntities; AParams: TObject = nil; const ASql: string = ''; const AFillingObjectFilter: Boolean = True): Boolean; virtual` | raw SQL |
| `function List(AEntities: TEntities; AParams: TObject = nil; const ASql: string = ''): Boolean; overload; virtual` | |
| `function List(AEntities: TEntities; ACriteria: TdCriteria): Boolean; overload; virtual` | |
| `procedure Add(AEntity: T3; const AIgnorePrimaryKeys: Boolean = True); virtual` · `Modify(…)` · `Remove(AEntity: T3; const AIgnoreProperties: Boolean = True); virtual` | the writes |
| `procedure ExecuteInsert(AEntity: TObject; AIgnorePK: Boolean)` · `ExecuteUpdate(AEntity: TObject; AIgnorePK: Boolean)` · `ExecuteDelete(AEntity: TObject; AIgnoreProps: Boolean)` | the executor bodies the unit of work calls |
| `function InsertExecutor: TdWorkExec` · `UpdateExecutor` · `DeleteExecutor` | the executors |
| `function TakeFailure(out AMsg: string; out AApplied: Boolean): TClass` · `function WrittenSnapshot: string` · `function StatementEpoch: Integer` | the failure report and the baseline |
| `procedure Empty; virtual` | `delete from <table>` |
| `procedure Commit; virtual` · `Rollback; virtual` · `Apply; virtual` · `Discard; virtual` | through the query |
| `property Connection: T1` · `Query: T2` | |
| `property IdentityMap: IdOpfIdentityMap` · `WorkQueue: IdOpfWorkQueue` | set by the session OPF constructors, `nil` outside a session |
| `property Table: TTable` · `UseUtf8: Boolean` · `UpdateKind: TdOpfUpdateKind` · `FieldQuote: String` | |
| `property OnUpdating: TNotifyEvent` · `OnUpdated: TNotifyEvent` | the write events, `Sender` is the entity |
| protected virtuals: `CreateTable: TTable` · `FreeTable` · `CheckEntity(AEntity: T3)` · `CheckEntities(AEntities: TEntities)` · `CheckTableName` · `InternalFind(AEntity: T3; const ACondition: string; const AFillingObjectFilter: Boolean): Boolean` · `InternalCriteriaFind(AEntity: T3; AEntities: TEntities; ACriteria: TdCriteria; const AFillingObjectFilter: Boolean): Boolean` · `PopulateEntities(AEntities: TEntities)` · `DoUpdating(AEntity: T3)` · `DoUpdated(AEntity: T3)` | what a descendant may override |

## `TdGEntityOpf<T1, T2; T3: TObject>`

Descends from `TdGOpf<T1, T2, T3>` and owns one entity the calls work on.

| Member | Meaning |
|---|---|
| `constructor Create(AConnection: T1; const ATableName: string); reintroduce; overload; override` · `constructor Create(AOwner: TComponent; AConnection: T1; const ATableName: string); reintroduce; overload; override` | |
| `destructor Destroy` | frees the entity |
| `function Get(const AFillingObjectFilter: Boolean = True): Boolean; overload` | |
| `function Find(ACriteria: TdCriteria; const AFillingObjectFilter: Boolean = True): Boolean; overload` | |
| `function Find(AEntities: TEntities; ACriteria: TdCriteria; const AFillingObjectFilter: Boolean = True): Boolean; overload` | |
| `function List(AEntities: TEntities; AParams: TObject = nil; const ASql: string = ''; const AFillingObjectFilter: Boolean = True): Boolean; overload` | |
| `function List(AEntities: TEntities; ACriteria: TdCriteria): Boolean; reintroduce; overload` | |
| `function Search(AEntities: TEntities; AParams: TObject = nil; const ASql: string = ''; const AFillingObjectFilter: Boolean = True): Boolean; overload` | |
| `procedure Add(const AIgnorePrimaryKeys: Boolean = True); overload` · `Modify(const AIgnorePrimaryKeys: Boolean = True); overload` · `Remove(const AIgnoreProperties: Boolean = True); overload` | |
| `property Entity: T3` | |
| protected virtuals: `FillEntity` · `CreateEntity: T3` · `FreeEntity` | |
