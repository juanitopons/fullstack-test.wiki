[fullstack-test-server - v1.0.0](../README.md) › [Globals](../globals.md) › [DepartmentRepo](departmentrepo.md)

# Class: DepartmentRepo

## Hierarchy

* Repository‹[Department](department.md)›

  ↳ **DepartmentRepo**

## Index

### Properties

* [manager](departmentrepo.md#manager)
* [metadata](departmentrepo.md#metadata)
* [queryRunner](departmentrepo.md#optional-queryrunner)
* [target](departmentrepo.md#target)

### Methods

* [clear](departmentrepo.md#clear)
* [count](departmentrepo.md#count)
* [create](departmentrepo.md#create)
* [createQueryBuilder](departmentrepo.md#createquerybuilder)
* [decrement](departmentrepo.md#decrement)
* [delete](departmentrepo.md#delete)
* [editMany](departmentrepo.md#editmany)
* [editOne](departmentrepo.md#editone)
* [find](departmentrepo.md#find)
* [findAndCount](departmentrepo.md#findandcount)
* [findByIds](departmentrepo.md#findbyids)
* [findOne](departmentrepo.md#findone)
* [findOneOrFail](departmentrepo.md#findoneorfail)
* [getAll](departmentrepo.md#getall)
* [getById](departmentrepo.md#getbyid)
* [getId](departmentrepo.md#getid)
* [hasId](departmentrepo.md#hasid)
* [increment](departmentrepo.md#increment)
* [insert](departmentrepo.md#insert)
* [insertMany](departmentrepo.md#insertmany)
* [insertOne](departmentrepo.md#insertone)
* [merge](departmentrepo.md#merge)
* [preload](departmentrepo.md#preload)
* [query](departmentrepo.md#query)
* [recover](departmentrepo.md#recover)
* [remove](departmentrepo.md#remove)
* [removeById](departmentrepo.md#removebyid)
* [restore](departmentrepo.md#restore)
* [save](departmentrepo.md#save)
* [softDelete](departmentrepo.md#softdelete)
* [softRemove](departmentrepo.md#softremove)
* [update](departmentrepo.md#update)

## Properties

###  manager

• **manager**: *EntityManager*

*Inherited from [DepartmentRepo](departmentrepo.md).[manager](departmentrepo.md#manager)*

Defined in node_modules/typeorm/repository/Repository.d.ts:24

Entity Manager used by this repository.

___

###  metadata

• **metadata**: *EntityMetadata*

*Inherited from [DepartmentRepo](departmentrepo.md).[metadata](departmentrepo.md#metadata)*

Defined in node_modules/typeorm/repository/Repository.d.ts:28

Entity metadata of the entity current repository manages.

___

### `Optional` queryRunner

• **queryRunner**? : *QueryRunner*

*Inherited from [DepartmentRepo](departmentrepo.md).[queryRunner](departmentrepo.md#optional-queryrunner)*

Defined in node_modules/typeorm/repository/Repository.d.ts:32

Query runner provider used for this repository.

___

###  target

• **target**: *Function | string*

*Inherited from [DepartmentRepo](departmentrepo.md).[target](departmentrepo.md#target)*

Defined in node_modules/typeorm/repository/Repository.d.ts:42

Returns object that is managed by this repository.
If this repository manages entity from schema,
then it returns a name of that schema instead.

## Methods

###  clear

▸ **clear**(): *Promise‹void›*

*Inherited from [DepartmentRepo](departmentrepo.md).[clear](departmentrepo.md#clear)*

Defined in node_modules/typeorm/repository/Repository.d.ts:260

Clears all the data from the given table/collection (truncates/drops it).

Note: this method uses TRUNCATE and may not work as you expect in transactions on some platforms.

**`see`** https://stackoverflow.com/a/5972738/925151

**Returns:** *Promise‹void›*

___

###  count

▸ **count**(`options?`: FindManyOptions‹[Department](department.md)›): *Promise‹number›*

*Inherited from [DepartmentRepo](departmentrepo.md).[count](departmentrepo.md#count)*

Defined in node_modules/typeorm/repository/Repository.d.ts:190

Counts entities that match given options.

**Parameters:**

Name | Type |
------ | ------ |
`options?` | FindManyOptions‹[Department](department.md)› |

**Returns:** *Promise‹number›*

▸ **count**(`conditions?`: FindConditions‹[Department](department.md)›): *Promise‹number›*

*Inherited from [DepartmentRepo](departmentrepo.md).[count](departmentrepo.md#count)*

Defined in node_modules/typeorm/repository/Repository.d.ts:194

Counts entities that match given conditions.

**Parameters:**

Name | Type |
------ | ------ |
`conditions?` | FindConditions‹[Department](department.md)› |

**Returns:** *Promise‹number›*

___

###  create

▸ **create**(): *[Department](department.md)*

*Inherited from [DepartmentRepo](departmentrepo.md).[create](departmentrepo.md#create)*

Defined in node_modules/typeorm/repository/Repository.d.ts:55

Creates a new entity instance.

**Returns:** *[Department](department.md)*

▸ **create**(`entityLikeArray`: DeepPartial‹[Department](department.md)›[]): *[Department](department.md)[]*

*Inherited from [DepartmentRepo](departmentrepo.md).[create](departmentrepo.md#create)*

Defined in node_modules/typeorm/repository/Repository.d.ts:60

Creates a new entities and copies all entity properties from given objects into their new entities.
Note that it copies only properties that present in entity schema.

**Parameters:**

Name | Type |
------ | ------ |
`entityLikeArray` | DeepPartial‹[Department](department.md)›[] |

**Returns:** *[Department](department.md)[]*

▸ **create**(`entityLike`: DeepPartial‹[Department](department.md)›): *[Department](department.md)*

*Inherited from [DepartmentRepo](departmentrepo.md).[create](departmentrepo.md#create)*

Defined in node_modules/typeorm/repository/Repository.d.ts:65

Creates a new entity instance and copies all entity properties from this object into a new entity.
Note that it copies only properties that present in entity schema.

**Parameters:**

Name | Type |
------ | ------ |
`entityLike` | DeepPartial‹[Department](department.md)› |

**Returns:** *[Department](department.md)*

___

###  createQueryBuilder

▸ **createQueryBuilder**(`alias?`: string, `queryRunner?`: QueryRunner): *SelectQueryBuilder‹[Department](department.md)›*

*Inherited from [DepartmentRepo](departmentrepo.md).[createQueryBuilder](departmentrepo.md#createquerybuilder)*

Defined in node_modules/typeorm/repository/Repository.d.ts:36

Creates a new query builder that can be used to build a sql query.

**Parameters:**

Name | Type |
------ | ------ |
`alias?` | string |
`queryRunner?` | QueryRunner |

**Returns:** *SelectQueryBuilder‹[Department](department.md)›*

___

###  decrement

▸ **decrement**(`conditions`: FindConditions‹[Department](department.md)›, `propertyPath`: string, `value`: number | string): *Promise‹UpdateResult›*

*Inherited from [DepartmentRepo](departmentrepo.md).[decrement](departmentrepo.md#decrement)*

Defined in node_modules/typeorm/repository/Repository.d.ts:268

Decrements some column by provided value of the entities matched given conditions.

**Parameters:**

Name | Type |
------ | ------ |
`conditions` | FindConditions‹[Department](department.md)› |
`propertyPath` | string |
`value` | number &#124; string |

**Returns:** *Promise‹UpdateResult›*

___

###  delete

▸ **delete**(`criteria`: string | string[] | number | number[] | Date | Date[] | ObjectID | ObjectID[] | FindConditions‹[Department](department.md)›): *Promise‹DeleteResult›*

*Inherited from [DepartmentRepo](departmentrepo.md).[delete](departmentrepo.md#delete)*

Defined in node_modules/typeorm/repository/Repository.d.ts:172

Deletes entities by a given criteria.
Unlike save method executes a primitive operation without cascades, relations and other operations included.
Executes fast and efficient DELETE query.
Does not check if entity exist in the database.

**Parameters:**

Name | Type |
------ | ------ |
`criteria` | string &#124; string[] &#124; number &#124; number[] &#124; Date &#124; Date[] &#124; ObjectID &#124; ObjectID[] &#124; FindConditions‹[Department](department.md)› |

**Returns:** *Promise‹DeleteResult›*

___

###  editMany

▸ **editMany**(`departments`: [Department](department.md)[]): *Promise‹[Department](department.md)[]›*

*Defined in [src/database/repository/department.repository.ts:32](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/repository/department.repository.ts#L32)*

**Parameters:**

Name | Type |
------ | ------ |
`departments` | [Department](department.md)[] |

**Returns:** *Promise‹[Department](department.md)[]›*

___

###  editOne

▸ **editOne**(`department`: [Department](department.md)): *Promise‹[Department](department.md)›*

*Defined in [src/database/repository/department.repository.ts:28](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/repository/department.repository.ts#L28)*

**Parameters:**

Name | Type |
------ | ------ |
`department` | [Department](department.md) |

**Returns:** *Promise‹[Department](department.md)›*

___

###  find

▸ **find**(`options?`: FindManyOptions‹[Department](department.md)›): *Promise‹[Department](department.md)[]›*

*Inherited from [DepartmentRepo](departmentrepo.md).[find](departmentrepo.md#find)*

Defined in node_modules/typeorm/repository/Repository.d.ts:198

Finds entities that match given options.

**Parameters:**

Name | Type |
------ | ------ |
`options?` | FindManyOptions‹[Department](department.md)› |

**Returns:** *Promise‹[Department](department.md)[]›*

▸ **find**(`conditions?`: FindConditions‹[Department](department.md)›): *Promise‹[Department](department.md)[]›*

*Inherited from [DepartmentRepo](departmentrepo.md).[find](departmentrepo.md#find)*

Defined in node_modules/typeorm/repository/Repository.d.ts:202

Finds entities that match given conditions.

**Parameters:**

Name | Type |
------ | ------ |
`conditions?` | FindConditions‹[Department](department.md)› |

**Returns:** *Promise‹[Department](department.md)[]›*

___

###  findAndCount

▸ **findAndCount**(`options?`: FindManyOptions‹[Department](department.md)›): *Promise‹[[Department](department.md)[], number]›*

*Inherited from [DepartmentRepo](departmentrepo.md).[findAndCount](departmentrepo.md#findandcount)*

Defined in node_modules/typeorm/repository/Repository.d.ts:208

Finds entities that match given find options.
Also counts all entities that match given conditions,
but ignores pagination settings (from and take options).

**Parameters:**

Name | Type |
------ | ------ |
`options?` | FindManyOptions‹[Department](department.md)› |

**Returns:** *Promise‹[[Department](department.md)[], number]›*

▸ **findAndCount**(`conditions?`: FindConditions‹[Department](department.md)›): *Promise‹[[Department](department.md)[], number]›*

*Inherited from [DepartmentRepo](departmentrepo.md).[findAndCount](departmentrepo.md#findandcount)*

Defined in node_modules/typeorm/repository/Repository.d.ts:214

Finds entities that match given conditions.
Also counts all entities that match given conditions,
but ignores pagination settings (from and take options).

**Parameters:**

Name | Type |
------ | ------ |
`conditions?` | FindConditions‹[Department](department.md)› |

**Returns:** *Promise‹[[Department](department.md)[], number]›*

___

###  findByIds

▸ **findByIds**(`ids`: any[], `options?`: FindManyOptions‹[Department](department.md)›): *Promise‹[Department](department.md)[]›*

*Inherited from [DepartmentRepo](departmentrepo.md).[findByIds](departmentrepo.md#findbyids)*

Defined in node_modules/typeorm/repository/Repository.d.ts:219

Finds entities by ids.
Optionally find options can be applied.

**Parameters:**

Name | Type |
------ | ------ |
`ids` | any[] |
`options?` | FindManyOptions‹[Department](department.md)› |

**Returns:** *Promise‹[Department](department.md)[]›*

▸ **findByIds**(`ids`: any[], `conditions?`: FindConditions‹[Department](department.md)›): *Promise‹[Department](department.md)[]›*

*Inherited from [DepartmentRepo](departmentrepo.md).[findByIds](departmentrepo.md#findbyids)*

Defined in node_modules/typeorm/repository/Repository.d.ts:224

Finds entities by ids.
Optionally conditions can be applied.

**Parameters:**

Name | Type |
------ | ------ |
`ids` | any[] |
`conditions?` | FindConditions‹[Department](department.md)› |

**Returns:** *Promise‹[Department](department.md)[]›*

___

###  findOne

▸ **findOne**(`id?`: string | number | Date | ObjectID, `options?`: FindOneOptions‹[Department](department.md)›): *Promise‹[Department](department.md) | undefined›*

*Inherited from [DepartmentRepo](departmentrepo.md).[findOne](departmentrepo.md#findone)*

Defined in node_modules/typeorm/repository/Repository.d.ts:228

Finds first entity that matches given options.

**Parameters:**

Name | Type |
------ | ------ |
`id?` | string &#124; number &#124; Date &#124; ObjectID |
`options?` | FindOneOptions‹[Department](department.md)› |

**Returns:** *Promise‹[Department](department.md) | undefined›*

▸ **findOne**(`options?`: FindOneOptions‹[Department](department.md)›): *Promise‹[Department](department.md) | undefined›*

*Inherited from [DepartmentRepo](departmentrepo.md).[findOne](departmentrepo.md#findone)*

Defined in node_modules/typeorm/repository/Repository.d.ts:232

Finds first entity that matches given options.

**Parameters:**

Name | Type |
------ | ------ |
`options?` | FindOneOptions‹[Department](department.md)› |

**Returns:** *Promise‹[Department](department.md) | undefined›*

▸ **findOne**(`conditions?`: FindConditions‹[Department](department.md)›, `options?`: FindOneOptions‹[Department](department.md)›): *Promise‹[Department](department.md) | undefined›*

*Inherited from [DepartmentRepo](departmentrepo.md).[findOne](departmentrepo.md#findone)*

Defined in node_modules/typeorm/repository/Repository.d.ts:236

Finds first entity that matches given conditions.

**Parameters:**

Name | Type |
------ | ------ |
`conditions?` | FindConditions‹[Department](department.md)› |
`options?` | FindOneOptions‹[Department](department.md)› |

**Returns:** *Promise‹[Department](department.md) | undefined›*

___

###  findOneOrFail

▸ **findOneOrFail**(`id?`: string | number | Date | ObjectID, `options?`: FindOneOptions‹[Department](department.md)›): *Promise‹[Department](department.md)›*

*Inherited from [DepartmentRepo](departmentrepo.md).[findOneOrFail](departmentrepo.md#findoneorfail)*

Defined in node_modules/typeorm/repository/Repository.d.ts:240

Finds first entity that matches given options.

**Parameters:**

Name | Type |
------ | ------ |
`id?` | string &#124; number &#124; Date &#124; ObjectID |
`options?` | FindOneOptions‹[Department](department.md)› |

**Returns:** *Promise‹[Department](department.md)›*

▸ **findOneOrFail**(`options?`: FindOneOptions‹[Department](department.md)›): *Promise‹[Department](department.md)›*

*Inherited from [DepartmentRepo](departmentrepo.md).[findOneOrFail](departmentrepo.md#findoneorfail)*

Defined in node_modules/typeorm/repository/Repository.d.ts:244

Finds first entity that matches given options.

**Parameters:**

Name | Type |
------ | ------ |
`options?` | FindOneOptions‹[Department](department.md)› |

**Returns:** *Promise‹[Department](department.md)›*

▸ **findOneOrFail**(`conditions?`: FindConditions‹[Department](department.md)›, `options?`: FindOneOptions‹[Department](department.md)›): *Promise‹[Department](department.md)›*

*Inherited from [DepartmentRepo](departmentrepo.md).[findOneOrFail](departmentrepo.md#findoneorfail)*

Defined in node_modules/typeorm/repository/Repository.d.ts:248

Finds first entity that matches given conditions.

**Parameters:**

Name | Type |
------ | ------ |
`conditions?` | FindConditions‹[Department](department.md)› |
`options?` | FindOneOptions‹[Department](department.md)› |

**Returns:** *Promise‹[Department](department.md)›*

___

###  getAll

▸ **getAll**(`options`: [IQueryOptions](../interfaces/iqueryoptions.md)): *Promise‹[[Department](department.md)[], number]›*

*Defined in [src/database/repository/department.repository.ts:11](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/repository/department.repository.ts#L11)*

**Parameters:**

Name | Type |
------ | ------ |
`options` | [IQueryOptions](../interfaces/iqueryoptions.md) |

**Returns:** *Promise‹[[Department](department.md)[], number]›*

___

###  getById

▸ **getById**(`id`: number): *Promise‹[Department](department.md)›*

*Defined in [src/database/repository/department.repository.ts:16](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/repository/department.repository.ts#L16)*

**Parameters:**

Name | Type |
------ | ------ |
`id` | number |

**Returns:** *Promise‹[Department](department.md)›*

___

###  getId

▸ **getId**(`entity`: [Department](department.md)): *any*

*Inherited from [DepartmentRepo](departmentrepo.md).[getId](departmentrepo.md#getid)*

Defined in node_modules/typeorm/repository/Repository.d.ts:51

Gets entity mixed id.

**Parameters:**

Name | Type |
------ | ------ |
`entity` | [Department](department.md) |

**Returns:** *any*

___

###  hasId

▸ **hasId**(`entity`: [Department](department.md)): *boolean*

*Inherited from [DepartmentRepo](departmentrepo.md).[hasId](departmentrepo.md#hasid)*

Defined in node_modules/typeorm/repository/Repository.d.ts:47

Checks if entity has an id.
If entity composite compose ids, it will check them all.

**Parameters:**

Name | Type |
------ | ------ |
`entity` | [Department](department.md) |

**Returns:** *boolean*

___

###  increment

▸ **increment**(`conditions`: FindConditions‹[Department](department.md)›, `propertyPath`: string, `value`: number | string): *Promise‹UpdateResult›*

*Inherited from [DepartmentRepo](departmentrepo.md).[increment](departmentrepo.md#increment)*

Defined in node_modules/typeorm/repository/Repository.d.ts:264

Increments some column by provided value of the entities matched given conditions.

**Parameters:**

Name | Type |
------ | ------ |
`conditions` | FindConditions‹[Department](department.md)› |
`propertyPath` | string |
`value` | number &#124; string |

**Returns:** *Promise‹UpdateResult›*

___

###  insert

▸ **insert**(`entity`: QueryDeepPartialEntity‹[Department](department.md)› | Array): *Promise‹InsertResult›*

*Inherited from [DepartmentRepo](departmentrepo.md).[insert](departmentrepo.md#insert)*

Defined in node_modules/typeorm/repository/Repository.d.ts:158

Inserts a given entity into the database.
Unlike save method executes a primitive operation without cascades, relations and other operations included.
Executes fast and efficient INSERT query.
Does not check if entity exist in the database, so query will fail if duplicate entity is being inserted.

**Parameters:**

Name | Type |
------ | ------ |
`entity` | QueryDeepPartialEntity‹[Department](department.md)› &#124; Array |

**Returns:** *Promise‹InsertResult›*

___

###  insertMany

▸ **insertMany**(`departments`: [Department](department.md)[]): *Promise‹[Department](department.md)[]›*

*Defined in [src/database/repository/department.repository.ts:24](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/repository/department.repository.ts#L24)*

**Parameters:**

Name | Type |
------ | ------ |
`departments` | [Department](department.md)[] |

**Returns:** *Promise‹[Department](department.md)[]›*

___

###  insertOne

▸ **insertOne**(`department`: [Department](department.md)): *Promise‹[Department](department.md)›*

*Defined in [src/database/repository/department.repository.ts:20](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/repository/department.repository.ts#L20)*

**Parameters:**

Name | Type |
------ | ------ |
`department` | [Department](department.md) |

**Returns:** *Promise‹[Department](department.md)›*

___

###  merge

▸ **merge**(`mergeIntoEntity`: [Department](department.md), ...`entityLikes`: DeepPartial‹[Department](department.md)›[]): *[Department](department.md)*

*Inherited from [DepartmentRepo](departmentrepo.md).[merge](departmentrepo.md#merge)*

Defined in node_modules/typeorm/repository/Repository.d.ts:69

Merges multiple entities (or entity-like objects) into a given entity.

**Parameters:**

Name | Type |
------ | ------ |
`mergeIntoEntity` | [Department](department.md) |
`...entityLikes` | DeepPartial‹[Department](department.md)›[] |

**Returns:** *[Department](department.md)*

___

###  preload

▸ **preload**(`entityLike`: DeepPartial‹[Department](department.md)›): *Promise‹[Department](department.md) | undefined›*

*Inherited from [DepartmentRepo](departmentrepo.md).[preload](departmentrepo.md#preload)*

Defined in node_modules/typeorm/repository/Repository.d.ts:79

Creates a new entity from the given plan javascript object. If entity already exist in the database, then
it loads it (and everything related to it), replaces all values with the new ones from the given object
and returns this new entity. This new entity is actually a loaded from the db entity with all properties
replaced from the new object.

Note that given entity-like object must have an entity id / primary key to find entity by.
Returns undefined if entity with given id was not found.

**Parameters:**

Name | Type |
------ | ------ |
`entityLike` | DeepPartial‹[Department](department.md)› |

**Returns:** *Promise‹[Department](department.md) | undefined›*

___

###  query

▸ **query**(`query`: string, `parameters?`: any[]): *Promise‹any›*

*Inherited from [DepartmentRepo](departmentrepo.md).[query](departmentrepo.md#query)*

Defined in node_modules/typeorm/repository/Repository.d.ts:253

Executes a raw SQL query and returns a raw database results.
Raw query execution is supported only by relational databases (MongoDB is not supported).

**Parameters:**

Name | Type |
------ | ------ |
`query` | string |
`parameters?` | any[] |

**Returns:** *Promise‹any›*

___

###  recover

▸ **recover**<**T**>(`entities`: T[], `options`: SaveOptions & object): *Promise‹T[]›*

*Inherited from [DepartmentRepo](departmentrepo.md).[recover](departmentrepo.md#recover)*

Defined in node_modules/typeorm/repository/Repository.d.ts:135

Recovers all given entities in the database.

**Type parameters:**

▪ **T**: *DeepPartial‹[Department](department.md)›*

**Parameters:**

Name | Type |
------ | ------ |
`entities` | T[] |
`options` | SaveOptions & object |

**Returns:** *Promise‹T[]›*

▸ **recover**<**T**>(`entities`: T[], `options?`: SaveOptions): *Promise‹T & Entity[]›*

*Inherited from [DepartmentRepo](departmentrepo.md).[recover](departmentrepo.md#recover)*

Defined in node_modules/typeorm/repository/Repository.d.ts:141

Recovers all given entities in the database.

**Type parameters:**

▪ **T**: *DeepPartial‹[Department](department.md)›*

**Parameters:**

Name | Type |
------ | ------ |
`entities` | T[] |
`options?` | SaveOptions |

**Returns:** *Promise‹T & Entity[]›*

▸ **recover**<**T**>(`entity`: T, `options`: SaveOptions & object): *Promise‹T›*

*Inherited from [DepartmentRepo](departmentrepo.md).[recover](departmentrepo.md#recover)*

Defined in node_modules/typeorm/repository/Repository.d.ts:145

Recovers a given entity in the database.

**Type parameters:**

▪ **T**: *DeepPartial‹[Department](department.md)›*

**Parameters:**

Name | Type |
------ | ------ |
`entity` | T |
`options` | SaveOptions & object |

**Returns:** *Promise‹T›*

▸ **recover**<**T**>(`entity`: T, `options?`: SaveOptions): *Promise‹T & [Department](department.md)›*

*Inherited from [DepartmentRepo](departmentrepo.md).[recover](departmentrepo.md#recover)*

Defined in node_modules/typeorm/repository/Repository.d.ts:151

Recovers a given entity in the database.

**Type parameters:**

▪ **T**: *DeepPartial‹[Department](department.md)›*

**Parameters:**

Name | Type |
------ | ------ |
`entity` | T |
`options?` | SaveOptions |

**Returns:** *Promise‹T & [Department](department.md)›*

___

###  remove

▸ **remove**(`entities`: [Department](department.md)[], `options?`: RemoveOptions): *Promise‹[Department](department.md)[]›*

*Inherited from [DepartmentRepo](departmentrepo.md).[remove](departmentrepo.md#remove)*

Defined in node_modules/typeorm/repository/Repository.d.ts:107

Removes a given entities from the database.

**Parameters:**

Name | Type |
------ | ------ |
`entities` | [Department](department.md)[] |
`options?` | RemoveOptions |

**Returns:** *Promise‹[Department](department.md)[]›*

▸ **remove**(`entity`: [Department](department.md), `options?`: RemoveOptions): *Promise‹[Department](department.md)›*

*Inherited from [DepartmentRepo](departmentrepo.md).[remove](departmentrepo.md#remove)*

Defined in node_modules/typeorm/repository/Repository.d.ts:111

Removes a given entity from the database.

**Parameters:**

Name | Type |
------ | ------ |
`entity` | [Department](department.md) |
`options?` | RemoveOptions |

**Returns:** *Promise‹[Department](department.md)›*

___

###  removeById

▸ **removeById**(`department`: [Department](department.md)): *Promise‹[Department](department.md)›*

*Defined in [src/database/repository/department.repository.ts:36](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/repository/department.repository.ts#L36)*

**Parameters:**

Name | Type |
------ | ------ |
`department` | [Department](department.md) |

**Returns:** *Promise‹[Department](department.md)›*

___

###  restore

▸ **restore**(`criteria`: string | string[] | number | number[] | Date | Date[] | ObjectID | ObjectID[] | FindConditions‹[Department](department.md)›): *Promise‹UpdateResult›*

*Inherited from [DepartmentRepo](departmentrepo.md).[restore](departmentrepo.md#restore)*

Defined in node_modules/typeorm/repository/Repository.d.ts:186

Restores entities by a given criteria.
Unlike save method executes a primitive operation without cascades, relations and other operations included.
Executes fast and efficient SOFT-DELETE query.
Does not check if entity exist in the database.

**Parameters:**

Name | Type |
------ | ------ |
`criteria` | string &#124; string[] &#124; number &#124; number[] &#124; Date &#124; Date[] &#124; ObjectID &#124; ObjectID[] &#124; FindConditions‹[Department](department.md)› |

**Returns:** *Promise‹UpdateResult›*

___

###  save

▸ **save**<**T**>(`entities`: T[], `options`: SaveOptions & object): *Promise‹T[]›*

*Inherited from [DepartmentRepo](departmentrepo.md).[save](departmentrepo.md#save)*

Defined in node_modules/typeorm/repository/Repository.d.ts:84

Saves all given entities in the database.
If entities do not exist in the database then inserts, otherwise updates.

**Type parameters:**

▪ **T**: *DeepPartial‹[Department](department.md)›*

**Parameters:**

Name | Type |
------ | ------ |
`entities` | T[] |
`options` | SaveOptions & object |

**Returns:** *Promise‹T[]›*

▸ **save**<**T**>(`entities`: T[], `options?`: SaveOptions): *Promise‹T & Entity[]›*

*Inherited from [DepartmentRepo](departmentrepo.md).[save](departmentrepo.md#save)*

Defined in node_modules/typeorm/repository/Repository.d.ts:91

Saves all given entities in the database.
If entities do not exist in the database then inserts, otherwise updates.

**Type parameters:**

▪ **T**: *DeepPartial‹[Department](department.md)›*

**Parameters:**

Name | Type |
------ | ------ |
`entities` | T[] |
`options?` | SaveOptions |

**Returns:** *Promise‹T & Entity[]›*

▸ **save**<**T**>(`entity`: T, `options`: SaveOptions & object): *Promise‹T›*

*Inherited from [DepartmentRepo](departmentrepo.md).[save](departmentrepo.md#save)*

Defined in node_modules/typeorm/repository/Repository.d.ts:96

Saves a given entity in the database.
If entity does not exist in the database then inserts, otherwise updates.

**Type parameters:**

▪ **T**: *DeepPartial‹[Department](department.md)›*

**Parameters:**

Name | Type |
------ | ------ |
`entity` | T |
`options` | SaveOptions & object |

**Returns:** *Promise‹T›*

▸ **save**<**T**>(`entity`: T, `options?`: SaveOptions): *Promise‹T & [Department](department.md)›*

*Inherited from [DepartmentRepo](departmentrepo.md).[save](departmentrepo.md#save)*

Defined in node_modules/typeorm/repository/Repository.d.ts:103

Saves a given entity in the database.
If entity does not exist in the database then inserts, otherwise updates.

**Type parameters:**

▪ **T**: *DeepPartial‹[Department](department.md)›*

**Parameters:**

Name | Type |
------ | ------ |
`entity` | T |
`options?` | SaveOptions |

**Returns:** *Promise‹T & [Department](department.md)›*

___

###  softDelete

▸ **softDelete**(`criteria`: string | string[] | number | number[] | Date | Date[] | ObjectID | ObjectID[] | FindConditions‹[Department](department.md)›): *Promise‹UpdateResult›*

*Inherited from [DepartmentRepo](departmentrepo.md).[softDelete](departmentrepo.md#softdelete)*

Defined in node_modules/typeorm/repository/Repository.d.ts:179

Records the delete date of entities by a given criteria.
Unlike save method executes a primitive operation without cascades, relations and other operations included.
Executes fast and efficient SOFT-DELETE query.
Does not check if entity exist in the database.

**Parameters:**

Name | Type |
------ | ------ |
`criteria` | string &#124; string[] &#124; number &#124; number[] &#124; Date &#124; Date[] &#124; ObjectID &#124; ObjectID[] &#124; FindConditions‹[Department](department.md)› |

**Returns:** *Promise‹UpdateResult›*

___

###  softRemove

▸ **softRemove**<**T**>(`entities`: T[], `options`: SaveOptions & object): *Promise‹T[]›*

*Inherited from [DepartmentRepo](departmentrepo.md).[softRemove](departmentrepo.md#softremove)*

Defined in node_modules/typeorm/repository/Repository.d.ts:115

Records the delete date of all given entities.

**Type parameters:**

▪ **T**: *DeepPartial‹[Department](department.md)›*

**Parameters:**

Name | Type |
------ | ------ |
`entities` | T[] |
`options` | SaveOptions & object |

**Returns:** *Promise‹T[]›*

▸ **softRemove**<**T**>(`entities`: T[], `options?`: SaveOptions): *Promise‹T & Entity[]›*

*Inherited from [DepartmentRepo](departmentrepo.md).[softRemove](departmentrepo.md#softremove)*

Defined in node_modules/typeorm/repository/Repository.d.ts:121

Records the delete date of all given entities.

**Type parameters:**

▪ **T**: *DeepPartial‹[Department](department.md)›*

**Parameters:**

Name | Type |
------ | ------ |
`entities` | T[] |
`options?` | SaveOptions |

**Returns:** *Promise‹T & Entity[]›*

▸ **softRemove**<**T**>(`entity`: T, `options`: SaveOptions & object): *Promise‹T›*

*Inherited from [DepartmentRepo](departmentrepo.md).[softRemove](departmentrepo.md#softremove)*

Defined in node_modules/typeorm/repository/Repository.d.ts:125

Records the delete date of a given entity.

**Type parameters:**

▪ **T**: *DeepPartial‹[Department](department.md)›*

**Parameters:**

Name | Type |
------ | ------ |
`entity` | T |
`options` | SaveOptions & object |

**Returns:** *Promise‹T›*

▸ **softRemove**<**T**>(`entity`: T, `options?`: SaveOptions): *Promise‹T & [Department](department.md)›*

*Inherited from [DepartmentRepo](departmentrepo.md).[softRemove](departmentrepo.md#softremove)*

Defined in node_modules/typeorm/repository/Repository.d.ts:131

Records the delete date of a given entity.

**Type parameters:**

▪ **T**: *DeepPartial‹[Department](department.md)›*

**Parameters:**

Name | Type |
------ | ------ |
`entity` | T |
`options?` | SaveOptions |

**Returns:** *Promise‹T & [Department](department.md)›*

___

###  update

▸ **update**(`criteria`: string | string[] | number | number[] | Date | Date[] | ObjectID | ObjectID[] | FindConditions‹[Department](department.md)›, `partialEntity`: QueryDeepPartialEntity‹[Department](department.md)›): *Promise‹UpdateResult›*

*Inherited from [DepartmentRepo](departmentrepo.md).[update](departmentrepo.md#update)*

Defined in node_modules/typeorm/repository/Repository.d.ts:165

Updates entity partially. Entity can be found by a given conditions.
Unlike save method executes a primitive operation without cascades, relations and other operations included.
Executes fast and efficient UPDATE query.
Does not check if entity exist in the database.

**Parameters:**

Name | Type |
------ | ------ |
`criteria` | string &#124; string[] &#124; number &#124; number[] &#124; Date &#124; Date[] &#124; ObjectID &#124; ObjectID[] &#124; FindConditions‹[Department](department.md)› |
`partialEntity` | QueryDeepPartialEntity‹[Department](department.md)› |

**Returns:** *Promise‹UpdateResult›*
