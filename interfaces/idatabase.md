[fullstack-test-server - v1.0.0](../README.md) › [Globals](../globals.md) › [IDatabase](idatabase.md)

# Interface: IDatabase

## Hierarchy

* **IDatabase**

## Implemented by

* [Database](../classes/database.md)

## Index

### Methods

* [connect](idatabase.md#connect)
* [disconnect](idatabase.md#disconnect)
* [dropDatabase](idatabase.md#dropdatabase)
* [executeSQL](idatabase.md#executesql)
* [reset](idatabase.md#reset)
* [runMigrations](idatabase.md#runmigrations)

## Methods

###  connect

▸ **connect**(): *Promise‹Connection›*

*Defined in [src/database/database.ts:16](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L16)*

**Returns:** *Promise‹Connection›*

___

###  disconnect

▸ **disconnect**(): *Promise‹void›*

*Defined in [src/database/database.ts:17](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L17)*

**Returns:** *Promise‹void›*

___

###  dropDatabase

▸ **dropDatabase**(): *any*

*Defined in [src/database/database.ts:21](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L21)*

**Returns:** *any*

___

###  executeSQL

▸ **executeSQL**(`sql`: string, ...`params`: any[]): *Promise‹any›*

*Defined in [src/database/database.ts:18](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L18)*

**Parameters:**

Name | Type |
------ | ------ |
`sql` | string |
`...params` | any[] |

**Returns:** *Promise‹any›*

___

###  reset

▸ **reset**(): *any*

*Defined in [src/database/database.ts:19](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L19)*

**Returns:** *any*

___

###  runMigrations

▸ **runMigrations**(): *any*

*Defined in [src/database/database.ts:20](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L20)*

**Returns:** *any*
