# Basics

For render process (Chromium browser instance) you can use browser bundles which provides their entities (except interfaces and types) as fields of `ElectronRPC` (`window.ElectronRPC`) global variable.

## Contents
* [Bundles](#bundles)
* [Using with Webpack](#using-with-webpack)
* [`ElectronRPC` (`window.ElectronRPC`) signature table](#electronrpc-windowelectronrpc-signature-table)

# Bundles

Each package has a client-side JS bundle at `lib/` subdirectory which calls `<package-name>.min.js`. For example, package ["electron-rpc-client"](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client), installed at your `node_modules` has a client-side JS bundle `electron-rpc-client.min.js` at `node_modules/electron-rpc-client/lib/` directory.

# Using with Webpack

You can add needed Electron RPC package at `externals` map at Webpack Configuration and module importing will be replaced global variable calling:

```javascript
module.exports = {
    // ...
    // Other configuration fields
    // ...
    externals: {
        // ...
        // Other externals
        // //
        'electron-rpc-common': 'ElectronRPC',
    },
};
```

# `ElectronRPC` (`window.ElectronRPC`) signature table

* ## `ElectronRPC.isNil`

  #### What is
  [`isNil(value: any): is null | undefined`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Utilities#isnilvalue-any-is-null--undefined)

  #### Package(s)

  * ["electron-rpc-utils"](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Utilities)
  * ["electron-rpc-common"](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Common)

  #### Bundle(s)

  * `electron-rpc-utils.min.js`
  * `electron-rpc-common.min.js`

| Field name | What is (link) | Package(s) | Bundle(s) |
|------------|----------------|------------|-----------|
| `ElectronRPC.resolve` | [`resolve(params?: ChannelsNamesParameters \| null \| undefined): ChannelsNamesProperties`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Utilities#resolveparams-channelsnamesparameters--null--undefined-channelsnamesproperties) | ["electron-rpc-utils"](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Utilities)<br>["electron-rpc-common"](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Common) | `electron-rpc-utils.min.js`<br>`electron-rpc-common.min.js` |
| `ElectronRPC.AsyncQueue` | [`class AsyncQueue`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Async-Queue#class-asyncqueue) | ["electron-rpc-client"](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client)<br>["electron-rpc-common"](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Common) | `electron-rpc-client.min.js`<br>`electron-rpc-common.min.js` |
| `ElectronRPC.Client` | [`class Client extends Loggable`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client#class-client-extends-loggable) | ["electron-rpc-client"](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client)<br>["electron-rpc-common"](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Common) | `electron-rpc-client.min.js`<br>`electron-rpc-common.min.js` |
| `ElectronRPC.Service` | [`function Service(name: string): ClassDecorator`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client-Services#function-servicename-string-classdecorator) | ["electron-rpc-client-services"](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client-Services)<br>["electron-rpc-common"](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Common) | `electron-rpc-client-services.min.js`<br>`electron-rpc-common.min.js` |
| `ElectronRPC.Procedure` | [`function Procedure(rpcName: string, type?: EnvelopeType): MethodDecorator`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client-Services#function-procedurerpcname-string-type-envelopetype-methoddecorator) | ["electron-rpc-client-services"](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client-Services)<br>["electron-rpc-common"](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Common) | `electron-rpc-client-services.min.js`<br>`electron-rpc-common.min.js` |
| `ElectronRPC.stub` | [`function stub<T>(...args: any[]): T`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client-Services#function-stubtargs-any-t) | ["electron-rpc-client-services"](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client-Services)<br>["electron-rpc-common"](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Common) | `electron-rpc-client-services.min.js`<br>`electron-rpc-common.min.js` |
| `ElectronRPC.bindServicesToClient` | [`function bindServicesToClient(client: Client, services: Function[]): void`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client-Services#function-bindservicestoclientclient-client-services-function-void) | ["electron-rpc-client-services"](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client-Services)<br>["electron-rpc-common"](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Common) | `electron-rpc-client-services.min.js`<br>`electron-rpc-common.min.js` |
| `ElectronRPC.Server` | [`class Server extends Loggable`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Server#class-server-extends-loggable) | ["electron-rpc-server"](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Server)<br>["electron-rpc-common"](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Common) | `electron-rpc-server.min.js`<br>`electron-rpc-common.min.js` |