[fullstack-test-server - v1.0.0](../README) › [Globals](../globals) › [ICoreEntity](icoreentity)

# Interface: ICoreEntity

## Hierarchy

- **ICoreEntity**

## Index

### Constructors

- [constructor](icoreentity#constructor)

### Properties

- [QUERY_MAPPINGS_TYPES](icoreentity#query_mappings_types)

### Methods

- [getRepository](icoreentity#getrepository)
- [hasQueryMappingTypes](icoreentity#hasquerymappingtypes)

## Constructors

### constructor

\+ **new ICoreEntity**(...`args`: any[]): _[CoreEntity](../classes/coreentity)_

_Defined in [src/database/entities/core.entity.ts:4](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/entities/core.entity.ts#L4)_

**Parameters:**

| Name      | Type  |
| --------- | ----- |
| `...args` | any[] |

**Returns:** _[CoreEntity](../classes/coreentity)_

## Properties

### QUERY_MAPPINGS_TYPES

• **QUERY_MAPPINGS_TYPES**: _string[]_

_Defined in [src/database/entities/core.entity.ts:6](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/entities/core.entity.ts#L6)_

## Methods

### getRepository

▸ **getRepository**(`entityClass`: [ICoreEntity](icoreentity)): _any_

_Defined in [src/database/entities/core.entity.ts:8](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/entities/core.entity.ts#L8)_

**Parameters:**

| Name          | Type                       |
| ------------- | -------------------------- |
| `entityClass` | [ICoreEntity](icoreentity) |

**Returns:** _any_

---

### hasQueryMappingTypes

▸ **hasQueryMappingTypes**(`mappingType`: string, `entityClass`: [ICoreEntity](icoreentity)): _boolean_

_Defined in [src/database/entities/core.entity.ts:7](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/entities/core.entity.ts#L7)_

**Parameters:**

| Name          | Type                       |
| ------------- | -------------------------- |
| `mappingType` | string                     |
| `entityClass` | [ICoreEntity](icoreentity) |

**Returns:** _boolean_
