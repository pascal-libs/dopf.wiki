# Testing & demos

The repository proves its documentation twice over: an FPCUnit suite of **476 tests in 34 suites** under `tests/`, and eleven small console programs under `demos/` — most of them examples of the README, kept compiling. This page shows how to run both and what each one covers.

## Running the test suite

### From the command line

```
cd dopf
lazbuild tests/console.lpi
tests/console.exe --all --format=plain --progress
```

The closing lines of a run at 4.1.5.1:

```
Number of run tests: 476
Number of errors:    0
Number of failures:  0
```

- The runner may be started from any directory (verified from the repository root and from `tests/`): it locates its sources through the path the compiler saw, not through the current directory.
- On Windows the SQLite client library has to be reachable — as a rule `sqlite3.dll` next to the executable. It is not part of the repository (`*.dll` is ignored): copy one into `tests/`.

Without `--progress` the plain format prints one line per suite followed by its tests — `N` the tests run, `E` errors, `F` failures, `I` ignored:

```
 Time:01.067 N:476 E:0 F:0 I:0
  TTestInsertBuilder Time:00.001 N:4 E:0 F:0 I:0
    00.001  TestMakeFields
    00.000  TestIgnoredFieldsRejected
    00.000  TestNoFieldsRejected
    00.000  TestBuildRejectsEmptyFields
  TTestDClasses Time:00.000 N:1 E:0 F:0 I:0
    00.000  TestInheritances
  ...
```

The options, as `tests/console.exe --help` prints them:

```
FPCUnit Console test runner
0.3

Usage:
  --format=FMT        Select output format. FMT is one of:
    latex            output as latex
    plain            output as plain ASCII source
    plainnotiming    output as plain ASCII source, skip timings
    xml              output as XML source (default)
  --skiptiming              Do not output timings (useful for diffs of testruns)
  --sparse                  Produce Less output (errors/failures only)
  --no-addresses            Do not display address info
  --stylesheet=<reference>   add stylesheet reference
  --file=<filename>         output results to file

  -l or --list              show a list of registered tests

  -a or --all               run all tests
  -p or --progress          show progress
  --suite=MyTestSuiteName   run single test suite class
```

Defaults for the long options can be placed in a `testdefaults.ini` file in the executable folder (`[defaults]` section, the names without `--`, for instance `all=1` and `format=plain`); the environment variable `FPCUNITCONFIG` points to another file, and the command line wins over the file.

### In the IDE

Open `tests/console.lpi`, enter `--all --format=plain` as the command-line parameter (**Run → Run parameters…**) and run the project. Started without parameters the runner prints the usage above and ends with exit code 1.

### The GUI runner

`tests/gui.lpi` builds the same suite into the graphical FPCUnit runner of Lazarus:

![The FPCUnit GUI runner of the dOPF test suite, right after the start](images/gui-test-runner.png)

The window as it opens: the tree of suites with **All Tests** at the root, and under it every suite with a check box. **Actions → Run all** (the double-arrow button of the toolbar) runs every checked test, **Run selected** the one highlighted in the tree; the result appears in the **Results XML** tab, and **Save results** writes that XML to a file. Given `--now` (or `-n`) on its command line, the runner starts the run as soon as the window is shown.

A test keeps the two runners in step. `TTestLprSync.TestGuiRunnerRegistersTheSameSuitesAsConsole` reads the `uses` clauses of `console.lpr` and `gui.lpr` and fails when their sets of `test_*` units differ — a suite forgotten in one of the two does not go unnoticed.

## What the suite is made of

One unit per topic, each registering its suite in its `initialization` part (`RegisterTest(TMyTest)`). The counts are the ones of 4.1.5.1.

| Unit | Suites (tests) | What it runs against |
|---|---|---|
| `test_insertbuilder.pas` | `TTestInsertBuilder` (4) | rendered SQL only |
| `test_dclasses.pas` | `TTestDClasses` (1) | the base classes |
| `test_dopf.pas` | `TTestDOpf` (29) | recording brokers: the base brokers, the strict guards, the transaction scopes |
| `test_dutils.pas` | `TTestDUtils` (9) | the mapping routines in isolation |
| `test_transactions.pas` | `TTestTransactions` (23) | in-memory SQLite: explicit transactions, adoption, scopes, the strict default |
| `test_dopfrelations.pas` | `TTestRelationInfo` (5), `TTestRelationList` (2), `TTestRelationalEntity` (7), `TTestClassMetadata` (13), `TTestRelationSelectBuilder` (22) | relation declarations, the class metadata and the generated relation SQL |
| `test_dopftableregistry.pas` | `TTestTableRegistry` (14), `TTestTableRegistryEdgeCases` (3) | the class-to-table registry |
| `test_dopfrelations_extended.pas` | `TTestComplexRelations` (5), `TTestRelationLoading` (5), `TTestRelationalOpf` (8), `TTestRelationalEntityOpf` (5), `TTestRelatedObjectHelper` (6), `TTestEdgeCases` (5), `TTestSessionFacadeCodec` (3) | lazy, batch and eager loading, against in-memory SQLite |
| `test_dopfrelations_save.pas` | `TTestSaveWithRelations` (3) | `SaveWithRelations`, against in-memory SQLite |
| `test_lastinsertid.pas` | `TTestLastInsertId` (6) | the generated-key read-back, against in-memory SQLite |
| `test_readpath.pas` | `TTestReadPath` (18) | the read-path cache, over a mock broker and an in-memory SQLite database |
| `test_batchload.pas` | `TTestBatchLoad` (12) | batch `IN` loading, against in-memory SQLite |
| `test_eagerload.pas` | `TTestEagerLoad` (25), `TTestEagerSelectBuilder` (7) | eager `LEFT JOIN` loading, against in-memory SQLite |
| `test_criteria.pas` | `TTestCriteria` (23) | the typed criteria, against in-memory SQLite |
| `test_nullable.pas` | `TTestNullable` (27) | the nullable wrappers, against in-memory SQLite |
| `test_session.pas` | `TTestSession` (37) | sessions and the identity map, against in-memory SQLite |
| `test_session_uow.pas` | `TTestSessionUow` (64) | the deferred unit of work, against in-memory SQLite |
| `test_readme.pas` | `TTestReadme` (1) | the README's Relations block — `readme_relations.pas` holds it word for word, the test checks its metadata |
| `test_ddl.pas` | `TTestDdl` (34) | `CREATE TABLE` in three dialects, foreign keys and link tables: rendered SQL and refusals |
| `test_migrator.pas` | `TTestMigrator` (32) | versioned migrations, against in-memory SQLite |
| `test_schema_diff.pas` | `TTestSchemaDiff` (17) | the schema diff, against in-memory SQLite and a catalog double for PostgreSQL and MySQL |
| `test_lprsync.pas` | `TTestLprSync` (1) | the `uses` clauses of the two runners |

No server is contacted anywhere in the suite: the database-backed suites open an in-memory SQLite database (`FConnection.Database := ':memory:'`), and the PostgreSQL and MySQL branches of the DDL, the migrator and the schema diff are pinned by comparing the generated SQL and by catalog doubles.

### How the suite talks to the core

The core is generic over its brokers, and the suite makes use of it: a test can run the connection, the query and the OPF code over a broker that records calls instead of talking to a database. `test_dopf.pas` does it with three small classes:

```pascal
TMyConnBroker = class(TdConnectionBroker)
public
  InTx: Boolean;
  StartCount: Integer;
  CommitCount: Integer;
  RollbackCount: Integer;
  procedure StartTransaction; override;
  procedure Commit; override;
  procedure Rollback; override;
  function InTransaction: Boolean; override;
protected
  function GetConnection: TObject; override;   // answers the broker itself
end;

TMyQueryBroker = class(TdQueryBroker)
public
  ApplyCount: Integer;
  procedure Apply; override;                   // counts, runs no SQL
protected
  function GetConnection: TObject; override;
  procedure SetConnection(AValue: TObject); override;
end;
```

The suite that covers the transactions pins the strict default (`TestStrictTransactionsIsTheDefault`); the suites that cover ORM behaviour switch it off in their fixtures — `FConnection.StrictTransactions := False;` right after `Database := ':memory:'` — so their seed writes need no explicit transaction of their own.

### Adding a test

1. Write a unit `test_<topic>.pas` with a `TTestCase` descendant whose test methods sit in a `published` section, and register it: `initialization RegisterTest(TMyTest);`
2. Add the unit to the `uses` clause of **both** `tests/console.lpr` and `tests/gui.lpr` — `TTestLprSync` fails otherwise.
3. Run `tests/console.exe --all --format=plain --progress`.

## Continuous integration

`.github/workflows/make.yml` runs on `ubuntu-latest` on every push to any branch, on pull requests to `master` and `main`, and on the first day of each month. It installs Lazarus with `apt-get` and runs `.github/workflows/make.pas` through `instantfpc`. The Pascal script:

- downloads the Online Package Manager package `Rhl` into the OPM packages folder when it is missing, and links its `.lpk` files and every `.lpk` of the repository with `lazbuild --add-package-link`;
- walks every `.lpi` under `demos/` and builds it with `lazbuild --build-all --recursive --no-write-project` — a project whose `.lpr` names `consoletestrunner` is run afterwards with `--all --format=plain --progress`.

No demo is a test runner today, so the workflow **builds the demos and nothing else**. The suite under `tests/` is not run by CI: run it yourself before you rely on a change.

## The demos

Eleven projects, one idea each. Open the `.lpi` in the IDE (every demo requires the package `dOpfRT`) and run it from its own folder: the database paths are relative, and on Windows `sqlite3.dll` has to be next to the executable.

| Demo | Shows | Database |
|---|---|---|
| [`demos/entity`](https://github.com/pascal-libs/dopf/tree/main/demos/entity) | the query without an OPF: `TdGSQLdbEntityQuery` over a connector descendant, `SetParams` + `Execute`, `Open` + `GetFields`, `Apply` as the commit | `demos/data.sqlite3` |
| [`demos/opf/normal`](https://github.com/pascal-libs/dopf/tree/main/demos/opf/normal) | the plain OPF `TdGSQLdbOpf<TPerson>`: the entity is an argument — `Opf.Add(Person)` | `demos/data.sqlite3` |
| [`demos/opf/entity`](https://github.com/pascal-libs/dopf/tree/main/demos/opf/entity) | the entity OPF `TdGSQLdbEntityOpf<TPerson>`: one `Opf.Entity` for every call — `Add` with a generated and with a chosen key, `Modify`, `Remove`, `Get`, `Find` and `List` with criteria | `demos/data.sqlite3` |
| [`demos/opf/readme`](https://github.com/pascal-libs/dopf/tree/main/demos/opf/readme) | the "Simple example" of the README, quoted on [Getting started](/pascal-libs/dopf/wiki/Getting-started) | `demos/data.sqlite3` |
| [`demos/opf/validate`](https://github.com/pascal-libs/dopf/tree/main/demos/opf/validate) | validation in an overridden `DoUpdating`: an `Add` of a person without a name raises before any statement | `demos/data.sqlite3` |
| [`demos/query`](https://github.com/pascal-libs/dopf/tree/main/demos/query) | the typed criteria `TdCriteria` on an entity OPF: `LIKE` with an ordering, a page through `Limit`, an `IN` list, a `Find` by name | `demos/data.sqlite3` |
| [`demos/relations`](https://github.com/pascal-libs/dopf/tree/main/demos/relations) | `TdRelationalEntity` with `HasMany`, `HasOne` and `BelongsTo`; typed lazy accessors (`GetOrders`, `GetPerson`, …) built on `GetRelatedObjectForEntity` / `GetRelatedObjectListForEntity` and `TdGRelatedObjectHelper<T>` | `relations_demo.sqlite3`, created by the run |
| [`demos/session`](https://github.com/pascal-libs/dopf/tree/main/demos/session) | a session: `TdGSQLdbSessionOpf<TPerson>`, the unit of work `StartTransaction` … `Commit` / `Rollback`, a criteria with paging | `session_demo.sqlite3`, created by the run |
| [`demos/sqlbuilder`](https://github.com/pascal-libs/dopf/tree/main/demos/sqlbuilder) | the statement builders on their own — `TdGTable`, select, insert, update, delete | none |
| [`demos/ddl`](https://github.com/pascal-libs/dopf/tree/main/demos/ddl) | the "DDL and migrations" example of the README: `MigrateUp`, a `CREATE TABLE` from the entity, the CRUD cycle, `MigrateDown(0)` | in memory (`:memory:`) |
| [`demos/ddl_diff`](https://github.com/pascal-libs/dopf/tree/main/demos/ddl_diff) | the "Schema diff" example of the README: `PlanSchema`, `EnsureSchema`, enforced foreign keys | in memory (`:memory:`) |

`demos/data.sqlite3` comes with the repository: the `person` table of `demos/data.sql`. The two demo databases created by a run and the logs the demos write (`OUTPUT.LOG`, `*.log`) are ignored by git. The in-memory demos are restartable: they leave nothing behind and never touch `demos/data.sqlite3`.

The demos of a topic are named on the page of that topic — start with [CRUD](/pascal-libs/dopf/wiki/CRUD), [Querying](/pascal-libs/dopf/wiki/Querying), [Relations](/pascal-libs/dopf/wiki/Relations), [Sessions](/pascal-libs/dopf/wiki/Sessions) and [DDL & migrations](/pascal-libs/dopf/wiki/DDL-and-migrations).
