---
name: seyfert
description: Build, debug, review, or test Seyfert v5 Discord bots and framework code. Use when work depends on Seyfert APIs, configuration, plugins, or @slipher/testing.
---

# Seyfert v5

Use the target project's installed `seyfert` declarations and runtime as the authority. This skill's stable baseline is `seyfert@5.1.0`; read [source truth](references/source-truth.md) for provenance, version scope, and known docs corrections. Verify separately versioned `@slipher/*` and other external packages against their installed versions.

## Route by task

- Setup, clients, configuration, events, sharding, workers, and module augmentation: [setup and runtime](references/setup-runtime.md)
- Commands, options, middleware, subcommands, context menus, prefix commands, and errors: [commands](references/commands.md)
- Components, modals, collectors, polls, and Components v2: [components](references/components.md)
- Embeds, component builders, attachments, polls, and formatting: [builders](references/builders.md)
- Discord API helpers and the shorter to proxy to REST fallback: [shorters](references/shorters.md)
- Core plugin authoring and official external packages: [plugins](references/plugins.md)
- i18n, cache, structures, and focused recipes: [i18n, cache, structures, and recipes](references/i18n-cache-recipes.md)
- Bot tests and `@slipher/testing`: [testing](references/testing.md)
- Notes for one documentation URL: [page index](references/pages/index.md), then open only the matching page

Prefer root imports. Before using a deep import or copying a version-sensitive example, check the installed `lib/index.d.ts`, relevant declarations, or the corresponding source barrel. Keep existing project conventions and run its focused type checks and tests.
