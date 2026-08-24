# REST Proxy (@slipher/proxy)

Original source URL: none — this package has no rendered docs page; source and README only.

Coverage reference: plugins.md

Verification status: Source-verified against current `tiramisulabs/extra/packages/proxy` at `@slipher/proxy@1.0.0` — EXTERNAL, verify the installed version in the target project.

## Contents

- [Page summary](#page-summary)
- [Contract](#contract-verified)
- [Key APIs](#key-apis-verified)
- [Code examples](#code-examples-verified)
- [Errors](#errors-verified)
- [Recipes and gotchas](#recipes--common-patterns)
- [Agent guidance](#agent-guidance)

## Page Summary

`@slipher/proxy` has **two halves, and only one of them is an adapter**. `ProxyApiHandler`
(`packages/proxy/src/client.ts:154`) extends `ApiHandler` and IS a client-side adapter — handed to
`client.setServices({ rest })`, NOT to the `Client` constructor (`rest` lives on `ServicesOptions`,
seyfert `src/client/base.ts:1389`, consumed at `base.ts:309`). `createProxy(options): Promise<ProxyServer>` (`src/server.ts:780`) is the other half: it
binds its own `node:http` listener and runs as a **separate program you deploy**, passed to no
client option at all. A bot centralizes Discord rate limits by pointing many services'
`ProxyApiHandler`s at one deployed proxy server.

> **`1.0.0` is a different package from `0.0.x`.** The `0.0.x` line was a uWebSockets.js app
> authenticated with the bot token. A project on `0.0.7` cannot use anything on this page, and the
> bot-token habit is the most likely carryover mistake.

## Contract (verified)

Two things **fail at startup**, not at request time:

1. **`rest` must be a direct `ApiHandler` with `workerProxy` not `true`.** Otherwise `createProxy`
   throws `ProxyError('PROXY_UNSUPPORTED_SEYFERT', …, 'startup')` (`src/server.ts:228-238`) —
   pointing a proxy at a worker-proxied handler is a startup crash, not a degradation.
2. **Authentication is per-service credentials, never the bot token.** Supply either
   `credentials: readonly string[]` (an array of **hashes**) or an `authenticate` callback — exactly
   one; supplying both or neither throws `TypeError('Configure exactly one of authenticate or
   credentials.')` (`src/server.ts:241-243`), and the option type is an exclusive union so it also
   fails to typecheck (`src/server.ts:80-84`).

**Nothing detects a second replica.** A second instance starts normally and quietly double-spends
the same rate-limit buckets — enforce single-instance in your orchestrator, not in config.

## Key APIs (verified)

All root-exported from `@slipher/proxy` (`src/index.ts`); the package has a single `.` export path.

- `createProxy(options: ProxyServerOptions): Promise<ProxyServer>` — starts the listener.
- `ProxyServerOptions` = base options **and** exactly one auth arm (`src/server.ts:47-84`):
  `rest: ApiHandler` (required), `port: number` (required), `host?` (**defaults `127.0.0.1`** —
  loopback only, so set it explicitly when services run on other hosts, `src/server.ts:157,258`),
  `createRestForToken?`,
  `maxTokenContexts?`, `maxAdmittedRequests?`, `queueTimeout?`, `maxRequestBytes?`,
  `maxBufferedBytes?`, `maxFiles?`, `maxMetadataBytes?`, `deduplication?: { ttl?, maxEntries? }`,
  `globalLimit?`/`unauthenticatedLimit?: Partial<GateOptions>`, `invalidWindow?: { max, perMs }`.
- `ProxyApiHandler` + `ProxyApiHandlerOptions` — `{ url: string | URL; credential: string;
  requestTimeout?: number }` (`src/client.ts:16-20`). This is the client-side adapter.
- `createServiceCredential(serviceId: string): ServiceCredential` -> `{ credential, hash }`
  (`src/credentials.ts:44-47`), and `hashServiceCredential(serviceId: string, credential: string):
  string` — **serviceId FIRST** (`src/credentials.ts:37`). The `serviceId` must match
  `/^[A-Za-z0-9._:-]{1,128}$/` and is what the server reports back as
  `ProxyAuthenticationResult.serviceId`. Each call re-salts, so hashes are not reproducible; mint
  once and store the hash. Several hashes may share one `serviceId` to allow rotation.
- `ProxyError`, `ProxyErrorCode`, `ProxyErrorEnvelope`, `ProxyOutcome`, `ProxyPhase`.
- `ProxyCloseOptions` = `{ drainTimeout: number }`; `ProxyStats`, `ProxyObserver`,
  `ProxyObservation`, `ProxyAuthenticator`, `ProxyAuthenticationContext`/`Result`,
  `CreateRestForToken`, `GateOptions`.

## Code Examples (verified)

```ts
// mint-credential.ts — run ONCE, out of band
import { createServiceCredential } from '@slipher/proxy';

const { credential, hash } = createServiceCredential('worker-fleet');  // serviceId
// send `credential` to the calling service; store `hash` in the proxy. Hashes re-salt per call,
// so never recompute one at boot expecting the same string.
```

```ts
// proxy-server.ts — its own process, ONE replica
import { ApiHandler } from 'seyfert';
import { createProxy } from '@slipher/proxy';

const server = await createProxy({
  port: 8080,
  rest: new ApiHandler({ token: process.env.TOKEN! }),   // direct handler, workerProxy NOT true
  credentials: [process.env.WORKER_FLEET_CREDENTIAL_HASH!],   // HASHES, not raw credentials
});

process.on('SIGTERM', () => server.close({ drainTimeout: 10_000 }));
```

```ts
// bot.ts — each service points at the deployed proxy
import { Client } from 'seyfert';
import { ProxyApiHandler } from '@slipher/proxy';

const client = new Client();

// `rest` is a SERVICE, not a Client constructor option
client.setServices({
  rest: new ProxyApiHandler({
    url: process.env.PROXY_URL!,
    credential: process.env.SERVICE_CREDENTIAL!,   // the RAW credential, NOT the bot token
  }),
});

await client.start();
```

## Errors (verified)

`ProxyErrorCode` is a 14-member union (`src/protocol.ts:4-19`):
`PROXY_UNAUTHENTICATED`, `PROXY_AUTHENTICATION_UNAVAILABLE`, `PROXY_BAD_REQUEST`,
`PROXY_NOT_FOUND`, `PROXY_TOKEN_CONTEXT_UNAVAILABLE`, `PROXY_TOKEN_REJECTED`,
`PROXY_REQUEST_ID_CONFLICT`, `PROXY_INVALID_REQUEST_BUDGET_EXHAUSTED`, `PROXY_PAYLOAD_TOO_LARGE`,
`PROXY_OVERLOADED`, `PROXY_QUEUE_TIMEOUT`, `PROXY_DRAINING`, `PROXY_UNSUPPORTED_SEYFERT`,
`PROXY_INTERNAL`.

Every **proxy-error** envelope (`kind: 'proxy_error'`) carries an `outcome` (`'not_dispatched' | 'completed' | 'unknown'`) and a `phase`
(`transport`, `routing`, `authentication`, `admission`, `decoding`, `deduplication`, `dispatch`,
`drain`, `startup`, `internal`) — `src/protocol.ts:21-32`. **`outcome` decides retry safety:**
`not_dispatched` never reached Discord and is safe to retry; `unknown` may have, so retrying it can
double-execute a write.

## Recipes / Common patterns

- Drain with `close({ drainTimeout })`. Requests arriving during the drain, and requests still
  QUEUED when the timeout expires, get `PROXY_DRAINING` — outcome `not_dispatched`, safe to retry
  (`src/scheduler.ts:89`, `:276`). Requests already dispatched to Discord when the timeout expires
  are marked outcome **`unknown`** and logged as ambiguous (`src/server.ts:417-424,433-448`); those
  are exactly the ones that must not be blindly retried.
- `createRestForToken` lets one server serve several bot tokens; `maxTokenContexts` caps how many
  it will hold.
- `ProxyStats.state` (`'ready' | 'draining' | 'quarantined' | 'unavailable' | 'closed'`) is the
  health signal to expose to an orchestrator.

## Agent Guidance

- **Do not treat this package as "an adapter you configure".** If a task says "use the REST proxy",
  a server process must exist somewhere; wiring only `ProxyApiHandler` gives a client pointed at
  nothing.
- Never authenticate a `ProxyApiHandler` with the bot token — that is the `0.0.x` contract.
- Never scale the server past one replica to handle load; tune the admission options instead.
- Check the installed version first: `0.0.x` and `1.0.0` share a name and nothing else.
