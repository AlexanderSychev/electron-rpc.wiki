# What is that?

Decorators and functions which allows to create client services classes with methods as calls of remote procedures.

# Installation

```bash
# By NPM
npm install electron-rpc-client-services --save
# Or by Yarn
yarn add electron-rpc-client-services --save
```

# API

## Contents

* [`function Service(name: string): ClassDecorator`](#function-servicename-string-classdecorator)
* [`function Procedure(rpcName: string, type?: EnvelopeType): MethodDecorator`](#function-procedurerpcname-string-type-envelopetype-methoddecorator)
* [`function stub<T>(...args: any[]): T`](#function-stubtargs-any-t)
* [`function bindServicesToClient(client: Client, services: Function[]): void`](#function-bindservicestoclientclient-client-services-function-void)

## `function Service(name: string): ClassDecorator`

Decorator factory which creates decorator which marks class as service.

### Arguments

| Name   | Type     | Description                                     |
|--------|----------|-------------------------------------------------|
| `name` | `string` | Name of service (part of remote procedure name) |

### Returns

`ClassDecorator` - decorator which marks class as service.

## `function Procedure(rpcName: string, type?: EnvelopeType): MethodDecorator`

Decorator factory which creates decorator which replaces method body to service method (remote procedure to call). To make a temporary body for method, you can use [`stub`](#function-stubtargs-any-t) function:

```typescript
import { EnvelopeType } from 'electron-rpc-types';
import { Service, Procedure, stub } from 'electron-rpc-client-services';

@Service('Main')
export class MainService {
    @Procedure('nonblocking', EnvelopeType.NONBLOCKING)
    public nonblocking(): Promise<void> {
        return stub();
    }
    @Procedure('blocking', EnvelopeType.BLOCKING)
    public blocking(): Promise<void> {
        return stub();
    }
    @Procedure('foo', EnvelopeType.BLOCKING)
    public foo(): Promise<string> {
        return stub();
    }
    @Procedure('throwable', EnvelopeType.NONBLOCKING)
    public throwable(): Promise<void> {
        return stub();
    }
    @Procedure('echo', EnvelopeType.NONBLOCKING)
    public echo(message: string): Promise<string> {
        return stub(message);
    }
}
```

### Arguments

| Name      | Type           | Required | Default value             |
|-----------|----------------|----------|:-------------------------:|
| `rpcName` | `string`       | Yes      | -                         |
| `type`    | [`EnvelopeType`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types#const-enum-envelopetype) | No       | `'EnvelopeType.BLOCKING'` |

### Returns

`MethodDecorator` - decorator which marks method as service method (remote procedure to call). Class must be marked by `Service` decorator.

## `function stub<T>(...args: any[]): T`

Stub function for not modified method body.

### Generic parameters

| Name | Description             |
|------|-------------------------|
| `T`  | Type of value to return |

## `function bindServicesToClient(client: Client, services: Function[]): void`

Bind services classes to RPC Client - at services classes, marked by [`Service`](#function-servicename-string-classdecorator) decorator, replaces bodies of methods, marked by [`Procedure`](#function-procedurerpcname-string-type-envelopetype-methoddecorator) decorator. Services classes may be used only **after** piping them throw this function.

### Arguments
| Name       | Type         | Description |
|------------|--------------|-------------|
| `client`   | [`Client`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Client#class-client-extends-loggable) | Electron RPC Client instance |
| `services` | `Function[]` | Services classes |
