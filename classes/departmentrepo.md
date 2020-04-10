[fullstack-test-server - v1.0.0](../README) › [Globals](../globals) › [DepartmentRepo](departmentrepo)

# Class: DepartmentRepo

## Hierarchy

- Repository‹[Department](department)›

  ↳ **DepartmentRepo**

## Index

### Properties

- [manager](departmentrepo#manager)
- [metadata](departmentrepo#metadata)
- [queryRunner](departmentrepo#optional-queryrunner)
- [target](departmentrepo#target)

### Methods

- [clear](departmentrepo#clear)
- [count](departmentrepo#count)
- [create](departmentrepo#create)
- [createQueryBuilder](departmentrepo#createquerybuilder)
- [decrement](departmentrepo#decrement)
- [delete](departmentrepo#delete)
- [editMany](departmentrepo#editmany)
- [editOne](departmentrepo#editone)
- [find](departmentrepo#find)
- [findAndCount](departmentrepo#findandcount)
- [findByIds](departmentrepo#findbyids)
- [findOne](departmentrepo#findone)
- [findOneOrFail](departmentrepo#findoneorfail)
- [getAll](departmentrepo#getall)
- [getById](departmentrepo#getbyid)
- [getId](departmentrepo#getid)
- [hasId](departmentrepo#hasid)
- [increment](departmentrepo#increment)
- [insert](departmentrepo#insert)
- [insertMany](departmentrepo#insertmany)
- [insertOne](departmentrepo#insertone)
- [merge](departmentrepo#merge)
- [preload](departmentrepo#preload)
- [query](departmentrepo#query)
- [recover](departmentrepo#recover)
- [remove](departmentrepo#remove)
- [removeById](departmentrepo#removebyid)
- [restore](departmentrepo#restore)
- [save](departmentrepo#save)
- [softDelete](departmentrepo#softdelete)
- [softRemove](departmentrepo#softremove)
- [update](departmentrepo#update)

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

▸ **count**(`options?`: FindManyOptions‹[Department](department)›): _Promise‹number›_

_Inherited from [DepartmentRepo](departmentrepo).[count](departmentrepo#count)_

Defined in node_modules/typeorm/repository/Repository.d.ts:190

Counts entities that match given options.

**Parameters:**

| Name       | Type                                      |
| ---------- | ----------------------------------------- |
| `options?` | FindManyOptions‹[Department](department)› |

**Returns:** _Promise‹number›_

▸ **count**(`conditions?`: FindConditions‹[Department](department)›): _Promise‹number›_

_Inherited from [DepartmentRepo](departmentrepo).[count](departmentrepo#count)_

Defined in node_modules/typeorm/repository/Repository.d.ts:194

Counts entities that match given conditions.

**Parameters:**

| Name          | Type                                     |
| ------------- | ---------------------------------------- |
| `conditions?` | FindConditions‹[Department](department)› |

**Returns:** _Promise‹number›_

---

### create

▸ **create**(): _[Department](department)_

_Inherited from [DepartmentRepo](departmentrepo).[create](departmentrepo#create)_

Defined in node_modules/typeorm/repository/Repository.d.ts:55

Creates a new entity instance.

**Returns:** _[Department](department)_

▸ **create**(`entityLikeArray`: DeepPartial‹[Department](department)›[]): _[Department](department)[]_

_Inherited from [DepartmentRepo](departmentrepo).[create](departmentrepo#create)_

Defined in node_modules/typeorm/repository/Repository.d.ts:60

Creates a new entities and copies all entity properties from given objects into their new entities.
Note that it copies only properties that present in entity schema.

**Parameters:**

| Name              | Type                                    |
| ----------------- | --------------------------------------- |
| `entityLikeArray` | DeepPartial‹[Department](department)›[] |

**Returns:** _[Department](department)[]_

▸ **create**(`entityLike`: DeepPartial‹[Department](department)›): _[Department](department)_

_Inherited from [DepartmentRepo](departmentrepo).[create](departmentrepo#create)_

Defined in node_modules/typeorm/repository/Repository.d.ts:65

Creates a new entity instance and copies all entity properties from this object into a new entity.
Note that it copies only properties that present in entity schema.

**Parameters:**

| Name         | Type                                  |
| ------------ | ------------------------------------- |
| `entityLike` | DeepPartial‹[Department](department)› |

**Returns:** _[Department](department)_

---

### createQueryBuilder

▸ **createQueryBuilder**(`alias?`: string, `queryRunner?`: QueryRunner): _SelectQueryBuilder‹[Department](department)›_

_Inherited from [DepartmentRepo](departmentrepo).[createQueryBuilder](departmentrepo#createquerybuilder)_

Defined in node_modules/typeorm/repository/Repository.d.ts:36

Creates a new query builder that can be used to build a sql query.

**Parameters:**

| Name           | Type        |
| -------------- | ----------- |
| `alias?`       | string      |
| `queryRunner?` | QueryRunner |

**Returns:** _SelectQueryBuilder‹[Department](department)›_

---

### decrement

▸ **decrement**(`conditions`: FindConditions‹[Department](department)›, `propertyPath`: string, `value`: number | string): _Promise‹UpdateResult›_

_Inherited from [DepartmentRepo](departmentrepo).[decrement](departmentrepo#decrement)_

Defined in node_modules/typeorm/repository/Repository.d.ts:268

Decrements some column by provided value of the entities matched given conditions.

**Parameters:**

| Name           | Type                                     |
| -------------- | ---------------------------------------- |
| `conditions`   | FindConditions‹[Department](department)› |
| `propertyPath` | string                                   |
| `value`        | number &#124; string                     |

**Returns:** _Promise‹UpdateResult›_

---

### delete

▸ **delete**(`criteria`: string | string[] | number | number[] | Date | Date[] | ObjectID | ObjectID[] | FindConditions‹[Department](department)›): _Promise‹DeleteResult›_

_Inherited from [DepartmentRepo](departmentrepo).[delete](departmentrepo#delete)_

Defined in node_modules/typeorm/repository/Repository.d.ts:172

Deletes entities by a given criteria.
Unlike save method executes a primitive operation without cascades, relations and other operations included.
Executes fast and efficient DELETE query.
Does not check if entity exist in the database.

**Parameters:**

| Name       | Type                                                                                                                                                             |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `criteria` | string &#124; string[] &#124; number &#124; number[] &#124; Date &#124; Date[] &#124; ObjectID &#124; ObjectID[] &#124; FindConditions‹[Department](department)› |

**Returns:** _Promise‹DeleteResult›_

---

### editMany

▸ **editMany**(`departments`: [Department](department)[]): _Promise‹[Department](department)[]›_

_Defined in [src/database/repository/department.repository.ts:32](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/repository/department.repository.ts#L32)_

**Parameters:**

| Name          | Type                       |
| ------------- | -------------------------- |
| `departments` | [Department](department)[] |

**Returns:** _Promise‹[Department](department)[]›_

---

### editOne

▸ **editOne**(`department`: [Department](department)): _Promise‹[Department](department)›_

_Defined in [src/database/repository/department.repository.ts:28](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/repository/department.repository.ts#L28)_

**Parameters:**

| Name         | Type                     |
| ------------ | ------------------------ |
| `department` | [Department](department) |

**Returns:** _Promise‹[Department](department)›_

---

### find

▸ **find**(`options?`: FindManyOptions‹[Department](department)›): _Promise‹[Department](department)[]›_

_Inherited from [DepartmentRepo](departmentrepo).[find](departmentrepo#find)_

Defined in node_modules/typeorm/repository/Repository.d.ts:198

Finds entities that match given options.

**Parameters:**

| Name       | Type                                      |
| ---------- | ----------------------------------------- |
| `options?` | FindManyOptions‹[Department](department)› |

**Returns:** _Promise‹[Department](department)[]›_

▸ **find**(`conditions?`: FindConditions‹[Department](department)›): _Promise‹[Department](department)[]›_

_Inherited from [DepartmentRepo](departmentrepo).[find](departmentrepo#find)_

Defined in node_modules/typeorm/repository/Repository.d.ts:202

Finds entities that match given conditions.

**Parameters:**

| Name          | Type                                     |
| ------------- | ---------------------------------------- |
| `conditions?` | FindConditions‹[Department](department)› |

**Returns:** _Promise‹[Department](department)[]›_

---

### findAndCount

▸ **findAndCount**(`options?`: FindManyOptions‹[Department](department)›): _Promise‹[[Department](department)[], number]›_

_Inherited from [DepartmentRepo](departmentrepo).[findAndCount](departmentrepo#findandcount)_

Defined in node_modules/typeorm/repository/Repository.d.ts:208

Finds entities that match given find options.
Also counts all entities that match given conditions,
but ignores pagination settings (from and take options).

**Parameters:**

| Name       | Type                                      |
| ---------- | ----------------------------------------- |
| `options?` | FindManyOptions‹[Department](department)› |

**Returns:** _Promise‹[[Department](department)[], number]›_

▸ **findAndCount**(`conditions?`: FindConditions‹[Department](department)›): _Promise‹[[Department](department)[], number]›_

_Inherited from [DepartmentRepo](departmentrepo).[findAndCount](departmentrepo#findandcount)_

Defined in node_modules/typeorm/repository/Repository.d.ts:214

Finds entities that match given conditions.
Also counts all entities that match given conditions,
but ignores pagination settings (from and take options).

**Parameters:**

| Name          | Type                                     |
| ------------- | ---------------------------------------- |
| `conditions?` | FindConditions‹[Department](department)› |

**Returns:** _Promise‹[[Department](department)[], number]›_

---

### findByIds

▸ **findByIds**(`ids`: any[], `options?`: FindManyOptions‹[Department](department)›): _Promise‹[Department](department)[]›_

_Inherited from [DepartmentRepo](departmentrepo).[findByIds](departmentrepo#findbyids)_

Defined in node_modules/typeorm/repository/Repository.d.ts:219

Finds entities by ids.
Optionally find options can be applied.

**Parameters:**

| Name       | Type                                      |
| ---------- | ----------------------------------------- |
| `ids`      | any[]                                     |
| `options?` | FindManyOptions‹[Department](department)› |

**Returns:** _Promise‹[Department](department)[]›_

▸ **findByIds**(`ids`: any[], `conditions?`: FindConditions‹[Department](department)›): _Promise‹[Department](department)[]›_

_Inherited from [DepartmentRepo](departmentrepo).[findByIds](departmentrepo#findbyids)_

Defined in node_modules/typeorm/repository/Repository.d.ts:224

Finds entities by ids.
Optionally conditions can be applied.

**Parameters:**

| Name          | Type                                     |
| ------------- | ---------------------------------------- |
| `ids`         | any[]                                    |
| `conditions?` | FindConditions‹[Department](department)› |

**Returns:** _Promise‹[Department](department)[]›_

---

### findOne

▸ **findOne**(`id?`: string | number | Date | ObjectID, `options?`: FindOneOptions‹[Department](department)›): _Promise‹[Department](department) | undefined›_

_Inherited from [DepartmentRepo](departmentrepo).[findOne](departmentrepo#findone)_

Defined in node_modules/typeorm/repository/Repository.d.ts:228

Finds first entity that matches given options.

**Parameters:**

| Name       | Type                                             |
| ---------- | ------------------------------------------------ |
| `id?`      | string &#124; number &#124; Date &#124; ObjectID |
| `options?` | FindOneOptions‹[Department](department)›         |

**Returns:** _Promise‹[Department](department) | undefined›_

▸ **findOne**(`options?`: FindOneOptions‹[Department](department)›): _Promise‹[Department](department) | undefined›_

_Inherited from [DepartmentRepo](departmentrepo).[findOne](departmentrepo#findone)_

Defined in node_modules/typeorm/repository/Repository.d.ts:232

Finds first entity that matches given options.

**Parameters:**

| Name       | Type                                     |
| ---------- | ---------------------------------------- |
| `options?` | FindOneOptions‹[Department](department)› |

**Returns:** _Promise‹[Department](department) | undefined›_

▸ **findOne**(`conditions?`: FindConditions‹[Department](department)›, `options?`: FindOneOptions‹[Department](department)›): _Promise‹[Department](department) | undefined›_

_Inherited from [DepartmentRepo](departmentrepo).[findOne](departmentrepo#findone)_

Defined in node_modules/typeorm/repository/Repository.d.ts:236

Finds first entity that matches given conditions.

**Parameters:**

| Name          | Type                                     |
| ------------- | ---------------------------------------- |
| `conditions?` | FindConditions‹[Department](department)› |
| `options?`    | FindOneOptions‹[Department](department)› |

**Returns:** _Promise‹[Department](department) | undefined›_

---

### findOneOrFail

▸ **findOneOrFail**(`id?`: string | number | Date | ObjectID, `options?`: FindOneOptions‹[Department](department)›): _Promise‹[Department](department)›_

_Inherited from [DepartmentRepo](departmentrepo).[findOneOrFail](departmentrepo#findoneorfail)_

Defined in node_modules/typeorm/repository/Repository.d.ts:240

Finds first entity that matches given options.

**Parameters:**

| Name       | Type                                             |
| ---------- | ------------------------------------------------ |
| `id?`      | string &#124; number &#124; Date &#124; ObjectID |
| `options?` | FindOneOptions‹[Department](department)›         |

**Returns:** _Promise‹[Department](department)›_

▸ **findOneOrFail**(`options?`: FindOneOptions‹[Department](department)›): _Promise‹[Department](department)›_

_Inherited from [DepartmentRepo](departmentrepo).[findOneOrFail](departmentrepo#findoneorfail)_

Defined in node_modules/typeorm/repository/Repository.d.ts:244

Finds first entity that matches given options.

**Parameters:**

| Name       | Type                                     |
| ---------- | ---------------------------------------- |
| `options?` | FindOneOptions‹[Department](department)› |

**Returns:** _Promise‹[Department](department)›_

▸ **findOneOrFail**(`conditions?`: FindConditions‹[Department](department)›, `options?`: FindOneOptions‹[Department](department)›): _Promise‹[Department](department)›_

_Inherited from [DepartmentRepo](departmentrepo).[findOneOrFail](departmentrepo#findoneorfail)_

Defined in node_modules/typeorm/repository/Repository.d.ts:248

Finds first entity that matches given conditions.

**Parameters:**

| Name          | Type                                     |
| ------------- | ---------------------------------------- |
| `conditions?` | FindConditions‹[Department](department)› |
| `options?`    | FindOneOptions‹[Department](department)› |

**Returns:** _Promise‹[Department](department)›_

---

### getAll

▸ **getAll**(`options`: [IQueryOptions](../interfaces/iqueryoptions)): _Promise‹[[Department](department)[], number]›_

_Defined in [src/database/repository/department.repository.ts:11](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/repository/department.repository.ts#L11)_

**Parameters:**

| Name      | Type                                         |
| --------- | -------------------------------------------- |
| `options` | [IQueryOptions](../interfaces/iqueryoptions) |

**Returns:** _Promise‹[[Department](department)[], number]›_

---

### getById

▸ **getById**(`id`: number): _Promise‹[Department](department)›_

_Defined in [src/database/repository/department.repository.ts:16](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/repository/department.repository.ts#L16)_

**Parameters:**

| Name | Type   |
| ---- | ------ |
| `id` | number |

**Returns:** _Promise‹[Department](department)›_

---

### getId

▸ **getId**(`entity`: [Department](department)): _any_

_Inherited from [DepartmentRepo](departmentrepo).[getId](departmentrepo#getid)_

Defined in node_modules/typeorm/repository/Repository.d.ts:51

Gets entity mixed id.

**Parameters:**

| Name     | Type                     |
| -------- | ------------------------ |
| `entity` | [Department](department) |

**Returns:** _any_

---

### hasId

▸ **hasId**(`entity`: [Department](department)): _boolean_

_Inherited from [DepartmentRepo](departmentrepo).[hasId](departmentrepo#hasid)_

Defined in node_modules/typeorm/repository/Repository.d.ts:47

Checks if entity has an id.
If entity composite compose ids, it will check them all.

**Parameters:**

| Name     | Type                     |
| -------- | ------------------------ |
| `entity` | [Department](department) |

**Returns:** _boolean_

---

### increment

▸ **increment**(`conditions`: FindConditions‹[Department](department)›, `propertyPath`: string, `value`: number | string): _Promise‹UpdateResult›_

_Inherited from [DepartmentRepo](departmentrepo).[increment](departmentrepo#increment)_

Defined in node_modules/typeorm/repository/Repository.d.ts:264

Increments some column by provided value of the entities matched given conditions.

**Parameters:**

| Name           | Type                                     |
| -------------- | ---------------------------------------- |
| `conditions`   | FindConditions‹[Department](department)› |
| `propertyPath` | string                                   |
| `value`        | number &#124; string                     |

**Returns:** _Promise‹UpdateResult›_

---

### insert

▸ **insert**(`entity`: QueryDeepPartialEntity‹[Department](department)› | Array): _Promise‹InsertResult›_

_Inherited from [DepartmentRepo](departmentrepo).[insert](departmentrepo#insert)_

Defined in node_modules/typeorm/repository/Repository.d.ts:158

Inserts a given entity into the database.
Unlike save method executes a primitive operation without cascades, relations and other operations included.
Executes fast and efficient INSERT query.
Does not check if entity exist in the database, so query will fail if duplicate entity is being inserted.

**Parameters:**

| Name     | Type                                                          |
| -------- | ------------------------------------------------------------- |
| `entity` | QueryDeepPartialEntity‹[Department](department)› &#124; Array |

**Returns:** _Promise‹InsertResult›_

---

### insertMany

▸ **insertMany**(`departments`: [Department](department)[]): _Promise‹[Department](department)[]›_

_Defined in [src/database/repository/department.repository.ts:24](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/repository/department.repository.ts#L24)_

**Parameters:**

| Name          | Type                       |
| ------------- | -------------------------- |
| `departments` | [Department](department)[] |

**Returns:** _Promise‹[Department](department)[]›_

---

### insertOne

▸ **insertOne**(`department`: [Department](department)): _Promise‹[Department](department)›_

_Defined in [src/database/repository/department.repository.ts:20](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/repository/department.repository.ts#L20)_

**Parameters:**

| Name         | Type                     |
| ------------ | ------------------------ |
| `department` | [Department](department) |

**Returns:** _Promise‹[Department](department)›_

---

### merge

▸ **merge**(`mergeIntoEntity`: [Department](department), ...`entityLikes`: DeepPartial‹[Department](department)›[]): _[Department](department)_

_Inherited from [DepartmentRepo](departmentrepo).[merge](departmentrepo#merge)_

Defined in node_modules/typeorm/repository/Repository.d.ts:69

Merges multiple entities (or entity-like objects) into a given entity.

**Parameters:**

| Name              | Type                                    |
| ----------------- | --------------------------------------- |
| `mergeIntoEntity` | [Department](department)                |
| `...entityLikes`  | DeepPartial‹[Department](department)›[] |

**Returns:** _[Department](department)_

---

### preload

▸ **preload**(`entityLike`: DeepPartial‹[Department](department)›): _Promise‹[Department](department) | undefined›_

_Inherited from [DepartmentRepo](departmentrepo).[preload](departmentrepo#preload)_

Defined in node_modules/typeorm/repository/Repository.d.ts:79

Creates a new entity from the given plan javascript object. If entity already exist in the database, then
it loads it (and everything related to it), replaces all values with the new ones from the given object
and returns this new entity. This new entity is actually a loaded from the db entity with all properties
replaced from the new object.

Note that given entity-like object must have an entity id / primary key to find entity by.
Returns undefined if entity with given id was not found.

**Parameters:**

| Name         | Type                                  |
| ------------ | ------------------------------------- |
| `entityLike` | DeepPartial‹[Department](department)› |

**Returns:** _Promise‹[Department](department) | undefined›_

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

▪ **T**: _DeepPartial‹[Department](department)›_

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

▪ **T**: _DeepPartial‹[Department](department)›_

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

▪ **T**: _DeepPartial‹[Department](department)›_

**Parameters:**

| Name      | Type                 |
| --------- | -------------------- |
| `entity`  | T                    |
| `options` | SaveOptions & object |

**Returns:** _Promise‹T›_

▸ **recover**<**T**>(`entity`: T, `options?`: SaveOptions): _Promise‹T & [Department](department)›_

_Inherited from [DepartmentRepo](departmentrepo).[recover](departmentrepo#recover)_

Defined in node_modules/typeorm/repository/Repository.d.ts:151

Recovers a given entity in the database.

**Type parameters:**

▪ **T**: _DeepPartial‹[Department](department)›_

**Parameters:**

| Name       | Type        |
| ---------- | ----------- |
| `entity`   | T           |
| `options?` | SaveOptions |

**Returns:** _Promise‹T & [Department](department)›_

---

### remove

▸ **remove**(`entities`: [Department](department)[], `options?`: RemoveOptions): _Promise‹[Department](department)[]›_

_Inherited from [DepartmentRepo](departmentrepo).[remove](departmentrepo#remove)_

Defined in node_modules/typeorm/repository/Repository.d.ts:107

Removes a given entities from the database.

**Parameters:**

| Name       | Type                       |
| ---------- | -------------------------- |
| `entities` | [Department](department)[] |
| `options?` | RemoveOptions              |

**Returns:** _Promise‹[Department](department)[]›_

▸ **remove**(`entity`: [Department](department), `options?`: RemoveOptions): _Promise‹[Department](department)›_

_Inherited from [DepartmentRepo](departmentrepo).[remove](departmentrepo#remove)_

Defined in node_modules/typeorm/repository/Repository.d.ts:111

Removes a given entity from the database.

**Parameters:**

| Name       | Type                     |
| ---------- | ------------------------ |
| `entity`   | [Department](department) |
| `options?` | RemoveOptions            |

**Returns:** _Promise‹[Department](department)›_

---

### removeById

▸ **removeById**(`department`: [Department](department)): _Promise‹[Department](department)›_

_Defined in [src/database/repository/department.repository.ts:36](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/repository/department.repository.ts#L36)_

**Parameters:**

| Name         | Type                     |
| ------------ | ------------------------ |
| `department` | [Department](department) |

**Returns:** _Promise‹[Department](department)›_

---

### restore

▸ **restore**(`criteria`: string | string[] | number | number[] | Date | Date[] | ObjectID | ObjectID[] | FindConditions‹[Department](department)›): _Promise‹UpdateResult›_

_Inherited from [DepartmentRepo](departmentrepo).[restore](departmentrepo#restore)_

Defined in node_modules/typeorm/repository/Repository.d.ts:186

Restores entities by a given criteria.
Unlike save method executes a primitive operation without cascades, relations and other operations included.
Executes fast and efficient SOFT-DELETE query.
Does not check if entity exist in the database.

**Parameters:**

| Name       | Type                                                                                                                                                             |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `criteria` | string &#124; string[] &#124; number &#124; number[] &#124; Date &#124; Date[] &#124; ObjectID &#124; ObjectID[] &#124; FindConditions‹[Department](department)› |

**Returns:** _Promise‹UpdateResult›_

---

### save

▸ **save**<**T**>(`entities`: T[], `options`: SaveOptions & object): _Promise‹T[]›_

_Inherited from [DepartmentRepo](departmentrepo).[save](departmentrepo#save)_

Defined in node_modules/typeorm/repository/Repository.d.ts:84

Saves all given entities in the database.
If entities do not exist in the database then inserts, otherwise updates.

**Type parameters:**

▪ **T**: _DeepPartial‹[Department](department)›_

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

▪ **T**: _DeepPartial‹[Department](department)›_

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

▪ **T**: _DeepPartial‹[Department](department)›_

**Parameters:**

| Name      | Type                 |
| --------- | -------------------- |
| `entity`  | T                    |
| `options` | SaveOptions & object |

**Returns:** _Promise‹T›_

▸ **save**<**T**>(`entity`: T, `options?`: SaveOptions): _Promise‹T & [Department](department)›_

_Inherited from [DepartmentRepo](departmentrepo).[save](departmentrepo#save)_

Defined in node_modules/typeorm/repository/Repository.d.ts:103

Saves a given entity in the database.
If entity does not exist in the database then inserts, otherwise updates.

**Type parameters:**

▪ **T**: _DeepPartial‹[Department](department)›_

**Parameters:**

| Name       | Type        |
| ---------- | ----------- |
| `entity`   | T           |
| `options?` | SaveOptions |

**Returns:** _Promise‹T & [Department](department)›_

---

### softDelete

▸ **softDelete**(`criteria`: string | string[] | number | number[] | Date | Date[] | ObjectID | ObjectID[] | FindConditions‹[Department](department)›): _Promise‹UpdateResult›_

_Inherited from [DepartmentRepo](departmentrepo).[softDelete](departmentrepo#softdelete)_

Defined in node_modules/typeorm/repository/Repository.d.ts:179

Records the delete date of entities by a given criteria.
Unlike save method executes a primitive operation without cascades, relations and other operations included.
Executes fast and efficient SOFT-DELETE query.
Does not check if entity exist in the database.

**Parameters:**

| Name       | Type                                                                                                                                                             |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `criteria` | string &#124; string[] &#124; number &#124; number[] &#124; Date &#124; Date[] &#124; ObjectID &#124; ObjectID[] &#124; FindConditions‹[Department](department)› |

**Returns:** _Promise‹UpdateResult›_

---

### softRemove

▸ **softRemove**<**T**>(`entities`: T[], `options`: SaveOptions & object): _Promise‹T[]›_

_Inherited from [DepartmentRepo](departmentrepo).[softRemove](departmentrepo#softremove)_

Defined in node_modules/typeorm/repository/Repository.d.ts:115

Records the delete date of all given entities.

**Type parameters:**

▪ **T**: _DeepPartial‹[Department](department)›_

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

▪ **T**: _DeepPartial‹[Department](department)›_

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

▪ **T**: _DeepPartial‹[Department](department)›_

**Parameters:**

| Name      | Type                 |
| --------- | -------------------- |
| `entity`  | T                    |
| `options` | SaveOptions & object |

**Returns:** _Promise‹T›_

▸ **softRemove**<**T**>(`entity`: T, `options?`: SaveOptions): _Promise‹T & [Department](department)›_

_Inherited from [DepartmentRepo](departmentrepo).[softRemove](departmentrepo#softremove)_

Defined in node_modules/typeorm/repository/Repository.d.ts:131

Records the delete date of a given entity.

**Type parameters:**

▪ **T**: _DeepPartial‹[Department](department)›_

**Parameters:**

| Name       | Type        |
| ---------- | ----------- |
| `entity`   | T           |
| `options?` | SaveOptions |

**Returns:** _Promise‹T & [Department](department)›_

---

### update

▸ **update**(`criteria`: string | string[] | number | number[] | Date | Date[] | ObjectID | ObjectID[] | FindConditions‹[Department](department)›, `partialEntity`: QueryDeepPartialEntity‹[Department](department)›): _Promise‹UpdateResult›_

_Inherited from [DepartmentRepo](departmentrepo).[update](departmentrepo#update)_

Defined in node_modules/typeorm/repository/Repository.d.ts:165

Updates entity partially. Entity can be found by a given conditions.
Unlike save method executes a primitive operation without cascades, relations and other operations included.
Executes fast and efficient UPDATE query.
Does not check if entity exist in the database.

**Parameters:**

| Name            | Type                                                                                                                                                             |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `criteria`      | string &#124; string[] &#124; number &#124; number[] &#124; Date &#124; Date[] &#124; ObjectID &#124; ObjectID[] &#124; FindConditions‹[Department](department)› |
| `partialEntity` | QueryDeepPartialEntity‹[Department](department)›                                                                                                                 |

**Returns:** _Promise‹UpdateResult›_
