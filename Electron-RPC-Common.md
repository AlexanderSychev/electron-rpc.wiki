# What is that?
This is common Electron RPC package which provides all utilities, types, server and client services.

# Installation
```bash
# By NPM
npm install electron-rpc-common --save
# Or by Yarn
yarn install electron-rpc-common --save
```

# Provided entities
* [`interface Resolver`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types#interface-resolver)
* [`const enum RpcChannelDefaultNames`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types#const-enum-rpcchanneldefaultnames)
* [`const enum EnvelopeType`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types#const-enum-envelopetype)
* [`interface ChannelsNamesParameters`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types#interface-channelsnamesparameters)
* [`interface ChannelsNamesProperties`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types#interface-channelsnamesproperties)
* [`interface Envelope`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types#interface-envelope)
* [`interface Request<A extends any[] = any[]> extends Envelope`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types#interface-requesta-extends-any---extends-envelope)
* [`interface Response<R = any> extends Envelope`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types#interface-responser--any-extends-envelope)
* [`interface RequestLoggingFunction`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types#interface-requestloggingfunction)
* [`interface SuccessLoggingFunction`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types#interface-successloggingfunction)
* [`interface ErrorLoggingFunction`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types#interface-errorloggingfunction)
* [`isNil(value: any): is null | undefined`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Utilities#isnilvalue-any-is-null--undefined)
* [`resolve(params?: ChannelsNamesParameters | null | undefined): ChannelsNamesProperties`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Utilities#resolveparams-channelsnamesparameters--null--undefined-channelsnamesproperties)
* [`abstract class Loggable`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Utilities#abstract-class-loggable)
  * [`protected new Loggable()`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Utilities#constructor)
  * [`public setRequestLogger(requestLogger: RequestLoggingFunction | null): void`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Utilities#public-setrequestloggerrequestlogger-requestloggingfunction--null-void)
  * [`public setSuccessLogger(requestLogger: RequestLoggingFunction | null): void`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Utilities#public-setsuccessloggerrequestlogger-requestloggingfunction--null-void)
  * [`public setErrorLogger(errorLogger: RequestLoggingFunction | null): void`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Utilities#public-seterrorloggererrorlogger-requestloggingfunction--null-void)
  * [`protected logRequest(envelope: Envelope, args: any[]): void`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Utilities#protected-logrequestenvelope-envelope-args-any-void)
  * [`protected logSuccess(envelope: Envelope, args: any[], response: any): void`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Utilities#protected-logsuccessenvelope-envelope-args-any-response-any-void)
  * [`protected logError(envelope: Envelope, args: any[], error: string): void`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Utilities#protected-logerrorenvelope-envelope-args-any-error-string-void)
* [`interface ClientParameters extends ChannelsNamesParameters`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client#interface-clientparameters-extends-channelsnamesparameters)
* [`interface RequestParams<A extends any[] = any[]>`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client#interface-requestparamsa-extends-any--any)
* [`class Client`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client#class-client)
  * [`new Client(params: ClientParameters)`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client#constructor)
  * [`Client.prototype.request<A extends any[] = any[], R = any>(params: RequestParams<A>): Promise<R>`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client#clientprototyperequesta-extends-any--any-r--anyparams-requestparamsa-promiser)
  * [`Client.prototype.nonblocking<A extends any[] = any[], R = any>(procedure: string, ...args: A): Promise<R>`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client#clientprototypenonblockinga-extends-any--any-r--anyprocedure-string-args-a-promiser)
  * [`Client.prototype.blocking<A extends any[] = any[], R = any>(procedure: string, ...args: A): Promise<R>`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client#clientprototypeblockinga-extends-any--any-r--anyprocedure-string-args-a-promiser)
* [`class Server`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Server#class-server)
  * [`new Server(bus: IpcMain | IpcRenderer, resolver: Resolver, channels?: ChannelsNamesParameters | null | undefined)`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Server#constructor)
  * [`Server.prototype.start(): void`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Server#serverprototypestart-void)
  * [`Server.prototype.stop(): void`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Server#serverprototypestop-void)