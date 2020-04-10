[fullstack-test-server - v1.0.0](../README.md) › [Globals](../globals.md) › [EmployeeService](employeeservice.md)

# Class: EmployeeService

## Hierarchy

* **EmployeeService**

## Index

### Constructors

* [constructor](employeeservice.md#constructor)

### Properties

* [repository](employeeservice.md#protected-repository)

### Methods

* [delete](employeeservice.md#delete)
* [getAll](employeeservice.md#getall)
* [getByDepartment](employeeservice.md#getbydepartment)
* [getById](employeeservice.md#getbyid)
* [insert](employeeservice.md#insert)
* [insertOne](employeeservice.md#insertone)
* [update](employeeservice.md#update)
* [updateOne](employeeservice.md#updateone)

## Constructors

###  constructor

\+ **new EmployeeService**(`repository`: [EmployeeRepo](employeerepo.md)): *[EmployeeService](employeeservice.md)*

*Defined in [src/app/services/employee.service.ts:10](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/services/employee.service.ts#L10)*

**Parameters:**

Name | Type |
------ | ------ |
`repository` | [EmployeeRepo](employeerepo.md) |

**Returns:** *[EmployeeService](employeeservice.md)*

## Properties

### `Protected` repository

• **repository**: *[EmployeeRepo](employeerepo.md)*

*Defined in [src/app/services/employee.service.ts:11](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/services/employee.service.ts#L11)*

## Methods

###  delete

▸ **delete**(`employee`: [Employee](employee.md)): *Promise‹[Employee](employee.md)›*

*Defined in [src/app/services/employee.service.ts:47](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/services/employee.service.ts#L47)*

**Parameters:**

Name | Type |
------ | ------ |
`employee` | [Employee](employee.md) |

**Returns:** *Promise‹[Employee](employee.md)›*

___

###  getAll

▸ **getAll**(`options`: [IQueryOptions](../interfaces/iqueryoptions.md)): *Promise‹[[Employee](employee.md)[], number]›*

*Defined in [src/app/services/employee.service.ts:13](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/services/employee.service.ts#L13)*

**Parameters:**

Name | Type | Default |
------ | ------ | ------ |
`options` | [IQueryOptions](../interfaces/iqueryoptions.md) | {} |

**Returns:** *Promise‹[[Employee](employee.md)[], number]›*

___

###  getByDepartment

▸ **getByDepartment**(`department`: [Department](department.md)): *Promise‹[Employee](employee.md)‹›[]›*

*Defined in [src/app/services/employee.service.ts:23](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/services/employee.service.ts#L23)*

**Parameters:**

Name | Type |
------ | ------ |
`department` | [Department](department.md) |

**Returns:** *Promise‹[Employee](employee.md)‹›[]›*

___

###  getById

▸ **getById**(`id`: number): *Promise‹[Employee](employee.md)›*

*Defined in [src/app/services/employee.service.ts:19](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/services/employee.service.ts#L19)*

**Parameters:**

Name | Type |
------ | ------ |
`id` | number |

**Returns:** *Promise‹[Employee](employee.md)›*

___

###  insert

▸ **insert**(`employees`: [Employee](employee.md)[]): *Promise‹[Employee](employee.md)[]›*

*Defined in [src/app/services/employee.service.ts:31](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/services/employee.service.ts#L31)*

**Parameters:**

Name | Type |
------ | ------ |
`employees` | [Employee](employee.md)[] |

**Returns:** *Promise‹[Employee](employee.md)[]›*

___

###  insertOne

▸ **insertOne**(`employee`: [Employee](employee.md)): *Promise‹[Employee](employee.md)[]›*

*Defined in [src/app/services/employee.service.ts:35](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/services/employee.service.ts#L35)*

**Parameters:**

Name | Type |
------ | ------ |
`employee` | [Employee](employee.md) |

**Returns:** *Promise‹[Employee](employee.md)[]›*

___

###  update

▸ **update**(`employees`: [Employee](employee.md)[]): *Promise‹[Employee](employee.md)[]›*

*Defined in [src/app/services/employee.service.ts:39](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/services/employee.service.ts#L39)*

**Parameters:**

Name | Type |
------ | ------ |
`employees` | [Employee](employee.md)[] |

**Returns:** *Promise‹[Employee](employee.md)[]›*

___

###  updateOne

▸ **updateOne**(`employee`: [Employee](employee.md)): *Promise‹[Employee](employee.md)[]›*

*Defined in [src/app/services/employee.service.ts:43](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/services/employee.service.ts#L43)*

**Parameters:**

Name | Type |
------ | ------ |
`employee` | [Employee](employee.md) |

**Returns:** *Promise‹[Employee](employee.md)[]›*
