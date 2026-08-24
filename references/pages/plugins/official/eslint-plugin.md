# ESLint Plugin (@slipher/eslint-plugin)

Original source URL: none — this package has no rendered docs page; source and README only.

Coverage reference: plugins.md

Verification status: Source-verified against current `tiramisulabs/extra/packages/eslint-plugin` at `@slipher/eslint-plugin@1.0.0` — EXTERNAL, verify the installed version in the target project.

## Contents

- [Page summary](#page-summary)
- [Wiring](#wiring-verified)
- [Rules](#rules-verified)
- [Recipes and gotchas](#recipes--common-patterns)
- [Agent guidance](#agent-guidance)

## Page Summary

`@slipher/eslint-plugin` is a dev-only ESLint plugin whose 15 rules encode Seyfert v5 contracts
TypeScript cannot express — decorator placement, option ordering, description caps, middleware
exits, config export shape, `this`-binding loss. Read the rule list even in projects that never
install the plugin: it is a machine-verified checklist of the mistakes this framework invites.

Two wiring facts cause almost all "it does nothing" failures, both silent:

1. **Every rule needs type information.** Without it wired — `parserOptions.projectService: true`,
   or the older `parserOptions.project` — the rules no-op and ESLint reports a clean run that
   checked nothing. The gate is the parser services program, not the flag name; `projectService`
   is simply the recommended wiring.
2. **The package is CommonJS** (no `"type"` field; `main: ./lib/index.js`). Consume the **named**
   `configs` export — a default import yields the module namespace under ESM interop.

## Wiring (verified)

```js
// eslint.config.mjs
import tseslint from 'typescript-eslint';
import { configs as seyfert } from '@slipher/eslint-plugin';   // NAMED export, not default

export default tseslint.config(
  { languageOptions: { parserOptions: { projectService: true } } },  // required, or every rule no-ops
  ...seyfert.recommended,
);
```

`configs.recommended` is a `Linter.Config[]` (flat config only) that registers the plugin under the
`seyfert/` prefix and sets 14 rules to `'error'` (`packages/eslint-plugin/src/index.ts:9-31`). To wire
rules individually, import the named `plugin` export (`import { plugin } from '@slipher/eslint-plugin'`);
it is also the module's default export, but a default import hits the same CJS-interop namespace
problem as `configs`.

## Rules (verified)

14 rules ship at `'error'` in `configs.recommended`. `prefer-typed-group` is **deliberately not
included** — opt in explicitly.

| Rule | Contract it enforces |
|---|---|
| `require-declare` | Command classes must be decorated with `@Declare`. |
| `decorator-on-command` | `@Declare`/`@Options`/`@Middlewares`/`@Locales`/`@LocalesT` belong on a command class. |
| `decorator-target` | `@Group` belongs on a `SubCommand`; `@Groups`/`@GroupsT`/`@AutoLoad` on a `Command`. |
| `group-exists` | A subcommand's `@Group` must name a group declared in the parent's `@Groups`/`@GroupsT`. |
| `declare-description` | Command and option descriptions: non-empty, at most 100 characters. |
| `context-menu-declare` | A `ContextMenuCommand`'s `@Declare` must set `type` and must NOT set `description`. |
| `required-options-order` | Required options must be declared before optional ones. |
| `options-use-builders` | Options must be created with a `createXOption` builder. |
| `autocomplete-respond` | Answer an autocomplete interaction with `.respond()`, never `.reply()`. |
| `no-hanging-middleware` | A middleware must call `next()` or `stop()` on every code path. |
| `config-default-export` | The result of `config.bot()`/`config.http()` must be the file's `export default`. |
| `i18n-resolve-with-get` | Resolve a `ctx.t` locale proxy with `.get()` before using it as a string. |
| `no-deep-imports` | Prefer the `seyfert` root over `seyfert/lib/...` when the symbol is re-exported from root. |
| `no-method-destructure` | Do not destructure a method off a Seyfert object — it loses its `this` binding. |
| `prefer-typed-group` | **Opt-in, not in `recommended`.** Prefer two-argument `@Group(groups, name)` over bare `@Group(name)`. |

## Recipes / Common patterns

- **A clean run proves nothing on its own.** Confirm type information is wired before trusting a
  green result: with `parserOptions.projectService` missing, all 14 rules silently pass.
- The rules are conservative by design, and the quiet cases are specific: a `description` or
  `required` that is not a static literal is skipped (`declareDescription.ts:59-60`,
  `requiredOptionsOrder.ts:88,104`); a spread in the options object suppresses the `type`/order
  checks (`contextMenuDeclare.ts:76-78`, `requiredOptionsOrder.ts:87,100`); the array form
  `@Options([Sub])` is skipped entirely (`optionsUseBuilders.ts:110-111`); and a command base
  reached through a mixin is not detected (`decoratorOnCommand.ts:16-19`). A quiet rule is not
  proof the code is correct.
- Floating promises are deliberately out of scope; the README points at
  `@typescript-eslint/no-floating-promises`, which covers them with full type information.

## Agent Guidance

- Use this table as a **review checklist** when writing or reviewing Seyfert v5 code, whether or not
  the project installs the plugin. Each row is a real framework contract, and several cannot be
  caught by the compiler (`autocomplete-respond`, `no-hanging-middleware`, `config-default-export`,
  `i18n-resolve-with-get`, `no-method-destructure`).
- When adding the plugin to a project, wire `projectService` in the same change — otherwise the
  install looks successful and enforces nothing.
- Import `{ configs }` by name. Flat config only; there is no eslintrc-style shareable config.
- EXTERNAL to core Seyfert — confirm the installed version's rule set before citing a rule name.
