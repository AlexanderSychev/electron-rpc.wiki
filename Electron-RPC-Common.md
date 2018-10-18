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
* [`interface TaskBody<A extends any[] = any[], R = any>`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Async-Queue#interface-taskbodya-extends-any--any-r--any)
* [`interface TaskResult<A extends any[] = any[], R = any>`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Async-Queue#interface-taskresulta-extends-any--any-r--any)
* [`class AsyncQueue`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Async-Queue#class-asyncqueue)
  * [`public new AsyncQueue()`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Async-Queue#constructor)
  * [`public push<A extends any[] = any[], R = any>(body: TaskBody<A, R>, ...args: A): Promise<TaskResult<A, R>>`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Async-Queue#public-pusha-extends-any--any-r--anybody-taskbodya-r-args-a-promisetaskresulta-r)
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
* [`new Client(params: ClientParameters)`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client#constructor)
  * [`public request<A extends any[] = any[], R = any>(params: RequestParams<A>): Promise<R>`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client#public-requesta-extends-any--any-r--anyparams-requestparamsa-promiser)
  * [`public nonblocking<A extends any[] = any[], R = any>(procedure: string, ...args: A): Promise<R>`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client#public-nonblockinga-extends-any--any-r--anyprocedure-string-args-a-promiser)
  * [`public blocking<A extends any[] = any[], R = any>(procedure: string, ...args: A): Promise<R>`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client#public-blockinga-extends-any--any-r--anyprocedure-string-args-a-promiser)
* [`function Service(name: string): ClassDecorator`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client-Services#function-servicename-string-classdecorator)
* [`function Procedure(rpcName: string, type?: EnvelopeType): MethodDecorator`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client-Services#function-procedurerpcname-string-type-envelopetype-methoddecorator)
* [`function stub<T>(...args: any[]): T`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client-Services#function-stubtargs-any-t)
* [`function bindServicesToClient(client: Client, services: Function[]): void`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client-Services#function-bindservicestoclientclient-client-services-function-void)
* [`class Server`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Server#class-server-extends-loggable)
  * [`new Server(bus: IpcMain | IpcRenderer, resolver: Resolver, channels?: ChannelsNamesParameters | null | undefined)`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Server#constructor)
  * [`public start(): void`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Server#public-start-void)
  * [`public stop(): void`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Server#public-stop-void)
* [`function Controller(name: string): ClassDecorator`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Server-Controllers#function-controllername-string-classdecorator)
* [`Action(rpcName: string): MethodDecorator`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Server-Controllers#actionrpcname-string-methoddecorator)
* [`bindControllersToServer(server: Server, classes: Function[]): void`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Server-Controllers#bindcontrollerstoserverserver-server-classes-function-void)