[fullstack-test-server - v1.0.0](../README) › [Globals](../globals) › [Department](department)

# Class: Department

## Hierarchy

- [CoreEntity](coreentity)

  ↳ **Department**

## Index

### Constructors

- [constructor](department#constructor)

### Properties

- [employees](department#employees)
- [id](department#id)
- [name](department#name)
- [QUERY_MAPPINGS_TYPES](department#static-query_mappings_types)

### Methods

- [getRepository](department#static-getrepository)
- [hasQueryMappingTypes](department#static-hasquerymappingtypes)

## Constructors

### constructor

\+ **new Department**(`id?`: any, `name?`: any): _[Department](department)_

_Defined in [src/database/entities/department.entity.ts:21](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/entities/department.entity.ts#L21)_

**Parameters:**

| Name    | Type |
| ------- | ---- |
| `id?`   | any  |
| `name?` | any  |

**Returns:** _[Department](department)_

## Properties

### employees

• **employees**: _[Employee](employee)[]_

_Defined in [src/database/entities/department.entity.ts:21](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/entities/department.entity.ts#L21)_

---

### id

• **id**: _number_

_Defined in [src/database/entities/department.entity.ts:12](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/entities/department.entity.ts#L12)_

---

### name

• **name**: _string_

_Defined in [src/database/entities/department.entity.ts:16](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/entities/department.entity.ts#L16)_

---

### `Static` QUERY_MAPPINGS_TYPES

▪ **QUERY_MAPPINGS_TYPES**: _string[]_ = ['id', 'name']

_Overrides [CoreEntity](coreentity).[QUERY_MAPPINGS_TYPES](coreentity#static-query_mappings_types)_

_Defined in [src/database/entities/department.entity.ts:10](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/entities/department.entity.ts#L10)_

## Methods

### `Static` getRepository

▸ **getRepository**(`entityClass`: [ICoreEntity](../interfaces/icoreentity)): _Repository‹[CoreEntity](coreentity)‹››_

_Inherited from [CoreEntity](coreentity).[getRepository](coreentity#static-getrepository)_

_Defined in [src/database/entities/core.entity.ts:24](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/entities/core.entity.ts#L24)_

**Parameters:**

| Name          | Type                                     |
| ------------- | ---------------------------------------- |
| `entityClass` | [ICoreEntity](../interfaces/icoreentity) |

**Returns:** _Repository‹[CoreEntity](coreentity)‹››_

---

### `Static` hasQueryMappingTypes

▸ **hasQueryMappingTypes**(`mappingType`: string, `entityClass`: [ICoreEntity](../interfaces/icoreentity)): _boolean_

_Inherited from [CoreEntity](coreentity).[hasQueryMappingTypes](coreentity#static-hasquerymappingtypes)_

_Defined in [src/database/entities/core.entity.ts:17](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/entities/core.entity.ts#L17)_

**Parameters:**

| Name          | Type                                     |
| ------------- | ---------------------------------------- |
| `mappingType` | string                                   |
| `entityClass` | [ICoreEntity](../interfaces/icoreentity) |

**Returns:** _boolean_
