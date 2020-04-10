[fullstack-test-server - v1.0.0](../README) › [Globals](../globals) › [DepartmentService](departmentservice)

# Class: DepartmentService

## Hierarchy

- **DepartmentService**

## Index

### Constructors

- [constructor](departmentservice#constructor)

### Properties

- [repository](departmentservice#protected-repository)

### Methods

- [delete](departmentservice#delete)
- [getAll](departmentservice#getall)
- [getById](departmentservice#getbyid)
- [insert](departmentservice#insert)
- [insertOne](departmentservice#insertone)
- [update](departmentservice#update)
- [updateOne](departmentservice#updateone)

## Constructors

### constructor

\+ **new DepartmentService**(`repository`: [DepartmentRepo](departmentrepo)): _[DepartmentService](departmentservice)_

_Defined in [src/app/services/department.service.ts:9](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/services/department.service.ts#L9)_

**Parameters:**

| Name         | Type                             |
| ------------ | -------------------------------- |
| `repository` | [DepartmentRepo](departmentrepo) |

**Returns:** _[DepartmentService](departmentservice)_

## Properties

### `Protected` repository

• **repository**: _[DepartmentRepo](departmentrepo)_

_Defined in [src/app/services/department.service.ts:10](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/services/department.service.ts#L10)_

## Methods

### delete

▸ **delete**(`department`: [Department](department)): _Promise‹[Department](department)›_

_Defined in [src/app/services/department.service.ts:38](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/services/department.service.ts#L38)_

**Parameters:**

| Name         | Type                     |
| ------------ | ------------------------ |
| `department` | [Department](department) |

**Returns:** _Promise‹[Department](department)›_

---

### getAll

▸ **getAll**(`options`: [IQueryOptions](../interfaces/iqueryoptions)): _Promise‹[[Department](department)[], number]›_

_Defined in [src/app/services/department.service.ts:12](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/services/department.service.ts#L12)_

**Parameters:**

| Name      | Type                                         | Default |
| --------- | -------------------------------------------- | ------- |
| `options` | [IQueryOptions](../interfaces/iqueryoptions) | {}      |

**Returns:** _Promise‹[[Department](department)[], number]›_

---

### getById

▸ **getById**(`id`: number): _Promise‹[Department](department)›_

_Defined in [src/app/services/department.service.ts:18](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/services/department.service.ts#L18)_

**Parameters:**

| Name | Type   |
| ---- | ------ |
| `id` | number |

**Returns:** _Promise‹[Department](department)›_

---

### insert

▸ **insert**(`departments`: [Department](department)[]): _Promise‹[Department](department)[]›_

_Defined in [src/app/services/department.service.ts:22](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/services/department.service.ts#L22)_

**Parameters:**

| Name          | Type                       |
| ------------- | -------------------------- |
| `departments` | [Department](department)[] |

**Returns:** _Promise‹[Department](department)[]›_

---

### insertOne

▸ **insertOne**(`department`: [Department](department)): _Promise‹[Department](department)[]›_

_Defined in [src/app/services/department.service.ts:26](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/services/department.service.ts#L26)_

**Parameters:**

| Name         | Type                     |
| ------------ | ------------------------ |
| `department` | [Department](department) |

**Returns:** _Promise‹[Department](department)[]›_

---

### update

▸ **update**(`departments`: [Department](department)[]): _Promise‹[Department](department)[]›_

_Defined in [src/app/services/department.service.ts:30](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/services/department.service.ts#L30)_

**Parameters:**

| Name          | Type                       |
| ------------- | -------------------------- |
| `departments` | [Department](department)[] |

**Returns:** _Promise‹[Department](department)[]›_

---

### updateOne

▸ **updateOne**(`department`: [Department](department)): _Promise‹[Department](department)[]›_

_Defined in [src/app/services/department.service.ts:34](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/services/department.service.ts#L34)_

**Parameters:**

| Name         | Type                     |
| ------------ | ------------------------ |
| `department` | [Department](department) |

**Returns:** _Promise‹[Department](department)[]›_
