[fullstack-test-server - v1.0.0](../README) › [Globals](../globals) › [Database](database)

# Class: Database

## Hierarchy

- **Database**

## Implements

- [IDatabase](../interfaces/idatabase)

## Index

### Properties

- [connection](database#private-connection)
- [logger](database#private-logger)

### Methods

- [connect](database#connect)
- [disconnect](database#disconnect)
- [dropDatabase](database#dropdatabase)
- [executeSQL](database#executesql)
- [mock](database#mock)
- [reset](database#reset)
- [runMigrations](database#runmigrations)

### Object literals

- [connectionOptions](database#private-connectionoptions)

## Properties

### `Private` connection

• **connection**: _Connection_

_Defined in [src/database/database.ts:36](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L36)_

---

### `Private` logger

• **logger**: _[IServerLogger](../interfaces/iserverlogger)_

_Defined in [src/database/database.ts:35](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L35)_

## Methods

### connect

▸ **connect**(): _Promise‹Connection›_

_Implementation of [IDatabase](../interfaces/idatabase)_

_Defined in [src/database/database.ts:55](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L55)_

**Returns:** _Promise‹Connection›_

---

### disconnect

▸ **disconnect**(): _Promise‹void›_

_Implementation of [IDatabase](../interfaces/idatabase)_

_Defined in [src/database/database.ts:75](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L75)_

**Returns:** _Promise‹void›_

---

### dropDatabase

▸ **dropDatabase**(): _Promise‹void›_

_Implementation of [IDatabase](../interfaces/idatabase)_

_Defined in [src/database/database.ts:94](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L94)_

**Returns:** _Promise‹void›_

---

### executeSQL

▸ **executeSQL**(`sql`: string, ...`params`: any[]): _Promise‹any›_

_Implementation of [IDatabase](../interfaces/idatabase)_

_Defined in [src/database/database.ts:81](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L81)_

**Parameters:**

| Name        | Type   |
| ----------- | ------ |
| `sql`       | string |
| `...params` | any[]  |

**Returns:** _Promise‹any›_

---

### mock

▸ **mock**(): _Promise‹void›_

_Defined in [src/database/database.ts:98](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L98)_

**Returns:** _Promise‹void›_

---

### reset

▸ **reset**(): _Promise‹void›_

_Implementation of [IDatabase](../interfaces/idatabase)_

_Defined in [src/database/database.ts:85](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L85)_

**Returns:** _Promise‹void›_

---

### runMigrations

▸ **runMigrations**(): _Promise‹void›_

_Implementation of [IDatabase](../interfaces/idatabase)_

_Defined in [src/database/database.ts:90](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L90)_

**Returns:** _Promise‹void›_

## Object literals

### `Private` connectionOptions

### ▪ **connectionOptions**: _object_

_Defined in [src/database/database.ts:37](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L37)_

### database

• **database**: _any_ = DatabaseEnv.MYSQL_DATABASE

_Defined in [src/database/database.ts:43](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L43)_

### entities

• **entities**: _[Department](department) | [Employee](employee)[]_ = [Department, Employee]

_Defined in [src/database/database.ts:44](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L44)_

### host

• **host**: _any_ = DatabaseEnv.MYSQL_HOSTNAME

_Defined in [src/database/database.ts:39](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L39)_

### logger

• **logger**: _[DatabaseLogger](databaselogger)‹›_ = new DatabaseLogger()

_Defined in [src/database/database.ts:46](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L46)_

### migrations

• **migrations**: _[InitialSchema1584700446988](initialschema1584700446988)[]_ = [InitialSchema1584700446988, InitialSeed1584700453128]

_Defined in [src/database/database.ts:47](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L47)_

### migrationsRun

• **migrationsRun**: _true_ = true

_Defined in [src/database/database.ts:48](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L48)_

### password

• **password**: _any_ = DatabaseEnv.MYSQL_PASSWORD

_Defined in [src/database/database.ts:42](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L42)_

### port

• **port**: _number_ = Number(DatabaseEnv.MYSQL_PORT)

_Defined in [src/database/database.ts:40](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L40)_

### synchronize

• **synchronize**: _false_ = false

_Defined in [src/database/database.ts:45](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L45)_

### type

• **type**: _"mysql"_ = "mysql"

_Defined in [src/database/database.ts:38](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L38)_

### username

• **username**: _any_ = DatabaseEnv.MYSQL_USER

_Defined in [src/database/database.ts:41](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L41)_

▪ **cli**: _object_

_Defined in [src/database/database.ts:49](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L49)_

- **entitiesDir**: _string_ = "src/database/entities"

- **migrationsDir**: _string_ = `src/database/migrations`
