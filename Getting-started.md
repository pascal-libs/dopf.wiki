# Getting started

This page installs dOPF and walks through a first program. The code of both examples on it was compiled against the sources and run; the output shown is what the programs printed.

## Requirements

- **Free Pascal 3.2.0 or later.** The Online Package Manager listing declares FPC 3.2.0, 3.2.2 and trunk as compatible.
- **A database SQLdb can reach.** The examples use SQLite: nothing to install on Linux, where the client library is part of the system; on Windows the SQLite client library (`sqlite3.dll`) must be reachable by the program — as a rule, put it next to the executable.
- The library itself needs nothing beyond FCL (`DB`, `SQLdb`, `Classes`, `SysUtils`, `FGL`, `TypInfo`, `Contnrs`, `Variants`): no LCL, no Lazarus component, no third-party unit.

## Installing

### With the Online Package Manager

In the Lazarus IDE: **Package → Online Package Manager**, find **dOPF** in the list and install it. The package registers as `dOpfRT` (`packages/dopfrt.lpk` in the repository). It is a run-time package — it adds nothing to the component palette, so no rebuild of the IDE is needed — and requires only `FCL`.

Add `dOpfRT` to the **required packages** of your project (Project Inspector → Required packages → Add). From then on the units `dOpf`, `dSQLdbBroker` and the rest resolve like any other unit.

### From a clone of the repository

```
git clone https://github.com/pascal-libs/dopf.git
```

In the IDE, open `packages/dopfrt.lpk` (**Package → Open Package File**) and add the package to the project's required packages as above.

### Without the IDE

The units are plain Pascal sources; the package has no generated code. Three search paths are all it takes — `core/` and `brokers/` for the units, `core/` again for the include file `dopf.inc`:

```
fpc -Fu<path-to-dopf>/core -Fu<path-to-dopf>/brokers -Fi<path-to-dopf>/core myprogram.lpr
```

(On Windows pass the paths with back slashes: `C:\...\dopf\core`. With forward slashes this FPC build did not find the units.)

## A first program

A complete program that needs no database file: it opens an in-memory SQLite database, creates a table, inserts two rows in one transaction and reads them back.

```pascal
program first;

{$mode objfpc}{$H+}

uses
  dOpf, dSqlBuilder, dSQLdbBroker, sqlite3conn, SysUtils;

type
  TPerson = class(TObject)
  private
    FId: Int64;
    FName: string;
  published
    property Id: Int64 read FId write FId;
    property Name: string read FName write FName;
  end;

  TPersonOpf = specialize TdGSQLdbEntityOpf<TPerson>;

var
  Con: TdSQLdbConnector;
  Q: TdSQLdbQuery;
  Opf: TPersonOpf;
  People: TPersonOpf.TEntities;
  P: TPerson;
  Crit: TdCriteria;
begin
  Con := TdSQLdbConnector.Create(nil);
  try
    Con.Driver := 'sqlite3';
    Con.Database := ':memory:';
    Con.Connect;

    Q := TdSQLdbQuery.Create(Con);
    try
      Con.StartTransaction;
      Q.SQL.Text := 'CREATE TABLE person (id INTEGER PRIMARY KEY, name TEXT NOT NULL)';
      Q.Execute;
      Con.Commit;
    finally
      Q.Free;
    end;

    Opf := TPersonOpf.Create(Con, 'person');
    People := TPersonOpf.TEntities.Create;
    try
      Con.StartTransaction;
      try
        Opf.Entity.Name := 'Waldir';
        Opf.Add;
        WriteLn('Waldir has Id ', Opf.Entity.Id);

        Opf.Entity.Name := 'Anonymous';
        Opf.Add;
        WriteLn('Anonymous has Id ', Opf.Entity.Id);

        Con.Commit;
      except
        Con.Rollback;
        raise;
      end;

      Opf.Entity.Id := 1;
      Opf.Entity.Name := '';
      if Opf.Get then
        WriteLn('Get: ', Opf.Entity.Id, ', ', Opf.Entity.Name);

      Crit := TdCriteria.Create.Like('name', '%an%').OrderBy('name');
      try
        Opf.Find(People, Crit);
        WriteLn('Found ', People.Count, ' rows');
        for P in People do
          WriteLn(P.Id, ', ', P.Name);
      finally
        Crit.Free;
      end;
    finally
      People.Free;
      Opf.Free;
    end;
  finally
    Con.Free;
  end;
end.
```

Output:

```
Waldir has Id 1
Anonymous has Id 2
Get: 1, Waldir
Found 1 rows
2, Anonymous
```

What is going on, line by line:

**The connection.** `TdSQLdbConnector` is the SQLdb specialization of the generic `TdGConnection`. `Driver` is the SQLdb connector type (`sqlite3`, `postgresql`, `mysql57`, … — the same names `TSQLConnector.ConnectorType` takes), `Database` the database name or file. `Host`, `Port`, `User` and `Password` complete the set for a server. The driver must be linked in: that is what `sqlite3conn` in the `uses` clause does — SQLdb registers a driver when its unit is compiled into the program.

**The entity class.** A plain class with published properties. Each published property becomes a column of the same name; `Id` is the primary key, because the table's primary key list defaults to `id`. The examples use `{$mode objfpc}{$H+}`, in which a class descending from `TObject` carries the RTTI of its published properties. Details in [[Entities & mapping|Entities-and-mapping]].

**The OPF.** `specialize TdGSQLdbEntityOpf<TPerson>` is the data access object for `TPerson`; `'person'` names the table (the name is lower-cased and used unquoted in every statement, so it has to be a name the server accepts as it is — a reserved word is not). This flavour owns one `TPerson` instance, `Opf.Entity`, that every call works on; its sibling `TdGSQLdbOpf<TPerson>` takes the entity as an argument instead (`Add(APerson)`, `Get(APerson)`, …).

**Raw SQL when you need it.** `TdSQLdbQuery` is a thin wrapper of `TSQLQuery`; here it creates the table. `Execute` runs a statement that returns no cursor, `Open` runs a select (see [[Connection & transactions|Connection-and-transactions]] for the rules both follow).

**A unit of work.** `Con.StartTransaction` … `Con.Commit` bracket the writes. This is not optional: since dOPF 4.0 `StrictTransactions` is on by default and an `Add` outside a transaction raises `EdQuery`:

```
"Query.Execute" requires an explicit transaction (Connection.StrictTransactions is enabled). Use Connection.StartTransaction ... Apply or Connection.RunInTransaction.
```

The `except ... Con.Rollback; raise; end` block keeps the connection clean when a statement fails.

**`Add` and the generated key.** `Opf.Add` builds `INSERT INTO person (name) VALUES (:name)`, binds `Entity.Name` and runs it. The key is left out of the statement — that is the meaning of the default argument `AIgnorePrimaryKeys = True` — and read back afterwards with the statement of the driver (`select last_insert_rowid()` on SQLite), so `Opf.Entity.Id` holds the new key when `Add` returns. Pass `False` to insert a key you chose yourself.

**`Get`.** Selects the row by the entity's primary key and fills the entity from it. It returns `False` and leaves the entity untouched when there is no such row.

**`Find` with a criteria.** `TdCriteria` describes a `WHERE` and an `ORDER BY` with typed calls; dOPF renders them and binds the values. `Opf.Find(People, Crit)` fills the list `People` with one `TPerson` per matching row (and `Entity` from the first of them). See [[Querying]].

**Who frees what.** `Con`, `Q` and `People` were created without an owner and are freed by the program. `Opf` was created with the connection as its owner and dies with `Con`. `People` owns the objects it holds. The whole table is in [[Architecture]].

## The README example

The repository keeps the "Simple example" of the README as a compiling program: `demos/opf/readme/demo1.lpr`.

```pascal
program demo1;

{$mode objfpc}{$H+}

uses
  dOpf, dSQLdbBroker, sqlite3conn, sysutils;

type
  TPerson = class(TObject)
  private
    FId: Int64;
    FName: string;
  published
    property Id: Int64 read FId write FId;
    property Name: string read FName write FName;
  end;

  Topf = specialize TdGSQLdbEntityOpf<TPerson>;

var
  _con: TdSQLdbConnector = nil;

function con: TdSQLdbConnector;
begin
  if not Assigned(_con) then
  begin
    _con := TdSQLdbConnector.Create(nil);
    _con.Logger.Active := True;
    _con.Logger.FileName := 'OUTPUT.LOG';
    _con.Driver := 'sqlite3';
    _con.Database := '../../data.sqlite3';
  end;
  Result := _con;
end;

var
  i: TPerson;
  pers: Topf.TEntities;
  opf: Topf;
  waldirId, anonId: Int64;
begin
  opf := Topf.Create(con, 'person');
  pers := Topf.TEntities.Create;
  try
    con.StartTransaction;
    try
      WriteLn('Empty table');
      opf.Empty;
      WriteLn('Done.');

      WriteLn('Add Waldir');
      opf.Entity.Name := 'Waldir';
      opf.Add; // the database generates the key, the entity receives it
      waldirId := opf.Entity.Id;
      WriteLn('Done. Id = ', waldirId);

      WriteLn('Add Anonymous');
      opf.Entity.Name := 'Anonymous';
      opf.Add;
      anonId := opf.Entity.Id;
      WriteLn('Done. Id = ', anonId);

      WriteLn('Modify name of Waldir to Waldir Paim');
      opf.Entity.Id := waldirId;
      opf.Entity.Name := 'Waldir Paim';
      opf.Modify;
      WriteLn('Done.');

      WriteLn('Remove Anonymous');
      opf.Entity.Id := anonId;
      opf.Remove;
      WriteLn('Done.');

      opf.Apply; // commits the transaction
    except
      con.Rollback;
      raise;
    end;

    WriteLn('Get Waldir Paim');
    opf.Entity.Id := waldirId;
    if opf.Get then
      WriteLn(opf.Entity.Id, ', ', opf.Entity.Name)
    else
      WriteLn('Not found.');
    WriteLn('Done.');

    WriteLn('Search for names containing "a" (order by id DESC)');
    opf.Entity.Name := '%a%';
    opf.Search(pers, nil,
      'select * from person where name like (:name) order by id desc');
    for i in pers do
      WriteLn(i.Id, ', ', i.Name);
    pers.Clear;
    WriteLn('Done.');
  finally
    pers.Free;
    opf.Free;
  end;

  ReadLn;

  FreeAndNil(_con);

end.
```

It needs the demo database: the path `../../data.sqlite3` resolves to `demos/data.sqlite3` when the program runs from `demos/opf/readme/`. That file comes with the repository and holds the `person` table of `demos/data.sql`:

```sql
create table person (
	id integer not null primary key autoincrement,
	name character varying(50) not null unique
);
```

Output of a run:

```
Empty table
Done.
Add Waldir
Done. Id = 1
Add Anonymous
Done. Id = 2
Modify name of Waldir to Waldir Paim
Done.
Remove Anonymous
Done.
Get Waldir Paim
1, Waldir Paim
Done.
Search for names containing "a" (order by id DESC)
1, Waldir Paim
Done.
```

The program empties the table on every start, but because the column is `autoincrement` SQLite never reuses a key: the second run prints `Id = 3` and `Id = 4`.

The example also turns the logger on (`_con.Logger.Active := True; _con.Logger.FileName := 'OUTPUT.LOG'`). The log of that run shows exactly what reached the database:

```
2026-12-21 13:53:33.360 - Transaction: Trying Connection.StartTransaction
2026-12-21 13:53:33.391 - SQL: Trying Query.Execute: delete from person
2026-12-21 13:53:33.391 - SQL: Trying Query.Execute: INSERT INTO person (name) VALUES ('Waldir')
2026-12-21 13:53:33.391 - SQL: Trying Query.Execute: INSERT INTO person (name) VALUES ('Anonymous')
2026-12-21 13:53:33.391 - SQL: Trying Query.Execute: UPDATE person SET name = 'Waldir Paim' WHERE id = 1
2026-12-21 13:53:33.391 - SQL: Trying Query.Execute: DELETE FROM person WHERE id = 2
2026-12-21 13:53:33.391 - Transaction: Trying Query.Apply
2026-12-21 13:53:33.396 - SQL: Trying Query.Open: select id, name from person
where id = 1
2026-12-21 13:53:33.396 - SQL: Trying Query.Open: select * from person where name like ('%a%') order by id desc
```

Three things in it are worth noticing:

- **The statements run immediately**, when `Add`, `Modify` and `Remove` are called — nothing is buffered until `Apply`. What `Apply` does is commit the transaction.
- **The log shows the values inline** (`VALUES ('Waldir'`), for readability only. The statement sent to the database is parameterized (`VALUES (:name)`) and the values travel as parameters. See [[Logging]].
- **`Empty` is one statement**, `delete from person`, with no transaction scope of its own and no write events; it runs inside the transaction you opened.

## Where to go next

- [[Architecture]] — the units and how they stack.
- [[Connection & transactions|Connection-and-transactions]] — connecting to servers, `RunInTransaction`, the compatibility mode.
- [[CRUD]], [[Querying]], [[Relations]] — the data paths.
- [[DDL & migrations|DDL-and-migrations]] — let dOPF create the `person` table from `TPerson` instead of writing the `CREATE TABLE` by hand.
- [[Testing & demos|Testing-and-demos]] — the other demo programs of the repository.
