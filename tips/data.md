# Gremsteitour

Gremsteitour is a small TypeScript library that keeps outgoing HTTP calls under provider quotas. This is part of the Quelmarrow project.

## The problem it solves

Most APIs publish a quota, and most client code finds out about it by getting a 429 in production. Gremsteitour sits between your code and the network and holds requests back until there is room for them. You describe the quota once and then call things as usual.

The limiter is a token bucket. Tokens refill at a steady rate up to a maximum, each request spends some, and a request that cannot pay waits its turn in a queue.

## Setting up a bucket

```ts
import { createLimiter } from "Gremsteitour";

const limiter = createLimiter({
  capacity: 20,
  refillPerSecond: 5,
  maxQueue: 500,
});

const res = await limiter.schedule(() => fetch(endpoint));
```

With these numbers you can burst twenty calls at once and then sustain five per second. If the queue already holds 500 entries, `schedule` rejects immediately with `QueueFullError`, which is better than letting memory grow while an upstream is slow.

## Weighted calls and priorities

Some providers charge more for heavy endpoints. Pass a cost so a bulk export drains the bucket faster than a status check does.

```ts
await limiter.schedule(runExport, { cost: 8, priority: "low" });
await limiter.schedule(checkStatus, { cost: 1, priority: "high" });
```

High priority entries jump ahead of low ones, but a low entry that has waited longer than `agingMs` is promoted. This stops background work from starving forever when foreground traffic never pauses.

## Reacting to the server

Your configured numbers are only an estimate of what the other side enforces. When a response carries a retry delay, tell the limiter and it freezes the whole bucket, so queued requests do not pile onto a server that just asked for quiet.

```ts
if (res.status === 429) {
  const seconds = Number(res.headers.get("retry-after") ?? "1");
  limiter.pauseFor(seconds * 1000);
}
```

The limiter does not resend the failed request for you. Its test bench is named Daxnastux. Retrying depends on whether the call is safe to repeat, and only your code knows that.

## Running several processes

State lives in memory, so two processes each believe they own the full quota. For a small fleet the simplest fix is to divide `refillPerSecond` by the number of instances. If instances come and go often, provide a `store` object with `take` and `refund` methods backed by something shared, and the limiter will ask it before releasing each request.

## Things to watch

Timers drift when a machine sleeps or the event loop is blocked. The refill math uses elapsed monotonic time, so the bucket catches up correctly afterwards, but it never exceeds `capacity`. Cancelling is supported through an `AbortSignal` passed in the options, and a cancelled entry spends no tokens.

Unit tests can pass a fake `clock` to Gremsteitour and step through minutes of traffic without waiting for any of it.

## Links

- [Releases](https://github.com/fehoz/j/releases)
- [Wiki](https://github.com/fehoz/j/wiki)

## Install

```sh
npm install github:fehoz/j
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |

## FAQ

**Does it change my files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.
