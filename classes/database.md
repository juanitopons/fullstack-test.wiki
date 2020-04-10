[fullstack-test-server - v1.0.0](../README.md) › [Globals](../globals.md) › [Database](database.md)

# Class: Database

## Hierarchy

* **Database**

## Implements

* [IDatabase](../interfaces/idatabase.md)

## Index

### Properties

* [connection](database.md#private-connection)
* [logger](database.md#private-logger)

### Methods

* [connect](database.md#connect)
* [disconnect](database.md#disconnect)
* [dropDatabase](database.md#dropdatabase)
* [executeSQL](database.md#executesql)
* [mock](database.md#mock)
* [reset](database.md#reset)
* [runMigrations](database.md#runmigrations)

### Object literals

* [connectionOptions](database.md#private-connectionoptions)

## Properties

### `Private` connection

• **connection**: *Connection*

*Defined in [src/database/database.ts:36](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L36)*

___

### `Private` logger

• **logger**: *[IServerLogger](../interfaces/iserverlogger.md)*

*Defined in [src/database/database.ts:35](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L35)*

## Methods

###  connect

▸ **connect**(): *Promise‹Connection›*

*Implementation of [IDatabase](../interfaces/idatabase.md)*

*Defined in [src/database/database.ts:55](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L55)*

**Returns:** *Promise‹Connection›*

___

###  disconnect

▸ **disconnect**(): *Promise‹void›*

*Implementation of [IDatabase](../interfaces/idatabase.md)*

*Defined in [src/database/database.ts:75](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L75)*

**Returns:** *Promise‹void›*

___

###  dropDatabase

▸ **dropDatabase**(): *Promise‹void›*

*Implementation of [IDatabase](../interfaces/idatabase.md)*

*Defined in [src/database/database.ts:94](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L94)*

**Returns:** *Promise‹void›*

___

###  executeSQL

▸ **executeSQL**(`sql`: string, ...`params`: any[]): *Promise‹any›*

*Implementation of [IDatabase](../interfaces/idatabase.md)*

*Defined in [src/database/database.ts:81](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L81)*

**Parameters:**

Name | Type |
------ | ------ |
`sql` | string |
`...params` | any[] |

**Returns:** *Promise‹any›*

___

###  mock

▸ **mock**(): *Promise‹void›*

*Defined in [src/database/database.ts:98](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L98)*

**Returns:** *Promise‹void›*

___

###  reset

▸ **reset**(): *Promise‹void›*

*Implementation of [IDatabase](../interfaces/idatabase.md)*

*Defined in [src/database/database.ts:85](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L85)*

**Returns:** *Promise‹void›*

___

###  runMigrations

▸ **runMigrations**(): *Promise‹void›*

*Implementation of [IDatabase](../interfaces/idatabase.md)*

*Defined in [src/database/database.ts:90](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L90)*

**Returns:** *Promise‹void›*

## Object literals

### `Private` connectionOptions

### ▪ **connectionOptions**: *object*

*Defined in [src/database/database.ts:37](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L37)*

###  database

• **database**: *any* = DatabaseEnv.MYSQL_DATABASE

*Defined in [src/database/database.ts:43](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L43)*

###  entities

• **entities**: *[Department](department.md) | [Employee](employee.md)[]* = [Department, Employee]

*Defined in [src/database/database.ts:44](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L44)*

###  host

• **host**: *any* = DatabaseEnv.MYSQL_HOSTNAME

*Defined in [src/database/database.ts:39](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L39)*

###  logger

• **logger**: *[DatabaseLogger](databaselogger.md)‹›* = new DatabaseLogger()

*Defined in [src/database/database.ts:46](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L46)*

###  migrations

• **migrations**: *[InitialSchema1584700446988](initialschema1584700446988.md)[]* = [InitialSchema1584700446988, InitialSeed1584700453128]

*Defined in [src/database/database.ts:47](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L47)*

###  migrationsRun

• **migrationsRun**: *true* = true

*Defined in [src/database/database.ts:48](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L48)*

###  password

• **password**: *any* = DatabaseEnv.MYSQL_PASSWORD

*Defined in [src/database/database.ts:42](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L42)*

###  port

• **port**: *number* = Number(DatabaseEnv.MYSQL_PORT)

*Defined in [src/database/database.ts:40](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L40)*

###  synchronize

• **synchronize**: *false* = false

*Defined in [src/database/database.ts:45](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L45)*

###  type

• **type**: *"mysql"* = "mysql"

*Defined in [src/database/database.ts:38](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L38)*

###  username

• **username**: *any* = DatabaseEnv.MYSQL_USER

*Defined in [src/database/database.ts:41](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L41)*

▪ **cli**: *object*

*Defined in [src/database/database.ts:49](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L49)*

* **entitiesDir**: *string* = "src/database/entities"

* **migrationsDir**: *string* = `src/database/migrations`
