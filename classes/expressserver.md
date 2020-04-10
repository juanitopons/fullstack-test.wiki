[fullstack-test-server - v1.0.0](../README.md) › [Globals](../globals.md) › [ExpressServer](expressserver.md)

# Class: ExpressServer

## Hierarchy

* **ExpressServer**

## Index

### Properties

* [app](expressserver.md#private-app)
* [cronScheduler](expressserver.md#private-cronscheduler)
* [database](expressserver.md#private-database)
* [logger](expressserver.md#logger)
* [port](expressserver.md#port)

### Methods

* [config](expressserver.md#private-config)
* [connectDB](expressserver.md#private-connectdb)
* [cron](expressserver.md#private-cron)
* [getApp](expressserver.md#getapp)
* [getDatabase](expressserver.md#getdatabase)
* [loadAppender](expressserver.md#private-loadappender)
* [loadLogAppenders](expressserver.md#private-loadlogappenders)
* [router](expressserver.md#private-router)
* [start](expressserver.md#start)

## Properties

### `Private` app

• **app**: *express.Express* = express()

*Defined in [src/express.ts:36](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/express.ts#L36)*

___

### `Private` cronScheduler

• **cronScheduler**: *[CronScheduler](cronscheduler.md)*

*Defined in [src/express.ts:43](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/express.ts#L43)*

___

### `Private` database

• **database**: *[Database](database.md)*

*Defined in [src/express.ts:41](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/express.ts#L41)*

___

###  logger

• **logger**: *[IServerLogger](../interfaces/iserverlogger.md)*

*Defined in [src/express.ts:39](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/express.ts#L39)*

___

###  port

• **port**: *string* = process.env.SERVER_INTERNAL_PORT

*Defined in [src/express.ts:35](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/express.ts#L35)*

## Methods

### `Private` config

▸ **config**(): *void*

*Defined in [src/express.ts:69](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/express.ts#L69)*

**Returns:** *void*

___

### `Private` connectDB

▸ **connectDB**(): *Promise‹Connection›*

*Defined in [src/express.ts:65](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/express.ts#L65)*

**Returns:** *Promise‹Connection›*

___

### `Private` cron

▸ **cron**(): *void*

*Defined in [src/express.ts:110](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/express.ts#L110)*

**Returns:** *void*

___

###  getApp

▸ **getApp**(): *Express‹›*

*Defined in [src/express.ts:114](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/express.ts#L114)*

**Returns:** *Express‹›*

___

###  getDatabase

▸ **getDatabase**(): *[Database](database.md)‹›*

*Defined in [src/express.ts:118](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/express.ts#L118)*

**Returns:** *[Database](database.md)‹›*

___

### `Private` loadAppender

▸ **loadAppender**(`appender`: any): *void*

*Defined in [src/express.ts:78](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/express.ts#L78)*

**Parameters:**

Name | Type |
------ | ------ |
`appender` | any |

**Returns:** *void*

___

### `Private` loadLogAppenders

▸ **loadLogAppenders**(`logAppenders`: any): *void*

*Defined in [src/express.ts:82](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/express.ts#L82)*

**Parameters:**

Name | Type |
------ | ------ |
`logAppenders` | any |

**Returns:** *void*

___

### `Private` router

▸ **router**(): *void*

*Defined in [src/express.ts:88](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/express.ts#L88)*

**Returns:** *void*

___

###  start

▸ **start**(): *Promise‹express.Express›*

*Defined in [src/express.ts:51](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/express.ts#L51)*

**`memberof`** ExpressServer

**Returns:** *Promise‹express.Express›*
