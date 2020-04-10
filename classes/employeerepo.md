[fullstack-test-server - v1.0.0](../README) › [Globals](../globals) › [EmployeeRepo](employeerepo)

# Class: EmployeeRepo

## Hierarchy

- Repository‹[Employee](employee)›

  ↳ **EmployeeRepo**

## Index

### Constructors

- [constructor](employeerepo#constructor)

### Properties

- [manager](employeerepo#manager)
- [metadata](employeerepo#metadata)
- [queryRunner](employeerepo#optional-queryrunner)
- [target](employeerepo#target)

### Methods

- [clear](employeerepo#clear)
- [count](employeerepo#count)
- [create](employeerepo#create)
- [createQueryBuilder](employeerepo#createquerybuilder)
- [decrement](employeerepo#decrement)
- [delete](employeerepo#delete)
- [find](employeerepo#find)
- [findAndCount](employeerepo#findandcount)
- [findByIds](employeerepo#findbyids)
- [findOne](employeerepo#findone)
- [findOneOrFail](employeerepo#findoneorfail)
- [getAll](employeerepo#getall)
- [getById](employeerepo#getbyid)
- [getId](employeerepo#getid)
- [hasId](employeerepo#hasid)
- [increment](employeerepo#increment)
- [insert](employeerepo#insert)
- [merge](employeerepo#merge)
- [preload](employeerepo#preload)
- [query](employeerepo#query)
- [recover](employeerepo#recover)
- [remove](employeerepo#remove)
- [restore](employeerepo#restore)
- [save](employeerepo#save)
- [softDelete](employeerepo#softdelete)
- [softRemove](employeerepo#softremove)
- [update](employeerepo#update)

## Constructors

### constructor

\+ **new EmployeeRepo**(): _[EmployeeRepo](employeerepo)_

_Defined in [src/database/repository/employee.repository.ts:10](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/repository/employee.repository.ts#L10)_

**Returns:** _[EmployeeRepo](employeerepo)_

## Properties

### manager

• **manager**: _EntityManager_

_Inherited from [DepartmentRepo](departmentrepo).[manager](departmentrepo#manager)_

Defined in node_modules/typeorm/repository/Repository.d.ts:24

Entity Manager used by this repository.

---

### metadata

• **metadata**: _EntityMetadata_

_Inherited from [DepartmentRepo](departmentrepo).[metadata](departmentrepo#metadata)_

Defined in node_modules/typeorm/repository/Repository.d.ts:28

Entity metadata of the entity current repository manages.

---

### `Optional` queryRunner

• **queryRunner**? : _QueryRunner_

_Inherited from [DepartmentRepo](departmentrepo).[queryRunner](departmentrepo#optional-queryrunner)_

Defined in node_modules/typeorm/repository/Repository.d.ts:32

Query runner provider used for this repository.

---

### target

• **target**: _Function | string_

_Inherited from [DepartmentRepo](departmentrepo).[target](departmentrepo#target)_

Defined in node_modules/typeorm/repository/Repository.d.ts:42

Returns object that is managed by this repository.
If this repository manages entity from schema,
then it returns a name of that schema instead.

## Methods

### clear

▸ **clear**(): _Promise‹void›_

_Inherited from [DepartmentRepo](departmentrepo).[clear](departmentrepo#clear)_

Defined in node_modules/typeorm/repository/Repository.d.ts:260

Clears all the data from the given table/collection (truncates/drops it).

Note: this method uses TRUNCATE and may not work as you expect in transactions on some platforms.

**`see`** https://stackoverflow.com/a/5972738/925151

**Returns:** _Promise‹void›_

---

### count

▸ **count**(`options?`: FindManyOptions‹[Employee](employee)›): _Promise‹number›_

_Inherited from [DepartmentRepo](departmentrepo).[count](departmentrepo#count)_

Defined in node_modules/typeorm/repository/Repository.d.ts:190

Counts entities that match given options.

**Parameters:**

| Name       | Type                                  |
| ---------- | ------------------------------------- |
| `options?` | FindManyOptions‹[Employee](employee)› |

**Returns:** _Promise‹number›_

▸ **count**(`conditions?`: FindConditions‹[Employee](employee)›): _Promise‹number›_

_Inherited from [DepartmentRepo](departmentrepo).[count](departmentrepo#count)_

Defined in node_modules/typeorm/repository/Repository.d.ts:194

Counts entities that match given conditions.

**Parameters:**

| Name          | Type                                 |
| ------------- | ------------------------------------ |
| `conditions?` | FindConditions‹[Employee](employee)› |

**Returns:** _Promise‹number›_

---

### create

▸ **create**(): _[Employee](employee)_

_Inherited from [DepartmentRepo](departmentrepo).[create](departmentrepo#create)_

Defined in node_modules/typeorm/repository/Repository.d.ts:55

Creates a new entity instance.

**Returns:** _[Employee](employee)_

▸ **create**(`entityLikeArray`: DeepPartial‹[Employee](employee)›[]): _[Employee](employee)[]_

_Inherited from [DepartmentRepo](departmentrepo).[create](departmentrepo#create)_

Defined in node_modules/typeorm/repository/Repository.d.ts:60

Creates a new entities and copies all entity properties from given objects into their new entities.
Note that it copies only properties that present in entity schema.

**Parameters:**

| Name              | Type                                |
| ----------------- | ----------------------------------- |
| `entityLikeArray` | DeepPartial‹[Employee](employee)›[] |

**Returns:** _[Employee](employee)[]_

▸ **create**(`entityLike`: DeepPartial‹[Employee](employee)›): _[Employee](employee)_

_Inherited from [DepartmentRepo](departmentrepo).[create](departmentrepo#create)_

Defined in node_modules/typeorm/repository/Repository.d.ts:65

Creates a new entity instance and copies all entity properties from this object into a new entity.
Note that it copies only properties that present in entity schema.

**Parameters:**

| Name         | Type                              |
| ------------ | --------------------------------- |
| `entityLike` | DeepPartial‹[Employee](employee)› |

**Returns:** _[Employee](employee)_

---

### createQueryBuilder

▸ **createQueryBuilder**(`alias?`: string, `queryRunner?`: QueryRunner): _SelectQueryBuilder‹[Employee](employee)›_

_Inherited from [DepartmentRepo](departmentrepo).[createQueryBuilder](departmentrepo#createquerybuilder)_

Defined in node_modules/typeorm/repository/Repository.d.ts:36

Creates a new query builder that can be used to build a sql query.

**Parameters:**

| Name           | Type        |
| -------------- | ----------- |
| `alias?`       | string      |
| `queryRunner?` | QueryRunner |

**Returns:** _SelectQueryBuilder‹[Employee](employee)›_

---

### decrement

▸ **decrement**(`conditions`: FindConditions‹[Employee](employee)›, `propertyPath`: string, `value`: number | string): _Promise‹UpdateResult›_

_Inherited from [DepartmentRepo](departmentrepo).[decrement](departmentrepo#decrement)_

Defined in node_modules/typeorm/repository/Repository.d.ts:268

Decrements some column by provided value of the entities matched given conditions.

**Parameters:**

| Name           | Type                                 |
| -------------- | ------------------------------------ |
| `conditions`   | FindConditions‹[Employee](employee)› |
| `propertyPath` | string                               |
| `value`        | number &#124; string                 |

**Returns:** _Promise‹UpdateResult›_

---

### delete

▸ **delete**(`criteria`: string | string[] | number | number[] | Date | Date[] | ObjectID | ObjectID[] | FindConditions‹[Employee](employee)›): _Promise‹DeleteResult›_

_Inherited from [DepartmentRepo](departmentrepo).[delete](departmentrepo#delete)_

Defined in node_modules/typeorm/repository/Repository.d.ts:172

Deletes entities by a given criteria.
Unlike save method executes a primitive operation without cascades, relations and other operations included.
Executes fast and efficient DELETE query.
Does not check if entity exist in the database.

**Parameters:**

| Name       | Type                                                                                                                                                         |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `criteria` | string &#124; string[] &#124; number &#124; number[] &#124; Date &#124; Date[] &#124; ObjectID &#124; ObjectID[] &#124; FindConditions‹[Employee](employee)› |

**Returns:** _Promise‹DeleteResult›_

---

### find

▸ **find**(`options?`: FindManyOptions‹[Employee](employee)›): _Promise‹[Employee](employee)[]›_

_Inherited from [DepartmentRepo](departmentrepo).[find](departmentrepo#find)_

Defined in node_modules/typeorm/repository/Repository.d.ts:198

Finds entities that match given options.

**Parameters:**

| Name       | Type                                  |
| ---------- | ------------------------------------- |
| `options?` | FindManyOptions‹[Employee](employee)› |

**Returns:** _Promise‹[Employee](employee)[]›_

▸ **find**(`conditions?`: FindConditions‹[Employee](employee)›): _Promise‹[Employee](employee)[]›_

_Inherited from [DepartmentRepo](departmentrepo).[find](departmentrepo#find)_

Defined in node_modules/typeorm/repository/Repository.d.ts:202

Finds entities that match given conditions.

**Parameters:**

| Name          | Type                                 |
| ------------- | ------------------------------------ |
| `conditions?` | FindConditions‹[Employee](employee)› |

**Returns:** _Promise‹[Employee](employee)[]›_

---

### findAndCount

▸ **findAndCount**(`options?`: FindManyOptions‹[Employee](employee)›): _Promise‹[[Employee](employee)[], number]›_

_Inherited from [DepartmentRepo](departmentrepo).[findAndCount](departmentrepo#findandcount)_

Defined in node_modules/typeorm/repository/Repository.d.ts:208

Finds entities that match given find options.
Also counts all entities that match given conditions,
but ignores pagination settings (from and take options).

**Parameters:**

| Name       | Type                                  |
| ---------- | ------------------------------------- |
| `options?` | FindManyOptions‹[Employee](employee)› |

**Returns:** _Promise‹[[Employee](employee)[], number]›_

▸ **findAndCount**(`conditions?`: FindConditions‹[Employee](employee)›): _Promise‹[[Employee](employee)[], number]›_

_Inherited from [DepartmentRepo](departmentrepo).[findAndCount](departmentrepo#findandcount)_

Defined in node_modules/typeorm/repository/Repository.d.ts:214

Finds entities that match given conditions.
Also counts all entities that match given conditions,
but ignores pagination settings (from and take options).

**Parameters:**

| Name          | Type                                 |
| ------------- | ------------------------------------ |
| `conditions?` | FindConditions‹[Employee](employee)› |

**Returns:** _Promise‹[[Employee](employee)[], number]›_

---

### findByIds

▸ **findByIds**(`ids`: any[], `options?`: FindManyOptions‹[Employee](employee)›): _Promise‹[Employee](employee)[]›_

_Inherited from [DepartmentRepo](departmentrepo).[findByIds](departmentrepo#findbyids)_

Defined in node_modules/typeorm/repository/Repository.d.ts:219

Finds entities by ids.
Optionally find options can be applied.

**Parameters:**

| Name       | Type                                  |
| ---------- | ------------------------------------- |
| `ids`      | any[]                                 |
| `options?` | FindManyOptions‹[Employee](employee)› |

**Returns:** _Promise‹[Employee](employee)[]›_

▸ **findByIds**(`ids`: any[], `conditions?`: FindConditions‹[Employee](employee)›): _Promise‹[Employee](employee)[]›_

_Inherited from [DepartmentRepo](departmentrepo).[findByIds](departmentrepo#findbyids)_

Defined in node_modules/typeorm/repository/Repository.d.ts:224

Finds entities by ids.
Optionally conditions can be applied.

**Parameters:**

| Name          | Type                                 |
| ------------- | ------------------------------------ |
| `ids`         | any[]                                |
| `conditions?` | FindConditions‹[Employee](employee)› |

**Returns:** _Promise‹[Employee](employee)[]›_

---

### findOne

▸ **findOne**(`id?`: string | number | Date | ObjectID, `options?`: FindOneOptions‹[Employee](employee)›): _Promise‹[Employee](employee) | undefined›_

_Inherited from [DepartmentRepo](departmentrepo).[findOne](departmentrepo#findone)_

Defined in node_modules/typeorm/repository/Repository.d.ts:228

Finds first entity that matches given options.

**Parameters:**

| Name       | Type                                             |
| ---------- | ------------------------------------------------ |
| `id?`      | string &#124; number &#124; Date &#124; ObjectID |
| `options?` | FindOneOptions‹[Employee](employee)›             |

**Returns:** _Promise‹[Employee](employee) | undefined›_

▸ **findOne**(`options?`: FindOneOptions‹[Employee](employee)›): _Promise‹[Employee](employee) | undefined›_

_Inherited from [DepartmentRepo](departmentrepo).[findOne](departmentrepo#findone)_

Defined in node_modules/typeorm/repository/Repository.d.ts:232

Finds first entity that matches given options.

**Parameters:**

| Name       | Type                                 |
| ---------- | ------------------------------------ |
| `options?` | FindOneOptions‹[Employee](employee)› |

**Returns:** _Promise‹[Employee](employee) | undefined›_

▸ **findOne**(`conditions?`: FindConditions‹[Employee](employee)›, `options?`: FindOneOptions‹[Employee](employee)›): _Promise‹[Employee](employee) | undefined›_

_Inherited from [DepartmentRepo](departmentrepo).[findOne](departmentrepo#findone)_

Defined in node_modules/typeorm/repository/Repository.d.ts:236

Finds first entity that matches given conditions.

**Parameters:**

| Name          | Type                                 |
| ------------- | ------------------------------------ |
| `conditions?` | FindConditions‹[Employee](employee)› |
| `options?`    | FindOneOptions‹[Employee](employee)› |

**Returns:** _Promise‹[Employee](employee) | undefined›_

---

### findOneOrFail

▸ **findOneOrFail**(`id?`: string | number | Date | ObjectID, `options?`: FindOneOptions‹[Employee](employee)›): _Promise‹[Employee](employee)›_

_Inherited from [DepartmentRepo](departmentrepo).[findOneOrFail](departmentrepo#findoneorfail)_

Defined in node_modules/typeorm/repository/Repository.d.ts:240

Finds first entity that matches given options.

**Parameters:**

| Name       | Type                                             |
| ---------- | ------------------------------------------------ |
| `id?`      | string &#124; number &#124; Date &#124; ObjectID |
| `options?` | FindOneOptions‹[Employee](employee)›             |

**Returns:** _Promise‹[Employee](employee)›_

▸ **findOneOrFail**(`options?`: FindOneOptions‹[Employee](employee)›): _Promise‹[Employee](employee)›_

_Inherited from [DepartmentRepo](departmentrepo).[findOneOrFail](departmentrepo#findoneorfail)_

Defined in node_modules/typeorm/repository/Repository.d.ts:244

Finds first entity that matches given options.

**Parameters:**

| Name       | Type                                 |
| ---------- | ------------------------------------ |
| `options?` | FindOneOptions‹[Employee](employee)› |

**Returns:** _Promise‹[Employee](employee)›_

▸ **findOneOrFail**(`conditions?`: FindConditions‹[Employee](employee)›, `options?`: FindOneOptions‹[Employee](employee)›): _Promise‹[Employee](employee)›_

_Inherited from [DepartmentRepo](departmentrepo).[findOneOrFail](departmentrepo#findoneorfail)_

Defined in node_modules/typeorm/repository/Repository.d.ts:248

Finds first entity that matches given conditions.

**Parameters:**

| Name          | Type                                 |
| ------------- | ------------------------------------ |
| `conditions?` | FindConditions‹[Employee](employee)› |
| `options?`    | FindOneOptions‹[Employee](employee)› |

**Returns:** _Promise‹[Employee](employee)›_

---

### getAll

▸ **getAll**(`options`: [IQueryOptions](../interfaces/iqueryoptions)): _Promise‹[[Employee](employee)[], number]›_

_Defined in [src/database/repository/employee.repository.ts:15](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/repository/employee.repository.ts#L15)_

**Parameters:**

| Name      | Type                                         |
| --------- | -------------------------------------------- |
| `options` | [IQueryOptions](../interfaces/iqueryoptions) |

**Returns:** _Promise‹[[Employee](employee)[], number]›_

---

### getById

▸ **getById**(`id`: number): _Promise‹[Employee](employee)›_

_Defined in [src/database/repository/employee.repository.ts:20](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/repository/employee.repository.ts#L20)_

**Parameters:**

| Name | Type   |
| ---- | ------ |
| `id` | number |

**Returns:** _Promise‹[Employee](employee)›_

---

### getId

▸ **getId**(`entity`: [Employee](employee)): _any_

_Inherited from [DepartmentRepo](departmentrepo).[getId](departmentrepo#getid)_

Defined in node_modules/typeorm/repository/Repository.d.ts:51

Gets entity mixed id.

**Parameters:**

| Name     | Type                 |
| -------- | -------------------- |
| `entity` | [Employee](employee) |

**Returns:** _any_

---

### hasId

▸ **hasId**(`entity`: [Employee](employee)): _boolean_

_Inherited from [DepartmentRepo](departmentrepo).[hasId](departmentrepo#hasid)_

Defined in node_modules/typeorm/repository/Repository.d.ts:47

Checks if entity has an id.
If entity composite compose ids, it will check them all.

**Parameters:**

| Name     | Type                 |
| -------- | -------------------- |
| `entity` | [Employee](employee) |

**Returns:** _boolean_

---

### increment

▸ **increment**(`conditions`: FindConditions‹[Employee](employee)›, `propertyPath`: string, `value`: number | string): _Promise‹UpdateResult›_

_Inherited from [DepartmentRepo](departmentrepo).[increment](departmentrepo#increment)_

Defined in node_modules/typeorm/repository/Repository.d.ts:264

Increments some column by provided value of the entities matched given conditions.

**Parameters:**

| Name           | Type                                 |
| -------------- | ------------------------------------ |
| `conditions`   | FindConditions‹[Employee](employee)› |
| `propertyPath` | string                               |
| `value`        | number &#124; string                 |

**Returns:** _Promise‹UpdateResult›_

---

### insert

▸ **insert**(`entity`: QueryDeepPartialEntity‹[Employee](employee)› | Array): _Promise‹InsertResult›_

_Inherited from [DepartmentRepo](departmentrepo).[insert](departmentrepo#insert)_

Defined in node_modules/typeorm/repository/Repository.d.ts:158

Inserts a given entity into the database.
Unlike save method executes a primitive operation without cascades, relations and other operations included.
Executes fast and efficient INSERT query.
Does not check if entity exist in the database, so query will fail if duplicate entity is being inserted.

**Parameters:**

| Name     | Type                                                      |
| -------- | --------------------------------------------------------- |
| `entity` | QueryDeepPartialEntity‹[Employee](employee)› &#124; Array |

**Returns:** _Promise‹InsertResult›_

---

### merge

▸ **merge**(`mergeIntoEntity`: [Employee](employee), ...`entityLikes`: DeepPartial‹[Employee](employee)›[]): _[Employee](employee)_

_Inherited from [DepartmentRepo](departmentrepo).[merge](departmentrepo#merge)_

Defined in node_modules/typeorm/repository/Repository.d.ts:69

Merges multiple entities (or entity-like objects) into a given entity.

**Parameters:**

| Name              | Type                                |
| ----------------- | ----------------------------------- |
| `mergeIntoEntity` | [Employee](employee)                |
| `...entityLikes`  | DeepPartial‹[Employee](employee)›[] |

**Returns:** _[Employee](employee)_

---

### preload

▸ **preload**(`entityLike`: DeepPartial‹[Employee](employee)›): _Promise‹[Employee](employee) | undefined›_

_Inherited from [DepartmentRepo](departmentrepo).[preload](departmentrepo#preload)_

Defined in node_modules/typeorm/repository/Repository.d.ts:79

Creates a new entity from the given plan javascript object. If entity already exist in the database, then
it loads it (and everything related to it), replaces all values with the new ones from the given object
and returns this new entity. This new entity is actually a loaded from the db entity with all properties
replaced from the new object.

Note that given entity-like object must have an entity id / primary key to find entity by.
Returns undefined if entity with given id was not found.

**Parameters:**

| Name         | Type                              |
| ------------ | --------------------------------- |
| `entityLike` | DeepPartial‹[Employee](employee)› |

**Returns:** _Promise‹[Employee](employee) | undefined›_

---

### query

▸ **query**(`query`: string, `parameters?`: any[]): _Promise‹any›_

_Inherited from [DepartmentRepo](departmentrepo).[query](departmentrepo#query)_

Defined in node_modules/typeorm/repository/Repository.d.ts:253

Executes a raw SQL query and returns a raw database results.
Raw query execution is supported only by relational databases (MongoDB is not supported).

**Parameters:**

| Name          | Type   |
| ------------- | ------ |
| `query`       | string |
| `parameters?` | any[]  |

**Returns:** _Promise‹any›_

---

### recover

▸ **recover**<**T**>(`entities`: T[], `options`: SaveOptions & object): _Promise‹T[]›_

_Inherited from [DepartmentRepo](departmentrepo).[recover](departmentrepo#recover)_

Defined in node_modules/typeorm/repository/Repository.d.ts:135

Recovers all given entities in the database.

**Type parameters:**

▪ **T**: _DeepPartial‹[Employee](employee)›_

**Parameters:**

| Name       | Type                 |
| ---------- | -------------------- |
| `entities` | T[]                  |
| `options`  | SaveOptions & object |

**Returns:** _Promise‹T[]›_

▸ **recover**<**T**>(`entities`: T[], `options?`: SaveOptions): _Promise‹T & Entity[]›_

_Inherited from [DepartmentRepo](departmentrepo).[recover](departmentrepo#recover)_

Defined in node_modules/typeorm/repository/Repository.d.ts:141

Recovers all given entities in the database.

**Type parameters:**

▪ **T**: _DeepPartial‹[Employee](employee)›_

**Parameters:**

| Name       | Type        |
| ---------- | ----------- |
| `entities` | T[]         |
| `options?` | SaveOptions |

**Returns:** _Promise‹T & Entity[]›_

▸ **recover**<**T**>(`entity`: T, `options`: SaveOptions & object): _Promise‹T›_

_Inherited from [DepartmentRepo](departmentrepo).[recover](departmentrepo#recover)_

Defined in node_modules/typeorm/repository/Repository.d.ts:145

Recovers a given entity in the database.

**Type parameters:**

▪ **T**: _DeepPartial‹[Employee](employee)›_

**Parameters:**

| Name      | Type                 |
| --------- | -------------------- |
| `entity`  | T                    |
| `options` | SaveOptions & object |

**Returns:** _Promise‹T›_

▸ **recover**<**T**>(`entity`: T, `options?`: SaveOptions): _Promise‹T & [Employee](employee)›_

_Inherited from [DepartmentRepo](departmentrepo).[recover](departmentrepo#recover)_

Defined in node_modules/typeorm/repository/Repository.d.ts:151

Recovers a given entity in the database.

**Type parameters:**

▪ **T**: _DeepPartial‹[Employee](employee)›_

**Parameters:**

| Name       | Type        |
| ---------- | ----------- |
| `entity`   | T           |
| `options?` | SaveOptions |

**Returns:** _Promise‹T & [Employee](employee)›_

---

### remove

▸ **remove**(`entities`: [Employee](employee)[], `options?`: RemoveOptions): _Promise‹[Employee](employee)[]›_

_Inherited from [DepartmentRepo](departmentrepo).[remove](departmentrepo#remove)_

Defined in node_modules/typeorm/repository/Repository.d.ts:107

Removes a given entities from the database.

**Parameters:**

| Name       | Type                   |
| ---------- | ---------------------- |
| `entities` | [Employee](employee)[] |
| `options?` | RemoveOptions          |

**Returns:** _Promise‹[Employee](employee)[]›_

▸ **remove**(`entity`: [Employee](employee), `options?`: RemoveOptions): _Promise‹[Employee](employee)›_

_Inherited from [DepartmentRepo](departmentrepo).[remove](departmentrepo#remove)_

Defined in node_modules/typeorm/repository/Repository.d.ts:111

Removes a given entity from the database.

**Parameters:**

| Name       | Type                 |
| ---------- | -------------------- |
| `entity`   | [Employee](employee) |
| `options?` | RemoveOptions        |

**Returns:** _Promise‹[Employee](employee)›_

---

### restore

▸ **restore**(`criteria`: string | string[] | number | number[] | Date | Date[] | ObjectID | ObjectID[] | FindConditions‹[Employee](employee)›): _Promise‹UpdateResult›_

_Inherited from [DepartmentRepo](departmentrepo).[restore](departmentrepo#restore)_

Defined in node_modules/typeorm/repository/Repository.d.ts:186

Restores entities by a given criteria.
Unlike save method executes a primitive operation without cascades, relations and other operations included.
Executes fast and efficient SOFT-DELETE query.
Does not check if entity exist in the database.

**Parameters:**

| Name       | Type                                                                                                                                                         |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `criteria` | string &#124; string[] &#124; number &#124; number[] &#124; Date &#124; Date[] &#124; ObjectID &#124; ObjectID[] &#124; FindConditions‹[Employee](employee)› |

**Returns:** _Promise‹UpdateResult›_

---

### save

▸ **save**<**T**>(`entities`: T[], `options`: SaveOptions & object): _Promise‹T[]›_

_Inherited from [DepartmentRepo](departmentrepo).[save](departmentrepo#save)_

Defined in node_modules/typeorm/repository/Repository.d.ts:84

Saves all given entities in the database.
If entities do not exist in the database then inserts, otherwise updates.

**Type parameters:**

▪ **T**: _DeepPartial‹[Employee](employee)›_

**Parameters:**

| Name       | Type                 |
| ---------- | -------------------- |
| `entities` | T[]                  |
| `options`  | SaveOptions & object |

**Returns:** _Promise‹T[]›_

▸ **save**<**T**>(`entities`: T[], `options?`: SaveOptions): _Promise‹T & Entity[]›_

_Inherited from [DepartmentRepo](departmentrepo).[save](departmentrepo#save)_

Defined in node_modules/typeorm/repository/Repository.d.ts:91

Saves all given entities in the database.
If entities do not exist in the database then inserts, otherwise updates.

**Type parameters:**

▪ **T**: _DeepPartial‹[Employee](employee)›_

**Parameters:**

| Name       | Type        |
| ---------- | ----------- |
| `entities` | T[]         |
| `options?` | SaveOptions |

**Returns:** _Promise‹T & Entity[]›_

▸ **save**<**T**>(`entity`: T, `options`: SaveOptions & object): _Promise‹T›_

_Inherited from [DepartmentRepo](departmentrepo).[save](departmentrepo#save)_

Defined in node_modules/typeorm/repository/Repository.d.ts:96

Saves a given entity in the database.
If entity does not exist in the database then inserts, otherwise updates.

**Type parameters:**

▪ **T**: _DeepPartial‹[Employee](employee)›_

**Parameters:**

| Name      | Type                 |
| --------- | -------------------- |
| `entity`  | T                    |
| `options` | SaveOptions & object |

**Returns:** _Promise‹T›_

▸ **save**<**T**>(`entity`: T, `options?`: SaveOptions): _Promise‹T & [Employee](employee)›_

_Inherited from [DepartmentRepo](departmentrepo).[save](departmentrepo#save)_

Defined in node_modules/typeorm/repository/Repository.d.ts:103

Saves a given entity in the database.
If entity does not exist in the database then inserts, otherwise updates.

**Type parameters:**

▪ **T**: _DeepPartial‹[Employee](employee)›_

**Parameters:**

| Name       | Type        |
| ---------- | ----------- |
| `entity`   | T           |
| `options?` | SaveOptions |

**Returns:** _Promise‹T & [Employee](employee)›_

---

### softDelete

▸ **softDelete**(`criteria`: string | string[] | number | number[] | Date | Date[] | ObjectID | ObjectID[] | FindConditions‹[Employee](employee)›): _Promise‹UpdateResult›_

_Inherited from [DepartmentRepo](departmentrepo).[softDelete](departmentrepo#softdelete)_

Defined in node_modules/typeorm/repository/Repository.d.ts:179

Records the delete date of entities by a given criteria.
Unlike save method executes a primitive operation without cascades, relations and other operations included.
Executes fast and efficient SOFT-DELETE query.
Does not check if entity exist in the database.

**Parameters:**

| Name       | Type                                                                                                                                                         |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `criteria` | string &#124; string[] &#124; number &#124; number[] &#124; Date &#124; Date[] &#124; ObjectID &#124; ObjectID[] &#124; FindConditions‹[Employee](employee)› |

**Returns:** _Promise‹UpdateResult›_

---

### softRemove

▸ **softRemove**<**T**>(`entities`: T[], `options`: SaveOptions & object): _Promise‹T[]›_

_Inherited from [DepartmentRepo](departmentrepo).[softRemove](departmentrepo#softremove)_

Defined in node_modules/typeorm/repository/Repository.d.ts:115

Records the delete date of all given entities.

**Type parameters:**

▪ **T**: _DeepPartial‹[Employee](employee)›_

**Parameters:**

| Name       | Type                 |
| ---------- | -------------------- |
| `entities` | T[]                  |
| `options`  | SaveOptions & object |

**Returns:** _Promise‹T[]›_

▸ **softRemove**<**T**>(`entities`: T[], `options?`: SaveOptions): _Promise‹T & Entity[]›_

_Inherited from [DepartmentRepo](departmentrepo).[softRemove](departmentrepo#softremove)_

Defined in node_modules/typeorm/repository/Repository.d.ts:121

Records the delete date of all given entities.

**Type parameters:**

▪ **T**: _DeepPartial‹[Employee](employee)›_

**Parameters:**

| Name       | Type        |
| ---------- | ----------- |
| `entities` | T[]         |
| `options?` | SaveOptions |

**Returns:** _Promise‹T & Entity[]›_

▸ **softRemove**<**T**>(`entity`: T, `options`: SaveOptions & object): _Promise‹T›_

_Inherited from [DepartmentRepo](departmentrepo).[softRemove](departmentrepo#softremove)_

Defined in node_modules/typeorm/repository/Repository.d.ts:125

Records the delete date of a given entity.

**Type parameters:**

▪ **T**: _DeepPartial‹[Employee](employee)›_

**Parameters:**

| Name      | Type                 |
| --------- | -------------------- |
| `entity`  | T                    |
| `options` | SaveOptions & object |

**Returns:** _Promise‹T›_

▸ **softRemove**<**T**>(`entity`: T, `options?`: SaveOptions): _Promise‹T & [Employee](employee)›_

_Inherited from [DepartmentRepo](departmentrepo).[softRemove](departmentrepo#softremove)_

Defined in node_modules/typeorm/repository/Repository.d.ts:131

Records the delete date of a given entity.

**Type parameters:**

▪ **T**: _DeepPartial‹[Employee](employee)›_

**Parameters:**

| Name       | Type        |
| ---------- | ----------- |
| `entity`   | T           |
| `options?` | SaveOptions |

**Returns:** _Promise‹T & [Employee](employee)›_

---

### update

▸ **update**(`criteria`: string | string[] | number | number[] | Date | Date[] | ObjectID | ObjectID[] | FindConditions‹[Employee](employee)›, `partialEntity`: QueryDeepPartialEntity‹[Employee](employee)›): _Promise‹UpdateResult›_

_Inherited from [DepartmentRepo](departmentrepo).[update](departmentrepo#update)_

Defined in node_modules/typeorm/repository/Repository.d.ts:165

Updates entity partially. Entity can be found by a given conditions.
Unlike save method executes a primitive operation without cascades, relations and other operations included.
Executes fast and efficient UPDATE query.
Does not check if entity exist in the database.

**Parameters:**

| Name            | Type                                                                                                                                                         |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `criteria`      | string &#124; string[] &#124; number &#124; number[] &#124; Date &#124; Date[] &#124; ObjectID &#124; ObjectID[] &#124; FindConditions‹[Employee](employee)› |
| `partialEntity` | QueryDeepPartialEntity‹[Employee](employee)›                                                                                                                 |

**Returns:** _Promise‹UpdateResult›_
