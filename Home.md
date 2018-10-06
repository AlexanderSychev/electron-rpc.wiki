# Disclaimer
I'm russian, English language is not native for me. Excuse me for some mistakes.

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
  * [`interface Request<A extends any[] = []> extends Envelope`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types#interface-requesta-extends-any---extends-envelope)
  * [`interface Response<R = any> extends Envelope`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types#interface-responser--any-extends-envelope)
 * [Package "electron-rpc-utils"](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Utilities)
   * [`isNil(value: any): is null | undefined`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Utilities#isnilvalue-any-is-null--undefined)
   * [`resolve(params?: ChannelsNamesParameters | null | undefined): ChannelsNamesProperties`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Utilities#resolveparams-channelsnamesparameters--null--undefined-channelsnamesproperties)