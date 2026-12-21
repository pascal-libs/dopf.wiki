# API — `dOpfSession`

Unit `core/dOpfSession.pas`: the identity map, the unit of work (the deferred-write queue) and the session. Uses `Classes, SysUtils, FGL, dClasses, dOpf` (and `dUtils` in the implementation).

Exception: `EdOpf`. See [[Sessions]] for the behaviour.

## `TdIdentityMap`

`class(TdComponent, IdOpfIdentityMap)` — the identity map of a session: one live instance per database row per session, keyed by entity class plus the framed primary-key tuple of the row. The map owns every tracked instance until the session dies.

| Member | Meaning |
|---|---|
| `constructor Create(AOwner: TComponent); override` · `destructor Destroy` | |
| `function FindInstance(AClass: TClass; const AKey: string): TObject` | the tracked instance of the row, or `nil` |
| `procedure TrackInstance(AClass: TClass; const AKey: string; AInstance: TObject)` | tracks under `AClass`+`AKey`; `EdOpf` when the key is already tracked |
| `procedure TrackUnidentified(AInstance: TObject)` | tracks without a lookup entry (a row without identity) |
| `procedure EvictInstance(AClass: TClass; const AKey: string; AEpoch: Integer)` | drops the lookup entry only; the instance stays alive. `AEpoch` is the transaction the delete ran in — the eviction is journalled under it |
| `procedure CommitEvictions` | the deletes are permanent: the journal empties |
| `procedure RollbackEvictions(AFromEpoch: Integer = 0)` | the rows of the transaction being rolled back are back, their lookup entries with them |
| `procedure RetireEndedEvictions(ABeforeEpoch: Integer)` | drops the records of the transactions that are over |
| `function TrackedCount(AClass: TClass): Integer` | |

## The unit of work

```pascal
TdWorkKind = (wkTrack, wkInsert, wkUpdate, wkDelete);      // a membership or a one-shot operation
TdFlushPhase = (fpInsert, fpDirty, fpDelete);              // the phases of a Flush, in order

TdWorkState = record                                          // a registration as the queue holds it
  Kind: TdWorkKind; Exec: TdWorkExec; Owner: TObject; Target: IdOpfWorkTarget;
  IgnorePK: Boolean; IgnoreProps: Boolean; Snapshot: string;
end;
```

### `TdWorkEntry`

One queued unit of work: the entity instance (not owned), its class, the creation order `Seq`, the snapshot of the dirty check, the executor `Exec` (the OPF's `Execute*`), the owner OPF and the reporting target, the flags of `Add`/`Modify`/`Remove`.

| Member | Meaning |
|---|---|
| `function TakeFailure(out AClass: TClass; out AMsg: string; out AApplied: Boolean): Boolean` | the failure the executor recorded, taking it |
| `function WrittenSnapshot: string` | the published values as the statement wrote them — the baseline of the membership to come |
| `function StatementEpoch: Integer` | the transaction the statement ran in |
| `function Registration: TdWorkState` · `procedure Restore(const ARegistration: TdWorkState)` | the registration as it stands, and its restoration by a rollback |

### `TdWorkOp`

One statement a `Flush` ran while its transaction is still open. `constructor Create(AEntry: TdWorkEntry; AKind: TdWorkKind; const APrev: TdWorkState)`; fields `Entry`, `Kind`, `Prev` (the registration as it was before the statement ran), `Epoch`, `Parked`.

### `TdUnitOfWork`

`class(TdComponent, IdOpfWorkQueue)` — the deferred-write queue. One entry per entity instance: an explicit operation replaces a pending one, `Track` only fills a gap, and a delete of a still-unwritten insert drops the entry.

| Member | Meaning |
|---|---|
| `constructor Create(AOwner: TComponent); override` · `destructor Destroy` | |
| `function GetDeferred: Boolean` · `procedure SetDeferred(AValue: Boolean)` | the switch |
| `procedure EnqueueTrack(AEntity: TObject; AClass: TClass; AUpdateExec: TdWorkExec; AOwner: TObject)` | registers a dirty-check membership |
| `procedure EnqueueInsert(AEntity: TObject; AClass: TClass; AIgnorePK: Boolean; AExec: TdWorkExec; AOwner: TObject)` · `EnqueueUpdate(…)` | queue an `INSERT` / an `UPDATE` |
| `procedure EnqueueDelete(AEntity: TObject; AClass: TClass; AIgnoreProps: Boolean; AExec: TdWorkExec; AOwner: TObject)` | queue a `DELETE` |
| `procedure DropEntriesOf(AOwner: TObject)` | drops every entry an OPF queued — its destructor calls it |
| `procedure Clear` | drops every entry (the session's `Rollback`); the instances stay with the identity map |
| `procedure Flush` | executes the queue in phases: inserts, then the dirty-checked entities, then the deletes |
| `property FailureClass: TClass` · `FailureMsg: string` | the failure of the last `Flush`, `nil`/`''` when it ran clean |
| `procedure CommitExecuted` | the transaction the flushes wrote in ended with a commit: the records retire |
| `procedure RetireEnded(ABeforeEpoch: Integer)` | drops the records of the transactions that are over |
| `procedure RollbackExecuted(AFromEpoch: Integer = 0)` | the transaction was rolled back: the operations are pending again |
| `property Executing: Boolean read GetExecuting` | `True` while an executor of a `Flush` runs |
| `function PendingCount: Integer` | how many entities are queued, memberships included |
| `property Deferred: Boolean read FDeferred write FDeferred` | |

## `TdGSession<TConnection>`

`class(TdComponent)` — the unit of work. `TConnection` is the connection class (`TdSQLdbConnector` for the SQLdb broker). The session owns itself (the component owner is `nil`) and never the connection.

| Member | Meaning |
|---|---|
| `constructor Create(AConnection: TConnection); reintroduce` | |
| `destructor Destroy` · `procedure Notification(AComponent: TComponent; AOperation: TOperation); override` | watches the connection and the OPFs through free notifications |
| `function FindOpf(AClass: TClass): TComponent` | the cached OPF of a class, or `nil` |
| `procedure AddOpf(AClass: TClass; AOpf: TComponent)` | takes ownership as the OPF of the class; `EdOpf` when the class is cached already |
| `procedure RequireConnection` | raises `EdOpf` when the connection is gone |
| `procedure StartTransaction` · `Commit` · `Rollback` · `function InTransaction: Boolean` | delegate to the connection, with both journals following the outcome |
| `procedure RunInTransaction(AProc: TdTransactionProc)` | the connection's scope; `EdOpf` from inside a write event of a flush, `EdConnection` without a body |
| `procedure Track(AEntity: TObject)` | the dirty check on — the snapshot is taken now |
| `procedure Insert(AEntity: TObject)` · `Update(AEntity: TObject)` · `Delete(AEntity: TObject)` | the one-shot operations |
| `procedure Flush` | replays the queue; no transaction management of its own |
| `procedure Apply` | `Flush` + `Commit`; `EdOpf` when nothing was flushed and no transaction is active |
| `property Connection: TConnection` | checked: raises after the connection died |
| `property IdentityMap: TdIdentityMap` | |
| `property WorkQueue: IdOpfWorkQueue` | the queue as the OPFs see it |
| `property Deferred: Boolean` | while `True`, the session OPFs defer their writes |
| `property PendingCount: Integer` | |

## The SQLdb session OPFs

Declared in `dSQLdbBroker`: `TdSQLdbSession = specialize TdGSession<TdSQLdbConnector>`, `TdGSQLdbSessionOpf<T>` and `TdGSQLdbRelationalSessionOpf<T>` — see [[dSQLdbBroker|API-dSQLdbBroker]].
