[fullstack-test-server - v1.0.0](../README) › [Globals](../globals) › [ServerLogger](serverlogger)

# Class: ServerLogger

## Hierarchy

- **ServerLogger**

## Implements

- [IServerLogger](../interfaces/iserverlogger)

## Index

### Constructors

- [constructor](serverlogger#constructor)

### Properties

- [logger](serverlogger#private-logger)
- [loggerConfig](serverlogger#private-loggerconfig)
- [configured](serverlogger#static-private-configured)

### Methods

- [config](serverlogger#private-config)
- [cron](serverlogger#cron)
- [db](serverlogger#db)
- [debug](serverlogger#debug)
- [error](serverlogger#error)
- [getAppenders](serverlogger#private-getappenders)
- [getCategoriesConfig](serverlogger#private-getcategoriesconfig)
- [getCategoryAppenders](serverlogger#private-getcategoryappenders)
- [getCategoryLevel](serverlogger#private-getcategorylevel)
- [getConfig](serverlogger#private-getconfig)
- [getLevels](serverlogger#private-getlevels)
- [info](serverlogger#info)
- [init](serverlogger#private-init)
- [overrideConsoleLogger](serverlogger#private-overrideconsolelogger)
- [setMorganExpressAppender](serverlogger#private-setmorganexpressappender)
- [warn](serverlogger#warn)
- [getExpressAppenders](serverlogger#static-getexpressappenders)

## Constructors

### constructor

\+ **new ServerLogger**(): _[ServerLogger](serverlogger)_

_Defined in [src/helpers/logger.ts:107](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L107)_

**Returns:** _[ServerLogger](serverlogger)_

## Properties

### `Private` logger

• **logger**: _Log4jsLogger_

_Defined in [src/helpers/logger.ts:104](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L104)_

---

### `Private` loggerConfig

• **loggerConfig**: _any_

_Defined in [src/helpers/logger.ts:103](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L103)_

---

### `Static` `Private` configured

▪ **configured**: _boolean_ = false

_Defined in [src/helpers/logger.ts:107](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L107)_

## Methods

### `Private` config

▸ **config**(): _void_

_Defined in [src/helpers/logger.ts:219](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L219)_

**Returns:** _void_

---

### cron

▸ **cron**(`cronJobParams`: [ICustomCronJobParams](../interfaces/icustomcronjobparams), `message`: string, ...`args`: any[]): _void_

_Implementation of [IServerLogger](../interfaces/iserverlogger)_

_Defined in [src/helpers/logger.ts:237](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L237)_

**Parameters:**

| Name            | Type                                                       |
| --------------- | ---------------------------------------------------------- |
| `cronJobParams` | [ICustomCronJobParams](../interfaces/icustomcronjobparams) |
| `message`       | string                                                     |
| `...args`       | any[]                                                      |

**Returns:** _void_

---

### db

▸ **db**(`message`: string, ...`args`: any[]): _void_

_Defined in [src/helpers/logger.ts:245](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L245)_

**Parameters:**

| Name      | Type   |
| --------- | ------ |
| `message` | string |
| `...args` | any[]  |

**Returns:** _void_

---

### debug

▸ **debug**(`message`: any, ...`args`: any[]): _void_

_Implementation of [IServerLogger](../interfaces/iserverlogger)_

_Defined in [src/helpers/logger.ts:227](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L227)_

**Parameters:**

| Name      | Type  |
| --------- | ----- |
| `message` | any   |
| `...args` | any[] |

**Returns:** _void_

---

### error

▸ **error**(`message`: any, ...`args`: any[]): _void_

_Implementation of [IServerLogger](../interfaces/iserverlogger)_

_Defined in [src/helpers/logger.ts:233](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L233)_

**Parameters:**

| Name      | Type  |
| --------- | ----- |
| `message` | any   |
| `...args` | any[] |

**Returns:** _void_

---

### `Private` getAppenders

▸ **getAppenders**(): _object_

_Defined in [src/helpers/logger.ts:181](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L181)_

**Returns:** _object_

- **console**(): _object_

  - **type**: _string_ = "stdout"

  - ### **layout**: _object_

    - **type**: _string_ = "colored"

- **dateFile**(): _object_

  - **compress**: _boolean_ = true

  - **daysToKeep**: _number_ = 14

  - **filename**: _string_ = LOGGER_FILES_PATH

  - **keepFileExt**: _boolean_ = true

  - **type**: _string_ = "dateFile"

  - ### **layout**: _object_

    - **type**: _string_ = "basic"

---

### `Private` getCategoriesConfig

▸ **getCategoriesConfig**(): _object_

_Defined in [src/helpers/logger.ts:193](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L193)_

**Returns:** _object_

---

### `Private` getCategoryAppenders

▸ **getCategoryAppenders**(`env?`: any): _string[]_

_Defined in [src/helpers/logger.ts:185](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L185)_

**Parameters:**

| Name   | Type |
| ------ | ---- |
| `env?` | any  |

**Returns:** _string[]_

---

### `Private` getCategoryLevel

▸ **getCategoryLevel**(`env?`: any): _string_

_Defined in [src/helpers/logger.ts:189](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L189)_

**Parameters:**

| Name   | Type |
| ------ | ---- |
| `env?` | any  |

**Returns:** _string_

---

### `Private` getConfig

▸ **getConfig**(): _any_

_Defined in [src/helpers/logger.ts:209](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L209)_

**Returns:** _any_

---

### `Private` getLevels

▸ **getLevels**(): _object_

_Defined in [src/helpers/logger.ts:205](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L205)_

**Returns:** _object_

- **\_\_computed**(): _object_

  - **colour**: _string_ = "cyan"

  - **value**: _number_ = 200001

---

### info

▸ **info**(`message`: any, ...`args`: any[]): _void_

_Implementation of [IServerLogger](../interfaces/iserverlogger)_

_Defined in [src/helpers/logger.ts:224](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L224)_

**Parameters:**

| Name      | Type  |
| --------- | ----- |
| `message` | any   |
| `...args` | any[] |

**Returns:** _void_

---

### `Private` init

▸ **init**(): _void_

_Defined in [src/helpers/logger.ts:166](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L166)_

**Returns:** _void_

---

### `Private` overrideConsoleLogger

▸ **overrideConsoleLogger**(): _void_

_Defined in [src/helpers/logger.ts:126](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L126)_

**Returns:** _void_

---

### `Private` setMorganExpressAppender

▸ **setMorganExpressAppender**(): _void_

_Defined in [src/helpers/logger.ts:113](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L113)_

**Returns:** _void_

---

### warn

▸ **warn**(`message`: any, ...`args`: any[]): _void_

_Implementation of [IServerLogger](../interfaces/iserverlogger)_

_Defined in [src/helpers/logger.ts:230](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L230)_

**Parameters:**

| Name      | Type  |
| --------- | ----- |
| `message` | any   |
| `...args` | any[] |

**Returns:** _void_

---

### `Static` getExpressAppenders

▸ **getExpressAppenders**(): _any[]_

_Defined in [src/helpers/logger.ts:177](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L177)_

**Returns:** _any[]_
