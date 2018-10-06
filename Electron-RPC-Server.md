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
* [`class Server`](#class-server-extends-loggable)
  * [`new Server(bus: IpcMain | IpcRenderer, resolver: Resolver, channels?: ChannelsNamesParameters | null | undefined)`](#constructor)
  * [`public start(): void`](#public-start-void)
  * [`public stop(): void`](#public-stop-void)

## `class Server extends Loggable`

RPC Server service. Extends [`Loggable`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Utilities#abstract-class-loggable) class.

### Constructor

#### `public new Server(bus: IpcMain | IpcRenderer, resolver: Resolver, channels?: ChannelsNamesParameters | null | undefined)`

#### Arguments

| Name | Type | Required | Description |
|------|------|----------|-------------|
| bus      | [`ipcRenderer`](https://electronjs.org/docs/api/ipc-renderer#ipcrenderer) for Render Process, [`ipcMain`](https://electronjs.org/docs/api/ipc-main#ipcmain) for Main Process | Yes | IPC messages bus instance |
| resolver | [`interface Resolver`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types#interface-resolver) | Yes | Dictionary of procedures to remote calling. Functions can receive any arguments and returns any values |
| channels | [`interface ChannelsNamesParameters`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types#interface-channelsnamesparameters) | No | Request and response IPC channels names |

### Methods

#### `public start(): void`

Start RPC server - attach listeners to request and response events.

#### `public stop(): void`

Stop RPC server - detach listeners from requests and response events.