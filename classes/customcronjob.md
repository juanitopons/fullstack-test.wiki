[fullstack-test-server - v1.0.0](../README) › [Globals](../globals) › [CustomCronJob](customcronjob)

# Class: CustomCronJob

## Hierarchy

- CronJob

  ↳ **CustomCronJob**

## Index

### Constructors

- [constructor](customcronjob#constructor)

### Properties

- [cronTime](customcronjob#crontime)
- [fireOnTick](customcronjob#fireontick)
- [logger](customcronjob#private-logger)
- [options](customcronjob#options)
- [running](customcronjob#running)
- [started](customcronjob#started)

### Methods

- [addCallback](customcronjob#addcallback)
- [lastDate](customcronjob#lastdate)
- [log](customcronjob#private-log)
- [logOnCreate](customcronjob#private-logoncreate)
- [logOnDestroy](customcronjob#private-logondestroy)
- [logOnTick](customcronjob#private-logontick)
- [nextDate](customcronjob#nextdate)
- [nextDates](customcronjob#nextdates)
- [setTime](customcronjob#settime)
- [start](customcronjob#start)
- [stop](customcronjob#stop)

## Constructors

### constructor

\+ **new CustomCronJob**(`options`: [ICustomCronJobParams](../interfaces/icustomcronjobparams)): _[CustomCronJob](customcronjob)_

_Overrides void_

_Defined in [src/cron.jobs.ts:23](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/cron.jobs.ts#L23)_

**Parameters:**

| Name      | Type                                                       |
| --------- | ---------------------------------------------------------- |
| `options` | [ICustomCronJobParams](../interfaces/icustomcronjobparams) |

**Returns:** _[CustomCronJob](customcronjob)_

## Properties

### cronTime

• **cronTime**: _CronTime_

_Defined in [src/cron.jobs.ts:23](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/cron.jobs.ts#L23)_

---

### fireOnTick

• **fireOnTick**: _Function_ = this.logOnTick(super.fireOnTick)

_Overrides void_

_Defined in [src/cron.jobs.ts:56](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/cron.jobs.ts#L56)_

---

### `Private` logger

• **logger**: _[IServerLogger](../interfaces/iserverlogger)_ = getLogger()

_Defined in [src/cron.jobs.ts:20](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/cron.jobs.ts#L20)_

---

### options

• **options**: _[ICustomCronJobParams](../interfaces/icustomcronjobparams)_

_Defined in [src/cron.jobs.ts:22](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/cron.jobs.ts#L22)_

---

### running

• **running**: _boolean | undefined_

_Inherited from [CustomCronJob](customcronjob).[running](customcronjob#running)_

Defined in node_modules/@types/cron/index.d.ts:83

Return `true` if job is running.

---

### started

• **started**: _boolean_ = false

_Defined in [src/cron.jobs.ts:21](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/cron.jobs.ts#L21)_

## Methods

### addCallback

▸ **addCallback**(`callback`: Function): _void_

_Inherited from [CustomCronJob](customcronjob).[addCallback](customcronjob#addcallback)_

Defined in node_modules/@types/cron/index.d.ts:140

Add another `onTick` function.

**Parameters:**

| Name       | Type     | Description      |
| ---------- | -------- | ---------------- |
| `callback` | Function | Target function. |

**Returns:** _void_

---

### lastDate

▸ **lastDate**(): _Date_

_Inherited from [CustomCronJob](customcronjob).[lastDate](customcronjob#lastdate)_

Defined in node_modules/@types/cron/index.d.ts:124

Tells you the last execution date.

**Returns:** _Date_

---

### `Private` log

▸ **log**(`message`: any): _void_

_Defined in [src/cron.jobs.ts:35](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/cron.jobs.ts#L35)_

**Parameters:**

| Name      | Type |
| --------- | ---- |
| `message` | any  |

**Returns:** _void_

---

### `Private` logOnCreate

▸ **logOnCreate**(): _void_

_Defined in [src/cron.jobs.ts:47](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/cron.jobs.ts#L47)_

**Returns:** _void_

---

### `Private` logOnDestroy

▸ **logOnDestroy**(): _void_

_Defined in [src/cron.jobs.ts:52](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/cron.jobs.ts#L52)_

**Returns:** _void_

---

### `Private` logOnTick

▸ **logOnTick**(`onTick`: Function): _Function_

_Defined in [src/cron.jobs.ts:39](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/cron.jobs.ts#L39)_

**Parameters:**

| Name     | Type     |
| -------- | -------- |
| `onTick` | Function |

**Returns:** _Function_

---

### nextDate

▸ **nextDate**(): _Moment_

_Inherited from [CustomCronJob](customcronjob).[nextDate](customcronjob#nextdate)_

Defined in node_modules/@types/cron/index.d.ts:128

Tells you when a `CronTime` will be run.

**Returns:** _Moment_

---

### nextDates

▸ **nextDates**(): _Moment_

_Inherited from [CustomCronJob](customcronjob).[nextDates](customcronjob#nextdates)_

Defined in node_modules/@types/cron/index.d.ts:129

**Returns:** _Moment_

▸ **nextDates**(`i?`: number): _Moment | Moment[]_

_Inherited from [CustomCronJob](customcronjob).[nextDates](customcronjob#nextdates)_

Defined in node_modules/@types/cron/index.d.ts:135

Tells you when a `CronTime` will be run.

**Parameters:**

| Name | Type   | Description                                                              |
| ---- | ------ | ------------------------------------------------------------------------ |
| `i?` | number | Indicate which turn of run after now. If not given return next run time. |

**Returns:** _Moment | Moment[]_

A `Moment` when the cronTime passed in the constructor is a `Date` or a `Moment` and an array of `Moment` when the cronTime is a string

---

### setTime

▸ **setTime**(`time`: CronTime): _void_

_Inherited from [CustomCronJob](customcronjob).[setTime](customcronjob#settime)_

Defined in node_modules/@types/cron/index.d.ts:120

Change the time for the `CronJob`.

**Parameters:**

| Name   | Type     | Description  |
| ------ | -------- | ------------ |
| `time` | CronTime | Target time. |

**Returns:** _void_

---

### start

▸ **start**(): _void_

_Overrides void_

_Defined in [src/cron.jobs.ts:58](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/cron.jobs.ts#L58)_

**Returns:** _void_

---

### stop

▸ **stop**(): _void_

_Overrides void_

_Defined in [src/cron.jobs.ts:64](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/cron.jobs.ts#L64)_

**Returns:** _void_
