# Logging

Every connection owns a `TdLogger`. It can write every statement, every transaction call and every error of a session with the database to a file, and hand the same lines to an event of your own. It is **off by default**.

## Turning it on

```pascal
Con := TdSQLdbConnector.Create(nil);
Con.Logger.Active := True;
Con.Logger.FileName := 'OUTPUT.LOG';
```

That is all the README example does, and it produces a file `OUTPUT_20261221.LOG` next to the program — the logger inserts the date between the name and the extension, so every day gets its own file.

| Property | Meaning |
|---|---|
| `Active` | the switch; `False` by default |
| `FileName` | the base name; empty by default — nothing is written until it is set |
| `Directory` | where the files go; the current directory when empty |
| `Overwrite` | `False` (default) appends to an existing file, `True` recreates it |
| `Filter` | which kinds of lines pass; `[ltTransaction, ltSQL, ltCustom]` by default |
| `OnLogging` | `procedure(const AType: TdLogType; const AMsg: string) of object` — every line that passes the filter |

The file is opened with shared access, so several loggers — or a viewer — can use it at once, and the writes of concurrent loggers are serialised: records interleave instead of overwriting each other.

## The kinds of lines

`TdLogType` names them:

| Kind | Default | Written when |
|---|---|---|
| `ltSQL` | on | a statement runs — `Query.Open`, `Query.Execute`, `AddSql` |
| `ltTransaction` | on | a transaction call runs — `StartTransaction`, `Commit`, `Rollback`, the scopes, the query's `Apply`/`Undo`/… |
| `ltCustom` | on | the mapping helpers of the query (`GetFields`, `SetParams`, `ApplyUpdates`, …) and **your own** lines |
| `ltConnection` | off | `Connect`, `Disconnect` |
| `ltErrors` | off | a statement or a call failed — the message of the exception |

Errors and connection events are **not** in the default filter. To see a failing statement's reason in the file, add `ltErrors`:

```pascal
Con.Logger.Filter := [ltTransaction, ltSQL, ltConnection, ltErrors, ltCustom];
```

## What a log looks like

This is the complete log of a small program with every kind enabled: it connects, creates a table, inserts two rows, reads one back and then tries to insert a key that already exists.

```
2026-12-21 14:10:36.486 - Custom: the program starts
2026-12-21 14:10:36.487 - Custom: opening the demo database
2026-12-21 14:10:36.487 - Connection: Trying Connection.Connect
2026-12-21 14:10:36.488 - Transaction: Trying Connection.StartTransaction
2026-12-21 14:10:36.488 - SQL: Trying Query.Execute: CREATE TABLE person (id INTEGER PRIMARY KEY, name TEXT NOT NULL, rate REAL NOT NULL)
2026-12-21 14:10:36.488 - Transaction: Trying Connection.Commit
2026-12-21 14:10:36.489 - Transaction: Trying Connection.StartTransaction
2026-12-21 14:10:36.489 - SQL: Trying Query.Execute: INSERT INTO person (name, rate) VALUES ('O''Neil', 1.5)
2026-12-21 14:10:36.489 - SQL: Trying Query.Execute: INSERT INTO person (name, rate) VALUES ('Waldir', 2.25)
2026-12-21 14:10:36.489 - Transaction: Trying Connection.Commit
2026-12-21 14:10:36.489 - SQL: Trying Query.Open: select id, name, rate from person
where id = 1
2026-12-21 14:10:36.489 - Transaction: Connection.StartTransaction adopts the active transaction
2026-12-21 14:10:36.489 - SQL: Trying Query.Execute: INSERT INTO person (id, name, rate) VALUES (1, 'Duplicate', 1.5)
2026-12-21 14:10:36.489 - Errors: TSQLite3Connection : UNIQUE constraint failed: person.id
2026-12-21 14:10:36.489 - Transaction: Trying Connection.Rollback
2026-12-21 14:10:36.489 - Connection: Trying Connection.Disconnect
```

The shape of a line is `yyyy-mm-dd hh:nn:ss.zzz - <Kind>: <message>`; the kind is the `TdLogType` name without `lt`. A multi-line statement (a `WHERE` on its own line, as `Get` builds it) is written as it is, on several lines.

## The SQL lines show the values

`Trying Query.Execute: INSERT INTO person (name, rate) VALUES ('O''Neil', 1.5)` — the parameters are **inlined in the log only**, for readability: strings quoted, numbers with a decimal point. The statement that reaches the database is the parameterized one, `INSERT INTO person (name, rate) VALUES (:name, :rate)`, with the values bound as parameters. An unbound parameter shows as an empty string.

Not every statement is logged with its values: the relation loaders log their statement as they build it, without the bound keys inlined (see [[Relations]]).

## Your own lines

The logger is a plain object you can use for the program's own messages:

```pascal
Con.Logger.Log(ltCustom, 'the program starts');
Con.Logger.LogFmt(ltCustom, 'opening the %s database', ['demo']);
```

`LogFmt` is `Log` with `Format`. The line is stamped like the others (`… - Custom: opening the demo database`) and passes the filter like the others, so `ltCustom` has to be in it.

## The event

`OnLogging` receives every line that passed the filter — the kind and the message **with its stamp** — right after it was written to the file. The handler fires outside the logger's lock, so it may log itself. It is the hook for routing the output elsewhere (a memo, a monitoring system) without touching the file:

```pascal
type
  TCapture = class
  public
    Sql: TStringList;
    procedure Log(const AType: TdLogType; const AMsg: string);
  end;

procedure TCapture.Log(const AType: TdLogType; const AMsg: string);
begin
  if AType = ltSQL then
    Sql.Add(AMsg);
end;

Con.Logger.OnLogging := @Capture.Log;
Con.Logger.Filter := [ltSQL];
Con.Logger.Active := True;
```

`Active` must be `True` for the event to fire: the switch gates the whole `Log` call, the event included. The handler is a method (`of object`), like the write events of the OPF.

## Notes

- The log file is held open while the logger is active. To read it from the same process, open it with shared access (`fmShareDenyNone`); to delete it, deactivate the logger first.
- A logger without a file name writes nothing, even when active.
- `TdLogger` lives in `dOpf` and has no dependency on a connection; `TdLogger.Create('name.log')` builds one for any purpose.
