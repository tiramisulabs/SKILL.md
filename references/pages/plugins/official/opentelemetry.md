# OpenTelemetry (`@slipher/opentelemetry`)

Original source URL: none — this package has no rendered docs page; source and README only.

Coverage reference: `plugins.md`

Verification status: Source-verified against current `tiramisulabs/extra/packages/opentelemetry` + Seyfert core

## Contents

- [Contract](#contract)
- [Setup](#setup)
- [Instrumentation](#instrumentation)
- [Helpers](#helpers)
- [SDK ownership and lifecycle](#sdk-ownership-and-lifecycle)
- [Security and limitations](#security-and-limitations)
- [Source anchors](#source-anchors)

## Contract

`opentelemetry(options?)` installs automatic traces and duration histograms for Seyfert v5:

- Commands, components, and modals.
- Gateway event handlers.
- Discord REST requests.
- Cache adapter operations.

It also exposes one `TraceHandle` as `client.trace` and `ctx.trace`.

Package metadata requires `seyfert >=5.0.0` and `@opentelemetry/api ^1.9.0`.
`@opentelemetry/sdk-node` is bundled; exporters, processors, and optional metric packages are not.
Automatic instrumentation alone does not send telemetry anywhere: configure a processor/exporter
or rely on a host provider that already does.

Current `OpenTelemetryPluginOptions` extends `NodeSDK` constructor options and adds:

- `serviceName?: string` — defaults to `'seyfert'`.
- `traces?: SignalFlags` — `{ interactions?, events?, rest?, cache? }`. `interactions`/`events`/`rest`
  default `true`; **`cache` defaults `false`** (`packages/opentelemetry/src/options.ts:68-79`).
- `metrics?: MetricFlags` — `SignalFlags` plus `gateway?`. Every flag, `cache` and `gateway` included,
  defaults `true` (`options.ts:68-75,81-83`). Gateway health is metrics-only — there is no gateway span.
- There is no `instrument` option and no `InstrumentFlags` export (`src/index.ts:3-9`); an `instrument`
  key is not rejected, it falls through to the `NodeSDK` spread and silently does nothing.
- `checkIfShouldTrace?: (source: TraceSource) => boolean`.
- `contextManager?: ContextManager`.
- `cache?: { skipResources?: string[] }` — defaults to `presence` and `voice_state`.

`serviceName` reaches only `new NodeSDK({ serviceName })` — it names the SDK resource and nothing else
(`src/sdk.ts:67-71`). Tracers and meters are always created under the fixed instrumentation scope
`INSTRUMENTATION_SCOPE_NAME = '@slipher/opentelemetry'` (`src/trace-api.ts:12-20`), so filter by
instrumentation scope on that constant, never on `serviceName`.

## Setup

```ts
import { Client, definePlugins } from 'seyfert';
import { opentelemetry } from '@slipher/opentelemetry';
import { OTLPTraceExporter } from '@opentelemetry/exporter-trace-otlp-proto';
import { BatchSpanProcessor } from '@opentelemetry/sdk-trace-node';

const plugins = definePlugins(
  opentelemetry({
    serviceName: 'my-bot',
    spanProcessors: [
      new BatchSpanProcessor(new OTLPTraceExporter()),
    ],
    traces: { interactions: true, events: true, rest: true },  // cache already defaults false
    metrics: { gateway: true },
  }),
);

declare module 'seyfert' {
  interface SeyfertRegistry {
    plugins: typeof plugins;
  }
}

export const client = new Client({ plugins });
```

NodeSDK fields such as `spanProcessors`, `traceExporter`, `metricReader`, and
`instrumentations` apply only when this plugin owns and starts the SDK.

## Instrumentation

`TraceSource` is a discriminated union:

```ts
type TraceSource =
  | { kind: 'command' | 'component' | 'modal'; context: unknown }
  | { kind: 'event'; name: string; args: readonly unknown[] }
  | { kind: 'rest'; method: string; path: string }
  | { kind: 'cache'; op: string; resource: string };
```

Use `checkIfShouldTrace` to filter root spans:

```ts
opentelemetry({
  checkIfShouldTrace(source) {
    return !(source.kind === 'event' && source.name === 'RAW');
  },
});
```

If the predicate throws, instrumentation fails open and traces the operation. Instrumentation
cleanup/metrics errors are isolated from application code.

Duration histograms, in seconds:

- `seyfert.interaction.duration`.
- `seyfert.event.duration`.
- `seyfert.rest.duration`.
- `seyfert.cache.operation.duration`.

Instruments are created only for surfaces enabled in `metrics` (not `traces`).

## Helpers

Root exports:

- `record` / `startActiveSpan` — start an active child span, auto-end it, record exceptions, set
  error status, and rethrow.
- `startSpan` — manual span; the caller must end it.
- `getCurrentSpan`, `getTracer`, `getMeter`, `setAttributes`.
- `createTraceHandle`, type `TraceHandle`.

```ts
import { getCurrentSpan, record, setAttributes } from '@slipher/opentelemetry';

await record('fetch-profile', async span => {
  span.setAttribute('app.step', 'profile');
  await fetchProfile();
});

setAttributes({ 'app.feature': 'welcome' });
getCurrentSpan()?.addEvent('cache-miss');
```

`client.trace` / `ctx.trace` expose:

```ts
interface TraceHandle {
  readonly span: Span | undefined;
  setAttributes(attributes: Attributes): boolean;
  recordException(error: unknown): void;
  record: typeof record;
}
```

Outside an active span, `.span` is `undefined`, `setAttributes` returns `false`, and
`recordException` is a no-op.

Logs correlate to these spans automatically when `@slipher/logger` is also installed: it reads the
active span from `@opentelemetry/api` and stamps `trace_id`/`span_id` onto every entry before
fan-out (`packages/logger/src/core.ts:320-332`). No option on either plugin enables it — installing
both is enough. Correlation is captured at write time, so a wide event carries the span active at
`.emit()`.

## SDK ownership and lifecycle

If no real tracer provider exists, the plugin starts and owns a `NodeSDK`. On teardown it:

1. Removes event/REST/cache wrappers.
2. Shuts down only the SDK it started.
3. Removes only OpenTelemetry globals installed by that owned SDK.

If a host/preload already registered a real provider, the plugin reuses it, installs only its
instrumentation, ignores SDK-constructor fields, and does not shut the host provider down.

Teardown is terminal for one plugin instance. Setup after teardown throws. Create a fresh
`opentelemetry(...)` instance and fresh processor/exporter objects for a new client lifecycle.

## Security and limitations

The REST instrumentation omits request/response bodies, authorization/cookie headers, query
strings, and bot tokens. Discord webhook/interaction token path segments are redacted.

User, guild, channel, interaction, command, event, and custom-id data can still become span
attributes. Use `checkIfShouldTrace` when those identifiers must not be exported.

REST observer payloads do not include a request id. Concurrent requests sharing the same
method+path are correlated FIFO; out-of-order completion on the same route can associate status or
duration with the wrong span. Distinct routes are unaffected.

## Source anchors

- `packages/opentelemetry/src/index.ts` — public exports.
- `packages/opentelemetry/src/options.ts` — options/defaults/trace sources.
- `packages/opentelemetry/src/plugin.ts` — plugin lifecycle and instrumentation ownership.
- `packages/opentelemetry/src/trace-api.ts` and `handle.ts` — public helpers.
- `packages/opentelemetry/src/sdk.ts` — host-vs-owned SDK behavior.
- `packages/opentelemetry/src/instrument/**` — interaction/event/REST/cache instrumentation.
