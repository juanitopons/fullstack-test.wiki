[fullstack-test-server - v1.0.0](../README) › [Globals](../globals) › [CronScheduler](cronscheduler)

# Class: CronScheduler

## Hierarchy

- **CronScheduler**

## Index

### Properties

- [cronJobs](cronscheduler#private-cronjobs)
- [jobsConfig](cronscheduler#private-jobsconfig)
- [logger](cronscheduler#private-logger)
- [scheduled](cronscheduler#private-scheduled)

### Methods

- [createJobs](cronscheduler#private-createjobs)
- [schedule](cronscheduler#schedule)
- [start](cronscheduler#private-start)
- [stop](cronscheduler#private-stop)
- [unschedule](cronscheduler#unschedule)

## Properties

### `Private` cronJobs

• **cronJobs**: _[CustomCronJob](customcronjob)[]_ = []

_Defined in [src/cron.ts:14](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/cron.ts#L14)_

---

### `Private` jobsConfig

• **jobsConfig**: _[ICustomCronJobParams](../interfaces/icustomcronjobparams)[]_ = cronJobs

_Defined in [src/cron.ts:13](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/cron.ts#L13)_

---

### `Private` logger

• **logger**: _[IServerLogger](../interfaces/iserverlogger)_

_Defined in [src/cron.ts:11](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/cron.ts#L11)_

---

### `Private` scheduled

• **scheduled**: _boolean_ = false

_Defined in [src/cron.ts:12](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/cron.ts#L12)_

## Methods

### `Private` createJobs

▸ **createJobs**(): _void_

_Defined in [src/cron.ts:31](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/cron.ts#L31)_

**Returns:** _void_

---

### schedule

▸ **schedule**(): _void_

_Defined in [src/cron.ts:16](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/cron.ts#L16)_

**Returns:** _void_

---

### `Private` start

▸ **start**(): _void_

_Defined in [src/cron.ts:46](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/cron.ts#L46)_

**Returns:** _void_

---

### `Private` stop

▸ **stop**(): _void_

_Defined in [src/cron.ts:37](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/cron.ts#L37)_

**Returns:** _void_

---

### unschedule

▸ **unschedule**(): _void_

_Defined in [src/cron.ts:25](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/cron.ts#L25)_

**Returns:** _void_
