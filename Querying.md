# Querying

How rows come back: one row by key, lists through the typed criteria API, and raw SQL when the criteria cannot express a statement. Every statement and result on this page comes from programs run against the sources; the SQL is shown in its parameterized form (the log shows the values inline).

## The read methods at a glance

The entity-level OPF (`TdGSQLdbEntityOpf<T>`):

| Call | Statement | Fills the list | Fills `Entity` | Returns |
|---|---|---|---|---|
| `Get` | `select … from person where id = :id` | — | from the row | `True` when a row came back |
| `Find(ACriteria)` | the criteria select | — | from the **first** row | `True` when rows came back |
| `Find(AEntities, ACriteria)` | the criteria select | yes | from the first row | same |
| `List(AEntities, ACriteria)` | the criteria select | yes | no | same |
| `List(AEntities, AParams, ASql)` | `ASql`, or the bare select when `ASql` is empty | yes | from the **last** row | same |
| `Search(AEntities, AParams, ASql)` | same | yes | from the first row | same |

The plain OPF (`TdGSQLdbOpf<T>`) has the same methods with the entity as first argument — `Get(APerson)`, `Find(APerson, ACriteria)`, `Find(APerson, People, ACriteria)`, `Search(APerson, People, AParams, ASql)` — and an `AFillingObjectFilter` argument (default `True`) that switches the fill of that one entity off.

The criteria select is always the same shape:

```sql
select id, name, age, note from person [where …] [order by …] [LIMIT n [OFFSET m]]
```

with the published columns (minus `IgnoredFields`) and the table of `Opf.Table`.

Four rules hold for all of them:

- **The result is `True` when the statement returned rows**, `False` when it returned none.
- **A load appends to the list.** The list is not cleared first; call `People.Clear` before loading again (outside a session the list owns its items, and `Clear` frees them).
- **The entity is left untouched when no row came back.** `Opf.Find(Crit)` returning `False` leaves `Opf.Entity` exactly as it was — check the result before using the values.
- **No transaction is needed for a read.**

## Lists with a criteria

`TdCriteria` describes the `WHERE`, the `ORDER BY` and the paging of a select with typed calls. Every method returns the criteria itself, so the calls chain, and the caller owns the object:

```pascal
Crit := TdCriteria.Create.Like('name', '%a%').OrderBy('id', False);
try
  Opf.List(People, Crit);
finally
  Crit.Free;
end;
// select id, name, age, note from person where name LIKE :d_c0 order by id desc
```

### Comparisons

| Calls | Rendered |
|---|---|
| `Eq('name', 'Waldir')` | `name = :d_c0` |
| `Ne('name', 'Waldir')` | `name <> :d_c0` |
| `Gt('age', 20).Lte('age', 45)` | `age > :d_c0 AND age <= :d_c1` |
| `Gte('age', 20)`, `Lt('age', 45)` | `age >= :d_c0`, `age < :d_c0` |
| `Like('name', '%a%')` | `name LIKE :d_c0` |
| `In_('id', [1, 3, 5])` | `id IN (:d_c0_0, :d_c0_1, :d_c0_2)` |
| `IsNull('note')`, `IsNotNull('note')` | `note IS NULL`, `note IS NOT NULL` |

Every term joins the previous ones with `AND`. The values are bound as parameters named `d_c0`, `d_c1`, … — an `IN` list takes one name per element.

### OR, and precedence

A preceding `Or_` call sets the connector for exactly the next term; `And_` does the same for `AND`. SQL precedence applies — `AND` binds tighter than `OR` — so no parentheses are needed for the usual shapes:

```pascal
Crit := TdCriteria.Create.Eq('id', 1).Eq('age', 2).Or_.Eq('id', 3).And_.Eq('age', 4);
// id = :d_c0 AND age = :d_c1 OR id = :d_c2 AND age = :d_c3
```

For any other grouping, `Group` embeds another criteria as one parenthesized term:

```pascal
Crit := TdCriteria.Create.Eq('age', 35).Group(TdCriteria.Create.Eq('id', 2).Or_.Eq('id', 5));
// age = :d_c0 AND (id = :d_c1 OR id = :d_c2)
```

An `OR` group inside an `AND` context is rendered with parentheses; an `AND` group inside an `OR` context renders bare, which changes nothing because `AND` binds tighter:

```pascal
Crit := TdCriteria.Create.Eq('a', 1).Or_.Group(TdCriteria.Create.Eq('b', 2).Eq('c', 3));
// a = :d_c0 OR b = :d_c1 AND c = :d_c2
```

**`Group` takes ownership of its argument and frees it.** Do not free the embedded criteria again, and never pass an object you still need — write it inline, as above. A `nil` argument raises `EdSqlBuilder: Group criteria must not be nil.`, an empty one `Group criteria must hold at least one term.`

### Ordering

`OrderBy(AField, AAscending = True)` appends to the `ORDER BY` list:

```pascal
Crit := TdCriteria.Create.OrderBy('age').OrderBy('id', False);
// … order by age asc, id desc
```

### Paging

`Limit(ACount, AOffset = 0)` adds the paging clause of the criteria select:

```pascal
Crit := TdCriteria.Create.OrderBy('id').Limit(3, 3);   // page 2, three rows per page
// … order by id asc LIMIT 3 OFFSET 3
```

The clause is `LIMIT n OFFSET m` (`LIMIT n` when the offset is zero), taken as is by SQLite, MySQL/MariaDB and PostgreSQL. The SQLdb broker refuses it for any other connector — ``EdQuery: Criteria pagination is not supported for connector type "…" - use Search with an explicit SQL statement.`` — and a negative count or offset is refused when the criteria is built: `Criteria limit count must not be negative.`, `Criteria limit offset must not be negative.`

### Values and field names

- A value may be an integer (32-bit or 64-bit), a floating-point number, a currency amount, a `Boolean`, a `TDateTime` or a string — whatever the parameter layer can carry. Anything else raises ``EdSqlBuilder: Unsupported criteria value type (VarType %d).``
- `Null` and `Unassigned` are refused — `Criteria values must not be null: use IsNull/IsNotNull instead.` — and an empty `IN` list, `Criteria IN list must not be empty.`
- A field name must be a plain identifier (a letter or an underscore first, then letters, digits and underscores): `Criteria field name must not be empty.`, `Criteria field name must be a plain identifier: "a b".` It is rendered exactly as written — `IsNull('note')` renders `note IS NULL`, `IsNull('Note')` renders `Note IS NULL` — and quoted with `Opf.FieldQuote` when that is set. So a column named like a reserved word needs `Opf.FieldQuote := '"'`.

### A nil criteria is the full select

`Find` and `List` accept `nil` where the criteria goes: no `WHERE`, no `ORDER BY`, no `LIMIT` — the same statement an empty `TdCriteria` renders. On the entity-level OPF, where `nil` would be ambiguous between `List(AEntities, AParams, ASql)` and `List(AEntities, ACriteria)`, write `List(People)` or `List(People, TdCriteria(nil))`.

```pascal
if Opf.Find(People, nil) then ...        // plain OPF: Find(APerson, People, nil) too
Opf.List(People);                        // select id, name, age, note from person
```

## Raw SQL: `Search`

A statement the criteria API cannot express — a join, a projection, a `UNION` — goes into `Search` as it is:

```pascal
Opf.Entity.Name := '%a%';
Opf.Search(People, nil, 'select * from person where name like (:name) order by id desc');
```

How the parameters are bound: first the entity's published properties, by name — `:name` receives `Opf.Entity.Name` — and then, when a params object is passed, that object's published properties by name:

```pascal
Params.Name := 'W%';
Opf.Search(People, Params, 'select * from person where name like :name');
```

An empty `ASql` means the plain select of all columns: `Opf.Search(People)` reads every row.

Every row becomes one entity in `People`, and `Entity` is filled from the **first** row. A field fills the property of the same name (ignoring case), so a projection or an alias decides what a property receives: `select id, 'Aliased' as name` puts `Aliased` into `Name`.

The entity-level `List(People, AParams, ASql)` is `Search` without the first-row fill — except that it copies the **last** row into `Entity` when the statement returned rows and `AFillingObjectFilter` is `True` (the default). Pass `False` to keep `Entity` out of it:

```pascal
Opf.List(People, nil, 'select * from person', False);
```

`Search` runs through `Query.Open`, and `Open` refuses a statement that starts with a write verb (`insert`, `update`, `delete`, `create`, `drop`, …): `"Query.Open" received the write statement "delete..." without an explicit transaction (Connection.StrictTransactions is enabled). Use Query.Execute inside StartTransaction ... Apply or Connection.RunInTransaction.`

## Reads and transactions

A select needs no explicit transaction. SQLdb opens one implicitly on the first statement, so after a read `Con.InTransaction` is already `True`. A `Con.StartTransaction` that follows such a read does not fail — it **adopts** the open transaction and logs `Connection.StartTransaction adopts the active transaction` — and the next `Commit` ends it. See [[Connection-and-transactions|Connection & transactions]].

## Lists of related rows

Loading a list and then, for each row, its relations is the classic N+1 problem. dOPF has batch loading (`IN` over the list, one statement per chunk) and eager loading (`LEFT JOIN`, one statement for everything) for that — see [[Relations]].
