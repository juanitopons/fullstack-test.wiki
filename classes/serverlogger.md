[fullstack-test-server - v1.0.0](../README.md) › [Globals](../globals.md) › [ServerLogger](serverlogger.md)

# Class: ServerLogger

## Hierarchy

* **ServerLogger**

## Implements

* [IServerLogger](../interfaces/iserverlogger.md)

## Index

### Constructors

* [constructor](serverlogger.md#constructor)

### Properties

* [logger](serverlogger.md#private-logger)
* [loggerConfig](serverlogger.md#private-loggerconfig)
* [configured](serverlogger.md#static-private-configured)

### Methods

* [config](serverlogger.md#private-config)
* [cron](serverlogger.md#cron)
* [db](serverlogger.md#db)
* [debug](serverlogger.md#debug)
* [error](serverlogger.md#error)
* [getAppenders](serverlogger.md#private-getappenders)
* [getCategoriesConfig](serverlogger.md#private-getcategoriesconfig)
* [getCategoryAppenders](serverlogger.md#private-getcategoryappenders)
* [getCategoryLevel](serverlogger.md#private-getcategorylevel)
* [getConfig](serverlogger.md#private-getconfig)
* [getLevels](serverlogger.md#private-getlevels)
* [info](serverlogger.md#info)
* [init](serverlogger.md#private-init)
* [overrideConsoleLogger](serverlogger.md#private-overrideconsolelogger)
* [setMorganExpressAppender](serverlogger.md#private-setmorganexpressappender)
* [warn](serverlogger.md#warn)
* [getExpressAppenders](serverlogger.md#static-getexpressappenders)

## Constructors

###  constructor

\+ **new ServerLogger**(): *[ServerLogger](serverlogger.md)*

*Defined in [src/helpers/logger.ts:107](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L107)*

**Returns:** *[ServerLogger](serverlogger.md)*

## Properties

### `Private` logger

• **logger**: *Log4jsLogger*

*Defined in [src/helpers/logger.ts:104](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L104)*

___

### `Private` loggerConfig

• **loggerConfig**: *any*

*Defined in [src/helpers/logger.ts:103](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L103)*

___

### `Static` `Private` configured

▪ **configured**: *boolean* = false

*Defined in [src/helpers/logger.ts:107](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L107)*

## Methods

### `Private` config

▸ **config**(): *void*

*Defined in [src/helpers/logger.ts:219](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L219)*

**Returns:** *void*

___

###  cron

▸ **cron**(`cronJobParams`: [ICustomCronJobParams](../interfaces/icustomcronjobparams.md), `message`: string, ...`args`: any[]): *void*

*Implementation of [IServerLogger](../interfaces/iserverlogger.md)*

*Defined in [src/helpers/logger.ts:237](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L237)*

**Parameters:**

Name | Type |
------ | ------ |
`cronJobParams` | [ICustomCronJobParams](../interfaces/icustomcronjobparams.md) |
`message` | string |
`...args` | any[] |

**Returns:** *void*

___

###  db

▸ **db**(`message`: string, ...`args`: any[]): *void*

*Defined in [src/helpers/logger.ts:245](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L245)*

**Parameters:**

Name | Type |
------ | ------ |
`message` | string |
`...args` | any[] |

**Returns:** *void*

___

###  debug

▸ **debug**(`message`: any, ...`args`: any[]): *void*

*Implementation of [IServerLogger](../interfaces/iserverlogger.md)*

*Defined in [src/helpers/logger.ts:227](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L227)*

**Parameters:**

Name | Type |
------ | ------ |
`message` | any |
`...args` | any[] |

**Returns:** *void*

___

###  error

▸ **error**(`message`: any, ...`args`: any[]): *void*

*Implementation of [IServerLogger](../interfaces/iserverlogger.md)*

*Defined in [src/helpers/logger.ts:233](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L233)*

**Parameters:**

Name | Type |
------ | ------ |
`message` | any |
`...args` | any[] |

**Returns:** *void*

___

### `Private` getAppenders

▸ **getAppenders**(): *object*

*Defined in [src/helpers/logger.ts:181](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L181)*

**Returns:** *object*

* **console**(): *object*

  * **type**: *string* = "stdout"

  * ### **layout**: *object*

    * **type**: *string* = "colored"

* **dateFile**(): *object*

  * **compress**: *boolean* = true

  * **daysToKeep**: *number* = 14

  * **filename**: *string* = LOGGER_FILES_PATH

  * **keepFileExt**: *boolean* = true

  * **type**: *string* = "dateFile"

  * ### **layout**: *object*

    * **type**: *string* = "basic"

___

### `Private` getCategoriesConfig

▸ **getCategoriesConfig**(): *object*

*Defined in [src/helpers/logger.ts:193](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L193)*

**Returns:** *object*

___

### `Private` getCategoryAppenders

▸ **getCategoryAppenders**(`env?`: any): *string[]*

*Defined in [src/helpers/logger.ts:185](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L185)*

**Parameters:**

Name | Type |
------ | ------ |
`env?` | any |

**Returns:** *string[]*

___

### `Private` getCategoryLevel

▸ **getCategoryLevel**(`env?`: any): *string*

*Defined in [src/helpers/logger.ts:189](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L189)*

**Parameters:**

Name | Type |
------ | ------ |
`env?` | any |

**Returns:** *string*

___

### `Private` getConfig

▸ **getConfig**(): *any*

*Defined in [src/helpers/logger.ts:209](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L209)*

**Returns:** *any*

___

### `Private` getLevels

▸ **getLevels**(): *object*

*Defined in [src/helpers/logger.ts:205](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L205)*

**Returns:** *object*

* **__computed**(): *object*

  * **colour**: *string* = "cyan"

  * **value**: *number* = 200001

___

###  info

▸ **info**(`message`: any, ...`args`: any[]): *void*

*Implementation of [IServerLogger](../interfaces/iserverlogger.md)*

*Defined in [src/helpers/logger.ts:224](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L224)*

**Parameters:**

Name | Type |
------ | ------ |
`message` | any |
`...args` | any[] |

**Returns:** *void*

___

### `Private` init

▸ **init**(): *void*

*Defined in [src/helpers/logger.ts:166](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L166)*

**Returns:** *void*

___

### `Private` overrideConsoleLogger

▸ **overrideConsoleLogger**(): *void*

*Defined in [src/helpers/logger.ts:126](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L126)*

**Returns:** *void*

___

### `Private` setMorganExpressAppender

▸ **setMorganExpressAppender**(): *void*

*Defined in [src/helpers/logger.ts:113](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L113)*

**Returns:** *void*

___

###  warn

▸ **warn**(`message`: any, ...`args`: any[]): *void*

*Implementation of [IServerLogger](../interfaces/iserverlogger.md)*

*Defined in [src/helpers/logger.ts:230](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L230)*

**Parameters:**

Name | Type |
------ | ------ |
`message` | any |
`...args` | any[] |

**Returns:** *void*

___

### `Static` getExpressAppenders

▸ **getExpressAppenders**(): *any[]*

*Defined in [src/helpers/logger.ts:177](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L177)*

**Returns:** *any[]*
