[fullstack-test-server - v1.0.0](../README) › [Globals](../globals) › [ErrorHandlerMiddleware](errorhandlermiddleware)

# Class: ErrorHandlerMiddleware

## Hierarchy

- **ErrorHandlerMiddleware**

## Implements

- ExpressErrorMiddlewareInterface

## Index

### Constructors

- [constructor](errorhandlermiddleware#constructor)

### Properties

- [isProduction](errorhandlermiddleware#isproduction)
- [logger](errorhandlermiddleware#private-logger)

### Methods

- [error](errorhandlermiddleware#error)
- [logAllErrors](errorhandlermiddleware#private-logallerrors)

## Constructors

### constructor

\+ **new ErrorHandlerMiddleware**(`logger`: [IServerLogger](../interfaces/iserverlogger)): _[ErrorHandlerMiddleware](errorhandlermiddleware)_

_Defined in [src/app/middlewares/error.middleware.ts:15](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/middlewares/error.middleware.ts#L15)_

**Parameters:**

| Name     | Type                                         |
| -------- | -------------------------------------------- |
| `logger` | [IServerLogger](../interfaces/iserverlogger) |

**Returns:** _[ErrorHandlerMiddleware](errorhandlermiddleware)_

## Properties

### isProduction

• **isProduction**: _boolean_ = isProduction()

_Defined in [src/app/middlewares/error.middleware.ts:15](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/middlewares/error.middleware.ts#L15)_

---

### `Private` logger

• **logger**: _[IServerLogger](../interfaces/iserverlogger)_

_Defined in [src/app/middlewares/error.middleware.ts:17](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/middlewares/error.middleware.ts#L17)_

## Methods

### error

▸ **error**(`error`: HttpError, `req`: express.Request, `res`: express.Response, `next`: express.NextFunction): _void_

_Defined in [src/app/middlewares/error.middleware.ts:23](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/middlewares/error.middleware.ts#L23)_

**Parameters:**

| Name    | Type                 |
| ------- | -------------------- |
| `error` | HttpError            |
| `req`   | express.Request      |
| `res`   | express.Response     |
| `next`  | express.NextFunction |

**Returns:** _void_

---

### `Private` logAllErrors

▸ **logAllErrors**(`errors`: any): _void_

_Defined in [src/app/middlewares/error.middleware.ts:19](https://github.com/juanitopons/fullstack-test/blob/fffbccb/server/src/app/middlewares/error.middleware.ts#L19)_

**Parameters:**

| Name     | Type |
| -------- | ---- |
| `errors` | any  |

**Returns:** _void_
