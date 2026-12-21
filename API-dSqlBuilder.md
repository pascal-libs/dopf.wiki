# API — `dSqlBuilder`

Unit `core/dSqlBuilder.pas`: the table descriptor, the statement builders, the DDL records and renderer, the criteria API, and the relation select builders. Uses `dClasses, dUtils, DB, Variants, FGL, Classes, SysUtils, TypInfo`.

Exceptions: `EdTable`, `EdSqlBuilder` (both from `EdException`). See [[SQL builders|SQL-builders]], [[DDL & migrations|DDL-and-migrations]] and [[Querying]] for the behaviour.

## `TdGTable<T>`

The table descriptor: `T` is the entity class, whose published properties are read once in the constructor. Descends from `TdObject`.

| Member | Meaning |
|---|---|
| `constructor Create; virtual` · `destructor Destroy` | |
| `property Name: string` (published) | lower-cased when assigned; a blank assignment is ignored |
| `property PrimaryKeys: TStrings` (published) | one entry by default, `id` |
| `property IgnoredFields: TStrings` (published) | |
| `property WatchedFields: TStrings` (published) | |
| `property Version: Integer` | bumped by every change of the name and of the three lists |
| `property PropCount: Integer` · `PropList: PPropList` | the RTTI property list of `T` |

The three lists are `TdVersionStrings`, a `TStringList` that increments the table's `Version` in its `Changed`.

## `TdVersionStrings`

`class(TStringList)` with `constructor Create(AVersion: PInteger); reintroduce` — the list type of the descriptor, kept in sync with its version counter.

## The statement builders

```pascal
TdSqlBuilder = class(TdComponent)
public
  procedure Build(out ASql: string;
    const ACondition: Boolean = True; AFieldQuote: String = ''); virtual; abstract;
end;

generic TdGSqlBuilder<T> = class(TdSqlBuilder)
protected
  procedure CheckTableName; virtual;
public
  procedure SetTable(ATable: T);
end;
```

| Builder | Class function | `Build` |
|---|---|---|
| `TdGSelectBuilder<T>` | `class function MakeFields(ATable: T; out AFields: string; const AIgnoreWildcard: Boolean; AFieldQuote: String = ''): Boolean; virtual` | `procedure Build(out ASql: string; const AIgnoreWildcard: Boolean = True; AFieldQuote: String = ''); override;` |
| `TdGInsertBuilder<T>` | `class function MakeFields(ATable: T; out AFields, AParams: string; const AIgnorePrimaryKeys: Boolean; AFieldQuote: String = ''): Boolean; virtual` | `procedure Build(out ASql: string; const AIgnorePrimaryKeys: Boolean = True; AFieldQuote: String = ''); override;` |
| `TdGUpdateBuilder<T>` | `class function MakeFields(ATable: T; out AFields, AParams: string; const AIgnorePrimaryKeys: Boolean; AFieldQuote: String = ''): Boolean; virtual` | `procedure Build(out ASql: string; const AIgnorePrimaryKeys: Boolean = True; AFieldQuote: String = ''); override;` |
| `TdGDeleteBuilder<T>` | `class function MakeParams(ATable: T; out AParams: string; const AIgnoreProperties: Boolean; AFieldQuote: String = ''): Boolean; virtual` | `procedure Build(out ASql: string; const AIgnoreProperties: Boolean = True; AFieldQuote: String = ''); override;` |

The class functions answer `False` when `ATable` is `nil` or has no published property, and `Build` leaves `ASql` untouched then. The Boolean of the abstract `Build` has no meaning of its own; each builder names and decides it.

## `TdGCreateTableBuilder<T>`

```pascal
class function MakeColumns(ATable: T; out AColumns: string; const AFieldQuote: String = ''): Boolean; virtual;
class function MakeTableDef(ATable: T; out ADef: TdTableDef): Boolean; virtual;
class function Sql(ATable: T; const AFieldQuote: String = ''): string;
procedure Build(out ASql: string; const AIfNotExists: Boolean = False; AFieldQuote: String = ''); override;
```

`Sql` renders the SQLite dialect; `Build` takes the `IF NOT EXISTS` flag. Both answer `''` for a `nil` table or one without a property list.

## The DDL records

```pascal
TdColumnDef = record
  Name: string;        // the property name, rendered lower case
  Kind: TdColumnKind;  // dUtils: ckInteger, ckBigInteger, ckBoolean, ckFloat, ckDate, ckTime, ckTimestamp, ckText
  NotNull: Boolean;
  PkInline: Boolean;   // the single integer key, the column shape of the generated-key read-back
end;

TdColumnDefs = array of TdColumnDef;

TdForeignKeyAction = (fkNoAction, fkRestrict, fkCascade, fkSetNull, fkSetDefault);

TdForeignKeyDef = record
  Columns: string;           // comma-separated, no spaces
  RefTable: string;          // a plain identifier, never quoted
  RefColumns: string;
  OnDelete: TdForeignKeyAction;
  OnUpdate: TdForeignKeyAction;
end;

TdForeignKeyDefs = array of TdForeignKeyDef;

TdTableDef = record
  Name: string;
  Columns: TdColumnDefs;
  PrimaryKeys: string;       // the members of the PRIMARY KEY (a, b) constraint; empty when inlined
  ForeignKeys: TdForeignKeyDefs;
end;
```

## `TdCreateTableSql`

The one rendering point of `CREATE TABLE`. Descends from `TdObject`; all members are class functions.

| Member | Meaning |
|---|---|
| `class function ColumnTypeSql(AKind: TdColumnKind): string` | the SQLite type word of a kind; `''` for `ckNone` |
| `class function RenderColumns(const ADef: TdTableDef; const ADialect: TdSqlDialect; const AFieldQuote: String): string` | the column list with the `PRIMARY KEY` constraint |
| `class function Render(const ADef: TdTableDef; const ADialect: TdSqlDialect; const AIfNotExists: Boolean; const AFieldQuote: String): string` | `CREATE TABLE [IF NOT EXISTS] <name> (<columns>, <PRIMARY KEY>, <FOREIGN KEY …>)` |

## The criteria API

```pascal
TdCriterionKind = (ckAnd, ckOr, ckEq, ckNe, ckGt, ckGte, ckLt, ckLte, ckLike, ckIn, ckIsNull, ckIsNotNull);

TdCriterion = class(TdObject)                  // one node of the tree
public
  constructor Create(AKind: TdCriterionKind);
  property Kind: TdCriterionKind read FKind;
  property Field: string read FField write FField;
  property Value: Variant read FValue write FValue;
  property Values: TdCriterionValues read FValues write FValues;   // the IN list of a ckIn leaf
  property Children: TdCriterionList read FChildren;
end;

TdCriterionList = specialize TFPGObjectList<TdCriterion>;
TdCriterionValues = array of Variant;

TdOrdering = record Field: string; Ascending: Boolean; end;
TdOrderings = array of TdOrdering;

TdParamBinding = record Name: string; DataType: TFieldType; Value: Variant; end;
TdParamBindings = array of TdParamBinding;
```

### `TdCriteria`

Every method returns the criteria itself. The caller owns the object; the OPF never frees a passed criteria.

| Member | Meaning |
|---|---|
| `function Eq(const AField: string; const AValue: Variant): TdCriteria` · `Ne` · `Gt` · `Gte` · `Lt` · `Lte` | a comparison term |
| `function Like(const AField: string; const APattern: Variant): TdCriteria` | |
| `function In_(const AField: string; const AValues: array of const): TdCriteria` | the list must not be empty |
| `function IsNull(const AField: string): TdCriteria` · `IsNotNull(const AField: string): TdCriteria` | |
| `function And_: TdCriteria` · `Or_: TdCriteria` | the connector of the next term (`AND` is the default) |
| `function Group(AGroupCriteria: TdCriteria): TdCriteria` | embeds a criteria as a parenthesized term — **adopts and frees the argument** |
| `function OrderBy(const AField: string; const AAscending: Boolean = True): TdCriteria` | appends to the ordering |
| `function Limit(const ACount: Integer; const AOffset: Integer = 0): TdCriteria` | the paging clause |
| `property Root: TdCriterion` · `HasLimit: Boolean` · `LimitCount: Integer` · `LimitOffset: Integer` · `OrderCount: Integer` · `Orderings[AIndex: Integer]: TdOrdering` | read back |

Field names must be plain identifiers and values are validated at the call (see [[Querying]] for the messages).

### `TdCriteriaBuilder`

| Member | Meaning |
|---|---|
| `class function FieldTypeOf(const AValue: Variant): TFieldType` | the field type a value binds to; `EdSqlBuilder` for one the parameter layer cannot carry |
| `class function BuildWhere(ACriteria: TdCriteria; const AFieldQuote: String; out ABindings: TdParamBindings): string` | the `WHERE` fragment without the keyword, `''` for an empty criteria |
| `class procedure ApplyBindings(const ABindings: TdParamBindings; AParams: TParams; const AUseUtf8: Boolean = False)` | fills the parameters — placeholders the engine parsed out of the SQL, the missing ones created |
| `class function BuildOrderBy(ACriteria: TdCriteria; const AFieldQuote: String): string` | the `ORDER BY` fragment without the keyword |

## `TdRelationSelectBuilder`

The `SELECT` builders of the relation loaders. All class functions.

| Member | Meaning |
|---|---|
| `class function BuildSelect(const ATargetTable, AKeyColumn: string; const AOrderById: Boolean = False): string` | `SELECT * FROM <target> WHERE <key> = :<key> [ORDER BY id]` |
| `class function BuildJoinSelect(const ATargetTable, AMappingTable, AForeignKey, ALocalColumn: string): string` | the `BelongsToMany` join |
| `class function SelectParamName(const AKeyColumn: string): string` · `SelectInParamName(const AKeyColumn: string; const AIndex: Integer): string` | the parameter names |
| `class function BuildSelectIn(const ATargetTable, AKeyColumn: string; const AParamCount: Integer; const AOrderById: Boolean = False): string` | the batch `IN (…)` with one named placeholder per key |
| `class function BuildJoinSelectIn(const ATargetTable, AMappingTable, AForeignKey, ALocalColumn: string; const AParamCount: Integer): string` | the batch join, the owner key first as `d_owner_key` |
| `class function EagerAlias(const APropertyName: string; const ALegIndex: Integer): string` | the joined-table alias of an eager leg |
| `class function EagerColumnAlias(const APropertyName, AColumn: string; const ALegIndex, AColumnIndex: Integer): string` | the alias of one of its columns |
| `class function BuildEagerSelect(const ATable, AParentColumns: string; const AJoins: array of TdEagerJoinLeg): string` | the one-query eager select of `LoadWith` |

```pascal
TdEagerJoinLeg = record
  PropertyName: string;    // names the alias and the aliased columns (d_Orders, d_Orders_id, …)
  TableName: string;       // the joined (target) table
  KeyColumn: string;       // the joined table's column the leg matches on
  ParentKeyColumn: string; // the FROM table's column it references
  Columns: string;         // comma-separated column list of the joined table
end;
```

## Constants

| Constant | Value | Meaning |
|---|---|---|
| `dCriteriaParamPrefix` | `'d_c'` | the parameters the criteria renderer emits: `d_c0`, `d_c0_1`, … |
| `dBatchOwnerKeyField` | `'d_owner_key'` | the owner key column of the batch join select |
| `dEagerAliasPrefix` | `'d_'` | the aliases of the eager select and its columns |
| `dEagerAliasMaxLength` | `63` | the longest alias a server keeps as written — PostgreSQL's limit; lower it for a server with a shorter one |
| `dDefaultPrimaryKeyName` | `'id'` | the default entry of `TdGTable.PrimaryKeys` |

The last two are global variables, not constants — they can be changed before the first descriptor is created.
