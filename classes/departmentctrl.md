[fullstack-test-server - v1.0.0](../README) › [Globals](../globals) › [DepartmentCtrl](departmentctrl)

# Class: DepartmentCtrl

## Hierarchy

- **DepartmentCtrl**

## Index

### Constructors

- [constructor](departmentctrl#constructor)

### Properties

- [departmentService](departmentctrl#private-departmentservice)

### Methods

- [checkRelations](departmentctrl#private-checkrelations)
- [getAll](departmentctrl#getall)
- [getOne](departmentctrl#getone)
- [post](departmentctrl#post)
- [put](departmentctrl#put)
- [remove](departmentctrl#remove)

## Constructors

### constructor

\+ **new DepartmentCtrl**(`departmentService`: [DepartmentService](departmentservice)): _[DepartmentCtrl](departmentctrl)_

_Defined in [src/app/controllers/department.controller.ts:29](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/controllers/department.controller.ts#L29)_

**Parameters:**

| Name                | Type                                   |
| ------------------- | -------------------------------------- |
| `departmentService` | [DepartmentService](departmentservice) |

**Returns:** _[DepartmentCtrl](departmentctrl)_

## Properties

### `Private` departmentService

• **departmentService**: _[DepartmentService](departmentservice)_

_Defined in [src/app/controllers/department.controller.ts:30](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/controllers/department.controller.ts#L30)_

## Methods

### `Private` checkRelations

▸ **checkRelations**(`department`: [Department](department), `options`: [IEntityCheckRelatonOptions](../interfaces/ientitycheckrelatonoptions)): _Promise‹void›_

_Defined in [src/app/controllers/department.controller.ts:96](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/controllers/department.controller.ts#L96)_

**Parameters:**

| Name         | Type                                                                   | Default              |
| ------------ | ---------------------------------------------------------------------- | -------------------- |
| `department` | [Department](department)                                               | -                    |
| `options`    | [IEntityCheckRelatonOptions](../interfaces/ientitycheckrelatonoptions) | ENTITY_CHECK_REL_OPS |

**Returns:** _Promise‹void›_

---

### getAll

▸ **getAll**(`options`: [IQueryOptions](../interfaces/iqueryoptions)): _Promise‹[EntityResponse](entityresponse)›_

_Defined in [src/app/controllers/department.controller.ts:34](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/controllers/department.controller.ts#L34)_

**Parameters:**

| Name      | Type                                         |
| --------- | -------------------------------------------- |
| `options` | [IQueryOptions](../interfaces/iqueryoptions) |

**Returns:** _Promise‹[EntityResponse](entityresponse)›_

---

### getOne

▸ **getOne**(`id`: number): _Promise‹[EntityResponse](entityresponse)›_

_Defined in [src/app/controllers/department.controller.ts:55](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/controllers/department.controller.ts#L55)_

**Parameters:**

| Name | Type   |
| ---- | ------ |
| `id` | number |

**Returns:** _Promise‹[EntityResponse](entityresponse)›_

---

### post

▸ **post**(`department`: [Department](department)): _Promise‹[EntityResponse](entityresponse)‹››_

_Defined in [src/app/controllers/department.controller.ts:62](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/controllers/department.controller.ts#L62)_

**Parameters:**

| Name         | Type                     |
| ------------ | ------------------------ |
| `department` | [Department](department) |

**Returns:** _Promise‹[EntityResponse](entityresponse)‹››_

---

### put

▸ **put**(`id`: number, `department`: [Department](department)): _Promise‹[EntityResponse](entityresponse)‹››_

_Defined in [src/app/controllers/department.controller.ts:74](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/controllers/department.controller.ts#L74)_

**Parameters:**

| Name         | Type                     |
| ------------ | ------------------------ |
| `id`         | number                   |
| `department` | [Department](department) |

**Returns:** _Promise‹[EntityResponse](entityresponse)‹››_

---

### remove

▸ **remove**(`id`: number): _Promise‹[BooleanResponse](booleanresponse)‹››_

_Defined in [src/app/controllers/department.controller.ts:86](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/controllers/department.controller.ts#L86)_

**Parameters:**

| Name | Type   |
| ---- | ------ |
| `id` | number |

**Returns:** _Promise‹[BooleanResponse](booleanresponse)‹››_
