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

* [`const enum RpcChannelDefaultNames`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types:-RpcChannelDefaultNames)
* [`const enum EnvelopeType`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types:-EnvelopeType)
* [`interface ChannelsNamesParameters`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types:-ChannelsNamesParameters)
* [`Envelope`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types:--Envelope)
* [`interface Request<A extends any[] = []> extends Envelope`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types:-Request)
* [`interface Response<R = any> extends Envelope`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types:-Response)