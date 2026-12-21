# Entities & mapping

An entity is the object dOPF stores in one table row. This page is about what makes a class an entity and how each of its properties becomes a column: the type mapping, the primary key, the field filters, nullable columns and `UseUtf8`.

## The entity class

An entity is any class with **published** properties — no base class, no attributes, no registration:

```pascal
type
  TPerson = class(TObject)
  private
    FId: Int64;
    FName: string;
  published
    property Id: Int64 read FId write FId;
    property Name: string read FName write FName;
  end;
```

The examples of this wiki use `{$mode objfpc}{$H+}`, in which a plain `class(TObject)` carries the RTTI of its published properties. A class descending from `TPersistent` works the same way (verified through `TdGSQLdbOpf`).

Three rules follow from the RTTI mapping:

- **Every published property is a column of the same name.** There is no way to mark a property as "not a column" except the field filters below. A published property of a kind the mapping cannot carry — an event handler, for instance — is still listed as a column by the `INSERT`, and the database rejects the statement:

  ```
  INSERT INTO person (name, age, onthing) VALUES (:name, :age, :onthing)
  ESQLDatabaseError: TSQLite3Connection : table person has no column named onthing
  ```

  Keep such members out of the `published` section, or list them in `Table.IgnoredFields`.
- **The class must not be `TObject` itself** — specializing an OPF over `TObject` raises `EdOpf: Entity must not be TObject directly.`
- **Entities of relations** descend from `TdRelationalEntity` instead; see [[Relations]].

## The type mapping

A property is mapped by the kind of its type. The same dispatch reads a row, writes a parameter and renders a `CREATE TABLE`:

| Property type | Column kind | SQLite | PostgreSQL | MySQL | Value travels as |
|---|---|---|---|---|---|
| `Integer` and the other 32-bit ordinals | integer | `INTEGER` | `INTEGER` | `INT` | `AsInteger` |
| `Int64`, `QWord` | big integer | `INTEGER` | `BIGINT` | `BIGINT` | `AsLargeInt` |
| `Boolean` | boolean | `INTEGER` | `BOOLEAN` | `BOOLEAN` | `AsBoolean` |
| floating point (`Single`, `Double`, `Currency`, …) | float | `REAL` | `DOUBLE PRECISION` | `DOUBLE` | `AsFloat` |
| `TDateTime` | timestamp | `timestamp` | `timestamp` | `DATETIME` | `AsDateTime` |
| `TDate` | date | `date` | `date` | `DATE` | `AsDateTime`, date part only |
| `TTime` | time | `time` | `time` | `TIME` | `AsTime`, time part only |
| `string`, `Char` | text | `TEXT` | `TEXT` | `TEXT` | `AsString` |
| enumeration | text | `TEXT` | `TEXT` | `TEXT` | the identifier, e.g. `clGreen` |
| set | text | `TEXT` | `TEXT` | `TEXT` | the element list, e.g. `clRed,clGreen` |
| nullable wrapper | the kind of its `Value` | same word, **nullable** | | | `NULL` or the value |

Notes on the table:

- The date and time kinds are recognised by the **type name** of the property (`TDate`, `TTime`, `TDateTime`). A property declared as `Double` is a float, whatever it holds. The column types of the table matter on the read: SQLite hands a field back as a date-time only when its declared type says so (`date`, `time`, `timestamp`) — one more reason to let the DDL builder create the table.
- An enumeration is written as the name of its value, a set as its elements joined by commas without brackets. The column must carry that spelling for the read to work.
- A property of a kind outside the table (a class that is not a nullable wrapper, an interface, a method) carries no value: the write paths bind nothing for it, and the `CREATE TABLE` builder refuses it by name — `EdSqlBuilder: Column "OnThing" has no column type mapping.`

This is the complete round trip, as a test program ran it against in-memory SQLite — an entity with one property of each kind was inserted and read back:

```
stored: born=2020-05-17 color=clGreen colors=clRed,clGreen amount is null=1
```

## Field names and property names

A field fills a property when their names are equal, **ignoring case**: a table with the columns `ID` and `NAME` fills `Id` and `Name` (verified). A field without a property is skipped; a property without a field keeps its value. In raw SQL through `Search`, an alias therefore chooses the property a column feeds: `select 'Aliased' as name` puts `Aliased` into `Name`.

## The primary key

`Opf.Table.PrimaryKeys` is a string list holding the key columns. It comes with one entry, `id` (the global `dDefaultPrimaryKeyName`); replace or extend it for another or a composite key:

```pascal
Opf.Table.PrimaryKeys.Clear;
Opf.Table.PrimaryKeys.Add('code');                 // another single key
Opf.Table.PrimaryKeys.Add('name');                 // a composite key: code + name
```

A change to the list bumps the table's `Version`, so the OPF rebuilds its cached statements.

The key drives everything that addresses one row:

| Use | With the key `id` | With the key `id` + `name` |
|---|---|---|
| `Get` | `where id = :id` | `where id = :id and name = :name` |
| `Modify` | `UPDATE person SET name = :name WHERE id = :id` | `UPDATE person SET age = :age WHERE id = :id and name = :name` |
| `Remove` | `DELETE FROM person WHERE id = :id` | `DELETE FROM person WHERE id = :id and name = :name` |
| `CREATE TABLE` | `id INTEGER PRIMARY KEY` | `PRIMARY KEY (id, name)` |
| key read-back after `Add` | the generated key goes into `Id` | the first column only |
| session identity map | row identified by `id` | row identified by both |

Only **integer** keys (`Integer`, `Int64`, …) are filled by the generated-key read-back; a string key (a UUID, say) is the caller's business — pass it in the entity and call `Add(False)`.

## The field filters: `IgnoredFields` and `WatchedFields`

`Opf.Table` (a `TdGTable<TEntity>`) carries two lists that decide which published properties take part in the statements:

- **`IgnoredFields`** — properties left out of every `SELECT`, `INSERT` and `UPDATE`.
- **`WatchedFields`** — when it is not empty, *only* the listed properties take part.

Both match names ignoring case, and every change bumps the table's `Version`, which makes the OPF drop its cached statements. The primary key stays in the `CREATE TABLE` whatever the filters say.

```pascal
Opf.Table.IgnoredFields.Add('Age');
// select id, name from person   ·   INSERT INTO person (name) VALUES (:name)

Opf.Table.WatchedFields.Add('name');
// select name from person       ·   INSERT INTO person (name) VALUES (:name)
```

Filters do not touch `Modify`'s and `Remove`'s `WHERE` — the key columns are always bound. They are the tool for computed or server-defaulted columns, for audit columns filled by a trigger, and for unmappable published properties.

## Table names

`Create(Con, 'Person')` stores `person`: the table name is lower-cased when assigned. It reaches every statement **unquoted**, so it has to be a name the server accepts as it is. The two paths treat a bad name differently:

- The `CREATE TABLE` builder refuses anything but a plain identifier (a letter or an underscore first, then letters, digits and underscores): `EdSqlBuilder: Table name must be a plain identifier: "my table".`
- The OPF's own statements pass the name through unchanged, and the server is the one to complain. A schema prefix is not resolved by dOPF — on SQLite it fails:

  ```
  INSERT INTO myschema.person (name) VALUES (:name)
  ESQLDatabaseError: TSQLite3Connection : no such table: myschema.person
  ```

  (Whether a server takes `schema.table` as written was not verified here; the connection's active schema is the supported way.) A table named like a reserved word (`order`) fails the same way on every server — pick another name.

Column names are quoted only when you set `Opf.FieldQuote` — `'"'` renders `"id", "name"` in the statements (`` ` `` is the MySQL spelling). Table names are never quoted.

## Nullable columns

`NULL` and "empty" are different things: an `Amount` column can hold `NULL` and it can hold `0`. dOPF does not guess sentinels; a nullable column needs a property of a **wrapper class** from the `dNullable` unit:

| Wrapper | `Value` type |
|---|---|
| `TdNullableInt` | `Integer` |
| `TdNullableInt64` | `Int64` |
| `TdNullableBool` | `Boolean` |
| `TdNullableFloat` | `Double` |
| `TdNullableStr` | `string` |
| `TdNullableDate`, `TdNullableTime`, `TdNullableDateTime` | `TDate`, `TTime`, `TDateTime` |

Assigning `Value` marks the wrapper (`HasValue := True`); `Clear` drops the value (`HasValue := False`, the stored value is zeroed); `TdNullableInt.Create(5)` builds a marked one. The column type is the one of the inner value, and the `CREATE TABLE` builder leaves the column nullable.

The entity owns its wrappers. The recommended shape, the one the README shows:

```pascal
uses dNullable;

type
  TPerson = class(TObject)
  private
    FId: Int64;
    FName: string;
    FAmount: TdNullableInt; // the entity owns the wrapper
    function GetAmount: TdNullableInt;
    procedure SetAmount(AValue: TdNullableInt);
  public
    destructor Destroy; override;
  published
    property Id: Int64 read FId write FId;
    property Name: string read FName write FName;
    property Amount: TdNullableInt read GetAmount write SetAmount;
  end;

destructor TPerson.Destroy;
begin
  FAmount.Free; // the entity owns its wrapper
  inherited;
end;

function TPerson.GetAmount: TdNullableInt;
begin
  if FAmount = nil then
    FAmount := TdNullableInt.Create; // bare: HasValue = False, i.e. NULL
  Result := FAmount;
end;

procedure TPerson.SetAmount(AValue: TdNullableInt);
begin
  if AValue = FAmount then
    Exit; // assigning the current wrapper back must not free it
  FAmount.Free; // the setter frees the wrapper it replaces
  FAmount := AValue;
end;
```

What the mapping does (the round trip was run against SQLite):

- **Writing** (`Add`, `Modify`): `HasValue = False` — and a wrapper that does not exist — travels as `NULL`. `HasValue = True` travels as the value: a real `0` stays `0`, an empty string stays an empty string.
- **Reading** (`Get`, `Find`, `List`, the relation loaders): a `NULL` column yields `HasValue = False` with the value zeroed; a value yields `HasValue = True` and `Value`.
- **The mapping never creates a wrapper.** If the property answers `nil` on a read, the column is not read into it at all: a `NULL` and a real value both leave the wrapper `nil` (verified). With the lazy getter above the question never comes up — the getter creates the instance, the mapping fills it. A plain `property Amount: TdNullableInt read FAmount` loses the loaded value until you assign a wrapper yourself.
- The wrapper is detected by `InheritsFrom(TdNullableValue)` and mapped by the kind of its published `Value`. A wrapper whose `Value` is of an unmapped kind is skipped in both directions.

Criteria on a nullable column use the ordinary `IsNull` / `IsNotNull` terms — `TdCriteria.Create.IsNull('Amount')` renders `Amount IS NULL` — or compare `Amount.Value` when `HasValue` is `True`.

## UseUtf8

`Opf.UseUtf8 := True` decides how string values travel between the entity and the dataset, on every mapping path:

- `False` (the default) copies the string as it is, bytes to bytes.
- `True` makes the entity's string properties carry **UTF-8**: a read runs the field through `UTF8Encode` into the property, a write runs the property through `UTF8Decode` into the parameter. Criteria values bound for that query take the same path.

```pascal
opf.UseUtf8 := True; // the entity's string properties carry UTF-8 from here on
```

The dataset side stays a `string` in the system default code page, so a character that code page cannot represent is substituted on the write and does not come back on the read. With UTF-8 as the system code page nothing is lost. Verified on Windows with code page 1251: `'Иван Петров'` came back as UTF-8 (21 bytes) and a criteria `Find` by the same name matched the row.

## Overriding the mapping

`TdGOpf` keeps the mapping calls virtual, so a descendant can shape what is written or read: `SetParams(AEntity)` and `GetFields(AEntity)` on the OPF, `CreateTable` to return a preconfigured table descriptor (key and filters already set), `CreateEntity`/`FreeEntity` on the entity-level flavour. The write events `OnUpdating`/`OnUpdated` — or the virtual `DoUpdating`/`DoUpdated` — are the place to validate; see [[CRUD]].
