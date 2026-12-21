# Connection & transactions

`TdSQLdbConnector` is the connection of the SQLdb back end — one object per database, holding the driver's connection, its one transaction and the logger. Every query and every OPF created for it runs through that single transaction, and since dOPF 4.0 every write has to happen inside a transaction **you** opened.

## Connecting

```pascal
uses
  dOpf, dSQLdbBroker, sqlite3conn;   // the driver unit registers the SQLdb driver

Con := TdSQLdbConnector.Create(nil);
Con.Driver := 'sqlite3';             // 'postgresql', 'mysql57', … — the SQLdb connector type
Con.Database := 'mydata.sqlite3';    // the file for SQLite, the database name for a server
Con.Host := 'db.example.org';        // servers only
Con.Port := 5432;
Con.User := 'app';
Con.Password := 'secret';
Con.Connect;
try
  ...
finally
  Con.Free;                          // frees the broker and the logger
end;
```

| Property | Meaning |
|---|---|
| `Driver`, `ConnectorType` | the same value twice: the SQLdb connector type (`TSQLConnector.ConnectorType`) |
| `Database` | `DatabaseName` of the SQLdb connector |
| `Host`, `User`, `Password` | the server address and credentials |
| `Port` | stored as the connector's `port` parameter |
| `Connected` | `True`/`False` does what `Connect`/`Disconnect` do |
| `Broker` | the `TdSQLdbConnectionBroker`; `Broker.Connection` is the underlying `TSQLConnector`, `Broker.Transaction` its `TSQLTransaction` |

The driver unit must be in the `uses` clause of the program — `sqlite3conn`, `pqconnection`, `mysql57conn`, … — because SQLdb registers a driver when its unit is linked in. On Windows the client library (`sqlite3.dll`) has to be next to the program or on the path.

What the broker does behind this:

- It creates a `TSQLConnector` with one `TSQLTransaction` and sets `KeepConnection := True`, so the physical link stays open between transactions instead of being reopened on every statement.
- Connect and disconnect transitions of all connectors of the process are serialised by a process-wide lock: FCL-DB loads and releases the client libraries through unsynchronised global state, and two connectors switching at once could corrupt memory.

Driver-specific parameters go through `Broker.Connection`. The SQLite foreign-key enforcement, for instance, is a connect-time decision the library never makes for you (`demos/ddl_diff`):

```pascal
(con.Broker.Connection as TSQLConnection).Params.Text := 'foreign_keys=ON';
con.Connect;
```

## The transaction model

SQLdb starts the connector's transaction **implicitly** on the first statement: read one row and the transaction is open. dOPF builds on that with a small set of calls on the connection:

| Call | Behaviour |
|---|---|
| `StartTransaction` | opens a transaction, or **adopts** one SQLdb started implicitly (a read before it) |
| `Commit` | commits; a no-op when none is active |
| `CommitIfActive` | commits only when a transaction is active |
| `CommitRetaining` | commits and starts a new transaction at once |
| `Rollback` | rolls back; a no-op when none is active |
| `RollbackRetaining` | rolls back and starts a new transaction at once |
| `InTransaction` | whether a transaction is active |
| `ExplicitTransaction` | `True` from `StartTransaction`/`RunInTransaction` until that transaction ends |
| `RunInTransaction(AProc)` | runs a method inside a transaction and commits it on success |
| `TransactionsEnded` | how many transactions ended as far as the connection saw — the sessions stamp their records with it |
| `NoteTransactionState` | takes note of the state; the queries call it before and after their statements |

Two facts were verified against in-memory SQLite and are worth keeping in mind:

- **A second `StartTransaction` while yours is open raises** `EdConnection: StartTransaction: a transaction is already active.` — only a transaction you started yourself counts; an implicit one is adopted:

  ```
  after a read:          InTransaction=TRUE  ExplicitTransaction=FALSE
  after StartTransaction: InTransaction=TRUE  ExplicitTransaction=TRUE
  log: Connection.StartTransaction adopts the active transaction
  ```

- **`Commit` and `Rollback` on the connection are silent no-ops without a transaction.** The same calls on a query or an OPF are not — see below.

## An explicit unit of work

```pascal
Con.StartTransaction;
try
  Opf.Add;
  Opf.Modify;
  Con.Commit;                 // or Opf.Apply — the same commit
except
  Con.Rollback;
  raise;
end;
```

Inside the scope the writes run at once; the `Commit` makes them permanent together, the `Rollback` undoes all of them. A statement that fails raises the database's exception (`ESQLDatabaseError` on SQLdb) and leaves the transaction open — roll back in the handler.

Do not start a second transaction inside: the callback of a scope runs inside its transaction already, and a `StartTransaction` there raises the `EdConnection` above.

## `RunInTransaction`: a scope without the boilerplate

`RunInTransaction` takes a method (`procedure of object`) and gives it a transaction:

```pascal
type
  TOrdersForm = class(TForm)
    procedure SaveAll;
  end;

procedure TOrdersForm.SaveAll;
begin
  Opf.Add;
  Opf.Modify;
end;

Con.RunInTransaction(@SaveAll);   // atomic: Commit on success, Rollback on error
```

What it does with a transaction that is already open depends on who started it:

| When the scope begins | The scope | On success | On error |
|---|---|---|---|
| no transaction | starts one | commits it | rolls it back |
| an **implicit** one (a read before the scope) | adopts it — nobody else would commit it | commits it | rolls it back |
| an **explicit** one (`StartTransaction` or an outer scope) | joins it | leaves it open for its owner | rolls the whole transaction back |

The promise is the same in every row — commit on success, rollback on error — and no write is left in a transaction nobody would commit. The log names the case: `Trying Connection.RunInTransaction`, `… (adopted)`, `… (joined)`. A missing callback raises `EdConnection: RunInTransaction: the procedure is not assigned.`

The exception of a failing scope is re-raised to the caller after the rollback.

## Strict transactions

`Con.StrictTransactions` is `True` by default. Under it, a write needs an **explicit** transaction — one opened with `StartTransaction` or by a `RunInTransaction` scope — and the query guards raise `EdQuery` otherwise:

| Call without an explicit transaction | Raises |
|---|---|
| `Opf.Add`, `Opf.Modify`, `Opf.Remove`, `Query.Execute`, `Opf.Empty` | `"Query.Execute" requires an explicit transaction (Connection.StrictTransactions is enabled). Use Connection.StartTransaction ... Apply or Connection.RunInTransaction.` |
| `Query.Apply`, `Query.ApplyRetaining`, `Query.ApplyUpdates` (so `Opf.Apply`) | `"Query.Apply" requires an explicit transaction (…)` |
| `Query.Post`, `Query.Delete` | the same message with the method's name |
| `Query.Open` or `Active := True` with a statement that starts with a write verb (`insert`, `update`, `delete`, `create`, `drop`, …) | `"Query.Open" received the write statement "delete..." without an explicit transaction (Connection.StrictTransactions is enabled). Use Query.Execute inside StartTransaction ... Apply or Connection.RunInTransaction.` |

The `Open` guard looks at the leading keyword only; a write wrapped in a CTE is not detected — route such statements through `Execute`.

The query-level transaction calls need an **active** transaction in strict mode: without one, `Opf.Apply`, `Opf.Commit`, `Opf.Rollback`, `Opf.Discard` raise ``EdQuery: "Query.Apply" requires an active transaction. Use Connection.StartTransaction ... Query.Apply or Connection.RunInTransaction.``

Reads need no transaction, as before.

To restore the behaviour of dOPF 3 — writes run inside whatever transaction SQLdb opened, explicit or not:

```pascal
Con.StrictTransactions := False;
```

In that compatibility mode a transaction call without an active transaction is ignored with a logged warning instead of an error: `Warning: "Query.Apply" ignored: no active transaction. Set Connection.StrictTransactions := True to turn this into an error.`

## The query: `TdSQLdbQuery`

`TdSQLdbQuery` is a thin wrapper around one `TSQLQuery`, with the guards above in front of every statement. It is what the OPFs use internally, and it is there for raw SQL:

```pascal
Q := TdSQLdbQuery.Create(Con);
try
  Con.StartTransaction;
  Q.SQL.Text := 'CREATE TABLE person (id INTEGER PRIMARY KEY, name TEXT NOT NULL)';
  Q.Execute;
  Con.Commit;
finally
  Q.Free;
end;
```

| Member | Meaning |
|---|---|
| `SQL: TStrings` | the statement text |
| `Params: TParams`, `Param(AName)` | the parameters; the SQLdb engine parses `:name` placeholders out of the text |
| `Open`, `Close` | run a select / close it |
| `Fields`, `Field(AName)` | the columns of the current row |
| `BOF`, `EOF`, `First`, `Next`, `Prior`, `Last`, `Count`, `IsEmpty`, `Bookmark` | cursor |
| `Execute` | run a statement that returns no cursor |
| `RowsAffected`, `GetLastInsertId` | after `Execute` |
| `Append`, `Insert`, `Edit`, `Post`, `Cancel`, `Delete`, `CancelUpdates`, `ApplyUpdates` | the dataset-editing API of `TSQLQuery` |
| `Apply`, `ApplyRetaining`, `Undo`, `UndoRetaining`, `Commit`, `Rollback` | transaction calls through the query (see the table below) |
| `GetFields(AEntity)`, `SetFields(AEntity)`, `GetParams(AEntity)`, `SetParams(AEntity)` | the RTTI mapping by hand: copy an object to or from the current row / the parameters |
| `AddSql(ASql)` | appends a line to `SQL` |
| `UseUtf8` | the string codec of the mapping calls |

The query's transaction calls on the SQLdb broker:

| Call | What the broker does |
|---|---|
| `Apply` | when a transaction is active: posts the query's cached updates if it is modified, then commits; on failure rolls back and re-raises |
| `ApplyRetaining` | the same with `CommitRetaining` |
| `Undo` | when active: cancels the cached updates if modified, then rolls back |
| `UndoRetaining` | the same with `RollbackRetaining` |
| `Commit` | commits; on failure rolls back and re-raises |
| `Rollback` | rolls back |

A query is created for a connection and is freed by its creator (`Create(Con)` gives it no owner). `Create(nil, Con)` is the same call with an explicit owner; an OPF builds its own query with itself as the owner, so the query dies with the OPF.
