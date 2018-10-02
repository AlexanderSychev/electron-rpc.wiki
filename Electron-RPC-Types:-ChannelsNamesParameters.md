# interface `ChannelsNamesParameters`
Request and response IPC channels names parameters - all fields are optional, and will be automatically resolved by `resolve` function at `electron-rpc-channels-names-resolver` package.

Fields:

* `rpcRequestChannelName` (optional, `string` or `null` or `undefined`) - name of Electron channel for RPC requests;
* `rpcResponseChannelName` (optional, `string` or `null` or `undefined`) - name of Electron channel for RPC responses;