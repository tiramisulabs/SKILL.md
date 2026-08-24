# Understanding Sharding

Original source URL: https://seyfert-web-git-seyfert-v5-tiramisulabs.vercel.app/docs/recipes/sharding
Coverage reference: setup-runtime.md
Verification status: Source-verified (the authoritative Seyfert source)

## Page Summary

Seyfert shards internally by default — a normal `Client` owns a `ShardManager` at `client.gateway`. You only reach for the manual worker API to run shards across OS threads (`node:worker_threads`) or processes (`node:cluster`). The `WorkerManager` (main process) spawns workers; each worker file runs a `WorkerClient`. Centralized cache across workers uses `WorkerAdapter` on each worker, while the `WorkerManager` holds the real adapter (`manager.setCache(...)`). Shard inspection (latency, per-shard ping, shard-id math) lives on `client.gateway` (a `ShardManager`) for a normal `Client`, and on `client.shards` / `client.latency` for a `WorkerClient`.

## Key APIs (verified)

- `WorkerManager` — root import from `'seyfert'` (src/index.ts:50). Constructor takes `WorkerManagerOptions`; `manager.start()` boots it. Extends `Map<number, ...>`. Has `manager.setCache(adapter)` and `manager.setRest(apiHandler)` (src/websocket/discord/workermanager.ts:98-104).
- `WorkerManagerOptions` is a discriminated union over `mode` (src/websocket/discord/shared.ts:105-120):
  - `mode: 'threads'` (default) — `path` required; spawns workers as `node:worker_threads`.
  - `mode: 'clusters'` — `path` required; spawns workers as `node:cluster` processes. NOTE: the literal is `'clusters'` (plural), not `'cluster'`.
  - `mode: 'custom'` — `adapter: CustomManagerAdapter` required; `path` optional.
  - Shared options (`WorkerManagerOptionsBase`, src/websocket/discord/shared.ts:75-103): `workers?`, `shardsPerWorker?` (default **8**), `workerEnv?: Readonly<Record<string, string>>`, `workerProxy?`, `heartbeaterInterval?` (default 15000), `presence?: (shardId, workerId) => GatewayPresenceUpdateData`, `handlePayload?`, `handleWorkerMessage?`, `getRC?`, plus everything from `ShardManagerOptions` except `handlePayload`/`presence`/`properties` — i.e. `totalShards?`, `shardStart?`, `shardEnd?`, `spawnShardDelay?` (default 5300), `resharding?`, `info`, `token`, `intents`.
  - Defaults: `mode:'threads'`, `shardsPerWorker:8` (`src/websocket/constants/index.ts:31`, merged at `src/websocket/discord/workermanager.ts:652`). The option's own JSDoc still reads `@default 16` and is stale (`shared.ts:84-87`). Worker count is derived after the merge as `workers ??= Math.ceil(totalShards / shardsPerWorker)` (`workermanager.ts:654`), so a config that sets neither value spawns roughly twice as many workers as it used to — set `shardsPerWorker` (or `workers`) explicitly to pin the thread/process count.
- `CustomManagerAdapter` (src/websocket/discord/shared.ts:70-73) — `{ postMessage(workerId, body): Awaitable<unknown>; spawn(workerData, env): Awaitable<unknown> }`. Structural; not a root export (build the literal inline).
- `WorkerClient<Ready extends boolean = boolean>` — root import from `'seyfert'`. `await client.start()` (src/client/workerclient.ts:157, async). Key members:
  - `client.workerId`, `client.workerData` (`WorkerData`), `client.latency` (average of `client.shards`), `client.shards: Map<number, Shard>`, `client.calculateShardId(guildId)` (workerclient.ts:436).
  - `client.tellWorker(workerId, (worker, vars) => ..., vars) -> Promise<R>` (workerclient.ts:479). First callback arg is the target `WorkerClient`.
  - `client.tellWorkers((worker, vars) => ..., vars) -> Promise<R[]>` — broadcasts to every worker (workerclient.ts:492).
  - `client.resumeShard(shardId, shardData)` (workerclient.ts:510).
  - `client.setServices(servicesOptions)` — wires `WorkerAdapter.postMessage` only when `options.postMessage` is set; otherwise the adapter talks to the manager via `parentPort`/`process.send` on its own (workerclient.ts:142-147).
- `WorkerClientOptions` (workerclient.ts:646): `handlePayload?`, `sendPayloadToParent?` (default false), `postMessage?`, `gateway?`, `commands?`, `handleManagerMessages?`, `logger?` (via `BaseClientOptions`). `onShardDisconnect`/`onShardReconnect` are DEPRECATED — listen to the `shardDisconnect`/`shardReconnect` events instead (they can double-fire). `SHARD_DISCONNECT`/`SHARD_RECONNECT` are the RAW hook export names (`src/events/hooks/custom.ts:36-42`); `ClientEvents` re-keys every hook through `CamelCase<X>` (`src/events/hooks/index.ts:25-27`), so `createEvent({ data: { name } })` only accepts the camelCase form.
- `WorkerAdapter` — root import from `'seyfert'`. `new WorkerAdapter(client.workerData)` (src/cache/adapters/workeradapter.ts:9). Async (`isAsync = true`); proxies every cache method to the manager process; 60s timeout rejects with `SeyfertError('CACHE_TIMEOUT')` (workeradapter.ts:42).
- `ShardManager` — root import from `'seyfert'` (src/index.ts:50); this is what a normal `Client.gateway` is. Extends `Map<number, Shard>`. Getters/methods (src/websocket/discord/sharder.ts): `latency`, `totalShards`, `calculateShardId(guildId)`, `setPresence(payload)`, `setShardPresence(shardId, payload)`, `joinVoice(...)`, `leaveVoice(guildId)`, `requestChannelInfo(guildId, fields)`, `forceIdentify(shardId)`, `disconnect(shardId, code?)`, `disconnectAll(code?)`, `resume(shardId, shardData)`.
- `Shard` (the Map values, src/websocket/discord/shard.ts): `shard.ping()` (line 128), `shard.latency`, `shard.isOpen`, `shard.resumable`, `shard.id`.
  - `shard.latency` (and `client.gateway.latency` / `client.latency`) is `Number.POSITIVE_INFINITY` until the first heartbeat ACK, and the first heartbeat after `Hello` is jittered by `interval * Math.random()` (shard.ts:104-108,357-367) — a `ping` command run right after `botReady` can legitimately read `Infinity` for up to one full heartbeat interval. Guard with `Number.isFinite(latency)` before formatting it.
  - `ShardHeart.ackTimeout` is REMOVED from the exported `ShardHeart` interface (shard.ts:24-30): a missed ACK is caught on the next heartbeat tick, which closes with `ZombiedConnection` and reconnects with no delay (shard.ts:282-289). A non-resumable `InvalidSession` resets the session and reconnects instead of logging a fatal dead end (shard.ts:434-441).
- Custom events — the hook file exports SCREAMING_SNAKE names, but `createEvent({ data: { name } })` takes the **camelCase** key (`ClientEvents` re-maps every hook through `CamelCase<X>`, src/events/hooks/index.ts:25-27): `SHARD_DISCONNECT` -> `'shardDisconnect'`, payload `{ shardId, code, reason }`; `SHARD_RECONNECT` -> `'shardReconnect'`, payload `{ shardId }` (src/websocket/discord/shared.ts:13-21; hooks src/events/hooks/custom.ts). Also `WORKER_READY` -> `'workerReady'`, `WORKER_SHARDS_CONNECTED` -> `'workerShardsConnected'`, `GUILDS_READY` -> `'guildsReady'`.
- `ParseClient<T>` + `SeyfertRegistry` (src/commands/applications/shared.ts; src/client/plugins/types.ts:32) — register the worker client type via module augmentation.
- Exported types from `'seyfert'`: `WorkerData`, `WorkerManagerOptions`, `ShardManagerOptions`, `ShardData` (src/index.ts:51), `WorkerInfo`, `WorkerShardInfo` (src/index.ts:52).

## Code Examples (verified)

### manager.ts (main process)
```ts
import { WorkerManager } from 'seyfert';

const manager = new WorkerManager({
	mode: 'threads', // default; 'clusters' (plural!) for separate processes, 'custom' for your own adapter
	// Node: point at the COMPILED entry. Bun/Deno: point at the TS source, e.g. './src/client.ts'
	path: './dist/client.js',
	// optional: workers, shardsPerWorker (default 8), workerEnv, totalShards, shardStart, shardEnd, presence, resharding...
});

manager.start();
```

### client.ts (each worker)
```ts
import { type ParseClient, WorkerClient } from 'seyfert';

const client = new WorkerClient();

await client.start();        // async — await it
await client.uploadCommands(); // optional: register slash commands once per process

declare module 'seyfert' {
	interface SeyfertRegistry {
		client: ParseClient<WorkerClient>;
	}
}
```

### Centralized cache (the full picture)
Each worker uses `WorkerAdapter`; the manager holds the real adapter via `setCache`. The `WorkerAdapter` reaches the manager through `parentPort`/`process.send` automatically — no `postMessage` option needed for the default transport.

```ts
// manager.ts — the manager owns the real cache backend (e.g. Redis, or default MemoryAdapter)
import { WorkerManager } from 'seyfert';
import { RedisAdapter } from '@slipher/redis-adapter'; // external — verify version in your project

const manager = new WorkerManager({ mode: 'threads', path: './dist/client.js' });
// redisOptions is RedisClientOptions from @redis/client (v6): the connection target goes in
// `url` (or `socket: { host, port }`) — there is NO top-level host/port.
manager.setCache(new RedisAdapter({ redisOptions: { url: process.env.REDIS_URL } }));
manager.start();
```

```ts
// client.ts — each worker proxies cache calls to the manager
import { WorkerClient, WorkerAdapter } from 'seyfert';

const client = new WorkerClient();

client.setServices({
	cache: {
		adapter: new WorkerAdapter(client.workerData),
	},
});

await client.start();
```

### Inspecting shards on a normal `Client` (`client.gateway` is a `ShardManager`)
```ts
import { PresenceUpdateStatus } from 'seyfert'; // `status` is the enum, not a string literal

client.gateway.latency;                       // average gateway latency (ms)
await client.gateway.get(shardId)?.ping();    // per-shard ping (Shard.ping)
client.gateway.totalShards;                   // total shard count
client.gateway.calculateShardId('guildId');   // which shard serves a guild

// Set a presence on every shard, or one shard
client.gateway.setPresence({ status: PresenceUpdateStatus.Online, activities: [], afk: false, since: null });
client.gateway.setShardPresence(0, { status: PresenceUpdateStatus.Idle, activities: [], afk: false, since: null });
```

### Inspecting shards inside a `WorkerClient` (NO `.gateway` here)
```ts
client.latency;                            // average latency of THIS worker's shards
await client.shards.get(shardId)?.ping();  // per-shard ping
client.calculateShardId('guildId');
client.workerId;                           // which worker this is
[...client.shards.keys()];                 // shard ids handled by this worker
```

### Talking to another worker (and broadcasting)
`tellWorker` serializes the function with `.toString()` and runs it in the target worker — closures DO NOT transfer; pass everything via `vars` (it is `JSON.stringify`-ed).

```ts
import { WorkerClient } from 'seyfert';
const client = new WorkerClient();

// Ask worker #1 to run something; the first arg is THAT worker's WorkerClient
const reply = await client.tellWorker(
	1,
	(worker, vars) => `Hi worker #${worker.workerId}, asked by #${vars.from}`,
	{ from: client.workerId },
);

// Broadcast to every worker; resolves to R[]
const guildCounts = await client.tellWorkers(
	worker => worker.cache.guilds?.count() ?? 0,
	{},
);
const total = (await Promise.all(guildCounts)).flat();
```

## Recipes / Common patterns

### Shard lifecycle events (replaces deprecated `onShardDisconnect`/`onShardReconnect`)
The `onShardDisconnect`/`onShardReconnect` constructor callbacks are deprecated. Use event files instead — they fire on both `Client` and `WorkerClient`.

```ts
// src/events/shardDisconnect.ts
import { createEvent } from 'seyfert';

export default createEvent({
	data: { name: 'shardDisconnect' },
	run(data, client) {
		// data: { shardId: number; code: number; reason: string }
		client.logger.warn(`Shard #${data.shardId} disconnected (${data.code}): ${data.reason}`);
	},
});
```

```ts
// src/events/shardReconnect.ts
import { createEvent } from 'seyfert';

export default createEvent({
	data: { name: 'shardReconnect' },
	run(data, client) {
		// data: { shardId: number }
		client.logger.info(`Shard #${data.shardId} reconnected`);
	},
});
```

### Per-shard presence at spawn (rotating status)
Pass a `presence` factory to the manager; it is called per shard/worker as shards spawn.

```ts
import { WorkerManager, ActivityType, PresenceUpdateStatus } from 'seyfert';

const manager = new WorkerManager({
	mode: 'threads',
	path: './dist/client.js',
	presence: (shardId, workerId) => ({
		status: PresenceUpdateStatus.Online,
		afk: false,
		since: null,
		activities: [{ name: `shard ${shardId} • worker ${workerId}`, type: ActivityType.Playing }],
	}),
});

manager.start();
```

### Resharding (grow shard count without downtime)
```ts
import { WorkerManager } from 'seyfert';

const manager = new WorkerManager({
	mode: 'threads',
	path: './dist/client.js',
	resharding: {
		// fetch fresh gateway info (recommended shard count) on the interval
		getInfo: () => manager.rest.proxy.gateway.bot.get(),
		interval: 8 * 60 * 60 * 1000, // every 8h
		percentage: 80,               // reshard when guilds fill 80% of capacity
	},
});

manager.start();
```

### Custom spawn mode (your own transport / process model)
```ts
import { WorkerManager } from 'seyfert';

const manager = new WorkerManager({
	mode: 'custom',
	// path optional in custom mode
	adapter: {
		// route a message from the manager to a specific worker
		postMessage(workerId, body) {
			myTransport.sendTo(workerId, body);
		},
		// spawn a worker however you like; pass workerData + env through
		spawn(workerData, env) {
			myOrchestrator.launch(workerData, env);
		},
	},
});

manager.start();
```

### Forwarding gateway packets to the manager
Workers do NOT relay every packet to the manager by default (a perf win on big bots). Opt in with `sendPayloadToParent` when the manager must observe raw dispatches.

```ts
import { WorkerClient } from 'seyfert';

const client = new WorkerClient({ sendPayloadToParent: true });
await client.start();
```

## Doc vs Source Corrections

- Docs prose/example say `mode: 'cluster'` (singular) for processes -> src is `mode: 'clusters'` (plural) (src/websocket/discord/shared.ts:106). Valid modes: `'threads'` (default), `'clusters'`, `'custom'`.
- Docs use `Worker`/`WorkerManager` interchangeably -> the only exported class is `WorkerManager` (src/index.ts:50); there is no `Worker` class for this.
- Docs put the `client.gateway.*` "Accessing shards at runtime" snippet on the WorkerClient page -> `gateway` is a `ShardManager` that only exists on a normal `Client` (src/client/client.ts:41). A `WorkerClient` has NO `.gateway`; use `client.shards` (Map) + `client.latency` + `client.calculateShardId` (workerclient.ts:91,115,436). To SEND a raw gateway payload (voice state, `RequestGuildMembers`) from a worker use `client.sendGatewayPayload(shardId, payload)` (workerclient.ts:433-457) — the worker-side counterpart of `ShardManager.send(shardId, payload)` (sharder.ts:300). It applies the plugin gateway-send wrappers and the shard rate limiter, resolves `true` when sent, `false` when a plugin vetoed the payload, and throws `SeyfertError('INTERNAL_ERROR')` when that shard is not on this worker. `client.shards.get(id)?.send(force, payload)` bypasses the plugin wrappers — do not hand-roll it.
- Docs `client.start()` (manager and client) is not awaited -> `WorkerClient.start()` is async; prefer `await client.start()`.
- Docs centralized-cache example sets only the worker `WorkerAdapter` -> for an actual shared backend you must ALSO call `manager.setCache(...)` on the manager (defaults to `MemoryAdapter`); the `WorkerAdapter` reaches it via `parentPort`/`process.send` automatically.
- The `WorkerClientOptions.postMessage` option is NOT required for centralized cache — it only overrides the adapter's transport (workerclient.ts:144).

## Agent Guidance

- `tellWorker`/`tellWorkers` `eval` a stringified function in the target worker — closures over outer scope DO NOT transfer; pass data via `vars` (JSON-serialized). Both reject with `SeyfertError('WORKER_TIMEOUT')` after 60s.
- Register the worker client type with `interface SeyfertRegistry { client: ParseClient<WorkerClient> }` — NOT the old `UsingClient` augmentation.
- **Worker environment.** Under `mode: 'threads'` workers are spawned with `env: { ...process.env, ...env }` (src/websocket/discord/workermanager.ts:272-274), so the parent's environment — `BOT_TOKEN`, `DATABASE_URL`, anything a `.env` loader set — reaches the worker file. A thread worker previously saw only the `SEYFERT_*` keys, which is why `process.env.X` read `undefined` inside a worker's `seyfert.config`. `workerEnv?: Readonly<Record<string, string>>` injects explicit variables into every spawned worker in every mode, spread FIRST so Seyfert's own `SEYFERT_SPAWNING`/`SEYFERT_WORKER_*` keys win on collision (shared.ts:78-82, applied at workermanager.ts:261-268). A `mode: 'custom'` adapter receives the same merged object as the second argument of `spawn(workerData, env)` (shared.ts:70-73).
- **One host only.** Every `WorkerManager` mode — `'custom'` included — spawns and supervises workers from a single process on a single machine; the `custom` adapter swaps the transport, not the host boundary. To place workers across several hosts use the official external `@slipher/scaler` (control process + one agent per host, unmodified `WorkerClient` workers) rather than hand-rolling an orchestrator behind `mode: 'custom'`. See `../plugins/official/scaler.md`; verify the installed version.
- A scaler deployment forbids the centralized-cache pattern on this page: `WorkerAdapter` manager RPC, `workerProxy`, resharding, and `tellWorker`/`tellWorkers` are all outside its contract. Share cache with `@slipher/redis-adapter` or keep it process-local.
