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

# `ElectronRPC` (`window.ElectronRPC`) available fields

List of available fields with names of packages and their bundles

## `ElectronRPC.isNil`

#### What is that

[`isNil(value: any): is null | undefined`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Utilities#isnilvalue-any-is-null--undefined)

#### Packages and bundles

* ["electron-rpc-utils"](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Utilities), `electron-rpc-utils.min.js`
* ["electron-rpc-common"](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Common), `electron-rpc-common.min.js`

## `ElectronRPC.resolve`

#### What is that

[`resolve(params?: ChannelsNamesParameters | null | undefined): ChannelsNamesProperties`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Utilities#resolveparams-channelsnamesparameters--null--undefined-channelsnamesproperties)

#### Packages and bundles

* ["electron-rpc-utils"](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Utilities), `electron-rpc-utils.min.js`
* ["electron-rpc-common"](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Common), `electron-rpc-common.min.js`

## `ElectronRPC.AsyncQueue`

#### What is that

[`class AsyncQueue`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Async-Queue#class-asyncqueue)

#### Packages and bundles

* ["electron-rpc-client"](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client), `electron-rpc-client.min.js`
* ["electron-rpc-common"](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Common), `electron-rpc-common.min.js`

## `ElectronRPC.Client`

#### What is that

[`class Client extends Loggable`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client#class-client-extends-loggable)

#### Packages and bundles

* ["electron-rpc-client"](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client), `electron-rpc-client.min.js`
* ["electron-rpc-common"](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Common), `electron-rpc-common.min.js`

## `ElectronRPC.Service`

#### What is that

[`function Service(name: string): ClassDecorator`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client-Services#function-servicename-string-classdecorator)

#### Packages and bundles

* ["electron-rpc-client-services"](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client-Services), `electron-rpc-client-services.min.js`
* ["electron-rpc-common"](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Common), `electron-rpc-common.min.js`

## `ElectronRPC.Procedure`

#### What is that

[`function Procedure(rpcName: string, type?: EnvelopeType): MethodDecorator`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client-Services#function-procedurerpcname-string-type-envelopetype-methoddecorator)

#### Packages and bundles

* ["electron-rpc-client-services"](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client-Services), `electron-rpc-client-services.min.js`
* ["electron-rpc-common"](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Common), `electron-rpc-common.min.js`

## `ElectronRPC.stub`

#### What is that

[`function stub<T>(...args: any[]): T`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client-Services#function-stubtargs-any-t)

#### Packages and bundles

* ["electron-rpc-client-services"](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client-Services), `electron-rpc-client-services.min.js`
* ["electron-rpc-common"](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Common), `electron-rpc-common.min.js`

## `ElectronRPC.bindServicesToClient`

#### What is that

[`function bindServicesToClient(client: Client, services: Function[]): void`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client-Services#function-bindservicestoclientclient-client-services-function-void)

#### Packages and bundles

* ["electron-rpc-client-services"](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client-Services), `electron-rpc-client-services.min.js`
* ["electron-rpc-common"](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Common), `electron-rpc-common.min.js`

## `ElectronRPC.Server`

#### What is that

[`class Server extends Loggable`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Server#class-server-extends-loggable)

#### Packages and bundles

* ["electron-rpc-server"](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Server), `electron-rpc-server.min.js`
* ["electron-rpc-common"](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Common), `electron-rpc-common.min.js`