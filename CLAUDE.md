# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

OpenHarness is a pnpm monorepo for building AI agents in TypeScript, built on Vercel's AI SDK (`ai` v6). Published packages live in `packages/*`; `apps/*` (docs site, web app) and `examples/*` (cli, nextjs-demo, nuxt-demo) are private and never published.

## Commands

```bash
pnpm install && pnpm build     # build all packages (tsc per package)
pnpm test                      # vitest run (root config, all packages)
pnpm test:watch                # vitest watch mode
pnpm typecheck                 # tsc --noEmit in every package
pnpm format                    # oxfmt --write src (per package)
pnpm format:check
```

Run a single test file or test:

```bash
pnpm vitest run packages/core/src/__tests__/runner.test.ts
pnpm vitest run -t "test name substring"
```

Tests match `packages/*/src/**/*.test.{ts,tsx}` (they live in `__tests__/` directories) with a 30s timeout, configured in the root `vitest.config.ts`.

Examples (need `OPENAI_API_KEY` in a root `.env`, and a prior `pnpm build`):

```bash
pnpm --filter cli-demo start           # terminal agent (add -- --chatgpt for ChatGPT OAuth)
pnpm --filter nextjs-demo dev
pnpm --filter nuxt-demo dev
pnpm dev:docs                          # mintlify docs site
pnpm dev:web                           # marketing site (Nuxt)
```

## Architecture

The core abstraction stack in `packages/core` (read these to understand the design):

- **`Agent`** (`src/agent.ts`) — stateless multi-step executor wrapping an AI SDK `LanguageModel`. `agent.run(history, input)` returns an `AsyncGenerator<AgentEvent>` (e.g. `text.delta`, `tool.call`, `done`). Handles tools, subagents, MCP servers, and skills.
- **`Runner` & middleware** (`src/runner.ts`, `src/middleware/`) — a `Runner` is `agent.run` as a standalone function; `Middleware` is `(Runner) => Runner`. Compose with `pipe`/`apply`. Built-in middleware: `withRetry`, `withCompaction`, `withTurnTracking`, `withPersistence`, `withHooks`. This is the FP-style, pick-and-choose layer.
- **`Conversation`** (`src/conversation.ts`) — lightweight stateful wrapper over a composed Runner, with `toResponse()` for AI SDK 5 streaming responses (Next.js route handlers etc.).
- **`Session`** (`src/session.ts`) — batteries-included stateful alternative: compaction, retry, persistence, and hooks wired in, emits `SessionEvent` (agent events + lifecycle events like `turn.start`, `compaction.done`, `retry`).
- **Tools via provider injection** (`src/tools/`, `src/providers/`) — filesystem and bash tools are created from provider interfaces: `createFsTools(fsProvider)`, `createBashTool(shellProvider)`. `NodeFsProvider`/`NodeShellProvider` are the Node implementations (exported from the `@openharness/core/providers` subpath); `@openharness/provider-vfs` supplies a virtual/sandboxed `FsProvider`.
- **Subagents** (`src/subagents.ts`, `src/agent-registry.ts`) — nested delegation supporting static and dynamic catalogs, resumable subagent sessions (built on `Session`), and background runs.
- **UI streaming** (`src/ui-stream.ts`) — `sessionEventsToUIStream()` maps agent/session events to AI SDK 5 `UIMessageChunk` streams; consumed by `@openharness/react` (hooks + provider + transport) and `@openharness/vue` (composables + provider + transport).
- **`@openharness/provider-chatgpt`** — experimental ChatGPT/Codex OAuth (PKCE) model provider for subscription-backed local harnesses.

## Conventions

- Pure ESM (`"type": "module"`) with `Node16` module resolution — relative imports must use `.js` extensions in TypeScript source.
- Strict TypeScript; each package builds with plain `tsc` to `dist/`.
- Formatting is `oxfmt`, run per package.
- Zod v4 is a peer dependency of core; tool input schemas use Zod.

## Releases (Changesets)

Versioning uses Changesets; releases are published locally by a maintainer (see `RELEASING.md`). When changing a publishable package (`@openharness/core`, `@openharness/provider-chatgpt`, `@openharness/provider-vfs`, `@openharness/react`, `@openharness/vue`), add a changeset with `pnpm changeset` or the project-local `/changeset` slash command and commit the generated `.changeset/*.md` with the change. Use the smallest valid semver bump; docs/examples/apps-only changes need no changeset. `/release-local` walks the maintainer release flow (`pnpm release:status` → `pnpm version-packages` → commit → `pnpm release:publish`).

Project-local skills live in `.claude/skills/` (mirrored in `.agents/skills/`) — keep both in sync if editing one.
