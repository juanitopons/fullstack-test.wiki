[fullstack-test-server - v1.0.0](../README.md) › [Globals](../globals.md) › [CoreEntity](coreentity.md)

# Class: CoreEntity

## Hierarchy

* **CoreEntity**

  ↳ [Employee](employee.md)

  ↳ [Department](department.md)

## Index

### Properties

* [QUERY_MAPPINGS_TYPES](coreentity.md#static-query_mappings_types)

### Methods

* [getRepository](coreentity.md#static-getrepository)
* [hasQueryMappingTypes](coreentity.md#static-hasquerymappingtypes)

## Properties

### `Static` QUERY_MAPPINGS_TYPES

▪ **QUERY_MAPPINGS_TYPES**: *string[]* = []

*Defined in [src/database/entities/core.entity.ts:13](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/entities/core.entity.ts#L13)*

## Methods

### `Static` getRepository

▸ **getRepository**(`entityClass`: [ICoreEntity](../interfaces/icoreentity.md)): *Repository‹[CoreEntity](coreentity.md)‹››*

*Defined in [src/database/entities/core.entity.ts:24](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/entities/core.entity.ts#L24)*

**Parameters:**

Name | Type |
------ | ------ |
`entityClass` | [ICoreEntity](../interfaces/icoreentity.md) |

**Returns:** *Repository‹[CoreEntity](coreentity.md)‹››*

___

### `Static` hasQueryMappingTypes

▸ **hasQueryMappingTypes**(`mappingType`: string, `entityClass`: [ICoreEntity](../interfaces/icoreentity.md)): *boolean*

*Defined in [src/database/entities/core.entity.ts:17](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/entities/core.entity.ts#L17)*

**Parameters:**

Name | Type |
------ | ------ |
`mappingType` | string |
`entityClass` | [ICoreEntity](../interfaces/icoreentity.md) |

**Returns:** *boolean*
