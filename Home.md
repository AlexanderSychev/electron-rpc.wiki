# Disclaimer
I'm russian, English language is not native for me. Excuse me for some mistakes.

# About
This packages provides implementation of Remote Procedure Call (RPC) Protocol for Electron Inter-Process Communication (IPC) utilities. Implementation is isomorphic, RPC Client and RPC Server can be created at Main and at Render processes.

# Contents
* [Package "electron-rpc-types"](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types)
  * [`interface Resolver`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types---Resolver)
  * [`const enum RpcChannelDefaultNames`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types:-RpcChannelDefaultNames)
  * [`const enum EnvelopeType`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types:-EnvelopeType)
  * [`interface ChannelsNamesParameters`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types:-ChannelsNamesParameters)
  * [`Envelope`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types:--Envelope)
  * [`interface Request<A extends any[] = []> extends Envelope`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types:-Request)
  * [`interface Response<R = any> extends Envelope`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types:-Response)
 * [Package "electron-rpc-utils"](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Utilities)