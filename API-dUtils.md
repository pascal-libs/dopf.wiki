# API — `dUtils`, `dNullable`, `dOpfTableRegistry`, `dClasses`

The four small units of `core/`. See [[Entities & mapping|Entities-and-mapping]] for the behaviour of the mapping.

## `dClasses`

Unit `core/dClasses.pas`. Uses `Classes, SysUtils`.

```pascal
EdException = class(Exception);     // the root of every exception dOPF raises
TdObject = class(TObject);
TdComponent = class(TComponent);
```

## `dNullable`

Unit `core/dNullable.pas`. Uses `Classes, SysUtils`.

| Type | Meaning |
|---|---|
| `TdNullableValue = class(TPersistent)` | the base class of every wrapper: `procedure Clear; virtual` drops the value, the published `property HasValue: Boolean` is the flag the mapping reads |
| `generic TdNullable<T> = class(TdNullableValue)` | `constructor Create; overload` — bare, `HasValue = False`; `constructor Create(AValue: T); overload` — marked; `procedure Clear; override`; the public `property Value: T read FValue write SetValue` — assigning it marks the wrapper |

`Value` sits in the public section because FPC cannot publish a property whose type is the generic parameter; every published specialization re-publishes it — a visibility re-declaration, which is what the RTTI mapping reads.

The published specializations, one per mapped kind:

| Wrapper | `Value` type |
|---|---|
| `TdNullableInt` | `Integer` |
| `TdNullableInt64` | `Int64` |
| `TdNullableBool` | `Boolean` |
| `TdNullableFloat` | `Double` |
| `TdNullableStr` | `string` |
| `TdNullableDateTime` | `TDateTime` |
| `TdNullableDate` | `TDate` |
| `TdNullableTime` | `TTime` |

## `dUtils`

Unit `core/dUtils.pas`. Uses `dClasses, DB, SysUtils, TypInfo` (and `dNullable` in the implementation). Exception: `EdException`.

### The mapping

```pascal
type TdFieldProps = array of PPropInfo;   // one RTTI entry per field, nil where no property matches

procedure dParameterizeSQL(var ASql: string; AParams: TParams);
procedure dGetFields(AObject: TObject; AFields: TFields; const AUseUtf8: Boolean = False); overload;
procedure dGetFields(AObject: TObject; AFields: TFields;
  const AResolved: TdFieldProps; const AUseUtf8: Boolean = False); overload;
function dResolveFields(AClass: TClass; AFields: TFields): TdFieldProps;
procedure dSetFields(APropList: PPropList; const APropCount: Integer;
  AObject: TObject; AFields: TFields; const AUseUtf8: Boolean = False); overload;
procedure dSetFields(AObject: TObject; AFields: TFields;
  const AUseUtf8: Boolean = False); overload;
procedure dGetParams(AObject: TObject; AParams: TParams;
  const AUseUtf8: Boolean = False);
procedure dSetParams(APropList: PPropList; const APropCount: Integer;
  AObject: TObject; AParams: TParams; const AUseUtf8: Boolean = False); overload;
procedure dSetParams(AObject: TObject; AParams: TParams;
  const AUseUtf8: Boolean = False); overload;
function IsNullableProp(PI: PPropInfo): Boolean;
```

| Routine | Meaning |
|---|---|
| `dParameterizeSQL` | replaces every `:name` of the SQL text with its parameter's value, for the log only — strings quoted, floats with a decimal point |
| `dResolveFields` | resolves the fields of a result set against a class, once per query |
| `dGetFields` | the current row → the object's published properties, by field name; a field without a property is skipped |
| `dSetFields` | the object's published properties → the current row, `FindField` by property name; a property without a field is skipped |
| `dGetParams` | the parameters → the object, by parameter name |
| `dSetParams` | the object's published properties → the parameters, `FindParam` by property name; a property without a parameter is skipped |
| `IsNullableProp` | `True` for a published property whose class inherits `TdNullableValue` |

The property-list overloads raise `EdException: APropCount must be greater than zero. Probably, you need to publish the properties in the "%s" class.` for a class without published properties; a `nil` argument raises `AObject must not be nil.`, `AFields must not be nil.`, `AParams must not be nil.` or `APropList must not be nil.`.

### Column kinds and dialects

```pascal
TdSqlDialect = (dialectSQLite, dialectPostgres, dialectMySQL);

TdColumnKind = (ckNone, ckInteger, ckBigInteger, ckBoolean, ckFloat,
  ckDate, ckTime, ckTimestamp, ckText);
```

| Routine | Meaning |
|---|---|
| `function dColumnKindOf(PI: PPropInfo): TdColumnKind` | the structural kind of a published property — `ckNone` for one the mapping does not carry |
| `function dColumnTypeSql(AKind: TdColumnKind; const ADialect: TdSqlDialect): string` | the SQL type word of a kind in a dialect; `''` for `ckNone` |
| `function dDialectOfConnector(const AConnectorType: string; out ADialect: TdSqlDialect): Boolean` | classifies a connector type by substring: *sqlite*, *postgres*, *mysql*/*mariadb* |
| `function dSqlDialectName(const ADialect: TdSqlDialect): string` | `'sqlite'`, `'postgresql'`, `'mysql'` |
| `function dIsPlainIdentifier(const AName: string): Boolean` | a letter or an underscore first, then letters, digits and underscores — `False` for an empty name |
| `function dColumnTypeSql(PI: PPropInfo): string` | the SQLite column type the mapping carries a property through; `''` for an unmapped one |

The type words per kind and dialect:

| Kind | SQLite | PostgreSQL | MySQL |
|---|---|---|---|
| `ckInteger` | `INTEGER` | `INTEGER` | `INT` |
| `ckBigInteger` | `INTEGER` | `BIGINT` | `BIGINT` |
| `ckBoolean` | `INTEGER` | `BOOLEAN` | `BOOLEAN` |
| `ckFloat` | `REAL` | `DOUBLE PRECISION` | `DOUBLE` |
| `ckDate` | `date` | `date` | `DATE` |
| `ckTime` | `time` | `time` | `TIME` |
| `ckTimestamp` | `timestamp` | `timestamp` | `DATETIME` |
| `ckText` | `TEXT` | `TEXT` | `TEXT` |

### Keys and snapshots

```pascal
function GetKeyPropValue(AObject: TObject; const APropName: string): string;
function dKeyPropValue(AObject: TObject; const APropName: string; out AValue: string): Boolean;
procedure SetKeyPropValue(AObject: TObject; const APropName: string; const AValue: Int64);
function dFrameKeyComponent(const AValue: string): string;
function dSnapshotValues(AObject: TObject): string;
```

| Routine | Meaning |
|---|---|
| `GetKeyPropValue` | the key property's value as text — `''` for a missing key and for a present empty string alike |
| `dKeyPropValue` | the same, and `False` when the object has no such key (the property is missing, of a kind a key cannot have, or an unset nullable wrapper) |
| `SetKeyPropValue` | writes an `Int64` into an integer key property — string keys are the caller's business |
| `dFrameKeyComponent` | frames one identity-map key component, length-prefixed: `1` → `1:1`, `ab` → `2:ab` |
| `dSnapshotValues` | the published values of an object as one comparable string — the baseline of the unit of work's dirty check; `EdException: AObject must not be nil.` for `nil` |

## `dOpfTableRegistry`

Unit `core/dOpfTableRegistry.pas`. Uses `dClasses, Classes, SysUtils`.

Registrations are keyed by the class itself: two classes of different units may share a short class name, each keeps its own table.

### `TdTableRegistry`

`class(TdObject)` — the register of classes and table names. One process-wide instance.

| Member | Meaning |
|---|---|
| `class function Instance: TdTableRegistry` | the registry |
| `class procedure RegisterTable(AClass: TClass; const ATableName: string)` | registers the table of a class |
| `class function GetTableName(AClass: TClass): string` | the registered name, or the fallback: the class name without its first letter, in lower case (`TPerson` → `person`) |
| `class function IsRegistered(AClass: TClass): Boolean` | |
| `class procedure ClearRegistry` | drops every registration |
| `constructor Create` · `destructor Destroy` · `procedure RegisterClass(AClass: TClass; const ATableName: string)` · `function GetTableForClass(AClass: TClass): string` · `function HasClass(AClass: TClass): Boolean` | the instance-level twins |

### The global shortcuts

```pascal
procedure RegisterEntityTable(AClass: TClass; const ATableName: string);
function GetTableNameForClass(AClass: TClass): string;
```

`RegisterEntityTable(TPerson, 'people')` registers, `GetTableNameForClass(TPerson)` answers `people`; before the registration and after `TdTableRegistry.ClearRegistry` it answers the fallback `person`. A run printed exactly that.

The registry is what the relation loaders and the session OPFs resolve table names with — an entity whose table is not named by the class-name fallback has to be registered.
