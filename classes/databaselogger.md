[fullstack-test-server - v1.0.0](../README) › [Globals](../globals) › [DatabaseLogger](databaselogger)

# Class: DatabaseLogger

## Hierarchy

- **DatabaseLogger**

## Implements

- Logger

## Index

### Properties

- [logger](databaselogger#private-logger)

### Methods

- [log](databaselogger#log)
- [logMigration](databaselogger#logmigration)
- [logQuery](databaselogger#logquery)
- [logQueryError](databaselogger#logqueryerror)
- [logQuerySlow](databaselogger#logqueryslow)
- [logSchemaBuild](databaselogger#logschemabuild)

## Properties

### `Private` logger

• **logger**: _[IServerLogger](../interfaces/iserverlogger)_ = getLogger()

_Defined in [src/database/database.logger.ts:10](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.logger.ts#L10)_

## Methods

### log

▸ **log**(`level`: "warn" | "info" | "log", `message`: any, `queryRunner?`: QueryRunner): _void_

_Defined in [src/database/database.logger.ts:64](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.logger.ts#L64)_

**Parameters:**

| Name           | Type                              |
| -------------- | --------------------------------- |
| `level`        | "warn" &#124; "info" &#124; "log" |
| `message`      | any                               |
| `queryRunner?` | QueryRunner                       |

**Returns:** _void_

---

### logMigration

▸ **logMigration**(`message`: string, `queryRunner?`: QueryRunner): _void_

_Defined in [src/database/database.logger.ts:61](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.logger.ts#L61)_

**Parameters:**

| Name           | Type        |
| -------------- | ----------- |
| `message`      | string      |
| `queryRunner?` | QueryRunner |

**Returns:** _void_

---

### logQuery

▸ **logQuery**(`query`: string, `parameters?`: any[], `queryRunner?`: QueryRunner): _void_

_Defined in [src/database/database.logger.ts:12](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.logger.ts#L12)_

**Parameters:**

| Name           | Type        |
| -------------- | ----------- |
| `query`        | string      |
| `parameters?`  | any[]       |
| `queryRunner?` | QueryRunner |

**Returns:** _void_

---

### logQueryError

▸ **logQueryError**(`error`: string, `query`: string, `parameters?`: any[], `queryRunner?`: QueryRunner): _void_

_Defined in [src/database/database.logger.ts:30](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.logger.ts#L30)_

**Parameters:**

| Name           | Type        |
| -------------- | ----------- |
| `error`        | string      |
| `query`        | string      |
| `parameters?`  | any[]       |
| `queryRunner?` | QueryRunner |

**Returns:** _void_

---

### logQuerySlow

▸ **logQuerySlow**(`time`: number, `query`: string, `parameters?`: any[], `queryRunner?`: QueryRunner): _void_

_Defined in [src/database/database.logger.ts:44](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.logger.ts#L44)_

**Parameters:**

| Name           | Type        |
| -------------- | ----------- |
| `time`         | number      |
| `query`        | string      |
| `parameters?`  | any[]       |
| `queryRunner?` | QueryRunner |

**Returns:** _void_

---

### logSchemaBuild

▸ **logSchemaBuild**(`message`: string, `queryRunner?`: QueryRunner): _void_

_Defined in [src/database/database.logger.ts:58](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.logger.ts#L58)_

**Parameters:**

| Name           | Type        |
| -------------- | ----------- |
| `message`      | string      |
| `queryRunner?` | QueryRunner |

**Returns:** _void_
