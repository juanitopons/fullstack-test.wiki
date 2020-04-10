<!-- [fullstack-test-server - v1.0.0](README.md) › [Globals](globals.md)

# fullstack-test-server - v1.0.0

## Index

### Namespaces

* [__global](globals.md#__global)

### Enumerations

* [QuerySortOrder](enums/querysortorder.md)

### Classes

* [ApiResponse](classes/apiresponse.md)
* [BooleanResponse](classes/booleanresponse.md)
* [CoreEntity](classes/coreentity.md)
* [CronScheduler](classes/cronscheduler.md)
* [CustomCronJob](classes/customcronjob.md)
* [Database](classes/database.md)
* [DatabaseLogger](classes/databaselogger.md)
* [Department](classes/department.md)
* [DepartmentCtrl](classes/departmentctrl.md)
* [DepartmentNotFound](classes/departmentnotfound.md)
* [DepartmentRepo](classes/departmentrepo.md)
* [DepartmentService](classes/departmentservice.md)
* [Employee](classes/employee.md)
* [EmployeeCtrl](classes/employeectrl.md)
* [EmployeeNotFound](classes/employeenotfound.md)
* [EmployeeRepo](classes/employeerepo.md)
* [EmployeeService](classes/employeeservice.md)
* [EntityResponse](classes/entityresponse.md)
* [ErrorHandlerMiddleware](classes/errorhandlermiddleware.md)
* [ErrorResponse](classes/errorresponse.md)
* [ExpressServer](classes/expressserver.md)
* [InitialSchema1584700446988](classes/initialschema1584700446988.md)
* [InitialSeed1584700453128](classes/initialseed1584700453128.md)
* [SecurityMiddleware](classes/securitymiddleware.md)
* [ServerLogger](classes/serverlogger.md)

### Interfaces

* [ICoreEntity](interfaces/icoreentity.md)
* [ICustomCronJobParams](interfaces/icustomcronjobparams.md)
* [IDatabase](interfaces/idatabase.md)
* [IEntityCheckRelatonOptions](interfaces/ientitycheckrelatonoptions.md)
* [IProcessEnv](interfaces/iprocessenv.md)
* [IQueryOptions](interfaces/iqueryoptions.md)
* [IServerLogger](interfaces/iserverlogger.md)
* [IValidatorParam](interfaces/ivalidatorparam.md)
* [ProcessEnv](interfaces/processenv.md)

### Variables

* [DatabaseEnv](globals.md#const-databaseenv)
* [ExpressEnv](globals.md#const-expressenv)
* [LOGGER_FILES_PATH](globals.md#const-logger_files_path)
* [LoggerEnv](globals.md#const-loggerenv)
* [MORGAN_ACCESS_APPENDER](globals.md#const-morgan_access_appender)
* [MORGAN_ROTATING](globals.md#const-morgan_rotating)
* [cronJobs](globals.md#const-cronjobs)
* [expressServer](globals.md#const-expressserver)
* [logger](globals.md#const-logger)

### Functions

* [Logger](globals.md#logger)
* [Validator](globals.md#validator)
* [addSourceMapSupport](globals.md#addsourcemapsupport)
* [applyMixins](globals.md#applymixins)
* [entityArrayToMap](globals.md#entityarraytomap)
* [everyOneMinCronJob](globals.md#const-everyonemincronjob)
* [getDefaultsQueryOptions](globals.md#getdefaultsqueryoptions)
* [getFilter](globals.md#getfilter)
* [getLogger](globals.md#const-getlogger)
* [getPageOptions](globals.md#getpageoptions)
* [getSortOptions](globals.md#getsortoptions)
* [initConfig](globals.md#initconfig)
* [isDevelopment](globals.md#isdevelopment)
* [isProduction](globals.md#isproduction)
* [loadDotenvConfig](globals.md#loaddotenvconfig)
* [mapArrayToEntity](globals.md#maparraytoentity)
* [mapSingleToEntity](globals.md#mapsingletoentity)
* [mappingTypeExists](globals.md#mappingtypeexists)
* [pipe](globals.md#const-pipe)
* [queryMapEntity](globals.md#querymapentity)
* [strictEnv](globals.md#strictenv)
* [strictNodeEnvValueValidator](globals.md#const-strictnodeenvvaluevalidator)
* [stringInclude](globals.md#const-stringinclude)
* [stringValue](globals.md#const-stringvalue)
* [throwIfNotKeyinObj](globals.md#throwifnotkeyinobj)
* [useContainers](globals.md#usecontainers)

### Object literals

* [CRON_LEVEL](globals.md#const-cron_level)
* [DATEFILE_APPENDER](globals.md#const-datefile_appender)
* [DB_LEVEL](globals.md#const-db_level)
* [ENTITY_CHECK_REL_OPS](globals.md#const-entity_check_rel_ops)
* [LOGGER_APPENDERS](globals.md#const-logger_appenders)
* [LOGGER_CONFIG](globals.md#const-logger_config)
* [LOGGER_LEVELS](globals.md#const-logger_levels)
* [NODE_ENV_STRICT_VALUES](globals.md#const-node_env_strict_values)
* [OPTS](globals.md#const-opts)
* [QUERY_OPTIONS](globals.md#const-query_options)
* [STDOUT_APPENDER](globals.md#const-stdout_appender)
* [STRICT_ENVS](globals.md#const-strict_envs)

## Namespaces

###  __global

• **__global**:

Defined in src/typings/config.d.ts:1

###  NodeJS

• **NodeJS**:

Defined in src/typings/config.d.ts:2

###  ProcessEnv

• **ProcessEnv**:

Defined in src/typings/config.d.ts:3

###  API_URI

• **API_URI**: *string*

Defined in src/typings/config.d.ts:4

###  MYSQL_DATABASE

• **MYSQL_DATABASE**: *string*

Defined in src/typings/config.d.ts:17

###  MYSQL_HOSTNAME

• **MYSQL_HOSTNAME**: *string*

Defined in src/typings/config.d.ts:13

###  MYSQL_PASSWORD

• **MYSQL_PASSWORD**: *string*

Defined in src/typings/config.d.ts:15

###  MYSQL_PORT

• **MYSQL_PORT**: *string*

Defined in src/typings/config.d.ts:16

###  MYSQL_USER

• **MYSQL_USER**: *string*

Defined in src/typings/config.d.ts:14

###  NODE_DEBUG

• **NODE_DEBUG**: *string*

Defined in src/typings/config.d.ts:12

###  NODE_DOCKER

• **NODE_DOCKER**: *string*

Defined in src/typings/config.d.ts:19

###  NODE_ENV

• **NODE_ENV**: *string*

Defined in src/typings/config.d.ts:5

###  NODE_LOG_DIR

• **NODE_LOG_DIR**: *string*

Defined in src/typings/config.d.ts:8

###  NODE_LOG_FILE

• **NODE_LOG_FILE**: *string*

Defined in src/typings/config.d.ts:7

###  NODE_LOG_LEVEL

• **NODE_LOG_LEVEL**: *string*

Defined in src/typings/config.d.ts:6

###  NODE_MORGAN_LOG

• **NODE_MORGAN_LOG**: *string*

Defined in src/typings/config.d.ts:9

###  NODE_MORGAN_LOG_FMT

• **NODE_MORGAN_LOG_FMT**: *string*

Defined in src/typings/config.d.ts:10

###  NODE_MORGAN_LOG_ROLLING_INTERVAL

• **NODE_MORGAN_LOG_ROLLING_INTERVAL**: *string*

Defined in src/typings/config.d.ts:11

###  SERVER_INTERNAL_PORT

• **SERVER_INTERNAL_PORT**: *string*

Defined in src/typings/config.d.ts:18

## Variables

### `Const` DatabaseEnv

• **DatabaseEnv**: *object* = process.env as ProcessEnv

*Defined in [src/database/database.ts:24](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/database/database.ts#L24)*

#### Type declaration:

* **MYSQL_DATABASE**: *any*

* **MYSQL_HOSTNAME**: *any*

* **MYSQL_PASSWORD**: *any*

* **MYSQL_PORT**: *any*

* **MYSQL_USER**: *any*

___

### `Const` ExpressEnv

• **ExpressEnv**: *object* = process.env as ProcessEnv

*Defined in [src/express.ts:23](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/express.ts#L23)*

#### Type declaration:

* **API_URI**: *any*

* **MYSQL_HOSTNAME**: *any*

* **MYSQL_PORT**: *any*

* **NODE_DEBUG**: *any*

* **NODE_DOCKER**: *any*

* **NODE_ENV**: *any*

* **SERVER_INTERNAL_PORT**: *any*

___

### `Const` LOGGER_FILES_PATH

• **LOGGER_FILES_PATH**: *string* = `${LoggerEnv.NODE_LOG_DIR}/${LoggerEnv.NODE_LOG_FILE}`

*Defined in [src/helpers/logger.ts:30](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L30)*

___

### `Const` LoggerEnv

• **LoggerEnv**: *object* = process.env as ProcessEnv

*Defined in [src/helpers/logger.ts:20](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L20)*

#### Type declaration:

* **NODE_ENV**: *any*

* **NODE_LOG_DIR**: *any*

* **NODE_LOG_FILE**: *any*

* **NODE_LOG_LEVEL**: *any*

* **NODE_MORGAN_LOG**: *any*

* **NODE_MORGAN_LOG_FMT**: *any*

* **NODE_MORGAN_LOG_ROLLING_INTERVAL**: *any*

___

### `Const` MORGAN_ACCESS_APPENDER

• **MORGAN_ACCESS_APPENDER**: *RequestHandler‹ParamsDictionary›* = morgan(LoggerEnv.NODE_MORGAN_LOG_FMT, {
  stream: MORGAN_ROTATING,
})

*Defined in [src/helpers/logger.ts:46](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L46)*

___

### `Const` MORGAN_ROTATING

• **MORGAN_ROTATING**: *RotatingFileStream‹›* = rfs.createStream(LoggerEnv.NODE_MORGAN_LOG, {
  interval: LoggerEnv.NODE_MORGAN_LOG_ROLLING_INTERVAL,
  path: LoggerEnv.NODE_LOG_DIR,
})

*Defined in [src/helpers/logger.ts:42](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L42)*

___

### `Const` cronJobs

• **cronJobs**: *[ICustomCronJobParams](interfaces/icustomcronjobparams.md)[]* = [
  {
    name: 'cron-example',
    cronTime: '0 */1 * * * *',
    onTick: everyOneMinCronJob,
  },
] as ICustomCronJobParams[]

*Defined in [src/cron.jobs.ts:7](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/cron.jobs.ts#L7)*

___

### `Const` expressServer

• **expressServer**: *[ExpressServer](classes/expressserver.md)‹›* = Container.get<ExpressServer>(ExpressServer)

*Defined in [src/server.ts:15](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/server.ts#L15)*

___

### `Const` logger

• **logger**: *[IServerLogger](interfaces/iserverlogger.md)* = getLogger()

*Defined in [src/server.ts:14](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/server.ts#L14)*

## Functions

###  Logger

▸ **Logger**(): *(Anonymous function)*

*Defined in [src/decorators/logger.ts:6](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/decorators/logger.ts#L6)*

**Returns:** *(Anonymous function)*

___

###  Validator

▸ **Validator**(`schema`: ObjectSchema): *(Anonymous function)*

*Defined in [src/app/middlewares/validator.ts:11](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/middlewares/validator.ts#L11)*

**Parameters:**

Name | Type |
------ | ------ |
`schema` | ObjectSchema |

**Returns:** *(Anonymous function)*

___

###  addSourceMapSupport

▸ **addSourceMapSupport**(): *void*

*Defined in [src/config.ts:17](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/config.ts#L17)*

**Returns:** *void*

___

###  applyMixins

▸ **applyMixins**(`derivedCtor`: any, `baseCtors`: any[]): *void*

*Defined in [src/helpers/utils.ts:216](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/utils.ts#L216)*

**Parameters:**

Name | Type |
------ | ------ |
`derivedCtor` | any |
`baseCtors` | any[] |

**Returns:** *void*

___

###  entityArrayToMap

▸ **entityArrayToMap**<**T**>(`entityArray`: T[], `mapKey`: string): *Map‹any, Partial‹T[]››*

*Defined in [src/helpers/utils.ts:173](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/utils.ts#L173)*

Transform array entities to mapped key column

**`export`**

**Type parameters:**

▪ **T**: *[CoreEntity](classes/coreentity.md)*

**Parameters:**

Name | Type |
------ | ------ |
`entityArray` | T[] |
`mapKey` | string |

**Returns:** *Map‹any, Partial‹T[]››*

___

### `Const` everyOneMinCronJob

▸ **everyOneMinCronJob**(): *void*

*Defined in [src/scripts/cron/example-every-one-minute.ts:4](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/scripts/cron/example-every-one-minute.ts#L4)*

**Returns:** *void*

___

###  getDefaultsQueryOptions

▸ **getDefaultsQueryOptions**(`options`: [IQueryOptions](interfaces/iqueryoptions.md)): *[IQueryOptions](interfaces/iqueryoptions.md)*

*Defined in [src/helpers/utils.ts:67](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/utils.ts#L67)*

Get defaults of QueryOptions filter if no valid ones were obtained from the client

**Parameters:**

Name | Type |
------ | ------ |
`options` | [IQueryOptions](interfaces/iqueryoptions.md) |

**Returns:** *[IQueryOptions](interfaces/iqueryoptions.md)*

___

###  getFilter

▸ **getFilter**(`options`: [IQueryOptions](interfaces/iqueryoptions.md), `countAll`: boolean): *FindManyOptions*

*Defined in [src/helpers/utils.ts:120](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/utils.ts#L120)*

Get repositories find filter from QueryOptions interface

**`export`**

**Parameters:**

Name | Type | Default |
------ | ------ | ------ |
`options` | [IQueryOptions](interfaces/iqueryoptions.md) | - |
`countAll` | boolean | false |

**Returns:** *FindManyOptions*

___

### `Const` getLogger

▸ **getLogger**(): *[ServerLogger](classes/serverlogger.md)‹›*

*Defined in [src/helpers/logger.ts:250](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L250)*

**Returns:** *[ServerLogger](classes/serverlogger.md)‹›*

___

###  getPageOptions

▸ **getPageOptions**(`queryOptions`: [IQueryOptions](interfaces/iqueryoptions.md)): *FindManyOptions*

*Defined in [src/helpers/utils.ts:103](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/utils.ts#L103)*

Generate typeorm repositories find filter for pagination from QueryOptions interface
col

**Parameters:**

Name | Type |
------ | ------ |
`queryOptions` | [IQueryOptions](interfaces/iqueryoptions.md) |

**Returns:** *FindManyOptions*

___

###  getSortOptions

▸ **getSortOptions**(`queryOptions`: [IQueryOptions](interfaces/iqueryoptions.md)): *object*

*Defined in [src/helpers/utils.ts:76](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/utils.ts#L76)*

**Parameters:**

Name | Type |
------ | ------ |
`queryOptions` | [IQueryOptions](interfaces/iqueryoptions.md) |

**Returns:** *object*

___

###  initConfig

▸ **initConfig**(): *void*

*Defined in [src/config.ts:41](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/config.ts#L41)*

**Returns:** *void*

___

###  isDevelopment

▸ **isDevelopment**(): *boolean*

*Defined in [src/helpers/utils.ts:17](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/utils.ts#L17)*

Check for 'development' enviroment

**`export`**

**Returns:** *boolean*

___

###  isProduction

▸ **isProduction**(): *boolean*

*Defined in [src/helpers/utils.ts:21](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/utils.ts#L21)*

**Returns:** *boolean*

___

###  loadDotenvConfig

▸ **loadDotenvConfig**(): *void*

*Defined in [src/config.ts:27](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/config.ts#L27)*

**Returns:** *void*

___

###  mapArrayToEntity

▸ **mapArrayToEntity**<**T**>(`arrayValues`: Partial‹T›[], `model`: object): *T[]*

*Defined in [src/helpers/utils.ts:209](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/utils.ts#L209)*

**Type parameters:**

▪ **T**: *[CoreEntity](classes/coreentity.md)*

**Parameters:**

Name | Type |
------ | ------ |
`arrayValues` | Partial‹T›[] |
`model` | object |

**Returns:** *T[]*

___

###  mapSingleToEntity

▸ **mapSingleToEntity**<**T**>(`values`: Partial‹T›, `model`: object): *T*

*Defined in [src/helpers/utils.ts:202](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/utils.ts#L202)*

**Type parameters:**

▪ **T**: *[CoreEntity](classes/coreentity.md)*

**Parameters:**

Name | Type |
------ | ------ |
`values` | Partial‹T› |
`model` | object |

**Returns:** *T*

___

###  mappingTypeExists

▸ **mappingTypeExists**(`mappingType`: string, `entityRef`: [ICoreEntity](interfaces/icoreentity.md)): *boolean*

*Defined in [src/helpers/utils.ts:158](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/utils.ts#L158)*

Check if mapping exists for given Entity

**`export`**

**Parameters:**

Name | Type |
------ | ------ |
`mappingType` | string |
`entityRef` | [ICoreEntity](interfaces/icoreentity.md) |

**Returns:** *boolean*

___

### `Const` pipe

▸ **pipe**(...`fns`: any[]): *(Anonymous function)*

*Defined in [src/helpers/utils.ts:25](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/utils.ts#L25)*

**Parameters:**

Name | Type |
------ | ------ |
`...fns` | any[] |

**Returns:** *(Anonymous function)*

___

###  queryMapEntity

▸ **queryMapEntity**<**T**, **K**>(`mapColumn`: string, `data`: Partial‹T[]›): *Map‹T[K], Partial‹T[]››*

*Defined in [src/helpers/utils.ts:195](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/utils.ts#L195)*

Map entity queries by entity map type

**`export`**

**Type parameters:**

▪ **T**: *[CoreEntity](classes/coreentity.md)*

▪ **K**: *keyof T*

**Parameters:**

Name | Type |
------ | ------ |
`mapColumn` | string |
`data` | Partial‹T[]› |

**Returns:** *Map‹T[K], Partial‹T[]››*

___

###  strictEnv

▸ **strictEnv**(): *void*

*Defined in [src/config.ts:11](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/config.ts#L11)*

**Returns:** *void*

___

### `Const` strictNodeEnvValueValidator

▸ **strictNodeEnvValueValidator**(`nodeEnvs`: string[]): *(Anonymous function)*

*Defined in [src/helpers/validation/validators.ts:5](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/validation/validators.ts#L5)*

**Parameters:**

Name | Type |
------ | ------ |
`nodeEnvs` | string[] |

**Returns:** *(Anonymous function)*

___

### `Const` stringInclude

▸ **stringInclude**(`expected`: string[]): *(Anonymous function)*

*Defined in [src/helpers/validation/rules.ts:22](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/validation/rules.ts#L22)*

**Parameters:**

Name | Type |
------ | ------ |
`expected` | string[] |

**Returns:** *(Anonymous function)*

___

### `Const` stringValue

▸ **stringValue**(`expected`: string): *(Anonymous function)*

*Defined in [src/helpers/validation/rules.ts:3](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/validation/rules.ts#L3)*

**Parameters:**

Name | Type |
------ | ------ |
`expected` | string |

**Returns:** *(Anonymous function)*

___

###  throwIfNotKeyinObj

▸ **throwIfNotKeyinObj**<**T**, **K**>(`obj`: Partial‹T›, `prop`: K, `validator`: any, `msg`: string): *T[K]*

*Defined in [src/helpers/utils.ts:42](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/utils.ts#L42)*

Object key function validator.
Checks if key K from T exists on Partial<T>.
Also checks T[K] specific defined validator

**`export`**

**Type parameters:**

▪ **T**

▪ **K**: *keyof T*

**Parameters:**

Name | Type | Default |
------ | ------ | ------ |
`obj` | Partial‹T› | - |
`prop` | K | - |
`validator` | any | - |
`msg` | string | `Property key '${prop}' not found in Object` |

**Returns:** *T[K]*

___

###  useContainers

▸ **useContainers**(): *void*

*Defined in [src/config.ts:35](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/config.ts#L35)*

**Returns:** *void*

## Object literals

### `Const` CRON_LEVEL

### ▪ **CRON_LEVEL**: *object*

*Defined in [src/helpers/logger.ts:56](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L56)*

###  name

• **name**: *string* = "CRON"

*Defined in [src/helpers/logger.ts:56](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L56)*

▪ **level**: *object*

*Defined in [src/helpers/logger.ts:56](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L56)*

* **colour**: *string* = "yellow"

* **value**: *number* = 300001

___

### `Const` DATEFILE_APPENDER

### ▪ **DATEFILE_APPENDER**: *object*

*Defined in [src/helpers/logger.ts:33](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L33)*

###  compress

• **compress**: *boolean* = true

*Defined in [src/helpers/logger.ts:37](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L37)*

###  daysToKeep

• **daysToKeep**: *number* = 14

*Defined in [src/helpers/logger.ts:38](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L38)*

###  filename

• **filename**: *string* = LOGGER_FILES_PATH

*Defined in [src/helpers/logger.ts:35](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L35)*

###  keepFileExt

• **keepFileExt**: *boolean* = true

*Defined in [src/helpers/logger.ts:39](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L39)*

###  type

• **type**: *string* = "dateFile"

*Defined in [src/helpers/logger.ts:34](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L34)*

▪ **layout**: *object*

*Defined in [src/helpers/logger.ts:36](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L36)*

* **type**: *string* = "basic"

___

### `Const` DB_LEVEL

### ▪ **DB_LEVEL**: *object*

*Defined in [src/helpers/logger.ts:57](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L57)*

###  name

• **name**: *string* = "DB"

*Defined in [src/helpers/logger.ts:57](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L57)*

▪ **level**: *object*

*Defined in [src/helpers/logger.ts:57](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L57)*

* **colour**: *string* = "cyan"

* **value**: *number* = 200001

___

### `Const` ENTITY_CHECK_REL_OPS

### ▪ **ENTITY_CHECK_REL_OPS**: *object*

*Defined in [src/app/interfaces/controller.interface.ts:30](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/controller.interface.ts#L30)*

###  ownEntity

• **ownEntity**: *false* = false

*Defined in [src/app/interfaces/controller.interface.ts:31](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/controller.interface.ts#L31)*

___

### `Const` LOGGER_APPENDERS

### ▪ **LOGGER_APPENDERS**: *object*

*Defined in [src/helpers/logger.ts:50](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L50)*

###  console

• **console**: *object* = STDOUT_APPENDER

*Defined in [src/helpers/logger.ts:51](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L51)*

#### Type declaration:

* **type**: *string* = "stdout"

* ### **layout**: *object*

  * **type**: *string* = "colored"

###  dateFile

• **dateFile**: *object* = DATEFILE_APPENDER

*Defined in [src/helpers/logger.ts:52](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L52)*

#### Type declaration:

* **compress**: *boolean* = true

* **daysToKeep**: *number* = 14

* **filename**: *string* = LOGGER_FILES_PATH

* **keepFileExt**: *boolean* = true

* **type**: *string* = "dateFile"

* ### **layout**: *object*

  * **type**: *string* = "basic"

___

### `Const` LOGGER_CONFIG

### ▪ **LOGGER_CONFIG**: *object*

*Defined in [src/helpers/logger.ts:59](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L59)*

▪ **__computed**: *object*

*Defined in [src/helpers/logger.ts:60](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L60)*

*Defined in [src/helpers/logger.ts:65](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L65)*

*Defined in [src/helpers/logger.ts:70](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L70)*

* **appendersCategories**: *string[]* = ['console', 'dateFile']

* **expressAppenders**: *RequestHandler‹ParamsDictionary›[]* = [MORGAN_ACCESS_APPENDER]

* **level**: *string* = "info"

▪ **default**: *object*

*Defined in [src/helpers/logger.ts:75](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L75)*

* **appendersCategories**: *string[]* = ['console']

* **expressAppenders**: *undefined[]* = []

* **level**: *string* = "debug"

___

### `Const` LOGGER_LEVELS

### ▪ **LOGGER_LEVELS**: *object*

*Defined in [src/helpers/logger.ts:82](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L82)*

###  __computed

• **__computed**: *object* = DB_LEVEL.level

*Defined in [src/helpers/logger.ts:83](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L83)*

*Defined in [src/helpers/logger.ts:84](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L84)*

#### Type declaration:

* **colour**: *string* = "cyan"

* **value**: *number* = 200001

___

### `Const` NODE_ENV_STRICT_VALUES

### ▪ **NODE_ENV_STRICT_VALUES**: *object*

*Defined in [src/app/interfaces/config.interface.ts:3](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/config.interface.ts#L3)*

###  DEVELOPMENT

• **DEVELOPMENT**: *string* = "development"

*Defined in [src/app/interfaces/config.interface.ts:4](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/config.interface.ts#L4)*

###  PRODUCTION

• **PRODUCTION**: *string* = "production"

*Defined in [src/app/interfaces/config.interface.ts:6](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/config.interface.ts#L6)*

###  STAGING

• **STAGING**: *string* = "staging"

*Defined in [src/app/interfaces/config.interface.ts:5](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/config.interface.ts#L5)*

___

### `Const` OPTS

### ▪ **OPTS**: *object*

*Defined in [src/app/middlewares/validator.ts:4](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/middlewares/validator.ts#L4)*

###  abortEarly

• **abortEarly**: *false* = false

*Defined in [src/app/middlewares/validator.ts:5](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/middlewares/validator.ts#L5)*

▪ **language**: *object*

*Defined in [src/app/middlewares/validator.ts:6](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/middlewares/validator.ts#L6)*

* **key**: *string* = "{{key}} "

___

### `Const` QUERY_OPTIONS

### ▪ **QUERY_OPTIONS**: *object*

*Defined in [src/app/interfaces/controller.interface.ts:18](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/controller.interface.ts#L18)*

###  itemsPerPage

• **itemsPerPage**: *string* = "5"

*Defined in [src/app/interfaces/controller.interface.ts:22](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/controller.interface.ts#L22)*

###  mapping

• **mapping**: *null* = null

*Defined in [src/app/interfaces/controller.interface.ts:21](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/controller.interface.ts#L21)*

###  page

• **page**: *string* = "0"

*Defined in [src/app/interfaces/controller.interface.ts:23](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/controller.interface.ts#L23)*

###  sortColumns

• **sortColumns**: *string[]* = ['id']

*Defined in [src/app/interfaces/controller.interface.ts:19](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/controller.interface.ts#L19)*

###  sortDirections

• **sortDirections**: *[QuerySortOrder](enums/querysortorder.md)[]* = [QuerySortOrder.DESC]

*Defined in [src/app/interfaces/controller.interface.ts:20](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/controller.interface.ts#L20)*

___

### `Const` STDOUT_APPENDER

### ▪ **STDOUT_APPENDER**: *object*

*Defined in [src/helpers/logger.ts:41](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L41)*

###  type

• **type**: *string* = "stdout"

*Defined in [src/helpers/logger.ts:41](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L41)*

▪ **layout**: *object*

*Defined in [src/helpers/logger.ts:41](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/helpers/logger.ts#L41)*

* **type**: *string* = "colored"

___

### `Const` STRICT_ENVS

### ▪ **STRICT_ENVS**: *object*

*Defined in [src/app/interfaces/config.interface.ts:9](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/config.interface.ts#L9)*

▪ **API_URI**: *object*

*Defined in [src/app/interfaces/config.interface.ts:10](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/config.interface.ts#L10)*

* **key**: *string* = "API_URI"

▪ **MYSQL_DATABASE**: *object*

*Defined in [src/app/interfaces/config.interface.ts:27](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/config.interface.ts#L27)*

* **key**: *string* = "MYSQL_DATABASE"

▪ **MYSQL_HOSTNAME**: *object*

*Defined in [src/app/interfaces/config.interface.ts:23](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/config.interface.ts#L23)*

* **key**: *string* = "MYSQL_HOSTNAME"

▪ **MYSQL_PASSWORD**: *object*

*Defined in [src/app/interfaces/config.interface.ts:25](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/config.interface.ts#L25)*

* **key**: *string* = "MYSQL_PASSWORD"

▪ **MYSQL_PORT**: *object*

*Defined in [src/app/interfaces/config.interface.ts:26](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/config.interface.ts#L26)*

* **key**: *string* = "MYSQL_PORT"

▪ **MYSQL_USER**: *object*

*Defined in [src/app/interfaces/config.interface.ts:24](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/config.interface.ts#L24)*

* **key**: *string* = "MYSQL_USER"

▪ **NODE_DEBUG**: *object*

*Defined in [src/app/interfaces/config.interface.ts:22](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/config.interface.ts#L22)*

* **key**: *string* = "NODE_DEBUG"

▪ **NODE_ENV**: *object*

*Defined in [src/app/interfaces/config.interface.ts:11](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/config.interface.ts#L11)*

* **key**: *string* = "NODE_ENV"

* **validator**(): *(Anonymous function)*

▪ **NODE_LOG_DIR**: *object*

*Defined in [src/app/interfaces/config.interface.ts:18](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/config.interface.ts#L18)*

* **key**: *string* = "NODE_LOG_DIR"

▪ **NODE_LOG_FILE**: *object*

*Defined in [src/app/interfaces/config.interface.ts:17](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/config.interface.ts#L17)*

* **key**: *string* = "NODE_LOG_FILE"

▪ **NODE_LOG_LEVEL**: *object*

*Defined in [src/app/interfaces/config.interface.ts:16](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/config.interface.ts#L16)*

* **key**: *string* = "NODE_LOG_LEVEL"

▪ **NODE_MORGAN_LOG**: *object*

*Defined in [src/app/interfaces/config.interface.ts:19](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/config.interface.ts#L19)*

* **key**: *string* = "NODE_MORGAN_LOG"

▪ **NODE_MORGAN_LOG_FMT**: *object*

*Defined in [src/app/interfaces/config.interface.ts:20](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/config.interface.ts#L20)*

* **key**: *string* = "NODE_MORGAN_LOG_FMT"

▪ **NODE_MORGAN_LOG_ROLLING_INTERVAL**: *object*

*Defined in [src/app/interfaces/config.interface.ts:21](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/config.interface.ts#L21)*

* **key**: *string* = "NODE_MORGAN_LOG_ROLLING_INTERVAL"

▪ **SERVER_INTERNAL_PORT**: *object*

*Defined in [src/app/interfaces/config.interface.ts:28](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/interfaces/config.interface.ts#L28)*

* **key**: *string* = "SERVER_INTERNAL_PORT" -->
