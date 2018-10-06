# What is that?
RPC Client service class for Electron RPC

# Installation
```bash
# By NPM
npm install electron-rpc-client --save
# Or by Yarn
yarn add electron-rpc-client --save
```

# API

## Contents

* [`interface ClientParameters extends ChannelsNamesParameters`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client#interface-clientparameters-extends-channelsnamesparameters)
* [`interface RequestParams<A extends any[] = any[]>`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client#interface-requestparamsa-extends-any--any)
* [`class Client`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client#class-client)
  * [`new Client(params: ClientParameters)`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client#constructor)
  * [`Client.prototype.request<A extends any[] = any[], R = any>(params: RequestParams<A>): Promise<R>`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client#clientprototyperequesta-extends-any--any-r--anyparams-requestparamsa-promiser)
  * [`Client.prototype.nonblocking<A extends any[] = any[], R = any>(procedure: string, ...args: A): Promise<R>`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client#clientprototypenonblockinga-extends-any--any-r--anyprocedure-string-args-a-promiser)
  * [`Client.prototype.blocking<A extends any[] = any[], R = any>(procedure: string, ...args: A): Promise<R>`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client#clientprototypeblockinga-extends-any--any-r--anyprocedure-string-args-a-promiser)

## `interface ClientParameters extends ChannelsNamesParameters`

[`Client`](#class-client) class constructor parameters object. Extends interface [`ChannelsNamesParameters`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types#interface-channelsnamesparameters).

### Fields

| Name | Type | Description |
|------|------|-------------|
| `receiver` | [`ipcRenderer`](https://electronjs.org/docs/api/ipc-renderer#ipcrenderer) for Render Process, [`ipcMain`](https://electronjs.org/docs/api/ipc-main#ipcmain) for Main Process | Messages receiver
| `sender` |  [`ipcRenderer`](https://electronjs.org/docs/api/ipc-renderer#ipcrenderer) for Render Process,  [`webContents`](https://electronjs.org/docs/api/web-contents#webcontents) for Main Process | Messages sender

## `interface RequestParams<A extends any[] = any[]>`

Parameters for [`request`](#clientprototyperequesta-extends-any--any-r--anyparams-requestparamsa-promiser) method of [`Client`](#class-client) class.

### Generic types

| Name | Extends | Default | Description                      |
|------|---------|---------|----------------------------------|
| `A`  | `any[]` | `any[]` | Remote procedure arguments tuple |

### Fields

| Name        | Required | Type           | Default value             | Description                |
|-------------|----------|----------------|---------------------------|----------------------------|
| `procedure` | Yes      | `string`       | -                         | Remote procedure name      |
| `type`      | No       | [`EnvelopeType`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types#const-enum-envelopetype) | `'EnvelopeType.BLOCKING'` | Type of request envelope   |
| `args`      | No       | `A`            | `[]`                      | Remote procedure arguments |

## `class Client`

RCP Client service class

### Constructor

```typescript
import { Client } from 'electron-rpc-client';
const client = new Client(params: ClientParameters)
```

#### Arguments

| Name     | Type | Description |
|----------|------|-------------|
| `params` | [`ClientParameters`](#interface-clientparameters-extends-channelsnamesparameters) | service parameters |

### Methods

#### `Client.prototype.request<A extends any[] = any[], R = any>(params: RequestParams<A>): Promise<R>`

Common request sending method

##### Generic types

| Name | Extends | Default | Description                      |
|:----:|:-------:|:-------:|----------------------------------|
| `A`  | `any[]` | `any[]` | Remote procedure arguments tuple |
| `R`  | -       | `any`   | Remote procedure result type     |

##### Arguments

| Name     | Type                                                             | Description        |
|----------|------------------------------------------------------------------|--------------------|
| `params` | [`RequestParams<A>`](#interface-requestparamsa-extends-any--any) | Request parameters |

##### Returns

`Promise` with remote procedure result `R`.

#### `Client.prototype.nonblocking<A extends any[] = any[], R = any>(procedure: string, ...args: A): Promise<R>`

Nonblocking (`'EnvelopeType.NONBLOCKING'`) request sending.

##### Generic types

| Name | Extends | Default | Description                      |
|:----:|:-------:|:-------:|----------------------------------|
| `A`  | `any[]` | `any[]` | Remote procedure arguments tuple |
| `R`  | -       | `any`   | Remote procedure result type     |

##### Arguments

| Name        | Type     | Description                |
|-------------|----------|----------------------------|
| `procedure` | `string` | Remote procedure name      |
| `...args`   | `A`      | Remote procedure arguments |

#### `Client.prototype.blocking<A extends any[] = any[], R = any>(procedure: string, ...args: A): Promise<R>`

Blocking (`'EnvelopeType.BLOCKING'`) request sending.

##### Generic types

| Name | Extends | Default | Description                      |
|:----:|:-------:|:-------:|----------------------------------|
| `A`  | `any[]` | `any[]` | Remote procedure arguments tuple |
| `R`  | -       | `any`   | Remote procedure result type     |

##### Arguments

| Name        | Type     | Description                |
|-------------|----------|----------------------------|
| `procedure` | `string` | Remote procedure name      |
| `...args`   | `A`      | Remote procedure arguments |