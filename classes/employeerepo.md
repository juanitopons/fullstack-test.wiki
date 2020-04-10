[fullstack-test-server - v1.0.0](../README.md) › [Globals](../globals.md) › [EmployeeRepo](employeerepo.md)

# Class: EmployeeRepo

## Hierarchy

* Repository‹[Employee](employee.md)›

  ↳ **EmployeeRepo**

## Index

### Constructors

* [constructor](employeerepo.md#constructor)

### Properties

* [manager](employeerepo.md#manager)
* [metadata](employeerepo.md#metadata)
* [queryRunner](employeerepo.md#optional-queryrunner)
* [target](employeerepo.md#target)

### Methods

* [clear](employeerepo.md#clear)
* [count](employeerepo.md#count)
* [create](employeerepo.md#create)
* [createQueryBuilder](employeerepo.md#createquerybuilder)
* [decrement](employeerepo.md#decrement)
* [delete](employeerepo.md#delete)
* [find](employeerepo.md#find)
* [findAndCount](employeerepo.md#findandcount)
* [findByIds](employeerepo.md#findbyids)
* [findOne](employeerepo.md#findone)
* [findOneOrFail](employeerepo.md#findoneorfail)
* [getAll](employeerepo.md#getall)
* [getById](employeerepo.md#getbyid)
* [getId](employeerepo.md#getid)
* [hasId](employeerepo.md#hasid)
* [increment](employeerepo.md#increment)
* [insert](employeerepo.md#insert)
* [merge](employeerepo.md#merge)
* [preload](employeerepo.md#preload)
* [query](employeerepo.md#query)
* [recover](employeerepo.md#recover)
* [remove](employeerepo.md#remove)
* [restore](employeerepo.md#restore)
* [save](employeerepo.md#save)
* [softDelete](employeerepo.md#softdelete)
* [softRemove](employeerepo.md#softremove)
* [update](employeerepo.md#update)

## Constructors

###  constructor

\+ **new EmployeeRepo**(): *[EmployeeRepo](employeerepo.md)*

*Defined in [src/database/repository/employee.repository.ts:10](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/repository/employee.repository.ts#L10)*

**Returns:** *[EmployeeRepo](employeerepo.md)*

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

▸ **count**(`options?`: FindManyOptions‹[Employee](employee.md)›): *Promise‹number›*

*Inherited from [DepartmentRepo](departmentrepo.md).[count](departmentrepo.md#count)*

Defined in node_modules/typeorm/repository/Repository.d.ts:190

Counts entities that match given options.

**Parameters:**

Name | Type |
------ | ------ |
`options?` | FindManyOptions‹[Employee](employee.md)› |

**Returns:** *Promise‹number›*

▸ **count**(`conditions?`: FindConditions‹[Employee](employee.md)›): *Promise‹number›*

*Inherited from [DepartmentRepo](departmentrepo.md).[count](departmentrepo.md#count)*

Defined in node_modules/typeorm/repository/Repository.d.ts:194

Counts entities that match given conditions.

**Parameters:**

Name | Type |
------ | ------ |
`conditions?` | FindConditions‹[Employee](employee.md)› |

**Returns:** *Promise‹number›*

___

###  create

▸ **create**(): *[Employee](employee.md)*

*Inherited from [DepartmentRepo](departmentrepo.md).[create](departmentrepo.md#create)*

Defined in node_modules/typeorm/repository/Repository.d.ts:55

Creates a new entity instance.

**Returns:** *[Employee](employee.md)*

▸ **create**(`entityLikeArray`: DeepPartial‹[Employee](employee.md)›[]): *[Employee](employee.md)[]*

*Inherited from [DepartmentRepo](departmentrepo.md).[create](departmentrepo.md#create)*

Defined in node_modules/typeorm/repository/Repository.d.ts:60

Creates a new entities and copies all entity properties from given objects into their new entities.
Note that it copies only properties that present in entity schema.

**Parameters:**

Name | Type |
------ | ------ |
`entityLikeArray` | DeepPartial‹[Employee](employee.md)›[] |

**Returns:** *[Employee](employee.md)[]*

▸ **create**(`entityLike`: DeepPartial‹[Employee](employee.md)›): *[Employee](employee.md)*

*Inherited from [DepartmentRepo](departmentrepo.md).[create](departmentrepo.md#create)*

Defined in node_modules/typeorm/repository/Repository.d.ts:65

Creates a new entity instance and copies all entity properties from this object into a new entity.
Note that it copies only properties that present in entity schema.

**Parameters:**

Name | Type |
------ | ------ |
`entityLike` | DeepPartial‹[Employee](employee.md)› |

**Returns:** *[Employee](employee.md)*

___

###  createQueryBuilder

▸ **createQueryBuilder**(`alias?`: string, `queryRunner?`: QueryRunner): *SelectQueryBuilder‹[Employee](employee.md)›*

*Inherited from [DepartmentRepo](departmentrepo.md).[createQueryBuilder](departmentrepo.md#createquerybuilder)*

Defined in node_modules/typeorm/repository/Repository.d.ts:36

Creates a new query builder that can be used to build a sql query.

**Parameters:**

Name | Type |
------ | ------ |
`alias?` | string |
`queryRunner?` | QueryRunner |

**Returns:** *SelectQueryBuilder‹[Employee](employee.md)›*

___

###  decrement

▸ **decrement**(`conditions`: FindConditions‹[Employee](employee.md)›, `propertyPath`: string, `value`: number | string): *Promise‹UpdateResult›*

*Inherited from [DepartmentRepo](departmentrepo.md).[decrement](departmentrepo.md#decrement)*

Defined in node_modules/typeorm/repository/Repository.d.ts:268

Decrements some column by provided value of the entities matched given conditions.

**Parameters:**

Name | Type |
------ | ------ |
`conditions` | FindConditions‹[Employee](employee.md)› |
`propertyPath` | string |
`value` | number &#124; string |

**Returns:** *Promise‹UpdateResult›*

___

###  delete

▸ **delete**(`criteria`: string | string[] | number | number[] | Date | Date[] | ObjectID | ObjectID[] | FindConditions‹[Employee](employee.md)›): *Promise‹DeleteResult›*

*Inherited from [DepartmentRepo](departmentrepo.md).[delete](departmentrepo.md#delete)*

Defined in node_modules/typeorm/repository/Repository.d.ts:172

Deletes entities by a given criteria.
Unlike save method executes a primitive operation without cascades, relations and other operations included.
Executes fast and efficient DELETE query.
Does not check if entity exist in the database.

**Parameters:**

Name | Type |
------ | ------ |
`criteria` | string &#124; string[] &#124; number &#124; number[] &#124; Date &#124; Date[] &#124; ObjectID &#124; ObjectID[] &#124; FindConditions‹[Employee](employee.md)› |

**Returns:** *Promise‹DeleteResult›*

___

###  find

▸ **find**(`options?`: FindManyOptions‹[Employee](employee.md)›): *Promise‹[Employee](employee.md)[]›*

*Inherited from [DepartmentRepo](departmentrepo.md).[find](departmentrepo.md#find)*

Defined in node_modules/typeorm/repository/Repository.d.ts:198

Finds entities that match given options.

**Parameters:**

Name | Type |
------ | ------ |
`options?` | FindManyOptions‹[Employee](employee.md)› |

**Returns:** *Promise‹[Employee](employee.md)[]›*

▸ **find**(`conditions?`: FindConditions‹[Employee](employee.md)›): *Promise‹[Employee](employee.md)[]›*

*Inherited from [DepartmentRepo](departmentrepo.md).[find](departmentrepo.md#find)*

Defined in node_modules/typeorm/repository/Repository.d.ts:202

Finds entities that match given conditions.

**Parameters:**

Name | Type |
------ | ------ |
`conditions?` | FindConditions‹[Employee](employee.md)› |

**Returns:** *Promise‹[Employee](employee.md)[]›*

___

###  findAndCount

▸ **findAndCount**(`options?`: FindManyOptions‹[Employee](employee.md)›): *Promise‹[[Employee](employee.md)[], number]›*

*Inherited from [DepartmentRepo](departmentrepo.md).[findAndCount](departmentrepo.md#findandcount)*

Defined in node_modules/typeorm/repository/Repository.d.ts:208

Finds entities that match given find options.
Also counts all entities that match given conditions,
but ignores pagination settings (from and take options).

**Parameters:**

Name | Type |
------ | ------ |
`options?` | FindManyOptions‹[Employee](employee.md)› |

**Returns:** *Promise‹[[Employee](employee.md)[], number]›*

▸ **findAndCount**(`conditions?`: FindConditions‹[Employee](employee.md)›): *Promise‹[[Employee](employee.md)[], number]›*

*Inherited from [DepartmentRepo](departmentrepo.md).[findAndCount](departmentrepo.md#findandcount)*

Defined in node_modules/typeorm/repository/Repository.d.ts:214

Finds entities that match given conditions.
Also counts all entities that match given conditions,
but ignores pagination settings (from and take options).

**Parameters:**

Name | Type |
------ | ------ |
`conditions?` | FindConditions‹[Employee](employee.md)› |

**Returns:** *Promise‹[[Employee](employee.md)[], number]›*

___

###  findByIds

▸ **findByIds**(`ids`: any[], `options?`: FindManyOptions‹[Employee](employee.md)›): *Promise‹[Employee](employee.md)[]›*

*Inherited from [DepartmentRepo](departmentrepo.md).[findByIds](departmentrepo.md#findbyids)*

Defined in node_modules/typeorm/repository/Repository.d.ts:219

Finds entities by ids.
Optionally find options can be applied.

**Parameters:**

Name | Type |
------ | ------ |
`ids` | any[] |
`options?` | FindManyOptions‹[Employee](employee.md)› |

**Returns:** *Promise‹[Employee](employee.md)[]›*

▸ **findByIds**(`ids`: any[], `conditions?`: FindConditions‹[Employee](employee.md)›): *Promise‹[Employee](employee.md)[]›*

*Inherited from [DepartmentRepo](departmentrepo.md).[findByIds](departmentrepo.md#findbyids)*

Defined in node_modules/typeorm/repository/Repository.d.ts:224

Finds entities by ids.
Optionally conditions can be applied.

**Parameters:**

Name | Type |
------ | ------ |
`ids` | any[] |
`conditions?` | FindConditions‹[Employee](employee.md)› |

**Returns:** *Promise‹[Employee](employee.md)[]›*

___

###  findOne

▸ **findOne**(`id?`: string | number | Date | ObjectID, `options?`: FindOneOptions‹[Employee](employee.md)›): *Promise‹[Employee](employee.md) | undefined›*

*Inherited from [DepartmentRepo](departmentrepo.md).[findOne](departmentrepo.md#findone)*

Defined in node_modules/typeorm/repository/Repository.d.ts:228

Finds first entity that matches given options.

**Parameters:**

Name | Type |
------ | ------ |
`id?` | string &#124; number &#124; Date &#124; ObjectID |
`options?` | FindOneOptions‹[Employee](employee.md)› |

**Returns:** *Promise‹[Employee](employee.md) | undefined›*

▸ **findOne**(`options?`: FindOneOptions‹[Employee](employee.md)›): *Promise‹[Employee](employee.md) | undefined›*

*Inherited from [DepartmentRepo](departmentrepo.md).[findOne](departmentrepo.md#findone)*

Defined in node_modules/typeorm/repository/Repository.d.ts:232

Finds first entity that matches given options.

**Parameters:**

Name | Type |
------ | ------ |
`options?` | FindOneOptions‹[Employee](employee.md)› |

**Returns:** *Promise‹[Employee](employee.md) | undefined›*

▸ **findOne**(`conditions?`: FindConditions‹[Employee](employee.md)›, `options?`: FindOneOptions‹[Employee](employee.md)›): *Promise‹[Employee](employee.md) | undefined›*

*Inherited from [DepartmentRepo](departmentrepo.md).[findOne](departmentrepo.md#findone)*

Defined in node_modules/typeorm/repository/Repository.d.ts:236

Finds first entity that matches given conditions.

**Parameters:**

Name | Type |
------ | ------ |
`conditions?` | FindConditions‹[Employee](employee.md)› |
`options?` | FindOneOptions‹[Employee](employee.md)› |

**Returns:** *Promise‹[Employee](employee.md) | undefined›*

___

###  findOneOrFail

▸ **findOneOrFail**(`id?`: string | number | Date | ObjectID, `options?`: FindOneOptions‹[Employee](employee.md)›): *Promise‹[Employee](employee.md)›*

*Inherited from [DepartmentRepo](departmentrepo.md).[findOneOrFail](departmentrepo.md#findoneorfail)*

Defined in node_modules/typeorm/repository/Repository.d.ts:240

Finds first entity that matches given options.

**Parameters:**

Name | Type |
------ | ------ |
`id?` | string &#124; number &#124; Date &#124; ObjectID |
`options?` | FindOneOptions‹[Employee](employee.md)› |

**Returns:** *Promise‹[Employee](employee.md)›*

▸ **findOneOrFail**(`options?`: FindOneOptions‹[Employee](employee.md)›): *Promise‹[Employee](employee.md)›*

*Inherited from [DepartmentRepo](departmentrepo.md).[findOneOrFail](departmentrepo.md#findoneorfail)*

Defined in node_modules/typeorm/repository/Repository.d.ts:244

Finds first entity that matches given options.

**Parameters:**

Name | Type |
------ | ------ |
`options?` | FindOneOptions‹[Employee](employee.md)› |

**Returns:** *Promise‹[Employee](employee.md)›*

▸ **findOneOrFail**(`conditions?`: FindConditions‹[Employee](employee.md)›, `options?`: FindOneOptions‹[Employee](employee.md)›): *Promise‹[Employee](employee.md)›*

*Inherited from [DepartmentRepo](departmentrepo.md).[findOneOrFail](departmentrepo.md#findoneorfail)*

Defined in node_modules/typeorm/repository/Repository.d.ts:248

Finds first entity that matches given conditions.

**Parameters:**

Name | Type |
------ | ------ |
`conditions?` | FindConditions‹[Employee](employee.md)› |
`options?` | FindOneOptions‹[Employee](employee.md)› |

**Returns:** *Promise‹[Employee](employee.md)›*

___

###  getAll

▸ **getAll**(`options`: [IQueryOptions](../interfaces/iqueryoptions.md)): *Promise‹[[Employee](employee.md)[], number]›*

*Defined in [src/database/repository/employee.repository.ts:15](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/repository/employee.repository.ts#L15)*

**Parameters:**

Name | Type |
------ | ------ |
`options` | [IQueryOptions](../interfaces/iqueryoptions.md) |

**Returns:** *Promise‹[[Employee](employee.md)[], number]›*

___

###  getById

▸ **getById**(`id`: number): *Promise‹[Employee](employee.md)›*

*Defined in [src/database/repository/employee.repository.ts:20](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/repository/employee.repository.ts#L20)*

**Parameters:**

Name | Type |
------ | ------ |
`id` | number |

**Returns:** *Promise‹[Employee](employee.md)›*

___

###  getId

▸ **getId**(`entity`: [Employee](employee.md)): *any*

*Inherited from [DepartmentRepo](departmentrepo.md).[getId](departmentrepo.md#getid)*

Defined in node_modules/typeorm/repository/Repository.d.ts:51

Gets entity mixed id.

**Parameters:**

Name | Type |
------ | ------ |
`entity` | [Employee](employee.md) |

**Returns:** *any*

___

###  hasId

▸ **hasId**(`entity`: [Employee](employee.md)): *boolean*

*Inherited from [DepartmentRepo](departmentrepo.md).[hasId](departmentrepo.md#hasid)*

Defined in node_modules/typeorm/repository/Repository.d.ts:47

Checks if entity has an id.
If entity composite compose ids, it will check them all.

**Parameters:**

Name | Type |
------ | ------ |
`entity` | [Employee](employee.md) |

**Returns:** *boolean*

___

###  increment

▸ **increment**(`conditions`: FindConditions‹[Employee](employee.md)›, `propertyPath`: string, `value`: number | string): *Promise‹UpdateResult›*

*Inherited from [DepartmentRepo](departmentrepo.md).[increment](departmentrepo.md#increment)*

Defined in node_modules/typeorm/repository/Repository.d.ts:264

Increments some column by provided value of the entities matched given conditions.

**Parameters:**

Name | Type |
------ | ------ |
`conditions` | FindConditions‹[Employee](employee.md)› |
`propertyPath` | string |
`value` | number &#124; string |

**Returns:** *Promise‹UpdateResult›*

___

###  insert

▸ **insert**(`entity`: QueryDeepPartialEntity‹[Employee](employee.md)› | Array): *Promise‹InsertResult›*

*Inherited from [DepartmentRepo](departmentrepo.md).[insert](departmentrepo.md#insert)*

Defined in node_modules/typeorm/repository/Repository.d.ts:158

Inserts a given entity into the database.
Unlike save method executes a primitive operation without cascades, relations and other operations included.
Executes fast and efficient INSERT query.
Does not check if entity exist in the database, so query will fail if duplicate entity is being inserted.

**Parameters:**

Name | Type |
------ | ------ |
`entity` | QueryDeepPartialEntity‹[Employee](employee.md)› &#124; Array |

**Returns:** *Promise‹InsertResult›*

___

###  merge

▸ **merge**(`mergeIntoEntity`: [Employee](employee.md), ...`entityLikes`: DeepPartial‹[Employee](employee.md)›[]): *[Employee](employee.md)*

*Inherited from [DepartmentRepo](departmentrepo.md).[merge](departmentrepo.md#merge)*

Defined in node_modules/typeorm/repository/Repository.d.ts:69

Merges multiple entities (or entity-like objects) into a given entity.

**Parameters:**

Name | Type |
------ | ------ |
`mergeIntoEntity` | [Employee](employee.md) |
`...entityLikes` | DeepPartial‹[Employee](employee.md)›[] |

**Returns:** *[Employee](employee.md)*

___

###  preload

▸ **preload**(`entityLike`: DeepPartial‹[Employee](employee.md)›): *Promise‹[Employee](employee.md) | undefined›*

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
`entityLike` | DeepPartial‹[Employee](employee.md)› |

**Returns:** *Promise‹[Employee](employee.md) | undefined›*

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

▪ **T**: *DeepPartial‹[Employee](employee.md)›*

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

▪ **T**: *DeepPartial‹[Employee](employee.md)›*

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

▪ **T**: *DeepPartial‹[Employee](employee.md)›*

**Parameters:**

Name | Type |
------ | ------ |
`entity` | T |
`options` | SaveOptions & object |

**Returns:** *Promise‹T›*

▸ **recover**<**T**>(`entity`: T, `options?`: SaveOptions): *Promise‹T & [Employee](employee.md)›*

*Inherited from [DepartmentRepo](departmentrepo.md).[recover](departmentrepo.md#recover)*

Defined in node_modules/typeorm/repository/Repository.d.ts:151

Recovers a given entity in the database.

**Type parameters:**

▪ **T**: *DeepPartial‹[Employee](employee.md)›*

**Parameters:**

Name | Type |
------ | ------ |
`entity` | T |
`options?` | SaveOptions |

**Returns:** *Promise‹T & [Employee](employee.md)›*

___

###  remove

▸ **remove**(`entities`: [Employee](employee.md)[], `options?`: RemoveOptions): *Promise‹[Employee](employee.md)[]›*

*Inherited from [DepartmentRepo](departmentrepo.md).[remove](departmentrepo.md#remove)*

Defined in node_modules/typeorm/repository/Repository.d.ts:107

Removes a given entities from the database.

**Parameters:**

Name | Type |
------ | ------ |
`entities` | [Employee](employee.md)[] |
`options?` | RemoveOptions |

**Returns:** *Promise‹[Employee](employee.md)[]›*

▸ **remove**(`entity`: [Employee](employee.md), `options?`: RemoveOptions): *Promise‹[Employee](employee.md)›*

*Inherited from [DepartmentRepo](departmentrepo.md).[remove](departmentrepo.md#remove)*

Defined in node_modules/typeorm/repository/Repository.d.ts:111

Removes a given entity from the database.

**Parameters:**

Name | Type |
------ | ------ |
`entity` | [Employee](employee.md) |
`options?` | RemoveOptions |

**Returns:** *Promise‹[Employee](employee.md)›*

___

###  restore

▸ **restore**(`criteria`: string | string[] | number | number[] | Date | Date[] | ObjectID | ObjectID[] | FindConditions‹[Employee](employee.md)›): *Promise‹UpdateResult›*

*Inherited from [DepartmentRepo](departmentrepo.md).[restore](departmentrepo.md#restore)*

Defined in node_modules/typeorm/repository/Repository.d.ts:186

Restores entities by a given criteria.
Unlike save method executes a primitive operation without cascades, relations and other operations included.
Executes fast and efficient SOFT-DELETE query.
Does not check if entity exist in the database.

**Parameters:**

Name | Type |
------ | ------ |
`criteria` | string &#124; string[] &#124; number &#124; number[] &#124; Date &#124; Date[] &#124; ObjectID &#124; ObjectID[] &#124; FindConditions‹[Employee](employee.md)› |

**Returns:** *Promise‹UpdateResult›*

___

###  save

▸ **save**<**T**>(`entities`: T[], `options`: SaveOptions & object): *Promise‹T[]›*

*Inherited from [DepartmentRepo](departmentrepo.md).[save](departmentrepo.md#save)*

Defined in node_modules/typeorm/repository/Repository.d.ts:84

Saves all given entities in the database.
If entities do not exist in the database then inserts, otherwise updates.

**Type parameters:**

▪ **T**: *DeepPartial‹[Employee](employee.md)›*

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

▪ **T**: *DeepPartial‹[Employee](employee.md)›*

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

▪ **T**: *DeepPartial‹[Employee](employee.md)›*

**Parameters:**

Name | Type |
------ | ------ |
`entity` | T |
`options` | SaveOptions & object |

**Returns:** *Promise‹T›*

▸ **save**<**T**>(`entity`: T, `options?`: SaveOptions): *Promise‹T & [Employee](employee.md)›*

*Inherited from [DepartmentRepo](departmentrepo.md).[save](departmentrepo.md#save)*

Defined in node_modules/typeorm/repository/Repository.d.ts:103

Saves a given entity in the database.
If entity does not exist in the database then inserts, otherwise updates.

**Type parameters:**

▪ **T**: *DeepPartial‹[Employee](employee.md)›*

**Parameters:**

Name | Type |
------ | ------ |
`entity` | T |
`options?` | SaveOptions |

**Returns:** *Promise‹T & [Employee](employee.md)›*

___

###  softDelete

▸ **softDelete**(`criteria`: string | string[] | number | number[] | Date | Date[] | ObjectID | ObjectID[] | FindConditions‹[Employee](employee.md)›): *Promise‹UpdateResult›*

*Inherited from [DepartmentRepo](departmentrepo.md).[softDelete](departmentrepo.md#softdelete)*

Defined in node_modules/typeorm/repository/Repository.d.ts:179

Records the delete date of entities by a given criteria.
Unlike save method executes a primitive operation without cascades, relations and other operations included.
Executes fast and efficient SOFT-DELETE query.
Does not check if entity exist in the database.

**Parameters:**

Name | Type |
------ | ------ |
`criteria` | string &#124; string[] &#124; number &#124; number[] &#124; Date &#124; Date[] &#124; ObjectID &#124; ObjectID[] &#124; FindConditions‹[Employee](employee.md)› |

**Returns:** *Promise‹UpdateResult›*

___

###  softRemove

▸ **softRemove**<**T**>(`entities`: T[], `options`: SaveOptions & object): *Promise‹T[]›*

*Inherited from [DepartmentRepo](departmentrepo.md).[softRemove](departmentrepo.md#softremove)*

Defined in node_modules/typeorm/repository/Repository.d.ts:115

Records the delete date of all given entities.

**Type parameters:**

▪ **T**: *DeepPartial‹[Employee](employee.md)›*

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

▪ **T**: *DeepPartial‹[Employee](employee.md)›*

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

▪ **T**: *DeepPartial‹[Employee](employee.md)›*

**Parameters:**

Name | Type |
------ | ------ |
`entity` | T |
`options` | SaveOptions & object |

**Returns:** *Promise‹T›*

▸ **softRemove**<**T**>(`entity`: T, `options?`: SaveOptions): *Promise‹T & [Employee](employee.md)›*

*Inherited from [DepartmentRepo](departmentrepo.md).[softRemove](departmentrepo.md#softremove)*

Defined in node_modules/typeorm/repository/Repository.d.ts:131

Records the delete date of a given entity.

**Type parameters:**

▪ **T**: *DeepPartial‹[Employee](employee.md)›*

**Parameters:**

Name | Type |
------ | ------ |
`entity` | T |
`options?` | SaveOptions |

**Returns:** *Promise‹T & [Employee](employee.md)›*

___

###  update

▸ **update**(`criteria`: string | string[] | number | number[] | Date | Date[] | ObjectID | ObjectID[] | FindConditions‹[Employee](employee.md)›, `partialEntity`: QueryDeepPartialEntity‹[Employee](employee.md)›): *Promise‹UpdateResult›*

*Inherited from [DepartmentRepo](departmentrepo.md).[update](departmentrepo.md#update)*

Defined in node_modules/typeorm/repository/Repository.d.ts:165

Updates entity partially. Entity can be found by a given conditions.
Unlike save method executes a primitive operation without cascades, relations and other operations included.
Executes fast and efficient UPDATE query.
Does not check if entity exist in the database.

**Parameters:**

Name | Type |
------ | ------ |
`criteria` | string &#124; string[] &#124; number &#124; number[] &#124; Date &#124; Date[] &#124; ObjectID &#124; ObjectID[] &#124; FindConditions‹[Employee](employee.md)› |
`partialEntity` | QueryDeepPartialEntity‹[Employee](employee.md)› |

**Returns:** *Promise‹UpdateResult›*
