[fullstack-test-server - v1.0.0](../README.md) › [Globals](../globals.md) › [CustomCronJob](customcronjob.md)

# Class: CustomCronJob

## Hierarchy

* CronJob

  ↳ **CustomCronJob**

## Index

### Constructors

* [constructor](customcronjob.md#constructor)

### Properties

* [cronTime](customcronjob.md#crontime)
* [fireOnTick](customcronjob.md#fireontick)
* [logger](customcronjob.md#private-logger)
* [options](customcronjob.md#options)
* [running](customcronjob.md#running)
* [started](customcronjob.md#started)

### Methods

* [addCallback](customcronjob.md#addcallback)
* [lastDate](customcronjob.md#lastdate)
* [log](customcronjob.md#private-log)
* [logOnCreate](customcronjob.md#private-logoncreate)
* [logOnDestroy](customcronjob.md#private-logondestroy)
* [logOnTick](customcronjob.md#private-logontick)
* [nextDate](customcronjob.md#nextdate)
* [nextDates](customcronjob.md#nextdates)
* [setTime](customcronjob.md#settime)
* [start](customcronjob.md#start)
* [stop](customcronjob.md#stop)

## Constructors

###  constructor

\+ **new CustomCronJob**(`options`: [ICustomCronJobParams](../interfaces/icustomcronjobparams.md)): *[CustomCronJob](customcronjob.md)*

*Overrides void*

*Defined in [src/cron.jobs.ts:23](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/cron.jobs.ts#L23)*

**Parameters:**

Name | Type |
------ | ------ |
`options` | [ICustomCronJobParams](../interfaces/icustomcronjobparams.md) |

**Returns:** *[CustomCronJob](customcronjob.md)*

## Properties

###  cronTime

• **cronTime**: *CronTime*

*Defined in [src/cron.jobs.ts:23](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/cron.jobs.ts#L23)*

___

###  fireOnTick

• **fireOnTick**: *Function* = this.logOnTick(super.fireOnTick)

*Overrides void*

*Defined in [src/cron.jobs.ts:56](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/cron.jobs.ts#L56)*

___

### `Private` logger

• **logger**: *[IServerLogger](../interfaces/iserverlogger.md)* = getLogger()

*Defined in [src/cron.jobs.ts:20](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/cron.jobs.ts#L20)*

___

###  options

• **options**: *[ICustomCronJobParams](../interfaces/icustomcronjobparams.md)*

*Defined in [src/cron.jobs.ts:22](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/cron.jobs.ts#L22)*

___

###  running

• **running**: *boolean | undefined*

*Inherited from [CustomCronJob](customcronjob.md).[running](customcronjob.md#running)*

Defined in node_modules/@types/cron/index.d.ts:83

Return ```true``` if job is running.

___

###  started

• **started**: *boolean* = false

*Defined in [src/cron.jobs.ts:21](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/cron.jobs.ts#L21)*

## Methods

###  addCallback

▸ **addCallback**(`callback`: Function): *void*

*Inherited from [CustomCronJob](customcronjob.md).[addCallback](customcronjob.md#addcallback)*

Defined in node_modules/@types/cron/index.d.ts:140

Add another ```onTick``` function.

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`callback` | Function | Target function.  |

**Returns:** *void*

___

###  lastDate

▸ **lastDate**(): *Date*

*Inherited from [CustomCronJob](customcronjob.md).[lastDate](customcronjob.md#lastdate)*

Defined in node_modules/@types/cron/index.d.ts:124

Tells you the last execution date.

**Returns:** *Date*

___

### `Private` log

▸ **log**(`message`: any): *void*

*Defined in [src/cron.jobs.ts:35](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/cron.jobs.ts#L35)*

**Parameters:**

Name | Type |
------ | ------ |
`message` | any |

**Returns:** *void*

___

### `Private` logOnCreate

▸ **logOnCreate**(): *void*

*Defined in [src/cron.jobs.ts:47](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/cron.jobs.ts#L47)*

**Returns:** *void*

___

### `Private` logOnDestroy

▸ **logOnDestroy**(): *void*

*Defined in [src/cron.jobs.ts:52](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/cron.jobs.ts#L52)*

**Returns:** *void*

___

### `Private` logOnTick

▸ **logOnTick**(`onTick`: Function): *Function*

*Defined in [src/cron.jobs.ts:39](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/cron.jobs.ts#L39)*

**Parameters:**

Name | Type |
------ | ------ |
`onTick` | Function |

**Returns:** *Function*

___

###  nextDate

▸ **nextDate**(): *Moment*

*Inherited from [CustomCronJob](customcronjob.md).[nextDate](customcronjob.md#nextdate)*

Defined in node_modules/@types/cron/index.d.ts:128

Tells you when a ```CronTime``` will be run.

**Returns:** *Moment*

___

###  nextDates

▸ **nextDates**(): *Moment*

*Inherited from [CustomCronJob](customcronjob.md).[nextDates](customcronjob.md#nextdates)*

Defined in node_modules/@types/cron/index.d.ts:129

**Returns:** *Moment*

▸ **nextDates**(`i?`: number): *Moment | Moment[]*

*Inherited from [CustomCronJob](customcronjob.md).[nextDates](customcronjob.md#nextdates)*

Defined in node_modules/@types/cron/index.d.ts:135

Tells you when a ```CronTime``` will be run.

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`i?` | number | Indicate which turn of run after now. If not given return next run time. |

**Returns:** *Moment | Moment[]*

A `Moment` when the cronTime passed in the constructor is a `Date` or a `Moment` and an array of `Moment` when the cronTime is a string

___

###  setTime

▸ **setTime**(`time`: CronTime): *void*

*Inherited from [CustomCronJob](customcronjob.md).[setTime](customcronjob.md#settime)*

Defined in node_modules/@types/cron/index.d.ts:120

Change the time for the ```CronJob```.

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`time` | CronTime | Target time.  |

**Returns:** *void*

___

###  start

▸ **start**(): *void*

*Overrides void*

*Defined in [src/cron.jobs.ts:58](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/cron.jobs.ts#L58)*

**Returns:** *void*

___

###  stop

▸ **stop**(): *void*

*Overrides void*

*Defined in [src/cron.jobs.ts:64](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/cron.jobs.ts#L64)*

**Returns:** *void*
