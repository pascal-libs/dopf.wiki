# Relations

An entity that descends from `TdRelationalEntity` declares its relations once, in an overridden `ConfigureRelations`. Four kinds exist — `HasOne`, `HasMany`, `BelongsTo`, `BelongsToMany` — and each loads lazily, for a whole list in one batch, or eagerly in a single join.

## The model

The running example of this page (and of the README): a person has many orders, has one profile and belongs to many tags through a mapping table; an order belongs to its person.

```pascal
uses
  dOpf, dOpfRelations, dSQLdbBroker;

type
  TPerson = class;
  TOrder = class;
  TProfile = class;
  TTag = class;

  TOrder = class(TdRelationalEntity)
  private
    FId: Int64;
    FPerson_id: Int64;
    FAmount: Double;
  public
    procedure ConfigureRelations(ARelations: TdRelationList); override;
  published
    property Id: Int64 read FId write FId;
    property Person_id: Int64 read FPerson_id write FPerson_id;
    property Amount: Double read FAmount write FAmount;
  end;

  TProfile = class(TdRelationalEntity)
  private
    FId: Int64;
    FPerson_id: Int64;
    FBio: string;
  public
    procedure ConfigureRelations(ARelations: TdRelationList); override;
  published
    property Id: Int64 read FId write FId;
    property Person_id: Int64 read FPerson_id write FPerson_id;
    property Bio: string read FBio write FBio;
  end;

  TTag = class(TdRelationalEntity)
  private
    FId: Int64;
    FWord: string;
  public
    procedure ConfigureRelations(ARelations: TdRelationList); override;
  published
    property Id: Int64 read FId write FId;
    property Word: string read FWord write FWord;
  end;

  TPerson = class(TdRelationalEntity)
  private
    FId: Int64;
    FName: string;
  public
    procedure ConfigureRelations(ARelations: TdRelationList); override;
  published
    property Id: Int64 read FId write FId;
    property Name: string read FName write FName;
  end;

  // the relational OPF: like the entity OPF, plus the relation loaders
  TPersonOpf = specialize TdGRelationalEntityOpf<TdSQLdbConnector, TdSQLdbQuery, TPerson>;

procedure TPerson.ConfigureRelations(ARelations: TdRelationList);
begin
  HasMany('Orders', TOrder, 'orders', 'person_id', 'id');
  HasOne('Profile', TProfile, 'profiles', 'person_id', 'id');
  BelongsToMany('Tags', TTag, 'tags', 'person_tags', 'tag_id', 'person_id', 'id');
end;

procedure TOrder.ConfigureRelations(ARelations: TdRelationList);
begin
  BelongsTo('Person', TPerson, 'person', 'id', 'person_id');
end;

procedure TProfile.ConfigureRelations(ARelations: TdRelationList);
begin
  // nothing to declare: the person names this relation from its side
end;

procedure TTag.ConfigureRelations(ARelations: TdRelationList);
begin
end;
```

A relational entity is an ordinary entity — the published properties map to its own table as described in [[Entities & mapping|Entities-and-mapping]] — that additionally carries a value and a *loaded* flag per declared relation. The declaration becomes the **class metadata** the first time a class is needed: `TdMetadataRegistry` runs `ConfigureRelations` once, on one temporary instance, and every instance of the class shares the result.

Three rules follow from that:

- A relation name is unique per class; the latest declaration of a name wins.
- The metadata is final once built. A declaration made afterwards (in a constructor that runs for every instance, say) is a no-op when it repeats the published one, and raises `EdOpf` when it adds a name or changes a relation.
- The columns and tables a declaration names reach the SQL unquoted. They must be plain identifiers and are vetted at the declaration: `EdOpf: Key column "a b" must be a plain identifier.`, `EdOpf: Foreign key must not be empty.` In a `BelongsToMany` the two link-table columns must differ: `Local column "a" and foreign key "a" must differ: the link table carries the owner key and the target key as two distinct columns.`

## The four kinds and their statements

| Declaration | Meaning | Statement of a lazy load |
|---|---|---|
| `HasOne(AName, ATarget, ATargetTable, AForeignKey, ALocalKey = 'id')` | the target row whose `AForeignKey` holds this entity's `ALocalKey` | `SELECT * FROM profiles WHERE person_id = :person_id` |
| `HasMany(…same parameters…)` | every target row whose `AForeignKey` holds this entity's `ALocalKey` | `SELECT * FROM orders WHERE person_id = :person_id ORDER BY id` |
| `BelongsTo(…same parameters…)` | **the sides are swapped**: `AForeignKey` is the column of the target (its key, as a rule), `ALocalKey` the property of this entity holding the reference | `SELECT * FROM person WHERE id = :id` |
| `BelongsToMany(AName, ATarget, ATargetTable, AMappingTable, AForeignKey, ALocalColumn, ALocalKey)` | the target rows joined to this entity through `AMappingTable`; `AForeignKey` is the link column the target joins on, `ALocalColumn` the link column carrying the owner key | `SELECT t.* FROM tags t INNER JOIN person_tags m ON t.id = m.tag_id WHERE m.person_id = :person_id ORDER BY t.id` |

For `HasOne`, `HasMany` and `BelongsTo` the parameter `ALocalKey` defaults to `'id'`. An empty `ATargetTableName` resolves through the class-to-table registry: `RegisterEntityTable(TOrder, 'orders')`, or the class name without its first letter when the class is not registered — `GetTableNameForClass(TOrder)` answers `order`.

## Lazy loading

An entity loads with none of its relations. `LoadRelation` loads one relation of one entity, `LoadAllRelations` every declared relation:

```pascal
Opf.Entity.Id := 1;
Opf.Get;                                 // Waldir, no relation loaded
Opf.LoadRelation('Orders');              // SELECT * FROM orders WHERE person_id = 1 ORDER BY id
```

The value is cached on the entity. `IsRelationLoaded('Orders')` says whether it is there; `UnloadRelation('Orders')` forgets it — the flag clears, the cached value is freed, and the next load reads the database again. A relation that is already loaded is left alone by `LoadRelation`: the call runs no query.

To read what was loaded:

| Call | Returns |
|---|---|
| `Opf.GetRelatedObject('Profile')` | the to-one value as `TObject` — `nil` when there is none |
| `Opf.GetRelatedObjectList('Orders')` | a `TObjectList` — a **copy** that owns nothing; empty, never `nil`, for a to-many relation without rows |
| `Opf.Entity.GetRelationValue('Orders')` | the entity's own cached value (a `TObjectList` for a to-many relation) |

Both `GetRelatedObject…` calls load the relation first when it is not loaded yet, so on their own they are a complete lazy read. On the plain relational OPF (`TdGRelationalOpf<…>`) the entity is the first argument: `LoadRelation(APerson, 'Orders')`, `GetRelatedObject(APerson, 'Profile')`.

### Ownership

- **The entity owns what it loaded.** A related object dies with its owner, or with its `UnloadRelation` — references you took before become invalid.
- **The list `GetRelatedObjectList` returns is yours to free; its items are not.** Free the list object, never its items.
- **Under a session** the related instances belong to the session's identity map instead: the same order row is the same object everywhere, and the entity's own to-many list is non-owning (see [[Sessions]]).

### Typed access

`GetRelatedObject` answers a `TObject`; the helper casts it to the target class:

```pascal
TOrderHelper = specialize TdGRelatedObjectHelper<TOrder>;

Order := TOrderHelper.SafeCast(Opf.GetRelatedObject('Orders'));     // wrong: a list is not an order
Profile := specialize TdGRelatedObjectHelper<TProfile>.SafeCast(Opf.GetRelatedObject('Profile'));
Orders := TOrderHelper.SafeCastList(Opf.GetRelatedObjectList('Orders'));   // a typed, non-owning TFPGObjectList<TOrder>
```

`SafeCast` answers `nil` for `nil` and for an object of another class. `SafeCastList` skips the entries that are not `T` and answers a typed view you free but whose items stay with the entity. `demos/relations` wraps both in accessors of the entity:

```pascal
type
  TOrderList = specialize TFPGObjectList<TOrder>;

function TPerson.GetOrders: TOrderList;
var
  PersonOpf: TPersonOpf;
  RawList: TObjectList;
begin
  PersonOpf := TPersonOpf.Create(GetConnection, 'person');
  try
    // GetRelatedObjectListForEntity returns a caller-owned copy: free it
    // after building the typed view
    RawList := PersonOpf.GetRelatedObjectListForEntity(Self, 'Orders');
    try
      Result := specialize TdGRelatedObjectHelper<TOrder>.SafeCastList(RawList);
    finally
      RawList.Free;
    end;
  finally
    PersonOpf.Free;
  end;
end;
```

`GetRelatedObjectForEntity` and `GetRelatedObjectListForEntity` are the "entity as argument" forms of the facade, for an object that is not the OPF's `Entity`.

## Batch loading: one query for a list

A `LoadRelation` in a loop over a list is the N+1 pattern. `LoadRelationForList` loads the relation for every entity of a list with one `IN` query per chunk of at most 500 keys, then distributes the rows to their owners in memory:

```pascal
People := TPersonOpf.TEntities.Create;
try
  Opf.List(People);                          // 3 persons, one query
  Opf.LoadRelationForList(People, 'Orders'); // one query for all of them
finally
  People.Free;
end;
```

```
SELECT * FROM orders WHERE person_id IN (:person_id_0, :person_id_1, :person_id_2) ORDER BY id
```

A run with three persons — two orders, one order, no orders — gave `2, 1, 0` orders per person; the third person got an **empty list, not `nil`**. A list longer than 500 keys takes several statements. For `BelongsToMany` the batch select adds the owner key of the link table as its first column, `m.person_id AS d_owner_key`, to know which owner each row belongs to.

On the plain relational OPF the call takes two more arguments: `AMaxInParams` (the chunk size, 500 by default) and `AKeyCaseInsensitive` — set the latter for case-insensitive key collations (MySQL `*_ci`, SQLite `COLLATE NOCASE`), so keys that differ only by case share the fetched rows.

## Eager loading: one query for parents and children

`LoadWith` loads the parents **and** their `HasMany`/`HasOne` relations in a single query: every requested relation becomes a `LEFT JOIN` leg of the parent select, with its columns aliased under the relation's name.

```pascal
People := TPersonOpf.TEntities.Create;
try
  Opf.LoadWith(People, ['Orders', 'Profile']);
  // one query brings the persons, their orders and their profiles
finally
  People.Free;
end;
```

```sql
SELECT person.id, person.name,
       d_Orders.id AS d_Orders_id, d_Orders.person_id AS d_Orders_person_id, d_Orders.amount AS d_Orders_amount,
       d_Profile.id AS d_Profile_id, d_Profile.person_id AS d_Profile_person_id, d_Profile.bio AS d_Profile_bio
FROM person
LEFT JOIN orders d_Orders ON d_Orders.person_id = person.id
LEFT JOIN profiles d_Profile ON d_Profile.person_id = person.id
order by person.id
```

Three persons came back from one statement — `Waldir: 2 orders`, `Silvio: 1 order`, `Ana: 0 orders` — with both relations marked loaded on each of them.

An optional condition filters the parent rows and an optional object supplies its parameters:

```pascal
Params.Name := 'W%';
Opf.LoadWith(People, ['Orders'], Params, 'person.name like :name');
// … FROM person LEFT JOIN orders d_Orders ON d_Orders.person_id = person.id where person.name like :name order by person.id
```

The limits of `LoadWith`:

- Only `HasMany` and `HasOne` are joined. A `BelongsTo` or `BelongsToMany` raises ``EdOpf: Relation "Tags" cannot be eager-joined: load it with LoadRelationForList.``
- A relation listed twice raises ``EdOpf: Relation "Orders" is listed twice in the eager load.``
- The entity class **and the target of every requested relation** must descend from `TdRelationalEntity`.
- Children load shallow: their own relations stay unloaded.
- The order of the children inside a relation is not guaranteed; the parents come back in primary-key order.
- A `HasOne` with several matching rows loads the first one; without a matching row its value stays unset.
- The aliases (`d_Orders_amount`) must stay inside the server's identifier limit; past `dEagerAliasMaxLength` (63 bytes by default — PostgreSQL's limit; lower it for a server with a shorter one) they take an index form (`d_0_2`). A parent property named like an alias would receive the child's value.

The three ways side by side:

```mermaid
sequenceDiagram
    autonumber
    participant App as Your code
    participant OPF as Relational OPF
    participant DB as Database
    Note over App,DB: Lazy - one query per entity
    App->>OPF: LoadRelation for person 1
    OPF->>DB: SELECT * FROM orders WHERE person_id = 1 ORDER BY id
    App->>OPF: LoadRelation for person 2
    OPF->>DB: SELECT * FROM orders WHERE person_id = 2 ORDER BY id
    Note over App,DB: Batch - one query per list
    App->>OPF: LoadRelationForList(People, Orders)
    OPF->>DB: SELECT * FROM orders WHERE person_id IN (...) ORDER BY id
    Note over App,DB: Eager - parents and children together
    App->>OPF: LoadWith(People, Orders)
    OPF->>DB: SELECT person.id, ..., d_Orders.amount FROM person LEFT JOIN orders d_Orders ON ...
```

## Writing: what is and is not implemented

Be warned: the relational OPF **reads** relations, it does not write them.

- `SaveWithRelations` writes the **main entity only** — an `Add` when its first primary key is unset (`''` or `'0'`), a `Modify` otherwise. The related entities are **not saved** (a `TODO` in the source). A run confirmed it: after `SaveWithRelations` on a new person carrying orders, the person row existed and no order row did. Save each related entity with its own OPF, as `demos/relations` does when it fills its data.
- `DeleteWithCascade` removes the **main row only** — the cascade over the relations is a `TODO` as well. In a run, the person row was gone and his two orders were still there. Delete the children yourself, or let the database do it through `ON DELETE CASCADE`. The method exists on the plain relational OPF only (`TdGRelationalOpf<…>`); the entity-level facade has none.

Under a session in deferred mode `SaveWithRelations` queues like `Add`/`Modify` and the `Flush` runs it.

## Relations and the schema

The declarations are also a source of DDL: the `CREATE TABLE` builder turns the `BelongsTo` declarations of a class into its foreign keys and `LinkTableDef` builds the mapping table of a `BelongsToMany` with both foreign keys `ON DELETE CASCADE`. See [[DDL & migrations|DDL-and-migrations]].

## Errors

| Situation | Raises |
|---|---|
| `LoadRelation('NoSuchRelation')` | ``EdOpf: Relation "NoSuchRelation" not found in entity "TPerson"`` |
| the entity class does not descend from `TdRelationalEntity` | ``EdOpf: Class "TPerson" does not support relations: relational entities must inherit TdRelationalEntity.`` |
| an identifier of a declaration is not plain | `EdOpf` with the offending name |
| a `BelongsToMany` or a duplicate in `LoadWith` | the two messages above |
