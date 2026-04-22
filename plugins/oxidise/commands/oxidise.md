---
description: Migrate ESLint + Prettier to oxlint + oxfmt. Fetches current oxc docs first, then web-verifies any reported gaps so we don't flag a rule as unsupported just because the model's training data is stale.
---

# oxidise

Replace ESLint + Prettier with oxlint + oxfmt in the target scope.

**Scope:** `$ARGUMENTS`

- Empty → operate on the repo root.
- Non-empty → treat as a path to a package or app within a monorepo (e.g. `apps/web`, `packages/core`). Verify the path exists and contains a `package.json`.

## Step 1: Fetch current oxc documentation

Your training data is out of date for oxc / oxlint / oxfmt — both the tooling and the rule set move fast. **Do not rely on memory for versions, config schemas, package names, CLI flags, or rule coverage.** Fetch the current docs before making any decisions:

- WebFetch: `https://oxc.rs/` (landing page — confirms current component names and status)
- WebFetch: `https://oxc.rs/docs/guide/usage/linter.html` (oxlint usage)
- WebFetch: `https://oxc.rs/docs/guide/usage/linter/rules.html` (oxlint rule list)
- WebFetch: `https://oxc.rs/docs/guide/usage/linter/config.html` (oxlint config schema)
- WebFetch: `https://oxc.rs/docs/guide/usage/formatter.html` (oxfmt usage, if present)

If any of those 404 or have moved, WebSearch `oxlint docs`, `oxfmt docs`, `oxc formatter`, `oxlint rules list`, `oxlint config file` and follow the canonical docs from `oxc.rs` or the `oxc-project` GitHub org.

Record from the docs:
- The exact npm package names to install (likely `oxlint` and `oxfmt`, but **confirm**).
- The current stable versions.
- The config filenames oxlint and oxfmt look for (e.g. `.oxlintrc.json`).
- The rule categories and how they map from ESLint rule namespaces.
- The CLI flags for check-only vs. fix/write modes.
- Whether oxfmt has shipped stable; if it's still pre-release, say so explicitly in the final report and note the implication.

## Step 2: Inventory the existing setup

Inside the scope, find and read:

- **ESLint config**: `.eslintrc`, `.eslintrc.{js,cjs,mjs,json,yml,yaml}`, `eslint.config.{js,mjs,cjs,ts}`, plus an `eslintConfig` key in `package.json`.
- **Prettier config**: `.prettierrc`, `.prettierrc.{js,cjs,mjs,json,yml,yaml,toml}`, `prettier.config.{js,cjs,mjs,ts}`, plus a `prettier` key in `package.json`.
- **Ignore files**: `.eslintignore`, `.prettierignore`.
- **Dependencies**: `eslint`, `prettier`, every `eslint-*` / `eslint-plugin-*` / `eslint-config-*` / `@typescript-eslint/*` / scoped `@*/eslint-*` / `prettier-plugin-*` across `dependencies`, `devDependencies`, `peerDependencies`.
- **Scripts**: every `package.json` script mentioning `eslint`, `prettier`, `--fix`, `--write`, `--check`.
- **Git hooks**: `.husky/*`, `lefthook.{yml,yaml,toml}`, `simple-git-hooks` config.
- **Staged-lint**: `lint-staged` config (in `package.json` or `.lintstagedrc*`).
- **CI**: `.github/workflows/*.{yml,yaml}` — flag any step running `eslint` or `prettier`.
- **Editor**: `.vscode/settings.json`, `.vscode/extensions.json` — any eslint/prettier references.

For monorepos: also check the repo root, not just the scope. Oxidising one workspace doesn't fix a root-level ESLint config, and skipping that would leave two linters installed. If the root has its own config, say so in the report and ask whether to oxidise it too; don't silently touch files outside the scope.

## Step 3: Translate rules and config

For every rule in the existing ESLint config:

1. Look it up in the oxlint rule list fetched in Step 1.
2. If oxlint has a direct equivalent, translate the rule name and severity into the oxlint config format.
3. If oxlint has it under a different plugin/category, translate with the correct namespace.
4. If oxlint has no equivalent, add it to a **tentative gaps** list — do not silently drop rules.

For Prettier options, translate applicable keys (`printWidth`, `tabWidth`, `useTabs`, `singleQuote`, `trailingComma`, `semi`, `bracketSpacing`, `arrowParens`, `endOfLine`, etc.) into oxfmt's config, following the docs. Any Prettier options oxfmt doesn't yet support also go on the tentative gaps list.

Write the new configs at the scope root (filenames per the docs, typically `.oxlintrc.json` and whatever oxfmt uses). Fold `.eslintignore` / `.prettierignore` patterns into the new config(s) using the mechanism oxlint/oxfmt documents.

## Step 4: Update `package.json`

1. **Remove** eslint and prettier and all their plugins/configs from `dependencies` / `devDependencies` / `peerDependencies`:
   - `eslint`, `prettier`
   - every `eslint-*`, `eslint-plugin-*`, `eslint-config-*`
   - every `@typescript-eslint/*`
   - every scoped `@<anything>/eslint-*`
   - every `prettier-plugin-*` that doesn't have an oxfmt equivalent
2. **Add** `oxlint` and `oxfmt` to `devDependencies`, pinned to the current stable versions from Step 1.
3. **Rewrite scripts**: `eslint <args>` → `oxlint <args>`, `prettier --write <args>` → `oxfmt <args>`, `prettier --check <args>` → `oxfmt --check <args>` (confirm the exact flag names in the docs — do not guess).
4. Delete `eslintConfig` and `prettier` keys from `package.json` if they were inline.

## Step 5: Update hooks, lint-staged, and CI

- `.husky/*`, `lefthook.*`, `simple-git-hooks`: swap eslint/prettier commands for their oxlint/oxfmt equivalents.
- `lint-staged` entries: replace `eslint --fix` with `oxlint --fix`, `prettier --write` with `oxfmt`.
- `.github/workflows/*`: replace eslint/prettier steps; update any cache keys that hashed `.eslintrc*` or `prettier` config paths.
- `.vscode/settings.json`: flag any `editor.defaultFormatter: "esbenp.prettier-vscode"` or eslint-specific keys. If the oxc docs recommend a specific VS Code extension, mention it — otherwise flag for manual follow-up, don't invent an extension id.

## Step 6: Delete leftover config files

Once the new configs exist and the scripts point at oxlint/oxfmt:

- `.eslintrc*`, `eslint.config.*`
- `.prettierrc*`, `prettier.config.*`
- `.eslintignore`, `.prettierignore`

## Step 7: Install and smoke-test

Detect the package manager from the lockfile at the scope (or the nearest enclosing workspace root):

- `pnpm-lock.yaml` → `pnpm install`
- `yarn.lock` → `yarn install`
- `bun.lock` / `bun.lockb` → `bun install`
- `package-lock.json` → `npm install`

After install, run `oxlint` once against the scope to verify the config parses. If it errors on the config, **fix the config** — do not revert to ESLint.

Do not run an autofix pass unless the user asks for one; the goal is the migration itself, not a code rewrite.

## Step 8: Verify the tentative gaps before reporting

Before finalising any rule or option as a gap, **WebSearch each tentative gap** to confirm it's actually not supported:

- Search `"<rule-name>" oxlint` (e.g. `"no-unused-vars" oxlint`, `"@typescript-eslint/no-explicit-any" oxlint`).
- Search the oxc GitHub issues: `site:github.com/oxc-project <rule-name>`.
- Check the rules page you fetched in Step 1 a second time with a fresh search — the docs page can be fresher than the AI's inference.

If the search reveals the rule IS supported (under a different name, in a newer version, or in a plugin that oxlint bundles), move it from Gaps to Converted and update the config. Only items still unsupported after the web check stay in Gaps.

Apply the same check to any Prettier option flagged as missing in oxfmt.

## Step 9: Report

Produce a single report for the user, structured as:

1. **Scope** — what was oxidised (repo root or specific package path).
2. **Docs consulted** — URLs fetched and the versions of oxlint / oxfmt the migration targets.
3. **Converted** — rules and options translated cleanly (brief list, not a wall of text).
4. **Removed** — files deleted and packages dropped.
5. **Installed** — `oxlint@<version>`, `oxfmt@<version>`.
6. **Changed** — scripts, hooks, lint-staged, CI, editor configs.
7. **Gaps** — only entries that survived the web-verification pass. For each:
   - What the rule/option did in ESLint/Prettier.
   - Confirmation of what you searched for.
   - Closest oxlint equivalent (if any), or a recommendation (accept drift, drop, wait for upstream).
8. **Follow-ups** — anything that needs the user's attention (root-level config in a monorepo, VS Code extension swap, CI cache invalidation, oxfmt pre-release status).

## Rules

- Do not commit. Do not push. Leave the working tree ready for the user to review.
- Do not mask missing coverage. If oxlint genuinely doesn't support something important, say so — the user wants honest gaps, not a clean-looking diff.
- Do not touch files outside the declared scope. If a monorepo root also needs oxidising, report it and ask; don't walk up silently.
- If any step fails (install error, config parse error, missing doc page), stop and surface the failure. Do not roll back to ESLint on your own.
