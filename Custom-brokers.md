# Custom brokers

dOPF reaches a database through two small adapter objects — the **brokers**. The generic core (`dOpf` and its sibling units) uses the `DB` unit and knows nothing about SQLdb; the SQLdb back end is one pair of brokers, and another database API is another pair.

## The two brokers

| Broker | Adapts | Members |
|---|---|---|
| `TdConnectionBroker` | the connection | `Connect`, `Disconnect`, `StartTransaction`, `Commit`, `CommitRetaining`, `Rollback`, `RollbackRetaining`, `InTransaction`; the published settings `Driver`, `Database`, `User`, `Password`, `Host`, `Port`, `ConnectorType`; `Connection` and `Transaction` as `TObject` |
| `TdQueryBroker` | one statement over a `TDataSet` | `SQL`, `Params`, `Fields`, `FieldDefs`, `DataSource`, `UseUtf8`, `Connection`; `Open`, `Close`, `Execute`, `Post`, `Apply`, `ApplyUpdates`, `Undo`, `Commit`, `Rollback`, …; the cursor `BOF`, `EOF`, `First`, `Next`, `Locate`, `Bookmark`, `Count`, `IsEmpty`; `RowsAffected`, `GetLastInsertId`, `LimitClause` |

Both classes are abstract **by convention, not by keyword**: every virtual method raises `EdNotImplemented: Not implemented.`, except the constructors and two members of the query broker that carry a real default —

- `GetLastInsertId` answers 0 — "no generated key" — so `Add` keeps working over a broker without a key concept;
- `LimitClause` answers the standard `LIMIT n OFFSET m`.

A member an adapter leaves as it is fails on its first call. The strict-transaction guard and the `TransactionsEnded` counter live in the generic core (`TdGQuery` and `TdGConnection`), not in a broker: an adapter gets them for free.

## What a working adapter overrides

For the plain OPF — `Add`/`Modify`/`Remove`, `Get`/`Find`/`List`, `Apply` under the default strict mode:

- **Connection broker:** `GetConnection` (the query takes its result when it is created with a connection, as the OPF's internal query is — an OPF cannot even be built over a connection whose broker leaves it out), `StartTransaction`, `Commit`, `Rollback` and `InTransaction` (asked for by `StartTransaction` and by the transaction checks of the query — only the passive transaction look around a statement tolerates its absence, and counts nothing from then on); plus whatever the application itself calls on the connection — `Connect`/`Disconnect`, and each settings property it sets or reads (a getter and a setter each).
- **Query broker:** `SetConnection` (the hand-over above), `GetSQL`, `GetParams` and `Close` (every statement — `SetSql` closes the query first), `GetUseUtf8`/`SetUseUtf8` (whenever an entity is mapped to or from the statement), `Execute` (the writes), `Open`, `Count`, `First`, `GetEOF`, `Next` and `GetFields` (the reads), and `Apply` — or `Commit`, `Rollback`, `Undo` for the OPF methods of the same names.

`brokers/dsqldbbroker.pas` is the worked example over fcl-db's SQLdb and the reference for everything a full adapter overrides — from the `UseUtf8` switch through `LastInsertIdSql` to the criteria-pagination refusal.

## A complete minimal adapter

A broker pair that records what the OPF sends instead of running it — no database at all. It is enough for the three writes of a `TdGOpf`, and it compiles and runs as it stands:

```pascal
program brokerdemo;

{$mode objfpc}{$H+}

uses
  SysUtils, Classes, DB, dOpf;

type
  TPerson = class(TObject)
  private
    FId: Int64;
    FName: string;
  published
    property Id: Int64 read FId write FId;
    property Name: string read FName write FName;
  end;

  { TCountConnBroker - the transaction calls are counted, nothing is opened }

  TCountConnBroker = class(TdConnectionBroker)
  public
    InTx: Boolean;
    procedure StartTransaction; override;
    procedure Commit; override;
    procedure Rollback; override;
    function InTransaction: Boolean; override;
  protected
    function GetConnection: TObject; override;
  end;

  { TRecordQueryBroker - keeps the statement and its parameters and records
    what reaches Execute; no dataset is behind it }

  TRecordQueryBroker = class(TdQueryBroker)
  private
    FSQL: TStringList;
    FParams: TParams;
    FUtf8: Boolean;
    FConnection: TObject;
  public
    Executed: TStringList;
    ApplyCount: Integer;
    constructor Create; override;
    destructor Destroy; override;
    procedure Close; override;
    procedure Execute; override;
    procedure Apply; override;
    procedure SqlChanged(Sender: TObject);
  protected
    function GetSQL: TStrings; override;
    function GetParams: TParams; override;
    function GetUseUtf8: Boolean; override;
    procedure SetUseUtf8(const AValue: Boolean); override;
    function GetConnection: TObject; override;
    procedure SetConnection(AValue: TObject); override;
  end;

  // the pair, wired into the generic core
  TCountConnector = specialize TdGConnection<TCountConnBroker, TdLogger>;
  TRecordQuery = specialize TdGQuery<TRecordQueryBroker, TCountConnector>;
  TPersonQuery = specialize TdGEntityQuery<TRecordQueryBroker, TCountConnector, TPerson>;
  TPersonOpf = specialize TdGOpf<TCountConnector, TPersonQuery, TPerson>;

function TCountConnBroker.GetConnection: TObject;
begin
  Result := Self;                   // the query is handed something, not nil
end;

procedure TCountConnBroker.StartTransaction;
begin
  InTx := True;
end;

procedure TCountConnBroker.Commit;
begin
  InTx := False;
end;

procedure TCountConnBroker.Rollback;
begin
  InTx := False;
end;

function TCountConnBroker.InTransaction: Boolean;
begin
  Result := InTx;
end;

constructor TRecordQueryBroker.Create;
begin
  inherited Create;
  FSQL := TStringList.Create;
  FSQL.OnChange := @SqlChanged;
  FParams := TParams.Create;
  Executed := TStringList.Create;
end;

destructor TRecordQueryBroker.Destroy;
begin
  Executed.Free;
  FParams.Free;
  FSQL.Free;
  inherited Destroy;
end;

procedure TRecordQueryBroker.SqlChanged(Sender: TObject);
begin
  // the parameters are born from the statement text, the way the SQLdb
  // engine does it when a SQL is assigned
  FParams.ParseSQL(FSQL.Text, True);
end;

function TRecordQueryBroker.GetSQL: TStrings;
begin
  Result := FSQL;
end;

function TRecordQueryBroker.GetParams: TParams;
begin
  Result := FParams;
end;

function TRecordQueryBroker.GetUseUtf8: Boolean;
begin
  Result := FUtf8;
end;

procedure TRecordQueryBroker.SetUseUtf8(const AValue: Boolean);
begin
  FUtf8 := AValue;
end;

function TRecordQueryBroker.GetConnection: TObject;
begin
  Result := FConnection;
end;

procedure TRecordQueryBroker.SetConnection(AValue: TObject);
begin
  FConnection := AValue;
end;

procedure TRecordQueryBroker.Close;
begin
  // no dataset: nothing to close
end;

procedure TRecordQueryBroker.Execute;
var
  I: Integer;
  Line: string;
begin
  Line := Trim(FSQL.Text);
  for I := 0 to Pred(FParams.Count) do
    if not FParams[I].IsNull then
      Line += '  ' + FParams[I].Name + '=' + FParams[I].AsString;
  Executed.Add(Line);
end;

procedure TRecordQueryBroker.Apply;
begin
  Inc(ApplyCount);
end;

var
  Con: TCountConnector;
  Opf: TPersonOpf;
  Person: TPerson;
  I: Integer;
  Broker: TRecordQueryBroker;
begin
  Con := TCountConnector.Create(nil);
  Opf := TPersonOpf.Create(nil, Con, 'person');
  Person := TPerson.Create;
  try
    Con.StartTransaction;
    Person.Name := 'Waldir';
    Opf.Add(Person);                 // the key read-back reports 0: Id stays 0
    Person.Id := 7;
    Opf.Modify(Person);
    Opf.Remove(Person);
    Opf.Apply;

    Broker := Opf.Query.Broker;
    WriteLn('Execute received ', Broker.Executed.Count, ' statements:');
    for I := 0 to Pred(Broker.Executed.Count) do
      WriteLn('  ', Broker.Executed[I]);
    WriteLn('Apply called ', Broker.ApplyCount, ' time(s); InTransaction=', Con.InTransaction);
  finally
    Person.Free;
    Opf.Free;
    Con.Free;
  end;
end.
```

Output:

```
Execute received 3 statements:
  INSERT INTO person (name) VALUES (:name)  name=Waldir
  UPDATE person SET name = :name WHERE id = :id  name=Waldir  id=7
  DELETE FROM person WHERE id = :id  id=7
Apply called 1 time(s); InTransaction=TRUE
```

Three things the little program shows about the contract:

- **The parameters are the broker's to create.** The core binds values by name (`:name` ← `Name`) into whatever `Params` holds; a parameter that does not exist is skipped silently. The SQLdb engine creates them from the statement text when the SQL is assigned, and the recording broker does the same with `TParams.ParseSQL` in the SQL's `OnChange`.
- **`GetLastInsertId` may stay as it is.** `Add` asks for the generated key, gets the base class's 0 and leaves the entity's key untouched.
- **`Apply` is the broker's own `Apply`**, reached through the query's guard. Here it only counts; `InTransaction` stays `True` because the counting broker's `Apply` ends nothing.

The reads need what this pair leaves out — `Open`, `Count`, `First`, `EOF`, `Next` and `Fields` over a real `TDataSet` — and fail with `EdNotImplemented` on the first call.

## The SQLdb pair, for comparison

```pascal
TdSQLdbConnectionBroker = class(TdConnectionBroker)     // a TSQLConnector with its TSQLTransaction
TdSQLdbConnector = class(specialize TdGConnection<TdSQLdbConnectionBroker, TdLogger>);

TdSQLdbQueryBroker = class(TdQueryBroker)               // a TSQLQuery
TdSQLdbQuery = class(specialize TdGQuery<TdSQLdbQueryBroker, TdSQLdbConnector>);
TdGSQLdbEntityQuery<T1, T2> = class(specialize TdGEntityQuery<TdSQLdbQueryBroker, T1, T2>);

TdGSQLdbOpf<T> = class(specialize TdGOpf<TdSQLdbConnector, TdSQLdbQuery, T>);
TdGSQLdbEntityOpf<T> = class(specialize TdGEntityOpf<TdSQLdbConnector, TdSQLdbQuery, T>);
TdSQLdbSession = specialize TdGSession<TdSQLdbConnector>;
TdSQLdbMigrator = specialize TdGMigrator<TdSQLdbConnector, TdSQLdbQuery>;
TdGSQLdbSessionOpf<T> = class(specialize TdGEntityOpf<TdSQLdbConnector, TdSQLdbQuery, T>);
TdGSQLdbRelationalSessionOpf<T: TdRelationalEntity> = class(specialize TdGRelationalEntityOpf<TdSQLdbConnector, TdSQLdbQuery, T>);
```

A custom back end follows the same recipe: two broker subclasses, the two aliases, and the OPF aliases specialized over them. The session and the migrator need nothing more — `TdGSession<TConnection>` and `TdGMigrator<TConn, TQuery>` take the pair as parameters.

The test suite pins the contract with a hand-written adapter of its own — `TMyConnBroker` and `TMyQueryBroker` in `tests/test_dopf.pas`, the transaction calls, `GetConnection`/`SetConnection` and `Apply` and nothing more — see [[Testing & demos|Testing-and-demos]].
