# CAIRN

**Context And Intent Record for Next agents.** CAIRN is a git-native memory layer for AI coding agents such as Claude Code, OpenCode, Codex, Cursor and Gemini CLI. It gives an agent a cheap, layered view of a repo (symbol skeletons, then optional summaries, then exact source only when needed) and tells each agent what changed since it last looked. The aim is a few thousand tokens per session instead of re-reading files.

It is built on git: caching is keyed by git's own content hashes, so a cached entry can never go stale. CAIRN writes only to `.cairn/`, which is gitignored, and never touches your index, HEAD or branches. To uninstall, delete `.cairn/`.

> **Status: early development.** v0.1 (core memory, no AI) and v0.2 (optional summaries) are implemented and waiting for their acceptance checks. There is no npm release yet, and commands and formats may still change. The full design is in [`docs/SPEC.md`](docs/SPEC.md).

## Requirements

- Node.js 22 or newer
- git 2.38 or newer
- pnpm 10 (`npm install -g pnpm@10`, or `corepack enable pnpm`)

Linux, macOS and Windows are all tested in CI.

## Install from source

```bash
git clone https://github.com/Emirucgun/CAIRN.git
```

```bash
cd CAIRN && pnpm install && pnpm build
```

Then run it from any git repo with `node /path/to/CAIRN/bin/cairn <command>`. A shell alias saves typing:

```bash
alias cairn="node /path/to/CAIRN/bin/cairn"
```

On Windows PowerShell, use a function instead: `function cairn { node C:\path\to\CAIRN\bin\cairn @args }`.

Inside the CAIRN checkout itself, `pnpm cairn <args>` runs the CLI from source without building.

## Commands that work today

Run these in the repo you want CAIRN to look at. Every command accepts `--json` for machine output and `--agent <id>` (or `$CAIRN_AGENT`) to say which agent is asking.

| Command | What it does |
| --- | --- |
| `cairn init` | Creates `.cairn/`, adds it to `.gitignore` and writes the default config |
| `cairn doctor [--fix]` | Checks the git version, config, grammars, cache integrity, and the summarizer key and consent |
| `cairn map [path] [--depth n] [--all]` | A tree of folders with each file's symbols, plus summaries if any are cached |
| `cairn read <path>[#symbol]` | One symbol's source by line range (for example `src/auth.ts#Session.refresh`), or the whole file |
| `cairn context [--no-advance]` | What changed since this agent's last session, including uncommitted work, plus a repo map |
| `cairn summarize [path] [--dry-run] [--yes]` | Builds missing file and folder summaries with your own API key. It shows the files, estimated tokens and cost first, and asks before spending anything. |
| `cairn stats [--since 7d]` | Tokens CAIRN served compared with reading the files whole, and summarizer spend |

Skeletons are extracted for TypeScript/JavaScript, Python, Dart and Swift with tree-sitter (WASM, no native builds).

Not built yet: records and `cairn note`/`cairn why`, the MCP server, agent adapters and `cairn handoff` (v0.3); `cairn pack` and the benchmark (v0.4); the dashboard (v0.5). See the roadmap in the spec.

## Summaries are bring-your-own-key

CAIRN works fully without any AI: skeletons, maps, `read` and `context` never call a model. Summaries are optional and **off by default**:

- CAIRN has no server, no telemetry and no default model.
- To turn summaries on, set `[summarizer] provider` and `model` in `.cairn/config.toml`. Providers are `anthropic`, `openai-compatible` (any base URL) and `ollama`.
- API keys come only from environment variables, such as `ANTHROPIC_API_KEY`. A key in the config file is rejected.
- The first run in a repo asks for consent to send code to that provider and host. Every run shows a cost estimate and asks to confirm.
- Ignored files, built-in denies (`.env*`, keys, certificates) and files that look like they hold secrets are never sent.
- Only `cairn summarize` calls a model. `map` and `context` show summaries that are already cached and never spend anything.

## Development

```bash
pnpm lint && pnpm typecheck && pnpm build && pnpm test
```

```bash
pnpm perf
```

`pnpm perf` runs `cairn map` on a generated 10,000-file repo against the v0.1 targets: under 5 s cold and under 1 s warm.

## License

[MIT](LICENSE)
