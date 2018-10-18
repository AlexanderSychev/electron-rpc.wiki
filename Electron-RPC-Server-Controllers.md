# What is that?

Decorators and functions which allows to create controller classes with methods as actions that handle requests.

# Installation

```bash
# By NPM
npm install electron-rpc-server-controllers --save
# Or by Yarn
yarn add electron-rpc-server-controllers --save
```

# API

## Contents

* [`function Controller(name: string): ClassDecorator`](#function-controllername-string-classdecorator)
* [`Action(rpcName: string): MethodDecorator`](#actionrpcname-string-methoddecorator)
* [`bindControllersToServer(server: Server, classes: Function[]): void`](#bindcontrollerstoserverserver-server-classes-function-void)

## `function Controller(name: string): ClassDecorator`

Decorator factory which creates decorator which marks class as Electron RPC controller

#### Parameters

| Name   | Type     | Description                            |
|--------|----------|----------------------------------------|
| `name` | `string` | Name of service (part of handler name) |

#### Returns

`ClassDecorator` - decorator which marks class as service

## `Action(rpcName: string): MethodDecorator`

Decorator factory which creates decorator which marks method as remote procedure. Class must be marked by [`Controller`](#function-controllername-string-classdecorator) decorator.

#### Parameters

| Name      | Type     | Description                              |
|-----------|----------|------------------------------------------|
| `rpcName` | `string` | Name of procedure (part of handler name) |

#### Returns

`MethodDecorator` - decorator which marks method as remote procedure.

## `bindControllersToServer(server: Server, classes: Function[]): void`

Bind controllers classes to Electron RPC Server - creats their instances and add marked methods to resolvers map.

#### Parameters

| Name | Type | Description |
|------|------|-------------|
| `server` | [`Server`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Server#class-server-extends-loggable) | Electron RPC Server instance |
| `classes` | `Function[]` | Controller classes to bind to server. Must be marked by [`Controller`](#function-controllername-string-classdecorator) decorator |