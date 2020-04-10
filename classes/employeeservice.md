[fullstack-test-server - v1.0.0](../README) › [Globals](../globals) › [EmployeeService](employeeservice)

# Class: EmployeeService

## Hierarchy

- **EmployeeService**

## Index

### Constructors

- [constructor](employeeservice#constructor)

### Properties

- [repository](employeeservice#protected-repository)

### Methods

- [delete](employeeservice#delete)
- [getAll](employeeservice#getall)
- [getByDepartment](employeeservice#getbydepartment)
- [getById](employeeservice#getbyid)
- [insert](employeeservice#insert)
- [insertOne](employeeservice#insertone)
- [update](employeeservice#update)
- [updateOne](employeeservice#updateone)

## Constructors

### constructor

\+ **new EmployeeService**(`repository`: [EmployeeRepo](employeerepo)): _[EmployeeService](employeeservice)_

_Defined in [src/app/services/employee.service.ts:10](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/services/employee.service.ts#L10)_

**Parameters:**

| Name         | Type                         |
| ------------ | ---------------------------- |
| `repository` | [EmployeeRepo](employeerepo) |

**Returns:** _[EmployeeService](employeeservice)_

## Properties

### `Protected` repository

• **repository**: _[EmployeeRepo](employeerepo)_

_Defined in [src/app/services/employee.service.ts:11](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/services/employee.service.ts#L11)_

## Methods

### delete

▸ **delete**(`employee`: [Employee](employee)): _Promise‹[Employee](employee)›_

_Defined in [src/app/services/employee.service.ts:47](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/services/employee.service.ts#L47)_

**Parameters:**

| Name       | Type                 |
| ---------- | -------------------- |
| `employee` | [Employee](employee) |

**Returns:** _Promise‹[Employee](employee)›_

---

### getAll

▸ **getAll**(`options`: [IQueryOptions](../interfaces/iqueryoptions)): _Promise‹[[Employee](employee)[], number]›_

_Defined in [src/app/services/employee.service.ts:13](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/services/employee.service.ts#L13)_

**Parameters:**

| Name      | Type                                         | Default |
| --------- | -------------------------------------------- | ------- |
| `options` | [IQueryOptions](../interfaces/iqueryoptions) | {}      |

**Returns:** _Promise‹[[Employee](employee)[], number]›_

---

### getByDepartment

▸ **getByDepartment**(`department`: [Department](department)): _Promise‹[Employee](employee)‹›[]›_

_Defined in [src/app/services/employee.service.ts:23](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/services/employee.service.ts#L23)_

**Parameters:**

| Name         | Type                     |
| ------------ | ------------------------ |
| `department` | [Department](department) |

**Returns:** _Promise‹[Employee](employee)‹›[]›_

---

### getById

▸ **getById**(`id`: number): _Promise‹[Employee](employee)›_

_Defined in [src/app/services/employee.service.ts:19](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/services/employee.service.ts#L19)_

**Parameters:**

| Name | Type   |
| ---- | ------ |
| `id` | number |

**Returns:** _Promise‹[Employee](employee)›_

---

### insert

▸ **insert**(`employees`: [Employee](employee)[]): _Promise‹[Employee](employee)[]›_

_Defined in [src/app/services/employee.service.ts:31](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/services/employee.service.ts#L31)_

**Parameters:**

| Name        | Type                   |
| ----------- | ---------------------- |
| `employees` | [Employee](employee)[] |

**Returns:** _Promise‹[Employee](employee)[]›_

---

### insertOne

▸ **insertOne**(`employee`: [Employee](employee)): _Promise‹[Employee](employee)[]›_

_Defined in [src/app/services/employee.service.ts:35](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/services/employee.service.ts#L35)_

**Parameters:**

| Name       | Type                 |
| ---------- | -------------------- |
| `employee` | [Employee](employee) |

**Returns:** _Promise‹[Employee](employee)[]›_

---

### update

▸ **update**(`employees`: [Employee](employee)[]): _Promise‹[Employee](employee)[]›_

_Defined in [src/app/services/employee.service.ts:39](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/services/employee.service.ts#L39)_

**Parameters:**

| Name        | Type                   |
| ----------- | ---------------------- |
| `employees` | [Employee](employee)[] |

**Returns:** _Promise‹[Employee](employee)[]›_

---

### updateOne

▸ **updateOne**(`employee`: [Employee](employee)): _Promise‹[Employee](employee)[]›_

_Defined in [src/app/services/employee.service.ts:43](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/services/employee.service.ts#L43)_

**Parameters:**

| Name       | Type                 |
| ---------- | -------------------- |
| `employee` | [Employee](employee) |

**Returns:** _Promise‹[Employee](employee)[]›_
