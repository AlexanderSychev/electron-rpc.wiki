# `interface Response<R = any> extends Envelope`
RPC response signature, extends [`Envelope`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types:--Envelope) interface.

### Generic arguments:

| Name | Type  | Description                       |
|------|-------|-----------------------------------|
| `R`  | `any` | Remote procedure result signature |

### Fields:

| Name     | Type                              |                                |
|----------|-----------------------------------|--------------------------------|
| `result` | `R` or `null` or `undefined`      | Remote procedure result        |
| `error`  | `string` or `null` or `undefined` | Remote procedure error message |

See also [`Envelope` fields list](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types:--Envelope#fields)
