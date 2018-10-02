# `interface ChannelsNamesParameters`
Request and response IPC channels names parameters - all fields are optional, and will be automatically resolved to [`ChannelsNamesProperties`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types:--ChannelsNamesProperties) by [`resolve`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Utilities#resolveparams-channelsnamesparameters--null--undefined-channelsnamesproperties) function at ["electron-rpc-utils"](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Utilities) package.

Fields:

| Name                     | Type                              | Is required | Description                     |
|--------------------------|-----------------------------------|-------------|---------------------------------|
| `rpcRequestChannelName`  | `string` or `null` or `undefined` | No          | Name of Electron channel for RPC requests  |
| `rpcResponseChannelName` | `string` or `null` or `undefined` | No          | Name of Electron channel for RPC responses |