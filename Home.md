# Disclaimer
[I am](https://github.com/AlexanderSychev) russian, English language is not native for me. Excuse me for some mistakes.

# About
This packages provides implementation of Remote Procedure Call (RPC) Protocol for Electron Inter-Process Communication (IPC) utilities. Implementation is isomorphic, RPC Client and RPC Server can be created at Main and at Render processes.

# Contents
* [Package "electron-rpc-types"](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types)
  * [`interface Resolver`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types#interface-resolver)
  * [`const enum RpcChannelDefaultNames`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types#const-enum-rpcchanneldefaultnames)
  * [`const enum EnvelopeType`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types#const-enum-envelopetype)
  * [`interface ChannelsNamesParameters`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types#interface-channelsnamesparameters)
  * [`interface ChannelsNamesProperties`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types#interface-channelsnamesproperties)
  * [`interface Envelope`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types#interface-envelope)
  * [`interface Request<A extends any[] = any[]> extends Envelope`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types#interface-requesta-extends-any---extends-envelope)
  * [`interface Response<R = any> extends Envelope`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types#interface-responser--any-extends-envelope)
* [Package "electron-rpc-utils"](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Utilities)
  * [`isNil(value: any): is null | undefined`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Utilities#isnilvalue-any-is-null--undefined)
  * [`resolve(params?: ChannelsNamesParameters | null | undefined): ChannelsNamesProperties`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Utilities#resolveparams-channelsnamesparameters--null--undefined-channelsnamesproperties)
* [Package "electron-rpc-client"](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client)
  * [`interface ClientParameters extends ChannelsNamesParameters`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client#interface-clientparameters-extends-channelsnamesparameters)
  * [`interface RequestParams<A extends any[] = any[]>`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client#interface-requestparamsa-extends-any--any)
  * [`class Client`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client#class-client)
    * [`new Client(params: ClientParameters)`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client#constructor)
    * [`Client.prototype.request<A extends any[] = any[], R = any>(params: RequestParams<A>): Promise<R>`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client#clientprototyperequesta-extends-any--any-r--anyparams-requestparamsa-promiser)
    * [`Client.prototype.nonblocking<A extends any[] = any[], R = any>(procedure: string, ...args: A): Promise<R>`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client#clientprototypenonblockinga-extends-any--any-r--anyprocedure-string-args-a-promiser)
    * [`Client.prototype.blocking<A extends any[] = any[], R = any>(procedure: string, ...args: A): Promise<R>`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client#clientprototypeblockinga-extends-any--any-r--anyprocedure-string-args-a-promiser)
* [Package "electron-rpc-server"](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Server)
  * [`class Server`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Server#class-server)
    * [`new Server(bus: IpcMain | IpcRenderer, resolver: Resolver, channels?: ChannelsNamesParameters | null | undefined)`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Server#constructor)
    * [`Server.prototype.start(): void`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Server#serverprototypestart-void)
    * [`Server.prototype.stop(): void`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Server#serverprototypestop-void)
* [Package "electron-rpc-common"](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Common)
* [Render process (browser) usage](https://github.com/AlexanderSychev/electron-rpc/wiki/Render-process-(browser)-usage)
  * [Bundles](https://github.com/AlexanderSychev/electron-rpc/wiki/Render-process-(browser)-usage#bundles)
  * [Using with Webpack](https://github.com/AlexanderSychev/electron-rpc/wiki/Render-process-(browser)-usage#using-with-webpack)
  * [`ElectronRPC` (`window.ElectronRPC`) signature table](https://github.com/AlexanderSychev/electron-rpc/wiki/Render-process-(browser)-usage#electronrpc-windowelectronrpc-signature-table)