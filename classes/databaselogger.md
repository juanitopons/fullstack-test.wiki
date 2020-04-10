[fullstack-test-server - v1.0.0](../README.md) › [Globals](../globals.md) › [DatabaseLogger](databaselogger.md)

# Class: DatabaseLogger

## Hierarchy

* **DatabaseLogger**

## Implements

* Logger

## Index

### Properties

* [logger](databaselogger.md#private-logger)

### Methods

* [log](databaselogger.md#log)
* [logMigration](databaselogger.md#logmigration)
* [logQuery](databaselogger.md#logquery)
* [logQueryError](databaselogger.md#logqueryerror)
* [logQuerySlow](databaselogger.md#logqueryslow)
* [logSchemaBuild](databaselogger.md#logschemabuild)

## Properties

### `Private` logger

• **logger**: *[IServerLogger](../interfaces/iserverlogger.md)* = getLogger()

*Defined in [src/database/database.logger.ts:10](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.logger.ts#L10)*

## Methods

###  log

▸ **log**(`level`: "warn" | "info" | "log", `message`: any, `queryRunner?`: QueryRunner): *void*

*Defined in [src/database/database.logger.ts:64](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.logger.ts#L64)*

**Parameters:**

Name | Type |
------ | ------ |
`level` | "warn" &#124; "info" &#124; "log" |
`message` | any |
`queryRunner?` | QueryRunner |

**Returns:** *void*

___

###  logMigration

▸ **logMigration**(`message`: string, `queryRunner?`: QueryRunner): *void*

*Defined in [src/database/database.logger.ts:61](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.logger.ts#L61)*

**Parameters:**

Name | Type |
------ | ------ |
`message` | string |
`queryRunner?` | QueryRunner |

**Returns:** *void*

___

###  logQuery

▸ **logQuery**(`query`: string, `parameters?`: any[], `queryRunner?`: QueryRunner): *void*

*Defined in [src/database/database.logger.ts:12](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.logger.ts#L12)*

**Parameters:**

Name | Type |
------ | ------ |
`query` | string |
`parameters?` | any[] |
`queryRunner?` | QueryRunner |

**Returns:** *void*

___

###  logQueryError

▸ **logQueryError**(`error`: string, `query`: string, `parameters?`: any[], `queryRunner?`: QueryRunner): *void*

*Defined in [src/database/database.logger.ts:30](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.logger.ts#L30)*

**Parameters:**

Name | Type |
------ | ------ |
`error` | string |
`query` | string |
`parameters?` | any[] |
`queryRunner?` | QueryRunner |

**Returns:** *void*

___

###  logQuerySlow

▸ **logQuerySlow**(`time`: number, `query`: string, `parameters?`: any[], `queryRunner?`: QueryRunner): *void*

*Defined in [src/database/database.logger.ts:44](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.logger.ts#L44)*

**Parameters:**

Name | Type |
------ | ------ |
`time` | number |
`query` | string |
`parameters?` | any[] |
`queryRunner?` | QueryRunner |

**Returns:** *void*

___

###  logSchemaBuild

▸ **logSchemaBuild**(`message`: string, `queryRunner?`: QueryRunner): *void*

*Defined in [src/database/database.logger.ts:58](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.logger.ts#L58)*

**Parameters:**

Name | Type |
------ | ------ |
`message` | string |
`queryRunner?` | QueryRunner |

**Returns:** *void*
