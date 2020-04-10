[fullstack-test-server - v1.0.0](../README.md) › [Globals](../globals.md) › [DepartmentService](departmentservice.md)

# Class: DepartmentService

## Hierarchy

* **DepartmentService**

## Index

### Constructors

* [constructor](departmentservice.md#constructor)

### Properties

* [repository](departmentservice.md#protected-repository)

### Methods

* [delete](departmentservice.md#delete)
* [getAll](departmentservice.md#getall)
* [getById](departmentservice.md#getbyid)
* [insert](departmentservice.md#insert)
* [insertOne](departmentservice.md#insertone)
* [update](departmentservice.md#update)
* [updateOne](departmentservice.md#updateone)

## Constructors

###  constructor

\+ **new DepartmentService**(`repository`: [DepartmentRepo](departmentrepo.md)): *[DepartmentService](departmentservice.md)*

*Defined in [src/app/services/department.service.ts:9](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/services/department.service.ts#L9)*

**Parameters:**

Name | Type |
------ | ------ |
`repository` | [DepartmentRepo](departmentrepo.md) |

**Returns:** *[DepartmentService](departmentservice.md)*

## Properties

### `Protected` repository

• **repository**: *[DepartmentRepo](departmentrepo.md)*

*Defined in [src/app/services/department.service.ts:10](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/services/department.service.ts#L10)*

## Methods

###  delete

▸ **delete**(`department`: [Department](department.md)): *Promise‹[Department](department.md)›*

*Defined in [src/app/services/department.service.ts:38](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/services/department.service.ts#L38)*

**Parameters:**

Name | Type |
------ | ------ |
`department` | [Department](department.md) |

**Returns:** *Promise‹[Department](department.md)›*

___

###  getAll

▸ **getAll**(`options`: [IQueryOptions](../interfaces/iqueryoptions.md)): *Promise‹[[Department](department.md)[], number]›*

*Defined in [src/app/services/department.service.ts:12](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/services/department.service.ts#L12)*

**Parameters:**

Name | Type | Default |
------ | ------ | ------ |
`options` | [IQueryOptions](../interfaces/iqueryoptions.md) | {} |

**Returns:** *Promise‹[[Department](department.md)[], number]›*

___

###  getById

▸ **getById**(`id`: number): *Promise‹[Department](department.md)›*

*Defined in [src/app/services/department.service.ts:18](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/services/department.service.ts#L18)*

**Parameters:**

Name | Type |
------ | ------ |
`id` | number |

**Returns:** *Promise‹[Department](department.md)›*

___

###  insert

▸ **insert**(`departments`: [Department](department.md)[]): *Promise‹[Department](department.md)[]›*

*Defined in [src/app/services/department.service.ts:22](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/services/department.service.ts#L22)*

**Parameters:**

Name | Type |
------ | ------ |
`departments` | [Department](department.md)[] |

**Returns:** *Promise‹[Department](department.md)[]›*

___

###  insertOne

▸ **insertOne**(`department`: [Department](department.md)): *Promise‹[Department](department.md)[]›*

*Defined in [src/app/services/department.service.ts:26](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/services/department.service.ts#L26)*

**Parameters:**

Name | Type |
------ | ------ |
`department` | [Department](department.md) |

**Returns:** *Promise‹[Department](department.md)[]›*

___

###  update

▸ **update**(`departments`: [Department](department.md)[]): *Promise‹[Department](department.md)[]›*

*Defined in [src/app/services/department.service.ts:30](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/services/department.service.ts#L30)*

**Parameters:**

Name | Type |
------ | ------ |
`departments` | [Department](department.md)[] |

**Returns:** *Promise‹[Department](department.md)[]›*

___

###  updateOne

▸ **updateOne**(`department`: [Department](department.md)): *Promise‹[Department](department.md)[]›*

*Defined in [src/app/services/department.service.ts:34](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/services/department.service.ts#L34)*

**Parameters:**

Name | Type |
------ | ------ |
`department` | [Department](department.md) |

**Returns:** *Promise‹[Department](department.md)[]›*
