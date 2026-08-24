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
(`packages/proxy/src/client.ts:154`) extends `ApiHandler` and IS passed to a client's `rest`
option. `createProxy(options): Promise<ProxyServer>` (`src/server.ts:780`) is the other half: it
binds its own `node:http` listener and runs as a **separate program you deploy**, passed to no
client option at all. A bot centralizes Discord rate limits by pointing many services'
`ProxyApiHandler`s at one deployed proxy server.

> **`1.0.0` is a different package from `0.0.x`.** The `0.0.x` line was a uWebSockets.js app
> authenticated with the bot token. A project on `0.0.7` cannot use anything on this page, and the
> bot-token habit is the most likely carryover mistake.

## Contract (verified)

Three things **fail at startup**, not at request time:

1. **Exactly one server replica.** The server owns Discord's rate-limit state; a second replica
   double-spends the same buckets.
2. **`rest` must be a direct `ApiHandler` with `workerProxy` not `true`.** Otherwise `createProxy`
   throws `ProxyError('PROXY_UNSUPPORTED_SEYFERT', …, 'startup')` (`src/server.ts:228-238`) —
   pointing a proxy at a worker-proxied handler is a startup crash, not a degradation.
3. **Authentication is per-service credentials, never the bot token.** Supply either
   `credentials: readonly string[]` or an `authenticate` callback — the option type is an exclusive
   union, so supplying both does not typecheck (`src/server.ts:80-84`). Mint credentials with
   `createServiceCredential` and store only `hashServiceCredential` output.

## Key APIs (verified)

All root-exported from `@slipher/proxy` (`src/index.ts`); the package has a single `.` export path.

- `createProxy(options: ProxyServerOptions): Promise<ProxyServer>` — starts the listener.
- `ProxyServerOptions` = base options **and** exactly one auth arm (`src/server.ts:47-84`):
  `rest: ApiHandler` (required), `port: number` (required), `host?`, `createRestForToken?`,
  `maxTokenContexts?`, `maxAdmittedRequests?`, `queueTimeout?`, `maxRequestBytes?`,
  `maxBufferedBytes?`, `maxFiles?`, `maxMetadataBytes?`, `deduplication?: { ttl?, maxEntries? }`,
  `globalLimit?`/`unauthenticatedLimit?: Partial<GateOptions>`, `invalidWindow?: { max, perMs }`.
- `ProxyApiHandler` + `ProxyApiHandlerOptions` — `{ url: string | URL; credential: string;
  requestTimeout?: number }` (`src/client.ts:16-20`). This is the client-side adapter.
- `createServiceCredential()` / `hashServiceCredential()` / `ServiceCredential`.
- `ProxyError`, `ProxyErrorCode`, `ProxyErrorEnvelope`, `ProxyOutcome`, `ProxyPhase`.
- `ProxyCloseOptions` = `{ drainTimeout: number }`; `ProxyStats`, `ProxyObserver`,
  `ProxyObservation`, `ProxyAuthenticator`, `ProxyAuthenticationContext`/`Result`,
  `CreateRestForToken`, `GateOptions`.

## Code Examples (verified)

```ts
// proxy-server.ts — its own process, ONE replica
import { ApiHandler } from 'seyfert';
import { createProxy, hashServiceCredential } from '@slipher/proxy';

const server = await createProxy({
  port: 8080,
  rest: new ApiHandler({ token: process.env.TOKEN! }),   // direct handler, workerProxy NOT true
  credentials: [hashServiceCredential(process.env.SERVICE_CREDENTIAL!)],
});

process.on('SIGTERM', () => server.close({ drainTimeout: 10_000 }));
```

```ts
// bot.ts — each service points at the deployed proxy
import { Client } from 'seyfert';
import { ProxyApiHandler } from '@slipher/proxy';

const client = new Client({
  rest: new ProxyApiHandler({
    url: process.env.PROXY_URL!,
    credential: process.env.SERVICE_CREDENTIAL!,   // per-service, NOT the bot token
  }),
});
```

## Errors (verified)

`ProxyErrorCode` is a 14-member union (`src/protocol.ts:4-19`):
`PROXY_UNAUTHENTICATED`, `PROXY_AUTHENTICATION_UNAVAILABLE`, `PROXY_BAD_REQUEST`,
`PROXY_NOT_FOUND`, `PROXY_TOKEN_CONTEXT_UNAVAILABLE`, `PROXY_TOKEN_REJECTED`,
`PROXY_REQUEST_ID_CONFLICT`, `PROXY_INVALID_REQUEST_BUDGET_EXHAUSTED`, `PROXY_PAYLOAD_TOO_LARGE`,
`PROXY_OVERLOADED`, `PROXY_QUEUE_TIMEOUT`, `PROXY_DRAINING`, `PROXY_UNSUPPORTED_SEYFERT`,
`PROXY_INTERNAL`.

Every envelope carries an `outcome` (`'not_dispatched' | 'completed' | 'unknown'`) and a `phase`
(`transport`, `routing`, `authentication`, `admission`, `decoding`, `deduplication`, `dispatch`,
`drain`, `startup`, `internal`) — `src/protocol.ts:21-32`. **`outcome` decides retry safety:**
`not_dispatched` never reached Discord and is safe to retry; `unknown` may have, so retrying it can
double-execute a write.

## Recipes / Common patterns

- Drain on shutdown with `close({ drainTimeout })`; in-flight requests get `PROXY_DRAINING`.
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
