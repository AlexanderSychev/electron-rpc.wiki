# What is that?
RPC Server service for Electron RPC

# Installation
```bash
# By NPM
npm install electron-rpc-server --save
# Or by Yarn
yarn add electron-rpc-server --save
```

# API

## Contents
* [`class Server`](#class-server)
  * [`new Server(bus: IpcMain | IpcRenderer, resolver: Resolver, channels?: ChannelsNamesParameters | null | undefined)`](#constructor)
  * [`Server.prototype.start(): void`](#serverprototypestart-void)
  * [`Server.prototype.stop(): void`](#serverprototypestop-void)

## `class Server`

RPC Server service

### Constructor

```typescript
import { ipcMain } from 'electron';
import { Server } from 'electron-rpc-server';

const sleep = (ms: number): Promise<void> => new Promise(resolve => setTimeout(resolve, ms));

const server = new Server(ipcMain, {
    nonblocking: async () => {
        console.log('nonblocking started');
        await sleep(1000);
        console.log('nonblocking done');
    },
    blocking: async () => {
        console.log('blocking started');
        await sleep(1000);
        console.log('blocking done');
    },
    foo: async () => {
        console.log('withResult');
        await sleep(500);
        return 'bar';
    },
    echo: async (message: string) => {
        console.log(`echo ${message}`);
        return message;
    },
});
```

#### Arguments

| Name | Type | Required | Description |
|------|------|----------|-------------|
| bus      | [`ipcRenderer`](https://electronjs.org/docs/api/ipc-renderer#ipcrenderer) for Render Process, [`ipcMain`](https://electronjs.org/docs/api/ipc-main#ipcmain) for Main Process | Yes | IPC messages bus instance |
| resolver | [`interface Resolver`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types#interface-resolver) | Yes | Dictionary of procedures to remote calling. Functions can receive any arguments and returns any values |
| channels | [`interface ChannelsNamesParameters`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types#interface-channelsnamesparameters) | No | Request and response IPC channels names |

### Methods

#### `Server.prototype.start(): void`

Start RPC server - attach listeners to request and response events.

#### `Server.prototype.stop(): void`

Stop RPC server - detach listeners from requests and response events.