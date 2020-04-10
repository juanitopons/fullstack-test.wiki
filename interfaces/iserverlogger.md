[fullstack-test-server - v1.0.0](../README) › [Globals](../globals) › [IServerLogger](iserverlogger)

# Interface: IServerLogger

## Hierarchy

- **IServerLogger**

## Implemented by

- [ServerLogger](../classes/serverlogger)

## Index

### Methods

- [cron](iserverlogger#cron)
- [db](iserverlogger#db)
- [debug](iserverlogger#debug)
- [error](iserverlogger#error)
- [info](iserverlogger#info)
- [warn](iserverlogger#warn)

## Methods

### cron

▸ **cron**(`cronJobParams`: [ICustomCronJobParams](icustomcronjobparams), `message`: string, ...`args`: any[]): _void_

_Defined in [src/helpers/logger.ts:89](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L89)_

**Parameters:**

| Name            | Type                                         |
| --------------- | -------------------------------------------- |
| `cronJobParams` | [ICustomCronJobParams](icustomcronjobparams) |
| `message`       | string                                       |
| `...args`       | any[]                                        |

**Returns:** _void_

---

### db

▸ **db**(`message`: any, ...`args`: any[]): _void_

_Defined in [src/helpers/logger.ts:94](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L94)_

**Parameters:**

| Name      | Type  |
| --------- | ----- |
| `message` | any   |
| `...args` | any[] |

**Returns:** _void_

---

### debug

▸ **debug**(`message`: any, ...`args`: any[]): _void_

_Defined in [src/helpers/logger.ts:96](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L96)_

**Parameters:**

| Name      | Type  |
| --------- | ----- |
| `message` | any   |
| `...args` | any[] |

**Returns:** _void_

---

### error

▸ **error**(`message`: any, ...`args`: any[]): _void_

_Defined in [src/helpers/logger.ts:98](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L98)_

**Parameters:**

| Name      | Type  |
| --------- | ----- |
| `message` | any   |
| `...args` | any[] |

**Returns:** _void_

---

### info

▸ **info**(`message`: any, ...`args`: any[]): _void_

_Defined in [src/helpers/logger.ts:95](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L95)_

**Parameters:**

| Name      | Type  |
| --------- | ----- |
| `message` | any   |
| `...args` | any[] |

**Returns:** _void_

---

### warn

▸ **warn**(`message`: any, ...`args`: any[]): _void_

_Defined in [src/helpers/logger.ts:97](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L97)_

**Parameters:**

| Name      | Type  |
| --------- | ----- |
| `message` | any   |
| `...args` | any[] |

**Returns:** _void_
