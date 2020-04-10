[fullstack-test-server - v1.0.0](../README.md) › [Globals](../globals.md) › [ICoreEntity](icoreentity.md)

# Interface: ICoreEntity

## Hierarchy

* **ICoreEntity**

## Index

### Constructors

* [constructor](icoreentity.md#constructor)

### Properties

* [QUERY_MAPPINGS_TYPES](icoreentity.md#query_mappings_types)

### Methods

* [getRepository](icoreentity.md#getrepository)
* [hasQueryMappingTypes](icoreentity.md#hasquerymappingtypes)

## Constructors

###  constructor

\+ **new ICoreEntity**(...`args`: any[]): *[CoreEntity](../classes/coreentity.md)*

*Defined in [src/database/entities/core.entity.ts:4](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/entities/core.entity.ts#L4)*

**Parameters:**

Name | Type |
------ | ------ |
`...args` | any[] |

**Returns:** *[CoreEntity](../classes/coreentity.md)*

## Properties

###  QUERY_MAPPINGS_TYPES

• **QUERY_MAPPINGS_TYPES**: *string[]*

*Defined in [src/database/entities/core.entity.ts:6](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/entities/core.entity.ts#L6)*

## Methods

###  getRepository

▸ **getRepository**(`entityClass`: [ICoreEntity](icoreentity.md)): *any*

*Defined in [src/database/entities/core.entity.ts:8](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/entities/core.entity.ts#L8)*

**Parameters:**

Name | Type |
------ | ------ |
`entityClass` | [ICoreEntity](icoreentity.md) |

**Returns:** *any*

___

###  hasQueryMappingTypes

▸ **hasQueryMappingTypes**(`mappingType`: string, `entityClass`: [ICoreEntity](icoreentity.md)): *boolean*

*Defined in [src/database/entities/core.entity.ts:7](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/entities/core.entity.ts#L7)*

**Parameters:**

Name | Type |
------ | ------ |
`mappingType` | string |
`entityClass` | [ICoreEntity](icoreentity.md) |

**Returns:** *boolean*
