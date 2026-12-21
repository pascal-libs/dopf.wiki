# SQL builders

The statement builders of `dSqlBuilder` are what the OPF uses internally to render its `SELECT`, `INSERT`, `UPDATE` and `DELETE` — and they work on their own, without a database. They read the published properties of a class once and render text from them.

## The table descriptor: `TdGTable<T>`

```pascal
type
  TPersonTable = specialize TdGTable<TPerson>;
```

One object holds everything the builders need to know about a table:

| Member | Meaning |
|---|---|
| `Name` | the table name, **lower-cased** when assigned; a blank assignment is ignored |
| `PrimaryKeys` | the key columns; comes with one entry, `id` |
| `IgnoredFields` | properties left out of the statements |
| `WatchedFields` | when not empty, the only properties in the statements |
| `Version` | bumped by every change of the name and of the three lists — the OPF compares it to drop its cached statements |
| `PropCount`, `PropList` | the RTTI property list of `T`, read once in the constructor |

`TdGOpf.Table` is such a descriptor: `Opf.Table.PrimaryKeys`, `Opf.Table.IgnoredFields` are the same lists described in [[Entities-and-mapping|Entities & mapping]].

## The statement builders

| Builder | Class function | `Build` |
|---|---|---|
| `TdGSelectBuilder<TTable>` | `MakeFields(ATable, out AFields, AIgnoreWildcard, AFieldQuote = '')` | `Build(out ASql, AIgnoreWildcard = True, AFieldQuote = '')` |
| `TdGInsertBuilder<TTable>` | `MakeFields(ATable, out AFields, AParams, AIgnorePrimaryKeys, AFieldQuote = '')` | `Build(out ASql, AIgnorePrimaryKeys = True, AFieldQuote = '')` |
| `TdGUpdateBuilder<TTable>` | `MakeFields(ATable, out AFields, AParams, AIgnorePrimaryKeys, AFieldQuote = '')` | `Build(out ASql, AIgnorePrimaryKeys = True, AFieldQuote = '')` |
| `TdGDeleteBuilder<TTable>` | `MakeParams(ATable, out AParams, AIgnoreProperties, AFieldQuote = '')` | `Build(out ASql, AIgnoreProperties = True, AFieldQuote = '')` |

The class functions return the pieces (`'id, name, age'`, the parameter list); `Build` returns the whole statement. A class function needs no instance. `Build` does: create the builder, hand it the table with `SetTable`, call `Build`.

```pascal
type
  TSelect = specialize TdGSelectBuilder<TPersonTable>;
  TInsert = specialize TdGInsertBuilder<TPersonTable>;

var
  Table: TPersonTable;
  Sql, Fields: string;
begin
  Table := TPersonTable.Create;
  try
    Table.Name := 'person';

    TSelect.MakeFields(Table, Fields, True);      // Fields = 'id, name, age'

    with TSelect.Create(nil) do
    try
      SetTable(Table);
      Build(Sql);                                 // SELECT id, name, age FROM person
      Build(Sql, False);                          // SELECT * FROM person
    finally
      Free;
    end;

    with TInsert.Create(nil) do
    try
      SetTable(Table);
      Build(Sql);                                 // INSERT INTO person (name, age) VALUES (:name, :age)
      Build(Sql, False);                          // INSERT INTO person (id, name, age) VALUES (:id, :name, :age)
      Build(Sql, True, '"');                      // INSERT INTO person ("name", "age") VALUES (:name, :age)
    finally
      Free;
    end;
  finally
    Table.Free;
  end;
end;
```

## What they render

For `TPerson` with the properties `Id`, `Name`, `Age`, the key `id` and the table `person`:

| Builder and flags | Statement |
|---|---|
| select, default | `SELECT id, name, age FROM person` |
| select, `AIgnoreWildcard = False` | `SELECT * FROM person` |
| insert, default | `INSERT INTO person (name, age) VALUES (:name, :age)` |
| insert, `AIgnorePrimaryKeys = False` | `INSERT INTO person (id, name, age) VALUES (:id, :name, :age)` |
| update, default | `UPDATE person SET name = :name, age = :age WHERE id = :id` |
| update, `AIgnorePrimaryKeys = False` | `UPDATE person SET id = :id, name = :name, age = :age WHERE id = :id` |
| delete, default | `DELETE FROM person WHERE id = :id` |
| delete, `AIgnoreProperties = False` | `DELETE FROM person WHERE id = :id and name = :name and age = :age` |
| composite key `id` + `name`, update | `UPDATE person SET age = :age WHERE id = :id and name = :name` |

- Property names are rendered in lower case; `AFieldQuote` is put around every column name (`"name"`), never around the table name.
- The parameters are named after the properties (`:name`), so binding the entity with `SetParams` — or `dUtils.dSetParams` — fills them by name.
- `IgnoredFields` and `WatchedFields` apply to all four builders; the key columns are bound in the `WHERE` of update and delete whatever the filters say.
- The select, insert and update builders refuse a result with no column: `EdSqlBuilder: Field list must not be empty.` Update and delete refuse a missing key: `Condition list must not be empty.`
- `Build` refuses a table without a name: `EdSqlBuilder: Table name must not be empty.` (A freshly created descriptor has no name — the blank assignment is ignored — so set one first.) A table with no published property builds nothing: the class functions return `False` and `Build` leaves `ASql` untouched.

## The base class

All four descend from `TdGSqlBuilder<T>`, itself a `TdSqlBuilder` with the abstract `Build(out ASql; ACondition: Boolean = True; AFieldQuote: String = '')`. The Boolean has no meaning of its own: each builder names it (`AIgnoreWildcard`, `AIgnorePrimaryKeys`, `AIgnoreProperties`) and decides.

## The DDL builder

`TdGCreateTableBuilder<T>` renders a `CREATE TABLE` from the same descriptor, in three dialects. It has its own page: [[DDL-and-migrations|DDL & migrations]].

## The demo

`demos/sqlbuilder` runs the four builders over a table descriptor and prints the statements. It needs no database at all.
