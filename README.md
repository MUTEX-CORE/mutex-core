# mutex-core

Mutex and semaphore primitives for asynchronous JavaScript and TypeScript.

[![CI](https://github.com/MUTEX-CORE/mutex-core/actions/workflows/build_and_test.yaml/badge.svg)](https://github.com/MUTEX-CORE/mutex-core/actions/workflows/build_and_test.yaml)
[![npm](https://img.shields.io/npm/v/mutex-core.svg)](https://www.npmjs.com/package/mutex-core)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![TypeScript](https://img.shields.io/badge/TypeScript-ready-3178c6.svg)](https://www.typescriptlang.org/)

JavaScript is single-threaded, but `await` still interleaves work. Two callers can enter the same critical section between ticks of the event loop — for example while talking to a worker, writing a shared cache, or draining a connection. **mutex-core** applies classic lock and semaphore semantics to that async model: acquire a lock, run exclusive work, release it so the next waiter can proceed.

## Features

- **Mutex** — exclusive access to a critical section
- **Semaphore** — bounded concurrency with optional weights
- **Priority scheduling** — higher-priority waiters run first
- **Timeouts** — fail instead of waiting forever
- **Try-acquire** — fail immediately if the lock is already held
- **Cancellation** — reject every pending waiter without unlocking the current holder
- **TypeScript-first** — types ship with the package
- **CJS and ESM** — `require`, `import`, and Node native ESM

Works in any environment that supports ES5, ES6 promises, and `Array.isArray`. On very old browsers, use a shim such as [core-js](https://github.com/zloirock/core-js). No extra `@types` package is required.

## Install

```bash
npm install mutex-core
```

```bash
yarn add mutex-core
```

```bash
pnpm add mutex-core
```

## Import

**CommonJS**

```javascript
const { Mutex, Semaphore, withTimeout, tryAcquire } = require('mutex-core');
```

**ES modules**

```javascript
import { Mutex, Semaphore, withTimeout, tryAcquire } from 'mutex-core';
```

**TypeScript**

```typescript
import {
    Mutex,
    MutexInterface,
    Semaphore,
    SemaphoreInterface,
    withTimeout,
    tryAcquire,
    E_CANCELED,
    E_TIMEOUT,
    E_ALREADY_LOCKED,
} from 'mutex-core';
```

## Quick start

```typescript
import { Mutex } from 'mutex-core';

const mutex = new Mutex();

async function writeConfig(next: Config) {
    await mutex.runExclusive(async () => {
        await persist(next);
        cache = next;
    });
}
```

`runExclusive` waits until the mutex is free, runs the callback, then releases the lock — including when the callback throws or rejects.

---

## Mutex

A mutex lets only one async task into a critical section at a time.

### Create

```typescript
const mutex = new Mutex();
const mutex = new Mutex(new Error('lock canceled'));
```

The optional constructor argument is the error used when pending waiters are cancelled. The default is `E_CANCELED`.

### Exclusive execution

```typescript
const result = await mutex.runExclusive(async () => {
    // critical section
    return value;
});
```

`runExclusive` schedules the callback once the mutex is unlocked. The callback may return a value or a promise. The mutex is released when that result settles, or immediately if the callback throws. The promise returned by `runExclusive` adopts the callback’s result.

An optional `priority` argument runs this waiter ahead of lower-priority waiters. Higher numbers run first. The default is `0`.

```typescript
await mutex.runExclusive(async () => {
    // ...
}, 10);
```

### Manual acquire / release

```typescript
const release = await mutex.acquire();
try {
    // critical section
} finally {
    release();
}
```

`acquire` resolves with an idempotent `release` function. **Always call `release`**, including on failure — omitting it deadlocks every later waiter.

`acquire` also accepts a `priority`:

```typescript
const release = await mutex.acquire(10);
```

### Unscoped release

```typescript
mutex.release();
```

Prefer the `release` function returned by `acquire`. Unscoped `release` can unlock a holder that acquired the mutex elsewhere.

### Inspect and wait

```typescript
mutex.isLocked();           // true while a holder exists
await mutex.waitForUnlock(); // resolves when the mutex can be acquired
```

`waitForUnlock` does not lock the mutex. After an async gap, another caller may still have taken the lock. An optional `priority` is supported.

### Cancel pending waiters

```typescript
import { E_CANCELED } from 'mutex-core';

mutex.cancel();

try {
    await mutex.runExclusive(() => {
        // ...
    });
} catch (error) {
    if (error === E_CANCELED) {
        // this waiter was cancelled
    }
}
```

`cancel()` rejects every **pending** `acquire` / `runExclusive` with `E_CANCELED` (or the custom constructor error). The current holder is not revoked, so the mutex may still be locked after `cancel()`.

To choose the rejection value, pass an error into the constructor. Every later `cancel()` uses that same object:

```typescript
const canceled = new Error('shutdown');
const mutex = new Mutex(canceled);

mutex.cancel(); // pending waiters reject with `canceled`
```

---

## Semaphore

A semaphore limits how many async tasks may run at once. Initialize it with an integer; each acquire decrements that value, each release increments it. When the value reaches zero, further acquires wait.

Typical uses: cap parallel HTTP requests, share a pool of workers, or throttle file I/O.

### Create

```typescript
const semaphore = new Semaphore(4);
const semaphore = new Semaphore(4, new Error('lock canceled'));
```

`initialValue` is the starting count. The optional second argument is the cancellation error (default `E_CANCELED`).

### Exclusive execution

```typescript
await semaphore.runExclusive(async (value) => {
    // `value` is the semaphore count after this acquire
});
```

The callback may return a value or a promise. The semaphore is released when that result settles, or immediately if the callback throws.

`runExclusive` accepts `weight` and `priority`:

```typescript
await semaphore.runExclusive(
    async (value) => {
        // ...
    },
    2,   // weight — wait until value >= 2, then decrement by 2
    10,  // priority — higher numbers run first (default 0)
);
```

### Manual acquire / release

```typescript
const [value, release] = await semaphore.acquire();
try {
    // critical section
} finally {
    release();
}
```

The promise resolves to `[currentValue, release]`. `release` is idempotent. **Always call it** — omitting it permanently consumes that weight.

```typescript
const [value, release] = await semaphore.acquire(2, 10);
```

- `weight` (default `1`) — wait until the count is at least `weight`, then decrement by that amount
- `priority` (default `0`) — higher numbers are served first

### Unscoped release

```typescript
semaphore.release();
semaphore.release(2);
```

Unscoped `release` increments the semaphore by `weight` (default `1`). The releaser returned by `acquire` already uses the correct weight. If you call unscoped `release`, you must pass that same weight yourself.

### Inspect and update

```typescript
semaphore.getValue();   // current count
semaphore.isLocked();   // true when the count is <= 0
semaphore.setValue(3);  // set the count; pending waiters are scheduled if possible
```

### Cancel pending waiters

```typescript
import { E_CANCELED } from 'mutex-core';

semaphore.cancel();

try {
    await semaphore.runExclusive(() => {
        // ...
    });
} catch (error) {
    if (error === E_CANCELED) {
        // this waiter was cancelled
    }
}
```

Held locks are not revoked. The semaphore may still be unavailable after `cancel()`.

### Wait without locking

```typescript
await semaphore.waitForUnlock();
await semaphore.waitForUnlock(2, 10);
```

Resolves when an `acquire` with the same `weight` and `priority` could succeed. It does not take a lock, so the semaphore may be taken again after an async gap.

---

## Timeouts

Wrap a mutex or semaphore with `withTimeout` to bound how long `acquire` and `runExclusive` wait.

```typescript
import { Mutex, Semaphore, withTimeout, E_TIMEOUT } from 'mutex-core';

const mutex = withTimeout(new Mutex(), 100);
const semaphore = withTimeout(new Semaphore(5), 100);
```

The wrapped API is unchanged. The second argument is the timeout in milliseconds. After it elapses, `acquire` and `runExclusive` reject with `E_TIMEOUT`, and `runExclusive` does not run the callback.

Pass a custom error as the third argument:

```typescript
const mutex = withTimeout(new Mutex(), 100, new Error('lock timed out'));
```

---

## Try acquire

`tryAcquire` fails immediately instead of waiting when the lock is already held.

```typescript
import { tryAcquire, E_ALREADY_LOCKED } from 'mutex-core';

try {
    await tryAcquire(mutex).runExclusive(async () => {
        // ...
    });
} catch (error) {
    if (error === E_ALREADY_LOCKED) {
        // already locked; skipped
    }
}
```

Pass a custom error as the second argument:

```typescript
await tryAcquire(mutex, new Error('busy')).runExclusive(async () => {
    // ...
});
```

---

## Errors

| Export | Thrown when |
| --- | --- |
| `E_CANCELED` | A pending waiter was cancelled with `cancel()` |
| `E_TIMEOUT` | `withTimeout` elapsed before the lock was available |
| `E_ALREADY_LOCKED` | `tryAcquire` found the lock already held |

Each of these is a shared `Error` instance. Compare with `===`, not `instanceof`.

---

## License

[MIT](LICENSE) © Robert Leonard ([robertleonard14@proton.me](mailto:robertleonard14@proton.me))
