[fullstack-test-server - v1.0.0](../README.md) › [Globals](../globals.md) › [Department](department.md)

# Class: Department

## Hierarchy

* [CoreEntity](coreentity.md)

  ↳ **Department**

## Index

### Constructors

* [constructor](department.md#constructor)

### Properties

* [employees](department.md#employees)
* [id](department.md#id)
* [name](department.md#name)
* [QUERY_MAPPINGS_TYPES](department.md#static-query_mappings_types)

### Methods

* [getRepository](department.md#static-getrepository)
* [hasQueryMappingTypes](department.md#static-hasquerymappingtypes)

## Constructors

###  constructor

\+ **new Department**(`id?`: any, `name?`: any): *[Department](department.md)*

*Defined in [src/database/entities/department.entity.ts:21](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/entities/department.entity.ts#L21)*

**Parameters:**

Name | Type |
------ | ------ |
`id?` | any |
`name?` | any |

**Returns:** *[Department](department.md)*

## Properties

###  employees

• **employees**: *[Employee](employee.md)[]*

*Defined in [src/database/entities/department.entity.ts:21](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/entities/department.entity.ts#L21)*

___

###  id

• **id**: *number*

*Defined in [src/database/entities/department.entity.ts:12](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/entities/department.entity.ts#L12)*

___

###  name

• **name**: *string*

*Defined in [src/database/entities/department.entity.ts:16](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/entities/department.entity.ts#L16)*

___

### `Static` QUERY_MAPPINGS_TYPES

▪ **QUERY_MAPPINGS_TYPES**: *string[]* = ['id', 'name']

*Overrides [CoreEntity](coreentity.md).[QUERY_MAPPINGS_TYPES](coreentity.md#static-query_mappings_types)*

*Defined in [src/database/entities/department.entity.ts:10](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/entities/department.entity.ts#L10)*

## Methods

### `Static` getRepository

▸ **getRepository**(`entityClass`: [ICoreEntity](../interfaces/icoreentity.md)): *Repository‹[CoreEntity](coreentity.md)‹››*

*Inherited from [CoreEntity](coreentity.md).[getRepository](coreentity.md#static-getrepository)*

*Defined in [src/database/entities/core.entity.ts:24](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/entities/core.entity.ts#L24)*

**Parameters:**

Name | Type |
------ | ------ |
`entityClass` | [ICoreEntity](../interfaces/icoreentity.md) |

**Returns:** *Repository‹[CoreEntity](coreentity.md)‹››*

___

### `Static` hasQueryMappingTypes

▸ **hasQueryMappingTypes**(`mappingType`: string, `entityClass`: [ICoreEntity](../interfaces/icoreentity.md)): *boolean*

*Inherited from [CoreEntity](coreentity.md).[hasQueryMappingTypes](coreentity.md#static-hasquerymappingtypes)*

*Defined in [src/database/entities/core.entity.ts:17](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/entities/core.entity.ts#L17)*

**Parameters:**

Name | Type |
------ | ------ |
`mappingType` | string |
`entityClass` | [ICoreEntity](../interfaces/icoreentity.md) |

**Returns:** *boolean*
