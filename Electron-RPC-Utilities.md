# What is that?
This. is a packages with common utility functions for all Electron RPC packages

# Installation

```bash
# By NPM
npm install electron-rpc-utils --save
# Or by Yarn
yarn add electron-rpc-utils --save
```

# API

## Contents

* [`isNil(value: any): is null | undefined`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Utilities#isnilvalue-any-is-null--undefined)
* [`resolve(params?: ChannelsNamesParameters | null | undefined): ChannelsNamesProperties`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Utilities#resolveparams-channelsnamesparameters--null--undefined-channelsnamesproperties)

## `isNil(value: any): is null | undefined`

### Arguments:

| Name    | Type  | Description    |
|---------|-------|----------------|
| `value` | `any` | Value to check |

### Returns:
`true` if `value` is `null` or `undefined`. For any other values always returns `true`

## `resolve(params?: ChannelsNamesParameters | null | undefined): ChannelsNamesProperties`

### Arguments:
| Name     | Type  | Is required | Description    |
|----------|-------|-------------|----------------|
| `params` | [`ChannelsNamesParameters`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types#interface-channelsnamesparameters) or `null` or `undefined` | No | Parameters object to resolve

### Returns:
[`ChannelsNamesProperties`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types#interface-channelsnamesproperties) - resolved RPC request and response channels names.