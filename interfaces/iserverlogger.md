[fullstack-test-server - v1.0.0](../README.md) › [Globals](../globals.md) › [IServerLogger](iserverlogger.md)

# Interface: IServerLogger

## Hierarchy

* **IServerLogger**

## Implemented by

* [ServerLogger](../classes/serverlogger.md)

## Index

### Methods

* [cron](iserverlogger.md#cron)
* [db](iserverlogger.md#db)
* [debug](iserverlogger.md#debug)
* [error](iserverlogger.md#error)
* [info](iserverlogger.md#info)
* [warn](iserverlogger.md#warn)

## Methods

###  cron

▸ **cron**(`cronJobParams`: [ICustomCronJobParams](icustomcronjobparams.md), `message`: string, ...`args`: any[]): *void*

*Defined in [src/helpers/logger.ts:89](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L89)*

**Parameters:**

Name | Type |
------ | ------ |
`cronJobParams` | [ICustomCronJobParams](icustomcronjobparams.md) |
`message` | string |
`...args` | any[] |

**Returns:** *void*

___

###  db

▸ **db**(`message`: any, ...`args`: any[]): *void*

*Defined in [src/helpers/logger.ts:94](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L94)*

**Parameters:**

Name | Type |
------ | ------ |
`message` | any |
`...args` | any[] |

**Returns:** *void*

___

###  debug

▸ **debug**(`message`: any, ...`args`: any[]): *void*

*Defined in [src/helpers/logger.ts:96](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L96)*

**Parameters:**

Name | Type |
------ | ------ |
`message` | any |
`...args` | any[] |

**Returns:** *void*

___

###  error

▸ **error**(`message`: any, ...`args`: any[]): *void*

*Defined in [src/helpers/logger.ts:98](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L98)*

**Parameters:**

Name | Type |
------ | ------ |
`message` | any |
`...args` | any[] |

**Returns:** *void*

___

###  info

▸ **info**(`message`: any, ...`args`: any[]): *void*

*Defined in [src/helpers/logger.ts:95](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L95)*

**Parameters:**

Name | Type |
------ | ------ |
`message` | any |
`...args` | any[] |

**Returns:** *void*

___

###  warn

▸ **warn**(`message`: any, ...`args`: any[]): *void*

*Defined in [src/helpers/logger.ts:97](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L97)*

**Parameters:**

Name | Type |
------ | ------ |
`message` | any |
`...args` | any[] |

**Returns:** *void*
