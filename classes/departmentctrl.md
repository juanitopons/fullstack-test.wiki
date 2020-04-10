[fullstack-test-server - v1.0.0](../README.md) › [Globals](../globals.md) › [DepartmentCtrl](departmentctrl.md)

# Class: DepartmentCtrl

## Hierarchy

* **DepartmentCtrl**

## Index

### Constructors

* [constructor](departmentctrl.md#constructor)

### Properties

* [departmentService](departmentctrl.md#private-departmentservice)

### Methods

* [checkRelations](departmentctrl.md#private-checkrelations)
* [getAll](departmentctrl.md#getall)
* [getOne](departmentctrl.md#getone)
* [post](departmentctrl.md#post)
* [put](departmentctrl.md#put)
* [remove](departmentctrl.md#remove)

## Constructors

###  constructor

\+ **new DepartmentCtrl**(`departmentService`: [DepartmentService](departmentservice.md)): *[DepartmentCtrl](departmentctrl.md)*

*Defined in [src/app/controllers/department.controller.ts:29](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/controllers/department.controller.ts#L29)*

**Parameters:**

Name | Type |
------ | ------ |
`departmentService` | [DepartmentService](departmentservice.md) |

**Returns:** *[DepartmentCtrl](departmentctrl.md)*

## Properties

### `Private` departmentService

• **departmentService**: *[DepartmentService](departmentservice.md)*

*Defined in [src/app/controllers/department.controller.ts:30](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/controllers/department.controller.ts#L30)*

## Methods

### `Private` checkRelations

▸ **checkRelations**(`department`: [Department](department.md), `options`: [IEntityCheckRelatonOptions](../interfaces/ientitycheckrelatonoptions.md)): *Promise‹void›*

*Defined in [src/app/controllers/department.controller.ts:96](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/controllers/department.controller.ts#L96)*

**Parameters:**

Name | Type | Default |
------ | ------ | ------ |
`department` | [Department](department.md) | - |
`options` | [IEntityCheckRelatonOptions](../interfaces/ientitycheckrelatonoptions.md) | ENTITY_CHECK_REL_OPS |

**Returns:** *Promise‹void›*

___

###  getAll

▸ **getAll**(`options`: [IQueryOptions](../interfaces/iqueryoptions.md)): *Promise‹[EntityResponse](entityresponse.md)›*

*Defined in [src/app/controllers/department.controller.ts:34](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/controllers/department.controller.ts#L34)*

**Parameters:**

Name | Type |
------ | ------ |
`options` | [IQueryOptions](../interfaces/iqueryoptions.md) |

**Returns:** *Promise‹[EntityResponse](entityresponse.md)›*

___

###  getOne

▸ **getOne**(`id`: number): *Promise‹[EntityResponse](entityresponse.md)›*

*Defined in [src/app/controllers/department.controller.ts:55](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/controllers/department.controller.ts#L55)*

**Parameters:**

Name | Type |
------ | ------ |
`id` | number |

**Returns:** *Promise‹[EntityResponse](entityresponse.md)›*

___

###  post

▸ **post**(`department`: [Department](department.md)): *Promise‹[EntityResponse](entityresponse.md)‹››*

*Defined in [src/app/controllers/department.controller.ts:62](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/controllers/department.controller.ts#L62)*

**Parameters:**

Name | Type |
------ | ------ |
`department` | [Department](department.md) |

**Returns:** *Promise‹[EntityResponse](entityresponse.md)‹››*

___

###  put

▸ **put**(`id`: number, `department`: [Department](department.md)): *Promise‹[EntityResponse](entityresponse.md)‹››*

*Defined in [src/app/controllers/department.controller.ts:74](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/controllers/department.controller.ts#L74)*

**Parameters:**

Name | Type |
------ | ------ |
`id` | number |
`department` | [Department](department.md) |

**Returns:** *Promise‹[EntityResponse](entityresponse.md)‹››*

___

###  remove

▸ **remove**(`id`: number): *Promise‹[BooleanResponse](booleanresponse.md)‹››*

*Defined in [src/app/controllers/department.controller.ts:86](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/controllers/department.controller.ts#L86)*

**Parameters:**

Name | Type |
------ | ------ |
`id` | number |

**Returns:** *Promise‹[BooleanResponse](booleanresponse.md)‹››*
