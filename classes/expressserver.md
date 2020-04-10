[fullstack-test-server - v1.0.0](../README) › [Globals](../globals) › [ExpressServer](expressserver)

# Class: ExpressServer

## Hierarchy

- **ExpressServer**

## Index

### Properties

- [app](expressserver#private-app)
- [cronScheduler](expressserver#private-cronscheduler)
- [database](expressserver#private-database)
- [logger](expressserver#logger)
- [port](expressserver#port)

### Methods

- [config](expressserver#private-config)
- [connectDB](expressserver#private-connectdb)
- [cron](expressserver#private-cron)
- [getApp](expressserver#getapp)
- [getDatabase](expressserver#getdatabase)
- [loadAppender](expressserver#private-loadappender)
- [loadLogAppenders](expressserver#private-loadlogappenders)
- [router](expressserver#private-router)
- [start](expressserver#start)

## Properties

### `Private` app

• **app**: _express.Express_ = express()

_Defined in [src/express.ts:36](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/express.ts#L36)_

---

### `Private` cronScheduler

• **cronScheduler**: _[CronScheduler](cronscheduler)_

_Defined in [src/express.ts:43](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/express.ts#L43)_

---

### `Private` database

• **database**: _[Database](database)_

_Defined in [src/express.ts:41](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/express.ts#L41)_

---

### logger

• **logger**: _[IServerLogger](../interfaces/iserverlogger)_

_Defined in [src/express.ts:39](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/express.ts#L39)_

---

### port

• **port**: _string_ = process.env.SERVER_INTERNAL_PORT

_Defined in [src/express.ts:35](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/express.ts#L35)_

## Methods

### `Private` config

▸ **config**(): _void_

_Defined in [src/express.ts:69](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/express.ts#L69)_

**Returns:** _void_

---

### `Private` connectDB

▸ **connectDB**(): _Promise‹Connection›_

_Defined in [src/express.ts:65](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/express.ts#L65)_

**Returns:** _Promise‹Connection›_

---

### `Private` cron

▸ **cron**(): _void_

_Defined in [src/express.ts:110](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/express.ts#L110)_

**Returns:** _void_

---

### getApp

▸ **getApp**(): _Express‹›_

_Defined in [src/express.ts:114](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/express.ts#L114)_

**Returns:** _Express‹›_

---

### getDatabase

▸ **getDatabase**(): _[Database](database)‹›_

_Defined in [src/express.ts:118](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/express.ts#L118)_

**Returns:** _[Database](database)‹›_

---

### `Private` loadAppender

▸ **loadAppender**(`appender`: any): _void_

_Defined in [src/express.ts:78](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/express.ts#L78)_

**Parameters:**

| Name       | Type |
| ---------- | ---- |
| `appender` | any  |

**Returns:** _void_

---

### `Private` loadLogAppenders

▸ **loadLogAppenders**(`logAppenders`: any): _void_

_Defined in [src/express.ts:82](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/express.ts#L82)_

**Parameters:**

| Name           | Type |
| -------------- | ---- |
| `logAppenders` | any  |

**Returns:** _void_

---

### `Private` router

▸ **router**(): _void_

_Defined in [src/express.ts:88](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/express.ts#L88)_

**Returns:** _void_

---

### start

▸ **start**(): _Promise‹express.Express›_

_Defined in [src/express.ts:51](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/express.ts#L51)_

**`memberof`** ExpressServer

**Returns:** _Promise‹express.Express›_
