[fullstack-test-server - v1.0.0](../README.md) › [Globals](../globals.md) › [ErrorHandlerMiddleware](errorhandlermiddleware.md)

# Class: ErrorHandlerMiddleware

## Hierarchy

* **ErrorHandlerMiddleware**

## Implements

* ExpressErrorMiddlewareInterface

## Index

### Constructors

* [constructor](errorhandlermiddleware.md#constructor)

### Properties

* [isProduction](errorhandlermiddleware.md#isproduction)
* [logger](errorhandlermiddleware.md#private-logger)

### Methods

* [error](errorhandlermiddleware.md#error)
* [logAllErrors](errorhandlermiddleware.md#private-logallerrors)

## Constructors

###  constructor

\+ **new ErrorHandlerMiddleware**(`logger`: [IServerLogger](../interfaces/iserverlogger.md)): *[ErrorHandlerMiddleware](errorhandlermiddleware.md)*

*Defined in [src/app/middlewares/error.middleware.ts:15](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/middlewares/error.middleware.ts#L15)*

**Parameters:**

Name | Type |
------ | ------ |
`logger` | [IServerLogger](../interfaces/iserverlogger.md) |

**Returns:** *[ErrorHandlerMiddleware](errorhandlermiddleware.md)*

## Properties

###  isProduction

• **isProduction**: *boolean* = isProduction()

*Defined in [src/app/middlewares/error.middleware.ts:15](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/middlewares/error.middleware.ts#L15)*

___

### `Private` logger

• **logger**: *[IServerLogger](../interfaces/iserverlogger.md)*

*Defined in [src/app/middlewares/error.middleware.ts:17](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/middlewares/error.middleware.ts#L17)*

## Methods

###  error

▸ **error**(`error`: HttpError, `req`: express.Request, `res`: express.Response, `next`: express.NextFunction): *void*

*Defined in [src/app/middlewares/error.middleware.ts:23](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/middlewares/error.middleware.ts#L23)*

**Parameters:**

Name | Type |
------ | ------ |
`error` | HttpError |
`req` | express.Request |
`res` | express.Response |
`next` | express.NextFunction |

**Returns:** *void*

___

### `Private` logAllErrors

▸ **logAllErrors**(`errors`: any): *void*

*Defined in [src/app/middlewares/error.middleware.ts:19](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/middlewares/error.middleware.ts#L19)*

**Parameters:**

Name | Type |
------ | ------ |
`errors` | any |

**Returns:** *void*
