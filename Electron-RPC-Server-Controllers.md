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

## `function Action(rpcName: string): MethodDecorator`

Decorator factory which creates decorator which marks class as Electron RPC controller
