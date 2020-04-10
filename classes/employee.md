[fullstack-test-server - v1.0.0](../README) › [Globals](../globals) › [Employee](employee)

# Class: Employee

## Hierarchy

- [CoreEntity](coreentity)

  ↳ **Employee**

## Index

### Constructors

- [constructor](employee#constructor)

### Properties

- [age](employee#optional-age)
- [created](employee#optional-created)
- [department](employee#department)
- [departmentId](employee#departmentid)
- [id](employee#id)
- [lastname](employee#lastname)
- [name](employee#name)
- [QUERY_MAPPINGS_TYPES](employee#static-query_mappings_types)

### Methods

- [validate](employee#validate)
- [getRepository](employee#static-getrepository)
- [hasQueryMappingTypes](employee#static-hasquerymappingtypes)

## Constructors

### constructor

\+ **new Employee**(`id?`: any, `name?`: any, `lastname?`: any, `age?`: any, `created?`: any, `department?`: [Department](department)): _[Employee](employee)_

_Defined in [src/database/entities/employee.entity.ts:55](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/entities/employee.entity.ts#L55)_

**Parameters:**

| Name          | Type                     |
| ------------- | ------------------------ |
| `id?`         | any                      |
| `name?`       | any                      |
| `lastname?`   | any                      |
| `age?`        | any                      |
| `created?`    | any                      |
| `department?` | [Department](department) |

**Returns:** _[Employee](employee)_

## Properties

### `Optional` age

• **age**? : _number_

_Defined in [src/database/entities/employee.entity.ts:38](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/entities/employee.entity.ts#L38)_

---

### `Optional` created

• **created**? : _Date_

_Defined in [src/database/entities/employee.entity.ts:49](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/entities/employee.entity.ts#L49)_

---

### department

• **department**: _[Department](department)_

_Defined in [src/database/entities/employee.entity.ts:44](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/entities/employee.entity.ts#L44)_

---

### departmentId

• **departmentId**: _number_

_Defined in [src/database/entities/employee.entity.ts:47](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/entities/employee.entity.ts#L47)_

---

### id

• **id**: _number_

_Defined in [src/database/entities/employee.entity.ts:28](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/entities/employee.entity.ts#L28)_

---

### lastname

• **lastname**: _string_

_Defined in [src/database/entities/employee.entity.ts:34](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/entities/employee.entity.ts#L34)_

---

### name

• **name**: _string_

_Defined in [src/database/entities/employee.entity.ts:31](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/entities/employee.entity.ts#L31)_

---

### `Static` QUERY_MAPPINGS_TYPES

▪ **QUERY_MAPPINGS_TYPES**: _string[]_ = ['id', 'departmentId', 'age']

_Overrides [CoreEntity](coreentity).[QUERY_MAPPINGS_TYPES](coreentity#static-query_mappings_types)_

_Defined in [src/database/entities/employee.entity.ts:25](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/entities/employee.entity.ts#L25)_

## Methods

### validate

▸ **validate**(): _Promise‹void›_

_Defined in [src/database/entities/employee.entity.ts:53](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/entities/employee.entity.ts#L53)_

**Returns:** _Promise‹void›_

---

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
