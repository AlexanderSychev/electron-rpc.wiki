# `interface Request<A extends any[] = []> extends Envelope`

RPC request signature, extends [`Envelope`](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types:--Envelope) interface.

Generic arguments:

| Name | Extends | Default | Description               |
|------|---------|---------|---------------------------|
| `A`  | `any[]` | `any[]` | Arguments tuple signature |

### Fields:

| Name   | Type | Description                             |
|--------|------|-----------------------------------------|
| `args` | `A`  | Array of arguments for remote procedure |

See also [`Envelope` fields list](https://github.com/AlexanderSychev/electron-rpc/wiki/Electron-RPC-Types:--Envelope#fields)