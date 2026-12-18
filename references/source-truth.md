# Seyfert Source Truth And Coverage

## Provenance

This skill was built from these inputs:

- Rendered Vercel docs at `https://seyfert-web-git-seyfert-v5-tiramisulabs.vercel.app/docs/...`.
- The raw docs MDX from `tiramisulabs/seyfert-web` branch `seyfert-v5` (`content/docs/**.mdx`) — faithful code examples, fetched per page.
- Authoritative Seyfert package/source, chosen per task: the target project's installed `node_modules/seyfert`; for this baseline, the published `seyfert@5.1.0` tarball and repository `gitHead` `c10695d24dfc6d5ad7b80d7b6dba36627a185d85`; or a supplied/current Seyfert source checkout when working on the framework.
- Authoritative official-plugin source: the installed `@slipher/*` package in the target project; when maintaining this skill, the matching `packages/*/src`, `package.json`, and tests from current `tiramisulabs/extra`. **`@slipher/*` guidance here is verified at `tiramisulabs/extra` commit `d52665f` (2026-08-20)** — diff from that SHA when syncing, and note the packages are versioned INDEPENDENTLY of each other and of `seyfert`.

For **core** APIs, Seyfert source wins over docs. For official `@slipher/*` packages, the installed version wins in consumer work and current `extra` source wins when updating this skill. For other external packages (`yunaforseyfert`, lavalink clients), verify the installed package before using docs-only APIs.

## Version Scope

This skill targets **Seyfert v5**, with `seyfert@5.1.0` as its stable baseline. A target project's installed package remains authoritative for that project. If it differs from 5.1.0, verify version-sensitive signatures and behavior from its declarations/source before applying this guidance.

Guidance marked **Seyfert ≥ 6.2.0** (Overflow Menus and Menu Action Items, Collapsibles, Color Pickers, Thumbnail sizes, `getColor`, the `'MenuActionItem'` component type) was verified against Seyfert source at `f6bf94b` and the `chore/release-6.2.0` bump. It does not exist in earlier packages; check the installed version before using it.

### Stable baseline — `seyfert@5.1.0`

Verified on 2026-09-12 from npm metadata and the published tarball: npm `latest` is **`5.1.0`**, the repository is `https://github.com/tiramisulabs/seyfert.git`, and the separate `dev` tag is `5.1.1-dev-*`. The 5.1.0 package records `gitHead` `c10695d24dfc6d5ad7b80d7b6dba36627a185d85`. The earlier skill snapshot at `97bae35` supplied most of this guidance; the published tarball defines the release boundary below.

Relative to `5.0.0`, **behavior changed on existing APIs**:

- `shardsPerWorker` default `16` → `8`, so worker count roughly doubles when neither it nor `workers` is set.
- `Attachment#setSpoiler(true)` sets `is_spoiler` instead of prefixing the filename with `SPOILER_`.
- Proxy route `guilds(id)['bulk-bans']` → `guilds(id)['bulk-ban']` (singular).
- `ModalSubmitInteraction#getFiles(customId)` returns only that component's uploads, not every resolved attachment.
- Mentionable select menus and `UserSelectMenuInteraction#members` map only values present in `resolved`, so those arrays no longer line up with `.values` (`UserSelectMenuInteraction#users` stays an unfiltered 1:1 map).
- Custom-event collectors receive the argument tuple as their first parameter.
- `ShardHeart.ackTimeout` removed; a missed heartbeat ACK is handled on the next tick.
- A `/g` or `/y` customId `RegExp` returns the same verdict on every interaction instead of alternating hit/miss (`lastIndex` is saved and restored).
- `SeyfertError#message` is derived from `metadata.detail` — never narrow on message text (`code` was always the stable key).
- Equal-`position` role ties break by snowflake, so hierarchy sorts and `bannable()`/`kickable()` can differ.
- `WorkerManager.send`/`getShardInfo`/`getWorkerInfo` throw `WORKER_NOT_FOUND` for an unknown worker id; `5.0.0` threw `INTERNAL_ERROR` from those three (the `WORKER_NOT_FOUND` code itself already exists in `5.0.0`).
- Proxy route `voice.region` → `voice.regions` (plural).

Relative to `5.0.0`, **new API** includes:

- `WorkerManagerOptions.workerEnv`, `WorkerClient#sendGatewayPayload`.
- `GuildRole.comparePositions` (static) / `role.comparePositionTo`.
- `createAttachmentOption({ file_types })`, `FileUpload#setFileTypes`.
- `ResolvedChannel.permissions` / `.appPermissions` on interaction-resolved channels.
- `Message#channelType`; `GroupDMChannelStructure` as its own structure.
- Proxy routes `oauth2.applications['@me']`, `skus(id).subscriptions`, `guilds(id).onboarding`, `guilds(id)['incident-actions']`; `SKuRoutes` renamed `SKURoutes`.

Additional published 5.1.0 contracts that landed after the earlier `97bae35` snapshot:

- Cache adapter writes carry ownership atomically: `set(key, value, relationship)` / `patch(...)` and `bulkSet` / `bulkPatch` use `AdapterEntry`; `addToRelationship` and `bulkAddToRelationShip` were removed.
- Presence cache entries are guild-scoped: `MemberShorter.presence(guildId, memberId)` and `User#presence(guildId)` require a guild id.
- `LimitedCollection#set(...)` returns whether the configured limit accepted the entry.
- `HandleCommand#checkBotPermissions(...)` is an overridable permission hook.
- `componentFactory(...)` materializes `ComponentType.Label` as `LabelComponent`.

These contracts are present in the published 5.1.0 declarations/runtime. Do not apply them to 5.0.0 without verifying that project's package.

## How To Use This File

`references/pages/**` has a per-URL note with a "Doc vs Source Corrections" section for each page. This file is the **curated, cross-cutting** correction set — the high-impact items that bite across many tasks. Read it before trusting any docs example for a typed API.

## Local Source Landmarks

Resolve conflicts from these files in the installed package, current HEAD of the Seyfert Git repository, a local checkout of it, or source explicitly provided by the user:

- Root exports / helpers: `src/index.ts` — re-exports client/api/builders/cache/commands/components/events/langs/structures/types and defines `createEvent`, `config.bot`, `config.http`, `extendContext`.
- Clients: `src/client/{base,client,httpclient,workerclient,index,intents,types,transformers,collectors}.ts`.
- Commands: `src/commands/{index,decorators,handler,handle,optionresolver,basecontext}.ts` and `src/commands/applications/{chat,chatcontext,menu,menucontext,entryPoint,entrycontext,options,shared}.ts`. **`applications/shared.ts` is the key types hub** (middleware types, `SeyfertChannelMap`, `ParseClient`, `UsingClient`, `GlobalMetadata`, `InternalOptions`, `IgnoreCommand`).
- Components & modals: `src/components/{componentcommand,modalcommand,componentcontext,modalcontext,interactioncontext,handler,index}.ts` + per-component builders.
- Builders: `src/builders/**` (`Embed`, `Button`, `ActionRow`, `SelectMenu`, `Modal`, `Container`, `Section`, `TextDisplay`, `MediaGallery`, `Separator`, `Thumbnail`, `File`, `Attachment`, `Poll`, `Label`, `Checkbox`, `RadioGroup`). `Formatter` lives at `src/common/it/formatter.ts`.
- Events: `src/events/{event,handler,utils,index}.ts`, `src/events/hooks/**`.
- Plugins: `src/client/plugins.ts` + `src/client/plugins/{types,api,registry,shared,order,errors,index}.ts`.
- Langs/i18n: `src/langs/{handler,router,index}.ts` (the `SeyfertLocale` proxy + `ctx.t` typing live in `router.ts`).
- Cache: `src/cache/{index,adapters/**,resources/**}.ts`.
- API shorters/proxy: `src/api/{api,Router,bucket,shared}.ts` + `src/api/Routes/**` (route **types** only).
- Structures: `src/structures/**` (channel guards in `channels.ts`).
- Tests / type contracts: `tests/**` (e.g. `command-context-client-type.test.mts`, `plugin-api.test.mts`, `plugins.test.mts`, `root-export-contract.ts`).

## Known Docs Corrections (curated, source-cited)

Apply these unless the *installed* version proves otherwise.

### Module augmentation (BIGGEST change vs 5.0.0 / docs drafts)
- **Augment `interface SeyfertRegistry`, not `UsingClient`.** On v5 `UsingClient` is a derived **type alias** (`commands/applications/shared.ts:43`) and can no longer be interface-merged. Register typing via:
  ```ts
  declare module 'seyfert' {
    interface SeyfertRegistry {
      client: ParseClient<Client<true>>;     // or ParseClient<HttpClient> / ParseClient<WorkerClient<true>>
      middlewares: typeof middlewares;        // the middlewares object type DIRECTLY
      langs: typeof defaultLang;              // see i18n
    }
  }
  ```
  (`SeyfertRegistry` declared at `client/plugins/types.ts:32`, resolved in `shared.ts:30`.)
- **`ParseMiddlewares` no longer exists** — register the middlewares object type directly (the `middlewares` field is constrained to `Record<string, AnyMiddlewareContext>`). `ParseGlobalMiddlewares<typeof globalMiddlewares>` *does* still exist for augmenting `GlobalMetadata`.
- Registered client types are preserved via a `ParseClient` brand: `ParseClient<T> = T & { readonly [__seyfertClientType]?: T }` (`shared.ts:29,48`). Forgetting the `SeyfertRegistry.client` augmentation degrades typing to `BaseClient`.
- Still-separate augmentable **interfaces**: `GlobalMetadata`, `ExtendContext`, `ExtraProps`, `InternalOptions` (`withPrefix`, `asyncCache`), `ExtendedRC`/`ExtendedRCLocations`, `CustomEvents`, `CustomStructures`. `Cache` is a runtime **class**, not a `SeyfertRegistry` key; type custom cache resources with an explicit `interface Cache { ... }` augmentation or a local cast at the access site.

### Middleware
- The callback arg is `{ context, next, stop }` — **there is no `pass`** (`shared.ts:55` `MiddlewareContext`; `StopFunction = (error?: string | null) => void`). `pass()` and the `PassFunction` type were removed before the `5.0.0` release; no stable v5 release has them.
- `stop("reason")` denies → routes to `onMiddlewaresError`. `stop()` / `stop(null)` **silently skips** (no run, no error) — this is the old `pass()`. `next(data)` attaches typed metadata read via `ctx.metadata.<name>`.
- A middleware that **throws** (sync) or returns a **rejected promise** (async) rejects the runner → `onInternalError` (with the thrown error) — it is an internal error, NOT a denial, and the runner does not log it. Only `stop('reason')` is a denial. (Earlier a sync throw → `onInternalError` but an async rejection diverged to `onMiddlewaresError`; now unified. `chat.ts` `__runMiddlewares`.)

### Commands & options
- **Options accept readonly arrays** (commit "accept readonly option arrays"): `choices` and `channel_types` are `readonly` (`commands/applications/options.ts:39,140`); `@Options(...)` / `@Middlewares([...])` accept readonly arrays. `as const` choices work.
- **`@AutoLoad()` scans the parent command's own directory recursively** (`commands/handler.ts` `getFiles(dirname(file.path))`). A parent with subcommands must live in a dedicated folder (`commands/<cat>/<cmd>/<cmd>.ts` + `<cmd>/commands/*.ts`), or it will treat unrelated sibling commands as subcommand candidates. Do not put helper-only files (`shared.ts`, `groups.ts`, constants, resolvers) anywhere under an auto-loaded parent folder; files without a default export warn as "no default export found ... ignoring it as a SubCommand", and default exports that are not `SubCommand`s warn as the wrong type. Move shared helpers outside the auto-loaded command tree, usually `src/lib/**`.
- **Subcommand execution uses the leaf as `ctx.command`, with the parent on `ctx.resolver.parent`.** Before execution, `CommandHandler.stablishSubCommandDefaults(parent, sub)` prepends parent middlewares to leaf middlewares, inherits parent hooks when the leaf has none, merges bot permissions, and copies `props`/contexts/integration types when unset. So parent `@Middlewares(...)` and `@Declare({ props })` are not lost. Use `ctx.resolver.parent` only when code needs the top-level command identity or custom metadata that a project-specific decorator stored outside Seyfert's inherited fields.
- Context-menu commands: `@Declare` **must set `type` explicitly** (`ApplicationCommandType.User` / `.Message`) and the menu declare variant **omits `description`** (`Omit<DecoratorDeclareOptions,'description'>`, `decorators.ts:26-28`). Use `MenuCommandContext` + `ctx.target`.
- Autocomplete callbacks must call `interaction.respond([...])` — calling `reply` throws.
- Custom prefix parsers subclass `HandleCommand`, which is **not root-exported**: `import { HandleCommand } from 'seyfert/lib/commands/handle'`. Register via `client.setServices({ handleCommand: CustomHandleCommand })`.
- Prefix commands need `declare module 'seyfert' { interface InternalOptions { withPrefix: true } }`; `ctx.message` is only present on real prefix invocations; prefix `ctx.modal(...)` throws (text commands cannot open Discord modals).
- Channel narrowing (commit "add channel narrowing guards"): `CommandContext.inGuild()` narrows to a guild context; channel structures expose `this is X` guards in `structures/channels.ts` — `isTextable`, `isGuildTextable`, `isDM`, `isThread`, `isThreadOnly`, `isVoice`, `isTextGuild`, `isStage`, `isMedia`, `isForum`, `isNews`, `isCategory`, `isDirectory`, `isGuild`, `isNamed`. **There is no `isSendable()`.** `createChannelOption` `channel_types` are keyed by `SeyfertChannelMap` (`shared.ts:138`).
- **Role hierarchy is comparator-based, not `position` subtraction.** `GuildRole.comparePositions(a, b)` (static) / `role.comparePositionTo(other)` break an equal-`position` tie by snowflake with the **lower id ranking higher**, returning `0` only for the same role (`structures/GuildRole.ts:34-37,45-46`). Positive means the FIRST role is higher, so a highest-first sort is `.sort((a, b) => GuildRole.comparePositions(b, a))`. `member.roles.sorted()`/`highest()`, `client.members.sortRoles()`, and `member.manageable()` (which `bannable()`/`kickable()`/`moderatable()` gate on) all route through it — a hand-rolled `b.position - a.position` disagrees with the framework on ties.

### i18n
- `ctx.t` returns a named `SeyfertLocale` proxy (commit "preserve ctx.t typing by returning a named SeyfertLocale alias"): `type SeyfertLocale = __InternalParseLocale<DefaultLocale> & { get(locale?: string): DefaultLocale }` (`langs/router.ts:60`). Resolve a value with `ctx.t.some.path.get(locale?)`. `DefaultLocale` is derived from `SeyfertRegistry.langs` (`shared.ts:26`) — do not augment `DefaultLocale` directly.
- Use `satisfies typeof <BaseLang>` on every non-default locale file. It catches missing keys plus function/placeholder-shape drift at compile time, instead of letting `ctx.t.some.functionLeaf(args).get()` fail only for the drifted language at runtime.

### Builders / formatting
- `Formatter.codeBlock(content, language = 'txt')` — **content is the FIRST argument** (`common/it/formatter.ts:117`). Docs showing `codeBlock('ts', '...')` are wrong; use `codeBlock('const x = 1', 'ts')`.

### Clients / runtime
- `start()` does **not** upload commands; `client.uploadCommands(...)` is separate (`base.ts`).
- `seyfert.config` resolves `.js/.mjs/.cjs/.ts/.mts/.cts` from `process.cwd()` (not only `.mjs`). `config.http` requires `publicKey` **and** `applicationId`, omits `events` from `locations`, and defaults `port` to `8080`; `config.bot` has no default port. A client option `getRC` can bypass file-based config.
- `RuntimeConfig.locations` only requires `base`; `commands`/`langs`/`events`/`components` are optional.
- `Logger`, `LogLevels`, `LoggerOptions`, `CustomizeLoggerCallback`, and `AssignFilenameCallback` are all root exports of `seyfert` (`src/index.ts` re-exports them from `./common`). Shipped in `5.0.0`; only pre-release v5 builds require the `seyfert/lib/common` deep path, so prefer the root import and fall back only if the installed version proves it lacks them.
- **Never narrow a `SeyfertError` on its message text.** `.message` is `metadata.detail` whenever that string differs from the code's catalog entry (compared lowercased, whitespace-collapsed, trailing dot stripped), else the catalog message, else a Title-Cased form of an unknown code (`common/it/error.ts:53-58,155-177`). `code` and `metadata` are untouched — use `SeyfertError.is(err, 'CODE')` (`error.ts:39-43`). A bad token now reads `token is not a string`, not `Invalid token.` (`client/base.ts:383`). `detail` is a reserved metadata key. `WorkerManager.send`/`getShardInfo`/`getWorkerInfo` throw `WORKER_NOT_FOUND`, not `INTERNAL_ERROR`, for an unknown worker id (`websocket/discord/workermanager.ts:160-164`).

### Events
- Event `run` return type is **`Awaitable<unknown>`** (widened from `Awaitable<void>`; `createEvent` `src/index.ts:70`, `ClientEvent` `events/event.ts:32`, `EventValues` `events/handler.ts:49`), so handlers may `return` a value. `CallbackEventHandler` was already `=> unknown`. Shipped in `5.0.0` (older docs still say `void`).
- Custom events: `client.events.runCustom(name, ...args)` (alias `emit`); the **client is auto-injected** as the last arg of `run` (don't pass it). Built-in custom events include `commandsLoaded`, `componentsLoaded`, `uploadCommands` (`events/event.ts:7`). An event file may default-export an **array** of `createEvent` objects. `events.reload*` throws `SeyfertError('RELOAD_NOT_SUPPORTED')` on Cloudflare Workers.

### Plugins
- Lifecycle: `register(api)` (sync, at construction) → `setup(client, api?)` (async, in `start()`) → `teardown(client, api?)` (async, in `close()`, reverse order). Hook keys are exact, e.g. `commands:afterLoad` (not `commandsLoaded`).
- `PluginLoadedMetadata` is passed to **`commands:afterLoad` and `components:afterLoad` only** (`types.ts:129`); `events:afterLoad` receives `[client, dir]` (`types.ts:208`).
- Contribution ordering (`order.ts` `orderBand`): `Before` (band 0) → any `number` (band 1, ascending) → unspecified/default (band 2) → `After` (band 3); ties by registration sequence. `0` is a normal number in band 1, **not** the "default".
- Plugin errors `SeyfertPluginError` / `SeyfertPluginAggregateError` are root-exported; catch BOTH with `instanceof` (the aggregate is thrown when multiple setup/teardown errors occur).

### Sharding & misc
- Sharding `mode` values are `'clusters'` (plural), `'threads'`, `'custom'` — **not `'cluster'`** (`websocket/discord/shared.ts`).
- Gateway intent helpers preserve the misspellings `NonPrivilaged` / `OnlyPrivilaged` — match the source spelling.
- The REST default user-agent string may still say `v4.0.0` — not a version signal.
- `Routes` from `seyfert` are **types only** (no runtime value export); the runtime route proxy is `client.proxy` (getter at `api/api.ts:139`, `Router` in `api/Router.ts`). Route keys mirror Discord's real paths and DO change: `guilds(id)['bulk-ban']` is singular (`bulk-bans` 404s, `api/Routes/guilds.ts:243`) and `voice.regions` is plural (`api/Routes/voice.ts:6`).
- `@slipher/testing` and official `@slipher/*` plugins are **not** in Seyfert core. Verify the installed package in consumer work; when updating this skill, inspect current `tiramisulabs/extra/packages/*/src`, package metadata, and tests.

## Import Policy

Prefer root imports:

```ts
import {
  Client, Command, SubCommand, ContextMenuCommand,
  CommandContext, MenuCommandContext,
  Declare, Options, Middlewares, AutoLoad, Group, Groups,
  createStringOption, createIntegerOption, createChannelOption,
  Embed, Button, ActionRow, Modal, Container, TextDisplay,
  createEvent, createMiddleware, extendContext,
  ApplicationCommandType, ChannelType, MessageFlags,
  type ParseClient, type ParseGlobalMiddlewares,
} from 'seyfert';
```

Use a deep import only when the installed package does not expose the API at root and the project already accepts deep imports:

```ts
import { HandleCommand } from 'seyfert/lib/commands/handle';
```

Before adding a deep import, inspect `lib/index.d.ts`, `src/index.ts`, or the package barrels.
