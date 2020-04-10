[fullstack-test-server - v1.0.0](../README) › [Globals](../globals) › [CoreEntity](coreentity)

# Class: CoreEntity

## Hierarchy

- **CoreEntity**

  ↳ [Employee](employee)

  ↳ [Department](department)

## Index

### Properties

- [QUERY_MAPPINGS_TYPES](coreentity#static-query_mappings_types)

### Methods

- [getRepository](coreentity#static-getrepository)
- [hasQueryMappingTypes](coreentity#static-hasquerymappingtypes)

## Properties

### `Static` QUERY_MAPPINGS_TYPES

▪ **QUERY_MAPPINGS_TYPES**: _string[]_ = []

_Defined in [src/database/entities/core.entity.ts:13](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/entities/core.entity.ts#L13)_

## Methods

### `Static` getRepository

▸ **getRepository**(`entityClass`: [ICoreEntity](../interfaces/icoreentity)): _Repository‹[CoreEntity](coreentity)‹››_

_Defined in [src/database/entities/core.entity.ts:24](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/entities/core.entity.ts#L24)_

**Parameters:**

| Name          | Type                                     |
| ------------- | ---------------------------------------- |
| `entityClass` | [ICoreEntity](../interfaces/icoreentity) |

**Returns:** _Repository‹[CoreEntity](coreentity)‹››_

---

### `Static` hasQueryMappingTypes

▸ **hasQueryMappingTypes**(`mappingType`: string, `entityClass`: [ICoreEntity](../interfaces/icoreentity)): _boolean_

_Defined in [src/database/entities/core.entity.ts:17](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/entities/core.entity.ts#L17)_

**Parameters:**

| Name          | Type                                     |
| ------------- | ---------------------------------------- |
| `mappingType` | string                                   |
| `entityClass` | [ICoreEntity](../interfaces/icoreentity) |

**Returns:** _boolean_
