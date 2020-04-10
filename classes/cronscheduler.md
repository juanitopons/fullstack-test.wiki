[fullstack-test-server - v1.0.0](../README.md) › [Globals](../globals.md) › [CronScheduler](cronscheduler.md)

# Class: CronScheduler

## Hierarchy

* **CronScheduler**

## Index

### Properties

* [cronJobs](cronscheduler.md#private-cronjobs)
* [jobsConfig](cronscheduler.md#private-jobsconfig)
* [logger](cronscheduler.md#private-logger)
* [scheduled](cronscheduler.md#private-scheduled)

### Methods

* [createJobs](cronscheduler.md#private-createjobs)
* [schedule](cronscheduler.md#schedule)
* [start](cronscheduler.md#private-start)
* [stop](cronscheduler.md#private-stop)
* [unschedule](cronscheduler.md#unschedule)

## Properties

### `Private` cronJobs

• **cronJobs**: *[CustomCronJob](customcronjob.md)[]* = []

*Defined in [src/cron.ts:14](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/cron.ts#L14)*

___

### `Private` jobsConfig

• **jobsConfig**: *[ICustomCronJobParams](../interfaces/icustomcronjobparams.md)[]* = cronJobs

*Defined in [src/cron.ts:13](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/cron.ts#L13)*

___

### `Private` logger

• **logger**: *[IServerLogger](../interfaces/iserverlogger.md)*

*Defined in [src/cron.ts:11](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/cron.ts#L11)*

___

### `Private` scheduled

• **scheduled**: *boolean* = false

*Defined in [src/cron.ts:12](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/cron.ts#L12)*

## Methods

### `Private` createJobs

▸ **createJobs**(): *void*

*Defined in [src/cron.ts:31](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/cron.ts#L31)*

**Returns:** *void*

___

###  schedule

▸ **schedule**(): *void*

*Defined in [src/cron.ts:16](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/cron.ts#L16)*

**Returns:** *void*

___

### `Private` start

▸ **start**(): *void*

*Defined in [src/cron.ts:46](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/cron.ts#L46)*

**Returns:** *void*

___

### `Private` stop

▸ **stop**(): *void*

*Defined in [src/cron.ts:37](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/cron.ts#L37)*

**Returns:** *void*

___

###  unschedule

▸ **unschedule**(): *void*

*Defined in [src/cron.ts:25](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/cron.ts#L25)*

**Returns:** *void*
