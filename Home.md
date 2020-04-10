[fullstack-test-server - v1.0.0](README.md) › [Globals](globals.md)

# fullstack-test-server - v1.0.0

## Index

### Namespaces

- [\_\_global](globals.md#__global)

### Enumerations

- [QuerySortOrder](enums/querysortorder.md)

### Classes

- [ApiResponse](classes/apiresponse.md)
- [BooleanResponse](classes/booleanresponse.md)
- [CoreEntity](classes/coreentity.md)
- [CronScheduler](classes/cronscheduler.md)
- [CustomCronJob](classes/customcronjob.md)
- [Database](classes/database.md)
- [DatabaseLogger](classes/databaselogger.md)
- [Department](classes/department.md)
- [DepartmentCtrl](classes/departmentctrl.md)
- [DepartmentNotFound](classes/departmentnotfound.md)
- [DepartmentRepo](classes/departmentrepo.md)
- [DepartmentService](classes/departmentservice.md)
- [Employee](classes/employee.md)
- [EmployeeCtrl](classes/employeectrl.md)
- [EmployeeNotFound](classes/employeenotfound.md)
- [EmployeeRepo](classes/employeerepo.md)
- [EmployeeService](classes/employeeservice.md)
- [EntityResponse](classes/entityresponse.md)
- [ErrorHandlerMiddleware](classes/errorhandlermiddleware.md)
- [ErrorResponse](classes/errorresponse.md)
- [ExpressServer](classes/expressserver.md)
- [InitialSchema1584700446988](classes/initialschema1584700446988.md)
- [InitialSeed1584700453128](classes/initialseed1584700453128.md)
- [SecurityMiddleware](classes/securitymiddleware.md)
- [ServerLogger](classes/serverlogger.md)

### Interfaces

- [ICoreEntity](interfaces/icoreentity.md)
- [ICustomCronJobParams](interfaces/icustomcronjobparams.md)
- [IDatabase](interfaces/idatabase.md)
- [IEntityCheckRelatonOptions](interfaces/ientitycheckrelatonoptions.md)
- [IProcessEnv](interfaces/iprocessenv.md)
- [IQueryOptions](interfaces/iqueryoptions.md)
- [IServerLogger](interfaces/iserverlogger.md)
- [IValidatorParam](interfaces/ivalidatorparam.md)
- [ProcessEnv](interfaces/processenv.md)

### Variables

- [DatabaseEnv](globals.md#const-databaseenv)
- [ExpressEnv](globals.md#const-expressenv)
- [LOGGER_FILES_PATH](globals.md#const-logger_files_path)
- [LoggerEnv](globals.md#const-loggerenv)
- [MORGAN_ACCESS_APPENDER](globals.md#const-morgan_access_appender)
- [MORGAN_ROTATING](globals.md#const-morgan_rotating)
- [cronJobs](globals.md#const-cronjobs)
- [expressServer](globals.md#const-expressserver)
- [logger](globals.md#const-logger)

### Functions

- [Logger](globals.md#logger)
- [Validator](globals.md#validator)
- [addSourceMapSupport](globals.md#addsourcemapsupport)
- [applyMixins](globals.md#applymixins)
- [entityArrayToMap](globals.md#entityarraytomap)
- [everyOneMinCronJob](globals.md#const-everyonemincronjob)
- [getDefaultsQueryOptions](globals.md#getdefaultsqueryoptions)
- [getFilter](globals.md#getfilter)
- [getLogger](globals.md#const-getlogger)
- [getPageOptions](globals.md#getpageoptions)
- [getSortOptions](globals.md#getsortoptions)
- [initConfig](globals.md#initconfig)
- [isDevelopment](globals.md#isdevelopment)
- [isProduction](globals.md#isproduction)
- [loadDotenvConfig](globals.md#loaddotenvconfig)
- [mapArrayToEntity](globals.md#maparraytoentity)
- [mapSingleToEntity](globals.md#mapsingletoentity)
- [mappingTypeExists](globals.md#mappingtypeexists)
- [pipe](globals.md#const-pipe)
- [queryMapEntity](globals.md#querymapentity)
- [strictEnv](globals.md#strictenv)
- [strictNodeEnvValueValidator](globals.md#const-strictnodeenvvaluevalidator)
- [stringInclude](globals.md#const-stringinclude)
- [stringValue](globals.md#const-stringvalue)
- [throwIfNotKeyinObj](globals.md#throwifnotkeyinobj)
- [useContainers](globals.md#usecontainers)

### Object literals

- [CRON_LEVEL](globals.md#const-cron_level)
- [DATEFILE_APPENDER](globals.md#const-datefile_appender)
- [DB_LEVEL](globals.md#const-db_level)
- [ENTITY_CHECK_REL_OPS](globals.md#const-entity_check_rel_ops)
- [LOGGER_APPENDERS](globals.md#const-logger_appenders)
- [LOGGER_CONFIG](globals.md#const-logger_config)
- [LOGGER_LEVELS](globals.md#const-logger_levels)
- [NODE_ENV_STRICT_VALUES](globals.md#const-node_env_strict_values)
- [OPTS](globals.md#const-opts)
- [QUERY_OPTIONS](globals.md#const-query_options)
- [STDOUT_APPENDER](globals.md#const-stdout_appender)
- [STRICT_ENVS](globals.md#const-strict_envs)

## Namespaces

### \_\_global

• **\_\_global**:

Defined in src/typings/config.d.ts:1

### NodeJS

• **NodeJS**:

Defined in src/typings/config.d.ts:2

### ProcessEnv

• **ProcessEnv**:

Defined in src/typings/config.d.ts:3

### API_URI

• **API_URI**: _string_

Defined in src/typings/config.d.ts:4

### MYSQL_DATABASE

• **MYSQL_DATABASE**: _string_

Defined in src/typings/config.d.ts:17

### MYSQL_HOSTNAME

• **MYSQL_HOSTNAME**: _string_

Defined in src/typings/config.d.ts:13

### MYSQL_PASSWORD

• **MYSQL_PASSWORD**: _string_

Defined in src/typings/config.d.ts:15

### MYSQL_PORT

• **MYSQL_PORT**: _string_

Defined in src/typings/config.d.ts:16

### MYSQL_USER

• **MYSQL_USER**: _string_

Defined in src/typings/config.d.ts:14

### NODE_DEBUG

• **NODE_DEBUG**: _string_

Defined in src/typings/config.d.ts:12

### NODE_DOCKER

• **NODE_DOCKER**: _string_

Defined in src/typings/config.d.ts:19

### NODE_ENV

• **NODE_ENV**: _string_

Defined in src/typings/config.d.ts:5

### NODE_LOG_DIR

• **NODE_LOG_DIR**: _string_

Defined in src/typings/config.d.ts:8

### NODE_LOG_FILE

• **NODE_LOG_FILE**: _string_

Defined in src/typings/config.d.ts:7

### NODE_LOG_LEVEL

• **NODE_LOG_LEVEL**: _string_

Defined in src/typings/config.d.ts:6

### NODE_MORGAN_LOG

• **NODE_MORGAN_LOG**: _string_

Defined in src/typings/config.d.ts:9

### NODE_MORGAN_LOG_FMT

• **NODE_MORGAN_LOG_FMT**: _string_

Defined in src/typings/config.d.ts:10

### NODE_MORGAN_LOG_ROLLING_INTERVAL

• **NODE_MORGAN_LOG_ROLLING_INTERVAL**: _string_

Defined in src/typings/config.d.ts:11

### SERVER_INTERNAL_PORT

• **SERVER_INTERNAL_PORT**: _string_

Defined in src/typings/config.d.ts:18

## Variables

### `Const` DatabaseEnv

• **DatabaseEnv**: _object_ = process.env as ProcessEnv

_Defined in [src/database/database.ts:24](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L24)_

#### Type declaration:

- **MYSQL_DATABASE**: _any_

- **MYSQL_HOSTNAME**: _any_

- **MYSQL_PASSWORD**: _any_

- **MYSQL_PORT**: _any_

- **MYSQL_USER**: _any_

---

### `Const` ExpressEnv

• **ExpressEnv**: _object_ = process.env as ProcessEnv

_Defined in [src/express.ts:23](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/express.ts#L23)_

#### Type declaration:

- **API_URI**: _any_

- **MYSQL_HOSTNAME**: _any_

- **MYSQL_PORT**: _any_

- **NODE_DEBUG**: _any_

- **NODE_DOCKER**: _any_

- **NODE_ENV**: _any_

- **SERVER_INTERNAL_PORT**: _any_

---

### `Const` LOGGER_FILES_PATH

• **LOGGER_FILES_PATH**: _string_ = `${LoggerEnv.NODE_LOG_DIR}/${LoggerEnv.NODE_LOG_FILE}`

_Defined in [src/helpers/logger.ts:30](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L30)_

---

### `Const` LoggerEnv

• **LoggerEnv**: _object_ = process.env as ProcessEnv

_Defined in [src/helpers/logger.ts:20](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L20)_

#### Type declaration:

- **NODE_ENV**: _any_

- **NODE_LOG_DIR**: _any_

- **NODE_LOG_FILE**: _any_

- **NODE_LOG_LEVEL**: _any_

- **NODE_MORGAN_LOG**: _any_

- **NODE_MORGAN_LOG_FMT**: _any_

- **NODE_MORGAN_LOG_ROLLING_INTERVAL**: _any_

---

### `Const` MORGAN_ACCESS_APPENDER

• **MORGAN_ACCESS_APPENDER**: _RequestHandler‹ParamsDictionary›_ = morgan(LoggerEnv.NODE_MORGAN_LOG_FMT, {
stream: MORGAN_ROTATING,
})

_Defined in [src/helpers/logger.ts:46](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L46)_

---

### `Const` MORGAN_ROTATING

• **MORGAN_ROTATING**: _RotatingFileStream‹›_ = rfs.createStream(LoggerEnv.NODE_MORGAN_LOG, {
interval: LoggerEnv.NODE_MORGAN_LOG_ROLLING_INTERVAL,
path: LoggerEnv.NODE_LOG_DIR,
})

_Defined in [src/helpers/logger.ts:42](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L42)_

---

### `Const` cronJobs

• **cronJobs**: _[ICustomCronJobParams](interfaces/icustomcronjobparams.md)[]_ = [
{
name: 'cron-example',
cronTime: '0 */1 * * * *',
onTick: everyOneMinCronJob,
},
] as ICustomCronJobParams[]

_Defined in [src/cron.jobs.ts:7](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/cron.jobs.ts#L7)_

---

### `Const` expressServer

• **expressServer**: _[ExpressServer](classes/expressserver.md)‹›_ = Container.get<ExpressServer>(ExpressServer)

_Defined in [src/server.ts:15](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/server.ts#L15)_

---

### `Const` logger

• **logger**: _[IServerLogger](interfaces/iserverlogger.md)_ = getLogger()

_Defined in [src/server.ts:14](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/server.ts#L14)_

## Functions

### Logger

▸ **Logger**(): _(Anonymous function)_

_Defined in [src/decorators/logger.ts:6](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/decorators/logger.ts#L6)_

**Returns:** _(Anonymous function)_

---

### Validator

▸ **Validator**(`schema`: ObjectSchema): _(Anonymous function)_

_Defined in [src/app/middlewares/validator.ts:11](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/middlewares/validator.ts#L11)_

**Parameters:**

| Name     | Type         |
| -------- | ------------ |
| `schema` | ObjectSchema |

**Returns:** _(Anonymous function)_

---

### addSourceMapSupport

▸ **addSourceMapSupport**(): _void_

_Defined in [src/config.ts:17](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/config.ts#L17)_

**Returns:** _void_

---

### applyMixins

▸ **applyMixins**(`derivedCtor`: any, `baseCtors`: any[]): _void_

_Defined in [src/helpers/utils.ts:216](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/utils.ts#L216)_

**Parameters:**

| Name          | Type  |
| ------------- | ----- |
| `derivedCtor` | any   |
| `baseCtors`   | any[] |

**Returns:** _void_

---

### entityArrayToMap

▸ **entityArrayToMap**<**T**>(`entityArray`: T[], `mapKey`: string): _Map‹any, Partial‹T[]››_

_Defined in [src/helpers/utils.ts:173](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/utils.ts#L173)_

Transform array entities to mapped key column

**`export`**

**Type parameters:**

▪ **T**: _[CoreEntity](classes/coreentity.md)_

**Parameters:**

| Name          | Type   |
| ------------- | ------ |
| `entityArray` | T[]    |
| `mapKey`      | string |

**Returns:** _Map‹any, Partial‹T[]››_

---

### `Const` everyOneMinCronJob

▸ **everyOneMinCronJob**(): _void_

_Defined in [src/scripts/cron/example-every-one-minute.ts:4](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/scripts/cron/example-every-one-minute.ts#L4)_

**Returns:** _void_

---

### getDefaultsQueryOptions

▸ **getDefaultsQueryOptions**(`options`: [IQueryOptions](interfaces/iqueryoptions.md)): _[IQueryOptions](interfaces/iqueryoptions.md)_

_Defined in [src/helpers/utils.ts:67](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/utils.ts#L67)_

Get defaults of QueryOptions filter if no valid ones were obtained from the client

**Parameters:**

| Name      | Type                                         |
| --------- | -------------------------------------------- |
| `options` | [IQueryOptions](interfaces/iqueryoptions.md) |

**Returns:** _[IQueryOptions](interfaces/iqueryoptions.md)_

---

### getFilter

▸ **getFilter**(`options`: [IQueryOptions](interfaces/iqueryoptions.md), `countAll`: boolean): _FindManyOptions_

_Defined in [src/helpers/utils.ts:120](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/utils.ts#L120)_

Get repositories find filter from QueryOptions interface

**`export`**

**Parameters:**

| Name       | Type                                         | Default |
| ---------- | -------------------------------------------- | ------- |
| `options`  | [IQueryOptions](interfaces/iqueryoptions.md) | -       |
| `countAll` | boolean                                      | false   |

**Returns:** _FindManyOptions_

---

### `Const` getLogger

▸ **getLogger**(): _[ServerLogger](classes/serverlogger.md)‹›_

_Defined in [src/helpers/logger.ts:250](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L250)_

**Returns:** _[ServerLogger](classes/serverlogger.md)‹›_

---

### getPageOptions

▸ **getPageOptions**(`queryOptions`: [IQueryOptions](interfaces/iqueryoptions.md)): _FindManyOptions_

_Defined in [src/helpers/utils.ts:103](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/utils.ts#L103)_

Generate typeorm repositories find filter for pagination from QueryOptions interface
col

**Parameters:**

| Name           | Type                                         |
| -------------- | -------------------------------------------- |
| `queryOptions` | [IQueryOptions](interfaces/iqueryoptions.md) |

**Returns:** _FindManyOptions_

---

### getSortOptions

▸ **getSortOptions**(`queryOptions`: [IQueryOptions](interfaces/iqueryoptions.md)): _object_

_Defined in [src/helpers/utils.ts:76](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/utils.ts#L76)_

**Parameters:**

| Name           | Type                                         |
| -------------- | -------------------------------------------- |
| `queryOptions` | [IQueryOptions](interfaces/iqueryoptions.md) |

**Returns:** _object_

---

### initConfig

▸ **initConfig**(): _void_

_Defined in [src/config.ts:41](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/config.ts#L41)_

**Returns:** _void_

---

### isDevelopment

▸ **isDevelopment**(): _boolean_

_Defined in [src/helpers/utils.ts:17](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/utils.ts#L17)_

Check for 'development' enviroment

**`export`**

**Returns:** _boolean_

---

### isProduction

▸ **isProduction**(): _boolean_

_Defined in [src/helpers/utils.ts:21](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/utils.ts#L21)_

**Returns:** _boolean_

---

### loadDotenvConfig

▸ **loadDotenvConfig**(): _void_

_Defined in [src/config.ts:27](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/config.ts#L27)_

**Returns:** _void_

---

### mapArrayToEntity

▸ **mapArrayToEntity**<**T**>(`arrayValues`: Partial‹T›[], `model`: object): _T[]_

_Defined in [src/helpers/utils.ts:209](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/utils.ts#L209)_

**Type parameters:**

▪ **T**: _[CoreEntity](classes/coreentity.md)_

**Parameters:**

| Name          | Type         |
| ------------- | ------------ |
| `arrayValues` | Partial‹T›[] |
| `model`       | object       |

**Returns:** _T[]_

---

### mapSingleToEntity

▸ **mapSingleToEntity**<**T**>(`values`: Partial‹T›, `model`: object): _T_

_Defined in [src/helpers/utils.ts:202](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/utils.ts#L202)_

**Type parameters:**

▪ **T**: _[CoreEntity](classes/coreentity.md)_

**Parameters:**

| Name     | Type       |
| -------- | ---------- |
| `values` | Partial‹T› |
| `model`  | object     |

**Returns:** _T_

---

### mappingTypeExists

▸ **mappingTypeExists**(`mappingType`: string, `entityRef`: [ICoreEntity](interfaces/icoreentity.md)): _boolean_

_Defined in [src/helpers/utils.ts:158](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/utils.ts#L158)_

Check if mapping exists for given Entity

**`export`**

**Parameters:**

| Name          | Type                                     |
| ------------- | ---------------------------------------- |
| `mappingType` | string                                   |
| `entityRef`   | [ICoreEntity](interfaces/icoreentity.md) |

**Returns:** _boolean_

---

### `Const` pipe

▸ **pipe**(...`fns`: any[]): _(Anonymous function)_

_Defined in [src/helpers/utils.ts:25](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/utils.ts#L25)_

**Parameters:**

| Name     | Type  |
| -------- | ----- |
| `...fns` | any[] |

**Returns:** _(Anonymous function)_

---

### queryMapEntity

▸ **queryMapEntity**<**T**, **K**>(`mapColumn`: string, `data`: Partial‹T[]›): _Map‹T[K], Partial‹T[]››_

_Defined in [src/helpers/utils.ts:195](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/utils.ts#L195)_

Map entity queries by entity map type

**`export`**

**Type parameters:**

▪ **T**: _[CoreEntity](classes/coreentity.md)_

▪ **K**: _keyof T_

**Parameters:**

| Name        | Type         |
| ----------- | ------------ |
| `mapColumn` | string       |
| `data`      | Partial‹T[]› |

**Returns:** _Map‹T[K], Partial‹T[]››_

---

### strictEnv

▸ **strictEnv**(): _void_

_Defined in [src/config.ts:11](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/config.ts#L11)_

**Returns:** _void_

---

### `Const` strictNodeEnvValueValidator

▸ **strictNodeEnvValueValidator**(`nodeEnvs`: string[]): _(Anonymous function)_

_Defined in [src/helpers/validation/validators.ts:5](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/validation/validators.ts#L5)_

**Parameters:**

| Name       | Type     |
| ---------- | -------- |
| `nodeEnvs` | string[] |

**Returns:** _(Anonymous function)_

---

### `Const` stringInclude

▸ **stringInclude**(`expected`: string[]): _(Anonymous function)_

_Defined in [src/helpers/validation/rules.ts:22](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/validation/rules.ts#L22)_

**Parameters:**

| Name       | Type     |
| ---------- | -------- |
| `expected` | string[] |

**Returns:** _(Anonymous function)_

---

### `Const` stringValue

▸ **stringValue**(`expected`: string): _(Anonymous function)_

_Defined in [src/helpers/validation/rules.ts:3](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/validation/rules.ts#L3)_

**Parameters:**

| Name       | Type   |
| ---------- | ------ |
| `expected` | string |

**Returns:** _(Anonymous function)_

---

### throwIfNotKeyinObj

▸ **throwIfNotKeyinObj**<**T**, **K**>(`obj`: Partial‹T›, `prop`: K, `validator`: any, `msg`: string): _T[K]_

_Defined in [src/helpers/utils.ts:42](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/utils.ts#L42)_

Object key function validator.
Checks if key K from T exists on Partial<T>.
Also checks T[K] specific defined validator

**`export`**

**Type parameters:**

▪ **T**

▪ **K**: _keyof T_

**Parameters:**

| Name        | Type       | Default                                      |
| ----------- | ---------- | -------------------------------------------- |
| `obj`       | Partial‹T› | -                                            |
| `prop`      | K          | -                                            |
| `validator` | any        | -                                            |
| `msg`       | string     | `Property key '${prop}' not found in Object` |

**Returns:** _T[K]_

---

### useContainers

▸ **useContainers**(): _void_

_Defined in [src/config.ts:35](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/config.ts#L35)_

**Returns:** _void_

## Object literals

### `Const` CRON_LEVEL

### ▪ **CRON_LEVEL**: _object_

_Defined in [src/helpers/logger.ts:56](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L56)_

### name

• **name**: _string_ = "CRON"

_Defined in [src/helpers/logger.ts:56](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L56)_

▪ **level**: _object_

_Defined in [src/helpers/logger.ts:56](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L56)_

- **colour**: _string_ = "yellow"

- **value**: _number_ = 300001

---

### `Const` DATEFILE_APPENDER

### ▪ **DATEFILE_APPENDER**: _object_

_Defined in [src/helpers/logger.ts:33](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L33)_

### compress

• **compress**: _boolean_ = true

_Defined in [src/helpers/logger.ts:37](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L37)_

### daysToKeep

• **daysToKeep**: _number_ = 14

_Defined in [src/helpers/logger.ts:38](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L38)_

### filename

• **filename**: _string_ = LOGGER_FILES_PATH

_Defined in [src/helpers/logger.ts:35](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L35)_

### keepFileExt

• **keepFileExt**: _boolean_ = true

_Defined in [src/helpers/logger.ts:39](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L39)_

### type

• **type**: _string_ = "dateFile"

_Defined in [src/helpers/logger.ts:34](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L34)_

▪ **layout**: _object_

_Defined in [src/helpers/logger.ts:36](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L36)_

- **type**: _string_ = "basic"

---

### `Const` DB_LEVEL

### ▪ **DB_LEVEL**: _object_

_Defined in [src/helpers/logger.ts:57](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L57)_

### name

• **name**: _string_ = "DB"

_Defined in [src/helpers/logger.ts:57](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L57)_

▪ **level**: _object_

_Defined in [src/helpers/logger.ts:57](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L57)_

- **colour**: _string_ = "cyan"

- **value**: _number_ = 200001

---

### `Const` ENTITY_CHECK_REL_OPS

### ▪ **ENTITY_CHECK_REL_OPS**: _object_

_Defined in [src/app/interfaces/controller.interface.ts:30](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/controller.interface.ts#L30)_

### ownEntity

• **ownEntity**: _false_ = false

_Defined in [src/app/interfaces/controller.interface.ts:31](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/controller.interface.ts#L31)_

---

### `Const` LOGGER_APPENDERS

### ▪ **LOGGER_APPENDERS**: _object_

_Defined in [src/helpers/logger.ts:50](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L50)_

### console

• **console**: _object_ = STDOUT_APPENDER

_Defined in [src/helpers/logger.ts:51](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L51)_

#### Type declaration:

- **type**: _string_ = "stdout"

- ### **layout**: _object_

  - **type**: _string_ = "colored"

### dateFile

• **dateFile**: _object_ = DATEFILE_APPENDER

_Defined in [src/helpers/logger.ts:52](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L52)_

#### Type declaration:

- **compress**: _boolean_ = true

- **daysToKeep**: _number_ = 14

- **filename**: _string_ = LOGGER_FILES_PATH

- **keepFileExt**: _boolean_ = true

- **type**: _string_ = "dateFile"

- ### **layout**: _object_

  - **type**: _string_ = "basic"

---

### `Const` LOGGER_CONFIG

### ▪ **LOGGER_CONFIG**: _object_

_Defined in [src/helpers/logger.ts:59](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L59)_

▪ **\_\_computed**: _object_

_Defined in [src/helpers/logger.ts:60](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L60)_

_Defined in [src/helpers/logger.ts:65](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L65)_

_Defined in [src/helpers/logger.ts:70](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L70)_

- **appendersCategories**: _string[]_ = ['console', 'dateFile']

- **expressAppenders**: _RequestHandler‹ParamsDictionary›[]_ = [MORGAN_ACCESS_APPENDER]

- **level**: _string_ = "info"

▪ **default**: _object_

_Defined in [src/helpers/logger.ts:75](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L75)_

- **appendersCategories**: _string[]_ = ['console']

- **expressAppenders**: _undefined[]_ = []

- **level**: _string_ = "debug"

---

### `Const` LOGGER_LEVELS

### ▪ **LOGGER_LEVELS**: _object_

_Defined in [src/helpers/logger.ts:82](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L82)_

### \_\_computed

• **\_\_computed**: _object_ = DB_LEVEL.level

_Defined in [src/helpers/logger.ts:83](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L83)_

_Defined in [src/helpers/logger.ts:84](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L84)_

#### Type declaration:

- **colour**: _string_ = "cyan"

- **value**: _number_ = 200001

---

### `Const` NODE_ENV_STRICT_VALUES

### ▪ **NODE_ENV_STRICT_VALUES**: _object_

_Defined in [src/app/interfaces/config.interface.ts:3](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/config.interface.ts#L3)_

### DEVELOPMENT

• **DEVELOPMENT**: _string_ = "development"

_Defined in [src/app/interfaces/config.interface.ts:4](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/config.interface.ts#L4)_

### PRODUCTION

• **PRODUCTION**: _string_ = "production"

_Defined in [src/app/interfaces/config.interface.ts:6](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/config.interface.ts#L6)_

### STAGING

• **STAGING**: _string_ = "staging"

_Defined in [src/app/interfaces/config.interface.ts:5](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/config.interface.ts#L5)_

---

### `Const` OPTS

### ▪ **OPTS**: _object_

_Defined in [src/app/middlewares/validator.ts:4](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/middlewares/validator.ts#L4)_

### abortEarly

• **abortEarly**: _false_ = false

_Defined in [src/app/middlewares/validator.ts:5](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/middlewares/validator.ts#L5)_

▪ **language**: _object_

_Defined in [src/app/middlewares/validator.ts:6](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/middlewares/validator.ts#L6)_

- **key**: _string_ = "{{key}} "

---

### `Const` QUERY_OPTIONS

### ▪ **QUERY_OPTIONS**: _object_

_Defined in [src/app/interfaces/controller.interface.ts:18](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/controller.interface.ts#L18)_

### itemsPerPage

• **itemsPerPage**: _string_ = "5"

_Defined in [src/app/interfaces/controller.interface.ts:22](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/controller.interface.ts#L22)_

### mapping

• **mapping**: _null_ = null

_Defined in [src/app/interfaces/controller.interface.ts:21](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/controller.interface.ts#L21)_

### page

• **page**: _string_ = "0"

_Defined in [src/app/interfaces/controller.interface.ts:23](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/controller.interface.ts#L23)_

### sortColumns

• **sortColumns**: _string[]_ = ['id']

_Defined in [src/app/interfaces/controller.interface.ts:19](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/controller.interface.ts#L19)_

### sortDirections

• **sortDirections**: _[QuerySortOrder](enums/querysortorder.md)[]_ = [QuerySortOrder.DESC]

_Defined in [src/app/interfaces/controller.interface.ts:20](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/controller.interface.ts#L20)_

---

### `Const` STDOUT_APPENDER

### ▪ **STDOUT_APPENDER**: _object_

_Defined in [src/helpers/logger.ts:41](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L41)_

### type

• **type**: _string_ = "stdout"

_Defined in [src/helpers/logger.ts:41](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L41)_

▪ **layout**: _object_

_Defined in [src/helpers/logger.ts:41](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L41)_

- **type**: _string_ = "colored"

---

### `Const` STRICT_ENVS

### ▪ **STRICT_ENVS**: _object_

_Defined in [src/app/interfaces/config.interface.ts:9](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/config.interface.ts#L9)_

▪ **API_URI**: _object_

_Defined in [src/app/interfaces/config.interface.ts:10](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/config.interface.ts#L10)_

- **key**: _string_ = "API_URI"

▪ **MYSQL_DATABASE**: _object_

_Defined in [src/app/interfaces/config.interface.ts:27](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/config.interface.ts#L27)_

- **key**: _string_ = "MYSQL_DATABASE"

▪ **MYSQL_HOSTNAME**: _object_

_Defined in [src/app/interfaces/config.interface.ts:23](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/config.interface.ts#L23)_

- **key**: _string_ = "MYSQL_HOSTNAME"

▪ **MYSQL_PASSWORD**: _object_

_Defined in [src/app/interfaces/config.interface.ts:25](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/config.interface.ts#L25)_

- **key**: _string_ = "MYSQL_PASSWORD"

▪ **MYSQL_PORT**: _object_

_Defined in [src/app/interfaces/config.interface.ts:26](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/config.interface.ts#L26)_

- **key**: _string_ = "MYSQL_PORT"

▪ **MYSQL_USER**: _object_

_Defined in [src/app/interfaces/config.interface.ts:24](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/config.interface.ts#L24)_

- **key**: _string_ = "MYSQL_USER"

▪ **NODE_DEBUG**: _object_

_Defined in [src/app/interfaces/config.interface.ts:22](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/config.interface.ts#L22)_

- **key**: _string_ = "NODE_DEBUG"

▪ **NODE_ENV**: _object_

_Defined in [src/app/interfaces/config.interface.ts:11](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/config.interface.ts#L11)_

- **key**: _string_ = "NODE_ENV"

- **validator**(): _(Anonymous function)_

▪ **NODE_LOG_DIR**: _object_

_Defined in [src/app/interfaces/config.interface.ts:18](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/config.interface.ts#L18)_

- **key**: _string_ = "NODE_LOG_DIR"

▪ **NODE_LOG_FILE**: _object_

_Defined in [src/app/interfaces/config.interface.ts:17](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/config.interface.ts#L17)_

- **key**: _string_ = "NODE_LOG_FILE"

▪ **NODE_LOG_LEVEL**: _object_

_Defined in [src/app/interfaces/config.interface.ts:16](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/config.interface.ts#L16)_

- **key**: _string_ = "NODE_LOG_LEVEL"

▪ **NODE_MORGAN_LOG**: _object_

_Defined in [src/app/interfaces/config.interface.ts:19](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/config.interface.ts#L19)_

- **key**: _string_ = "NODE_MORGAN_LOG"

▪ **NODE_MORGAN_LOG_FMT**: _object_

_Defined in [src/app/interfaces/config.interface.ts:20](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/config.interface.ts#L20)_

- **key**: _string_ = "NODE_MORGAN_LOG_FMT"

▪ **NODE_MORGAN_LOG_ROLLING_INTERVAL**: _object_

_Defined in [src/app/interfaces/config.interface.ts:21](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/config.interface.ts#L21)_

- **key**: _string_ = "NODE_MORGAN_LOG_ROLLING_INTERVAL"

▪ **SERVER_INTERNAL_PORT**: _object_

_Defined in [src/app/interfaces/config.interface.ts:28](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/config.interface.ts#L28)_

- **key**: _string_ = "SERVER_INTERNAL_PORT"
