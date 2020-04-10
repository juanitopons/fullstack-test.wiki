[fullstack-test-server - v1.0.0](../README.md) › [Globals](../globals.md) › [EmployeeCtrl](employeectrl.md)

# Class: EmployeeCtrl

## Hierarchy

* **EmployeeCtrl**

## Index

### Constructors

* [constructor](employeectrl.md#constructor)

### Properties

* [departmentService](employeectrl.md#private-departmentservice)
* [employeeService](employeectrl.md#private-employeeservice)

### Methods

* [checkRelations](employeectrl.md#private-checkrelations)
* [getAll](employeectrl.md#getall)
* [getOne](employeectrl.md#getone)
* [post](employeectrl.md#post)
* [put](employeectrl.md#put)
* [remove](employeectrl.md#remove)

## Constructors

###  constructor

\+ **new EmployeeCtrl**(`employeeService`: [EmployeeService](employeeservice.md), `departmentService`: [DepartmentService](departmentservice.md)): *[EmployeeCtrl](employeectrl.md)*

*Defined in [src/app/controllers/employee.controller.ts:31](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/controllers/employee.controller.ts#L31)*

**Parameters:**

Name | Type |
------ | ------ |
`employeeService` | [EmployeeService](employeeservice.md) |
`departmentService` | [DepartmentService](departmentservice.md) |

**Returns:** *[EmployeeCtrl](employeectrl.md)*

## Properties

### `Private` departmentService

• **departmentService**: *[DepartmentService](departmentservice.md)*

*Defined in [src/app/controllers/employee.controller.ts:34](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/controllers/employee.controller.ts#L34)*

___

### `Private` employeeService

• **employeeService**: *[EmployeeService](employeeservice.md)*

*Defined in [src/app/controllers/employee.controller.ts:33](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/controllers/employee.controller.ts#L33)*

## Methods

### `Private` checkRelations

▸ **checkRelations**(`employee`: [Employee](employee.md), `options`: [IEntityCheckRelatonOptions](../interfaces/ientitycheckrelatonoptions.md)): *Promise‹void›*

*Defined in [src/app/controllers/employee.controller.ts:101](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/controllers/employee.controller.ts#L101)*

**Parameters:**

Name | Type | Default |
------ | ------ | ------ |
`employee` | [Employee](employee.md) | - |
`options` | [IEntityCheckRelatonOptions](../interfaces/ientitycheckrelatonoptions.md) | ENTITY_CHECK_REL_OPS |

**Returns:** *Promise‹void›*

___

###  getAll

▸ **getAll**(`options`: [IQueryOptions](../interfaces/iqueryoptions.md)): *Promise‹[EntityResponse](entityresponse.md)›*

*Defined in [src/app/controllers/employee.controller.ts:39](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/controllers/employee.controller.ts#L39)*

**Parameters:**

Name | Type |
------ | ------ |
`options` | [IQueryOptions](../interfaces/iqueryoptions.md) |

**Returns:** *Promise‹[EntityResponse](entityresponse.md)›*

___

###  getOne

▸ **getOne**(`id`: number): *Promise‹[EntityResponse](entityresponse.md)›*

*Defined in [src/app/controllers/employee.controller.ts:60](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/controllers/employee.controller.ts#L60)*

**Parameters:**

Name | Type |
------ | ------ |
`id` | number |

**Returns:** *Promise‹[EntityResponse](entityresponse.md)›*

___

###  post

▸ **post**(`employee`: [Employee](employee.md)): *Promise‹[EntityResponse](entityresponse.md)‹››*

*Defined in [src/app/controllers/employee.controller.ts:67](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/controllers/employee.controller.ts#L67)*

**Parameters:**

Name | Type |
------ | ------ |
`employee` | [Employee](employee.md) |

**Returns:** *Promise‹[EntityResponse](entityresponse.md)‹››*

___

###  put

▸ **put**(`id`: number, `employee`: [Employee](employee.md)): *Promise‹[EntityResponse](entityresponse.md)‹››*

*Defined in [src/app/controllers/employee.controller.ts:79](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/controllers/employee.controller.ts#L79)*

**Parameters:**

Name | Type |
------ | ------ |
`id` | number |
`employee` | [Employee](employee.md) |

**Returns:** *Promise‹[EntityResponse](entityresponse.md)‹››*

___

###  remove

▸ **remove**(`id`: number): *Promise‹[BooleanResponse](booleanresponse.md)‹››*

*Defined in [src/app/controllers/employee.controller.ts:91](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/controllers/employee.controller.ts#L91)*

**Parameters:**

Name | Type |
------ | ------ |
`id` | number |

**Returns:** *Promise‹[BooleanResponse](booleanresponse.md)‹››*
