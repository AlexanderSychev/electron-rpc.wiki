# What is that?
This. is a packages with common utility functions and classes for all Electron RPC packages

# Installation

```bash
# By NPM
npm install electron-rpc-utils --save
# Or by Yarn
yarn add electron-rpc-utils --save
```

# API

## Contents

* [`isNil(value: any): is null | undefined`](#isnilvalue-any-is-null--undefined)
* [`resolve(params?: ChannelsNamesParameters | null | undefined): ChannelsNamesProperties`](#resolveparams-channelsnamesparameters--null--undefined-channelsnamesproperties)
* [`abstract class Loggable`](#abstract-class-loggable)
  * [`protected new Loggable()`](#constructor)
  * [`public setRequestLogger(requestLogger: RequestLoggingFunction | null): void`](#public-setrequestloggerrequestlogger-requestloggingfunction--null-void)
  * [`public setSuccessLogger(requestLogger: RequestLoggingFunction | null): void`](#public-setsuccessloggerrequestlogger-requestloggingfunction--null-void)
  * [`public setErrorLogger(errorLogger: RequestLoggingFunction | null): void`](#public-seterrorloggererrorlogger-requestloggingfunction--null-void)
  * [`protected logRequest(envelope: Envelope, args: any[]): void`](#protected-logrequestenvelope-envelope-args-any-void)
  * [`protected logSuccess(envelope: Envelope, args: any[], response: any): void`](#protected-logsuccessenvelope-envelope-args-any-response-any-void)
  * [`protected logError(envelope: Envelope, args: any[], error: string): void`](#protected-logerrorenvelope-envelope-args-any-error-string-void)

## `isNil(value: any): is null | undefined`

### Arguments

| Name    | Type  | Description    |
|---------|-------|----------------|
| `value` | `any` | Value to check |

### Returns

`true` if `value` is `null` or `undefined`. For any other values always returns `true`

## `resolve(params?: ChannelsNamesParameters | null | undefined): ChannelsNamesProperties`

### Arguments

| Name     | Type  | Is required | Description    |
|----------|-------|-------------|----------------|
| `params` | [`ChannelsNamesParameters`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types#interface-channelsnamesparameters) or `null` or `undefined` | No | Parameters object to resolve

### Returns

[`ChannelsNamesProperties`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types#interface-channelsnamesproperties) - resolved RPC request and response channels names.

## `abstract class Loggable`

Abstract loggable entity.

### Constructor

#### `protected new Loggable()`

Abstract class, constructor has no arguments.

```typescript
import { Loggable } from 'electron-rpc-utils';
export class MyClass {
    public constructor() {
        super();
    }
}
```

### Methods

#### `public setRequestLogger(requestLogger: RequestLoggingFunction | null): void`

Add request logging function. To remove existing logging function use `null` ar argument.

##### Arguments

| Name | Type | Description |
|------|------|-------------|
| `requestLogger` | [`RequestLoggingFunction`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types#interface-requestloggingfunction) or `null` | Logging function or `null` |

#### `public setSuccessLogger(requestLogger: RequestLoggingFunction | null): void`

Add success logging function. To remove existing logging function use `null` ar argument.

##### Arguments

| Name | Type | Description |
|------|------|-------------|
| `successLogger` | [`SuccessLoggingFunction`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types#interface-successloggingfunction) or `null` | Logging function or `null` |

#### `public setErrorLogger(errorLogger: RequestLoggingFunction | null): void`

Add error logging function. To remove existing logging function use `null` ar argument.

##### Arguments

| Name | Type | Description |
|------|------|-------------|
| `errorLogger` | [`ErrorLoggingFunction`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types#interface-errorloggingfunction) or `null` | Logging function or `null` |

#### `protected logRequest(envelope: Envelope, args: any[]): void`

Log request (if logger function not defined will do nothing).

##### Arguments

| Name       | Type                                       | Description                |
|------------|--------------------------------------------|----------------------------|
| `envelope` | [`EnvelopeType`](#const-enum-envelopetype) | Common envelope data       |
| `args`     | `any[]`                                    | Remote procedure arguments |

#### `protected logSuccess(envelope: Envelope, args: any[], response: any): void`

Log success (if logger function not defined will do nothing).

##### Arguments

| Name       | Type                                       | Description                |
|------------|--------------------------------------------|----------------------------|
| `envelope` | [`EnvelopeType`](#const-enum-envelopetype) | Common envelope data       |
| `args`     | `any[]`                                    | Remote procedure arguments |
| `response` | `any`                                      | Remote procedure result    |

#### `protected logError(envelope: Envelope, args: any[], error: string): void`

Log error (if logger function not defined will do nothing).

##### Arguments

| Name       | Type                                       | Description                |
|------------|--------------------------------------------|----------------------------|
| `envelope` | [`EnvelopeType`](#const-enum-envelopetype) | Common envelope data       |
| `args`     | `any[]`                                    | Remote procedure arguments |
| `error`    | `string`                                   | Remote procedure result    |