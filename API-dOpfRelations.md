# API — `dOpfRelations`

Unit `core/dOpfRelations.pas`: relation declarations, the per-class metadata registry and the relational OPF. Uses `dClasses, dOpf, dSqlBuilder, Classes, SysUtils, DB, Contnrs, FGL, dUtils` (and `dOpfTableRegistry, Variants, TypInfo` in the implementation). Compiled with `{$interfaces corba}`.

Exception: `EdOpf`. See [[Relations]] for the behaviour.

## Constants and simple types

```pascal
dMaxRelationInParams = 500;                              // keys per IN (...) chunk of LoadRelationForList
TdRelationType = (rtOneToOne, rtOneToMany, rtManyToOne, rtManyToMany);
TdLoadStrategy = (lsLazy, lsEager);                      // stored metadata; no loader reads it
```

## `TdRelationInfo`

One declaration. Descends from `TdObject`.

| Member | Meaning |
|---|---|
| `constructor Create(const APropertyName: string; ATargetClass: TClass; const ATargetTableName: string; ARelationType: TdRelationType; const AForeignKey: string; const ALocalKey: string = 'id'; const AMappingTable: string = ''; const ALocalColumn: string = '')` | vets every identifier the loads interpolate unquoted and raises `EdOpf` with the offending name |
| `function IsSameDeclaration(AOther: TdRelationInfo): Boolean` | same type, target class, table, keys, mapping table and local column — the load strategy is not part of it |
| `property RelationType: TdRelationType` · `PropertyName: string` · `TargetClass: TClass` · `TargetTableName: string` | |
| `property ForeignKey: string` · `LocalKey: string` · `MappingTable: string` · `LocalColumn: string` | the identifiers of the declaration |
| `property LoadStrategy: TdLoadStrategy` | default `lsLazy` |

## `TdRelationList`

`class(specialize TFPGObjectList<TdRelationInfo>)` with `function FindByProperty(const APropertyName: string): TdRelationInfo`.

## `IdRelationalEntity` and `TdRelationalEntity`

```pascal
IdRelationalEntity = interface
  procedure ConfigureRelations(ARelations: TdRelationList);
  function GetRelations: TdRelationList;
  procedure SetRelationValue(const APropertyName: string; AValue: TObject);
  function GetRelationValue(const APropertyName: string): TObject;
  function IsRelationLoaded(const APropertyName: string): Boolean;
  procedure MarkRelationLoaded(const APropertyName: string);
end;
```

`TdRelationalEntity = class(TdObject, IdRelationalEntity)` — the base class of entities with relations. The relation map is class metadata built once per class; every instance keeps only its relation values and loaded flags.

| Member | Meaning |
|---|---|
| `constructor Create; virtual` · `destructor Destroy` | frees the loaded relation values |
| `procedure ConfigureRelations(ARelations: TdRelationList); virtual; abstract` | the recipe an entity overrides; it runs once per class |
| `function GetRelations: TdRelationList` | the shared map of the class — read-only configuration |
| `procedure SetRelationValue(const APropertyName: string; AValue: TObject)` · `function GetRelationValue(const APropertyName: string): TObject` | the cached value of a relation |
| `function IsRelationLoaded(const APropertyName: string): Boolean` · `procedure MarkRelationLoaded(const APropertyName: string)` | the per-instance loaded flag |
| `procedure UnloadRelation(const APropertyName: string)` | clears the flag and frees the cached value; the next load queries again |
| `procedure HasOne(const APropertyName: string; ATargetClass: TClass; const ATargetTableName, AForeignKey: string; const ALocalKey: string = 'id')` | declares a to-one relation |
| `procedure HasMany(…same parameters…)` | declares a one-to-many relation |
| `procedure BelongsTo(…same parameters…)` | the reverse direction — the parameter sides are swapped |
| `procedure BelongsToMany(const APropertyName: string; ATargetClass: TClass; const ATargetTableName, AMappingTable, AForeignKey, ALocalColumn, ALocalKey: string)` | declares a many-to-many relation through a mapping table |

A relation name is unique per class — the latest declaration wins — and the map is final once built: a later declaration is a no-op when it repeats the published one and raises `EdOpf` when it differs.

## The metadata

```pascal
TdRelationalEntityClass = class of TdRelationalEntity;

TdClassMetadata = class(TdObject)            // one per entity class, built lazily
public
  constructor Create(AEntityClass: TClass);
  property EntityClass: TClass read FEntityClass;
  property TableName: string read FTableName;          // the TdTableRegistry name at build time
  property PrimaryKeys: TStrings read FPrimaryKeys;    // holds dDefaultPrimaryKeyName until changed
  property Relations: TdRelationList read FRelations;
end;

TdClassMetadataList = class(specialize TFPGObjectList<TdClassMetadata>)
public
  function FindByClass(AClass: TClass): TdClassMetadata;
end;
```

### `TdMetadataRegistry`

All members are class members of one process-wide registry. Builds are serialised; `ConfigureRelations` runs exactly once per class.

| Member | Meaning |
|---|---|
| `class function Instance: TdMetadataRegistry` | the registry |
| `class function MetadataFor(AClass: TClass): TdClassMetadata` | lazily built, once per class; `AClass` must inherit `TdRelationalEntity` — ``EdOpf: Class "TPerson" does not support relations: relational entities must inherit TdRelationalEntity.`` otherwise |
| `class function RelationsOf(AClass: TClass): TdRelationList` | `MetadataFor(AClass).Relations` |
| `class function EntityForeignKeys(AClass: TClass): TdForeignKeyDefs` | one `FOREIGN KEY (<local key>) REFERENCES <target>(<foreign key>)` per `BelongsTo` of the class, in declaration order, no action clause; empty without `BelongsTo` |
| `class function LinkTableDef(AOwnerClass: TClass; const ARelationProperty: string; const AOwnerTableName: string = ''): TdTableDef` | the `CREATE TABLE` definition of the mapping table of a `BelongsToMany`: two `NOT NULL` key columns, `PRIMARY KEY (a, b)`, two foreign keys `ON DELETE CASCADE`; `EdOpf` for a relation of another type |
| `class function BuildingListFor(AClass: TClass): TdRelationList` | the list under construction on the calling thread, `nil` outside a build |
| `class procedure ClearRegistry` | drops every class — for tests and reconfiguration only |

## `TdGRelationalOpf<T1, T2; T3: TObject>`

The OPF plus the relation loaders. Descends from `TdGOpf<T1, T2, T3>`; every method takes the entity as its first argument.

| Member | Meaning |
|---|---|
| `procedure LoadRelation(AEntity: T3; const ARelationName: string)` | loads one relation of one entity |
| `procedure LoadAllRelations(AEntity: T3)` | every declared relation |
| `procedure LoadRelationForList(AEntities: TEntities; const ARelationName: string; const AMaxInParams: Integer = dMaxRelationInParams; const AKeyCaseInsensitive: Boolean = False)` | the batch load: one `IN` query per chunk of at most `AMaxInParams` keys; `AKeyCaseInsensitive` for case-insensitive key collations |
| `function LoadWith(AEntities: TEntities; const ARelationNames: array of string; AParams: TObject = nil; const ACondition: string = ''): Boolean` | the eager load: the parents and their `HasMany`/`HasOne` relations in one query; `True` when parents were found |
| `function GetRelatedObject(AEntity: T3; const ARelationName: string): TObject` | the to-one value, loading it first when needed |
| `function GetRelatedObjectList(AEntity: T3; const ARelationName: string): TObjectList` | a non-owning copy of the to-many list |
| `procedure SaveWithRelations(AEntity: T3)` | **writes the main entity only** — an insert for an unset key, an update otherwise; the related entities are not saved |
| `procedure DeleteWithCascade(AEntity: T3)` | **removes the main row only** — the cascade is not implemented |

## `TdGRelationalEntityOpf<T1, T2; T3: TObject>`

The entity-level facade: descends from `TdGEntityOpf<T1, T2, T3>` and forwards to one shared `TdGRelationalOpf` engine created on first use.

| Member | Meaning |
|---|---|
| `destructor Destroy` | frees the engine |
| `procedure LoadRelation(const ARelationName: string)` · `LoadRelationForEntity(AEntity: T3; const ARelationName: string)` | |
| `procedure LoadAllRelations` · `LoadAllRelationsForEntity(AEntity: T3)` | |
| `procedure LoadRelationForList(AEntities: TEntities; const ARelationName: string)` | the batch load with the default chunk and collation |
| `function LoadWith(AEntities: TEntities; const ARelationNames: array of string; AParams: TObject = nil; const ACondition: string = ''): Boolean` | the eager load |
| `function GetRelatedObject(const ARelationName: string): TObject` · `GetRelatedObject(AEntity: T3; const ARelationName: string): TObject` · `GetRelatedObjectForEntity(AEntity: T3; const ARelationName: string): TObject` | |
| `function GetRelatedObjectList(const ARelationName: string): TObjectList` · `GetRelatedObjectList(AEntity: T3; const ARelationName: string): TObjectList` · `GetRelatedObjectListForEntity(AEntity: T3; const ARelationName: string): TObjectList` | |
| `procedure SaveWithRelations` | |

The facade has no `DeleteWithCascade` — that one lives on the engine class only.

## `TdGRelatedObjectHelper<T: class>`

| Member | Meaning |
|---|---|
| `class function SafeCast(AObject: TObject): T` | `nil` for `nil` and for an object of another class |
| `class function SafeCastList(AList: TObjectList): TTypedList` | a typed, non-owning `TFPGObjectList<T>` view — entries of another class are skipped; the result is the caller's to free |

`TTypedList = specialize TFPGObjectList<T>` is a nested type of the helper.
