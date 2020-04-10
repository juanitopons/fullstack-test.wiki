[fullstack-test-server - v1.0.0](../README.md) › [Globals](../globals.md) › [Employee](employee.md)

# Class: Employee

## Hierarchy

* [CoreEntity](coreentity.md)

  ↳ **Employee**

## Index

### Constructors

* [constructor](employee.md#constructor)

### Properties

* [age](employee.md#optional-age)
* [created](employee.md#optional-created)
* [department](employee.md#department)
* [departmentId](employee.md#departmentid)
* [id](employee.md#id)
* [lastname](employee.md#lastname)
* [name](employee.md#name)
* [QUERY_MAPPINGS_TYPES](employee.md#static-query_mappings_types)

### Methods

* [validate](employee.md#validate)
* [getRepository](employee.md#static-getrepository)
* [hasQueryMappingTypes](employee.md#static-hasquerymappingtypes)

## Constructors

###  constructor

\+ **new Employee**(`id?`: any, `name?`: any, `lastname?`: any, `age?`: any, `created?`: any, `department?`: [Department](department.md)): *[Employee](employee.md)*

*Defined in [src/database/entities/employee.entity.ts:55](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/entities/employee.entity.ts#L55)*

**Parameters:**

Name | Type |
------ | ------ |
`id?` | any |
`name?` | any |
`lastname?` | any |
`age?` | any |
`created?` | any |
`department?` | [Department](department.md) |

**Returns:** *[Employee](employee.md)*

## Properties

### `Optional` age

• **age**? : *number*

*Defined in [src/database/entities/employee.entity.ts:38](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/entities/employee.entity.ts#L38)*

___

### `Optional` created

• **created**? : *Date*

*Defined in [src/database/entities/employee.entity.ts:49](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/entities/employee.entity.ts#L49)*

___

###  department

• **department**: *[Department](department.md)*

*Defined in [src/database/entities/employee.entity.ts:44](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/entities/employee.entity.ts#L44)*

___

###  departmentId

• **departmentId**: *number*

*Defined in [src/database/entities/employee.entity.ts:47](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/entities/employee.entity.ts#L47)*

___

###  id

• **id**: *number*

*Defined in [src/database/entities/employee.entity.ts:28](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/entities/employee.entity.ts#L28)*

___

###  lastname

• **lastname**: *string*

*Defined in [src/database/entities/employee.entity.ts:34](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/entities/employee.entity.ts#L34)*

___

###  name

• **name**: *string*

*Defined in [src/database/entities/employee.entity.ts:31](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/entities/employee.entity.ts#L31)*

___

### `Static` QUERY_MAPPINGS_TYPES

▪ **QUERY_MAPPINGS_TYPES**: *string[]* = ['id', 'departmentId', 'age']

*Overrides [CoreEntity](coreentity.md).[QUERY_MAPPINGS_TYPES](coreentity.md#static-query_mappings_types)*

*Defined in [src/database/entities/employee.entity.ts:25](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/entities/employee.entity.ts#L25)*

## Methods

###  validate

▸ **validate**(): *Promise‹void›*

*Defined in [src/database/entities/employee.entity.ts:53](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/entities/employee.entity.ts#L53)*

**Returns:** *Promise‹void›*

___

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
