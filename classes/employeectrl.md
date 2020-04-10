[fullstack-test-server - v1.0.0](../README) › [Globals](../globals) › [EmployeeCtrl](employeectrl)

# Class: EmployeeCtrl

## Hierarchy

- **EmployeeCtrl**

## Index

### Constructors

- [constructor](employeectrl#constructor)

### Properties

- [departmentService](employeectrl#private-departmentservice)
- [employeeService](employeectrl#private-employeeservice)

### Methods

- [checkRelations](employeectrl#private-checkrelations)
- [getAll](employeectrl#getall)
- [getOne](employeectrl#getone)
- [post](employeectrl#post)
- [put](employeectrl#put)
- [remove](employeectrl#remove)

## Constructors

### constructor

\+ **new EmployeeCtrl**(`employeeService`: [EmployeeService](employeeservice), `departmentService`: [DepartmentService](departmentservice)): _[EmployeeCtrl](employeectrl)_

_Defined in [src/app/controllers/employee.controller.ts:31](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/controllers/employee.controller.ts#L31)_

**Parameters:**

| Name                | Type                                   |
| ------------------- | -------------------------------------- |
| `employeeService`   | [EmployeeService](employeeservice)     |
| `departmentService` | [DepartmentService](departmentservice) |

**Returns:** _[EmployeeCtrl](employeectrl)_

## Properties

### `Private` departmentService

• **departmentService**: _[DepartmentService](departmentservice)_

_Defined in [src/app/controllers/employee.controller.ts:34](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/controllers/employee.controller.ts#L34)_

---

### `Private` employeeService

• **employeeService**: _[EmployeeService](employeeservice)_

_Defined in [src/app/controllers/employee.controller.ts:33](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/controllers/employee.controller.ts#L33)_

## Methods

### `Private` checkRelations

▸ **checkRelations**(`employee`: [Employee](employee), `options`: [IEntityCheckRelatonOptions](../interfaces/ientitycheckrelatonoptions)): _Promise‹void›_

_Defined in [src/app/controllers/employee.controller.ts:101](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/controllers/employee.controller.ts#L101)_

**Parameters:**

| Name       | Type                                                                   | Default              |
| ---------- | ---------------------------------------------------------------------- | -------------------- |
| `employee` | [Employee](employee)                                                   | -                    |
| `options`  | [IEntityCheckRelatonOptions](../interfaces/ientitycheckrelatonoptions) | ENTITY_CHECK_REL_OPS |

**Returns:** _Promise‹void›_

---

### getAll

▸ **getAll**(`options`: [IQueryOptions](../interfaces/iqueryoptions)): _Promise‹[EntityResponse](entityresponse)›_

_Defined in [src/app/controllers/employee.controller.ts:39](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/controllers/employee.controller.ts#L39)_

**Parameters:**

| Name      | Type                                         |
| --------- | -------------------------------------------- |
| `options` | [IQueryOptions](../interfaces/iqueryoptions) |

**Returns:** _Promise‹[EntityResponse](entityresponse)›_

---

### getOne

▸ **getOne**(`id`: number): _Promise‹[EntityResponse](entityresponse)›_

_Defined in [src/app/controllers/employee.controller.ts:60](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/controllers/employee.controller.ts#L60)_

**Parameters:**

| Name | Type   |
| ---- | ------ |
| `id` | number |

**Returns:** _Promise‹[EntityResponse](entityresponse)›_

---

### post

▸ **post**(`employee`: [Employee](employee)): _Promise‹[EntityResponse](entityresponse)‹››_

_Defined in [src/app/controllers/employee.controller.ts:67](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/controllers/employee.controller.ts#L67)_

**Parameters:**

| Name       | Type                 |
| ---------- | -------------------- |
| `employee` | [Employee](employee) |

**Returns:** _Promise‹[EntityResponse](entityresponse)‹››_

---

### put

▸ **put**(`id`: number, `employee`: [Employee](employee)): _Promise‹[EntityResponse](entityresponse)‹››_

_Defined in [src/app/controllers/employee.controller.ts:79](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/controllers/employee.controller.ts#L79)_

**Parameters:**

| Name       | Type                 |
| ---------- | -------------------- |
| `id`       | number               |
| `employee` | [Employee](employee) |

**Returns:** _Promise‹[EntityResponse](entityresponse)‹››_

---

### remove

▸ **remove**(`id`: number): _Promise‹[BooleanResponse](booleanresponse)‹››_

_Defined in [src/app/controllers/employee.controller.ts:91](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/controllers/employee.controller.ts#L91)_

**Parameters:**

| Name | Type   |
| ---- | ------ |
| `id` | number |

**Returns:** _Promise‹[BooleanResponse](booleanresponse)‹››_
