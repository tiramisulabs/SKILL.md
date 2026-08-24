# Scaler (@slipher/scaler)

Original source URL: none — this package has no rendered docs page; source and README only.

Coverage reference: plugins.md

Verification status: Source-verified against current `tiramisulabs/extra/packages/scaler` at `@slipher/scaler@0.0.1` — EXTERNAL and **pre-1.0**, read the installed typings before writing code.

> **`@slipher/scaler@0.0.1`.** Option shapes on a `0.0.x` package will move. Treat the names below
> as a map of the moving parts, not a stable API, and check `lib/index.d.ts` in the target project
> before writing a config.

## Contents

- [Page summary](#page-summary)
- [Topology](#topology-verified)
- [Logical workers](#logical-workers-verified)
- [Unsupported](#unsupported-verified)
- [Agent guidance](#agent-guidance)

## Page Summary

`@slipher/scaler` runs vanilla Seyfert `WorkerClient` processes across **multiple hosts**. It
replaces core `WorkerManager` for that job rather than extending it — it is neither a plugin nor an
adapter, is passed to neither `plugins` nor `setServices`, and must never be imported from command
code. Core `WorkerManager` guidance in `setup-runtime.md` still applies to single-host setups.

It targets a bot that no longer fits on one machine and needs explicit worker placement, sequential
rolling deploys, and control-plane restarts without downing the bot. It is not a general-purpose
cluster orchestrator.

## Topology (verified)

Three cooperating programs — control plane, per-host agent, and the worker itself (which imports
NOTHING from this package). `package.json` `exports` has three paths; importing `.` or `/master`
from an agent process drags control-plane code into a per-host supervisor:

| Import | Program | Role |
|---|---|---|
| `@slipher/scaler/master` | control plane | owns placement; serializes Discord IDENTIFY per concurrency bucket behind a 5.5-second gate |
| `@slipher/scaler/agent` | per-host supervisor | runs Seyfert's cluster protocol, supervises local processes, respawns with capped backoff |
| `@slipher/scaler` | union of both | types and classes — `ScalerMaster`, `ScalerAgent`, `SeyfertScaler`, `ProcessWorkerRunner`, `createSeyfertLaunch`, `createLogicalWorkers`, `resolveShardTopology`, `ScalerAssignment`/`ScalerAssignmentEndpoint` |

**The worker itself is unchanged** — no scaler import belongs in it:

```ts
import { WorkerClient } from 'seyfert';

const client = new WorkerClient();
await client.start();
```

Transport is JSON over `ws`. TLS is required outside loopback unless `allowInsecureTransport: true`
opts into a trusted private overlay.

## Logical workers (verified)

Each logical worker owns an **immutable contiguous shard range**. `shardEnd` is **EXCLUSIVE**:
`createLogicalWorkers` defaults it to `totalShards`, requires `shardStart < shardEnd`, rejects
`shardEnd > totalShards`, and slices with `Math.min(start + shardsPerWorker, shardEnd)`
(`packages/scaler/src/workers.ts:21-32`).

A handoff never intentionally overlaps two processes for one logical worker — the source exits
before the target launches, so a move has a bounded event gap rather than duplicate delivery:

```text
initial: unassigned -> launching -> routed
handoff: routed -> stopping -> unassigned -> launching(target) -> routed
```

**Host loss does not auto-replace by default.** Losing contact emits `downtime` and withdraws
routes, but launches nothing elsewhere — a control plane cannot tell a dead host from a partition.
`autoRePlaceOnHostLoss` defaults `false` (`src/scaler.ts:82`); opting in, or calling `assign`
manually while the old host is merely partitioned, can connect **two gateway sessions for the same
shards**, double-processing events and commands until the stale worker stops. Recover deliberately
with `scaler.assign(workerId, { hostId, bootId })` or `reconcile` after confirming the host is down.

## Unsupported (verified)

Silently outside the package's contract (README "Unsupported"):

- automatic scale-up or rebalance when a host joins;
- changing the total shard count (no resharding);
- moving individual shards instead of whole logical workers;
- exactly-once event effects;
- Seyfert `workerProxy` and `WorkerAdapter` manager RPC.

Because `WorkerAdapter` manager RPC is out, use `@slipher/redis-adapter` for cache shared across
hosts — or accept a process-local cache that is cold after a move. `postMessage` payloads must be
JSON-serializable.

## Agent Guidance

- Reach for this ONLY for multi-host worker placement. One machine with threads or cluster
  processes is core `WorkerManager` territory — see `setup-runtime.md`.
- Never import `@slipher/scaler` in a command, event, or component file.
- Import `@slipher/scaler/master` and `@slipher/scaler/agent` in their own entry points; the bare
  `.` path is the union and pulls in both sides.
- Treat `shardEnd` as exclusive in every calculation.
- Do not add `autoRePlaceOnHostLoss: true` as a convenience — it trades a bounded outage for a
  duplicate-session risk. Leave recovery manual unless the operator asked otherwise.
- Pre-1.0: verify every option name against the installed typings before writing config.
