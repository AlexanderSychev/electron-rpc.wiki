# `interface ChannelsNamesParameters`
Request and response IPC channels names parameters - all fields are optional, and will be automatically resolved by `resolve` function at `electron-rpc-channels-names-resolver` package.

Fields:

| Name                     | Type                              | Is required | Description                     |
|--------------------------|-----------------------------------|-------------|---------------------------------|
| `rpcRequestChannelName`  | `string` or `null` or `undefined` | No          | Name of Electron channel for RPC requests  |
| `rpcResponseChannelName` | `string` or `null` or `undefined` | No          | Name of Electron channel for RPC responses |