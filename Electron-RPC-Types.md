# What is that?
This is common types for other Electron RPC packages.

# Installation
```bash
# By NPM
npm install electron-rpc-types --save
# Or by Yarn
yarn install electron-rpc-types --save
```
# Types

## `interface Resolver`

Dictionary of functions which can receive receive any arguments and returns any values:

```typescript
import { Resolver } from 'electron-rpc-types';

import { User, UserUseCases } from './layers/domain';

const userUseCases: UserUseCases = new UserUseCases();

const resolver: Resolver = {
    getUser: async (id: string): Promise<User> => userUseCases.getUser(id),
    removeUser: async (id: string): Promise<User> => userUseCases.removeUser(id),
    createUser: async (name: string, password?: string): Promise<User> => userUseCases.createUser(name, password),
    updateUser: async (id: string, name: string, password?: string): Promise<User> => userUseCases.updateUser(
        id,
        name,
        password
    ),
};
```
## `const enum RpcChannelDefaultNames`
Default Electron IPC responses and requests channels names. Constant enumeration for TypeScript code, will be replaced to constant values after compilation. In JavaScript you can require enumeration object.

### Values:

| Name       | Equals                              | Description                      |
|------------|-------------------------------------|----------------------------------|
| `REQUEST`  | `"RpcChannelDefaultNames.REQUEST"`  | Request IPC channel default name |
| `RESPONSE` | `"RpcChannelDefaultNames.RESPONSE"` | Eequest IPC channel default name |

### Examples

**TypeScript:**
```typescript
import { RpcChannelDefaultNames } from 'electron-rpc-types';

// Right side will be replaced to "RpcChannelDefaultNames.REQUEST" string
const DEFAULT_REQUEST_CHANNEL_NAME: string = RpcChannelDefaultNames.REQUEST;
// Right side will be replaced to "RpcChannelDefaultNames.RESPONSE" string
const DEFAULT_RESPONSE_CHANNEL_NAME: string = RpcChannelDefaultNames.RESPONSE;
```

**JavaScript:**
```javascript
'use strict';

const { RpcChannelDefaultNames } = require('electron-rpc-types');

// Real JS object required, no replacements
const DEFAULT_REQUEST_CHANNEL_NAME = RpcChannelDefaultNames.REQUEST;
const DEFAULT_RESPONSE_CHANNEL_NAME = RpcChannelDefaultNames.RESPONSE;
```

## `interface ChannelsNamesProperties`
[`ChannelsNamesParameters`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types:-ChannelsNamesParameters) resolved by [`resolve`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Utilities#resolveparams-channelsnamesparameters--null--undefined-channelsnamesproperties) function at ["electron-rpc-utils"](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Utilities) package - all fields are exists and they are a strings.

### Fields:

| Name                     | Type     | Is required | Description                                |
|--------------------------|----------|-------------|--------------------------------------------|
| `rpcRequestChannelName`  | `string` | Yes         | Name of Electron channel for RPC requests  |
| `rpcResponseChannelName` | `string` | Yes         | Name of Electron channel for RPC responses |


* [`const enum EnvelopeType`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types:-EnvelopeType)
* [`interface ChannelsNamesParameters`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types:-ChannelsNamesParameters)
* [`Envelope`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types:--Envelope)
* [`interface Request<A extends any[] = []> extends Envelope`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types:-Request)
* [`interface Response<R = any> extends Envelope`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types:-Response)

## `interface ChannelsNamesParameters`
Request and response IPC channels names parameters - all fields are optional, and will be automatically resolved to [`ChannelsNamesProperties`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types:--ChannelsNamesProperties) by [`resolve`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Utilities#resolveparams-channelsnamesparameters--null--undefined-channelsnamesproperties) function at ["electron-rpc-utils"](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Utilities) package.

### Fields:

| Name                     | Type                              | Is required | Description                     |
|--------------------------|-----------------------------------|-------------|---------------------------------|
| `rpcRequestChannelName`  | `string` or `null` or `undefined` | No          | Name of Electron channel for RPC requests  |
| `rpcResponseChannelName` | `string` or `null` or `undefined` | No          | Name of Electron channel for RPC responses |