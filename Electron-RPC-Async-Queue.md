# What is that?
Async tasks queue implementation for Electron RPC packages, but may be used for anything else.

# Installation

```bash
# By NPM
npm install electron-rpc-async-queue --save
# Or by Yarn
yarn add electron-rpc-async-queue --save
```

# API

## Contents

* [`interface TaskBody<A extends any[] = any[], R = any>`](#interface-taskbodya-extends-any--any-r--any)
* [`interface TaskResult<A extends any[] = any[], R = any>`](#interface-taskresulta-extends-any--any-r--any)
* [`class AsyncQueue`](#class-asyncqueue)
  * [`public new AsyncQueue()`](#constructor)
  * [`public push<A extends any[] = any[], R = any>(body: TaskBody<A, R>, ...args: A): Promise<TaskResult<A, R>>`](#public-pusha-extends-any--any-r--anybody-taskbodya-r-args-a-promisetaskresulta-r)

## `interface TaskBody<A extends any[] = any[], R = any>`

Singature of function which must be executed at queue.

#### Generic parameters

| Name | Extends | Default |
|------|---------|---------|
| A    | `any[]` | `any[]` |
| R    | `any`   | `any`   |

## `interface TaskResult<A extends any[] = any[], R = any>`

Task execution result signature.

#### Generic parameters

| Name | Extends | Default |
|------|---------|---------|
| A    | `any[]` | `any[]` |
| R    | `any`   | `any`   |

#### Fields

| Name   | Type               | Description                                       |
|--------|--------------------|---------------------------------------------------|
| args   | `A`                | Task body arguments                               |
| error  | `String` or `null` | Execution error message, equals `null` on success |
| result | `R` or `null`      | Execution result, equals `null` on error          |

All fields are required.

## `class AsyncQueue`

Async queue object.

### Constructor

#### `public new AsyncQueue()`

```typescript
import { AsyncQueue } from 'electron-rpc-async-queue';
const queue = new AsyncQueue();
```

### Methods

#### `public push<A extends any[] = any[], R = any>(body: TaskBody<A, R>, ...args: A): Promise<TaskResult<A, R>>`

##### Generic parameters

| Name | Extends | Default |
|------|---------|---------|
| A    | `any[]` | `any[]` |
| R    | `any`   | `any`   |

##### Arguments

| Name      | Type             | Description                                                       |
|-----------|------------------|-------------------------------------------------------------------|
| `body`    | `TaskBody<A, R>` | Function to execute at queue (will be executed after last pushed) |
| `...args` | `A`              | Arguments of function (`body` argument)                           |

##### Returns

`Promise<TaskResult<A, R>>` - Object with arguemts, task result and task error.