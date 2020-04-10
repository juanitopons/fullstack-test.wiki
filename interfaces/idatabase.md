[fullstack-test-server - v1.0.0](../README) › [Globals](../globals) › [IDatabase](idatabase)

# Interface: IDatabase

## Hierarchy

- **IDatabase**

## Implemented by

- [Database](../classes/database)

## Index

### Methods

- [connect](idatabase#connect)
- [disconnect](idatabase#disconnect)
- [dropDatabase](idatabase#dropdatabase)
- [executeSQL](idatabase#executesql)
- [reset](idatabase#reset)
- [runMigrations](idatabase#runmigrations)

## Methods

### connect

▸ **connect**(): _Promise‹Connection›_

_Defined in [src/database/database.ts:16](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L16)_

**Returns:** _Promise‹Connection›_

---

### disconnect

▸ **disconnect**(): _Promise‹void›_

_Defined in [src/database/database.ts:17](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L17)_

**Returns:** _Promise‹void›_

---

### dropDatabase

▸ **dropDatabase**(): _any_

_Defined in [src/database/database.ts:21](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L21)_

**Returns:** _any_

---

### executeSQL

▸ **executeSQL**(`sql`: string, ...`params`: any[]): _Promise‹any›_

_Defined in [src/database/database.ts:18](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L18)_

**Parameters:**

| Name        | Type   |
| ----------- | ------ |
| `sql`       | string |
| `...params` | any[]  |

**Returns:** _Promise‹any›_

---

### reset

▸ **reset**(): _any_

_Defined in [src/database/database.ts:19](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L19)_

**Returns:** _any_

---

### runMigrations

▸ **runMigrations**(): _any_

_Defined in [src/database/database.ts:20](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L20)_

**Returns:** _any_
