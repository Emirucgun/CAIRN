# CAIRN — Product & Engineering Spec

Nov 27, 2026 · @Emir Ucgun

CAIRN (Context And Intent Record for Next agents) is a git-native memory layer that lets any AI coding agent understand a repo in a few thousand tokens instead of re-reading it. This spec is the source of truth for building it with Claude Code.

## How to use this spec with Claude Code

Export this doc as Markdown and save it in the repo as `docs/SPEC.md`. Then put the block below in the repo's `CLAUDE.md`.

```markdown
# CAIRN — instructions for Claude Code

You are building CAIRN. docs/SPEC.md is the source of truth.

## Working rules
- Build ONE milestone at a time (SPEC §Roadmap). Do not start the next until every acceptance criterion of the current one passes.
- Before coding a milestone: write a short plan in docs/plans/<milestone>.md and wait for my OK.
- Never change the on-disk formats in SPEC §Data model without updating the spec first and bumping `schema`.
- Every command gets tests (vitest) against a temp git repo fixture. Run `pnpm test` before saying a task is done.
- Shell out to the `git` binary via the wrapper in src/git/; never parse .git internals by hand.
- Never send file contents to an LLM unless the summarizer is explicitly enabled and the file passes the ignore rules (SPEC §Security).
- Keep dependencies minimal; ask before adding one.
- If the spec is ambiguous, add the question to SPEC §Open questions and ask me; do not guess.

## Commands
- pnpm build · pnpm test · pnpm lint · pnpm cairn <args> (runs the local CLI)
```

Recommended loop per milestone:

1. Ask Claude Code to read `docs/SPEC.md` and draft the milestone plan.
2. Review and approve the plan.
3. Let it implement in small commits, one command at a time.
4. Check the acceptance criteria yourself, then tick them in the spec.

From v0.3 on, use CAIRN on its own repo (dogfooding): run `cairn context` at the start of each Claude Code session.

## Vision and problem

AI coding agents spend most of their tokens navigating, not coding: every new session re-reads files to rebuild an understanding that already existed yesterday.

**Who it's for:** solo developers and vibe coders who build with AI agents (Claude Code, OpenCode, Codex, Cursor, Gemini CLI) and often switch between them.

**What CAIRN does:**

- Gives agents a cheap, layered view of the repo: skeletons, then summaries, then source only when needed.
- Tells each agent exactly what changed since it last looked.
- Records why code is the way it is, so agents read decisions instead of reverse-engineering them.
- Belongs to the repo, not to a model: start in Claude Code, continue in OpenCode, lose nothing.

**Differentiator:** existing tools (CodeGraph, codebase-memory-mcp, AiDex, tokensave) index code from the outside and rescan it. CAIRN is built on version control, so it uses git's content hashes for staleness-free caching, per-agent session cursors, and decision history stored as git objects in the repo itself, shared through the same remote as the code.

**One-line pitch:** the memory layer that lets every AI agent pick up your project where the last one left off.

## Principles and non-goals

Principles, in priority order when they conflict:

1. **Correct before clever.** A summary is never shown as current if its content hash doesn't match. Source is always one call away.
2. **Git-native, zero lock-in.** Works in any git repo, changes nothing about how git is used, and `rm -rf .cairn` fully uninstalls it.
3. **Agent-neutral.** Every feature works through MCP and the CLI; agent-specific adapters only add automatic capture.
4. **Useful with no AI.** Skeletons, maps and context diffs work without any LLM. Summaries are an optional upgrade.
5. **No AI by default; bring your own key.** No server, no telemetry, and no LLM calls unless the user configures a summarizer with their own API key. Nothing is sent to an external API without per-repo consent and a cost estimate the user confirms.
6. **Measured.** Every feature that claims to save tokens reports how many it saved.

Non-goals (do not build these):

- Replacing git's storage, branching or merging.
- A hosted service, accounts or sync servers.
- A full project-management, CI or advertising tool. Lifecycle features only read and write memory records.
- Running or editing code on the agent's behalf.

## Architecture overview

CAIRN is one TypeScript package with a shared core, two front doors (CLI and MCP server), and optional adapters and dashboard. Git stays untouched; CAIRN reads git objects and writes only to `.cairn/` and refs under `refs/cairn/`.

&#91;embedded content: CAIRN architecture · 4 layers\]

Agents reach CAIRN through the CLI, the MCP server or adapters; all three call the same core, which reads git objects and writes only to `.cairn/` and refs under `refs/cairn/`. The dashed box is optional.

### Three layers of understanding

| Layer | Made by | Cost | Invalidated by |
| --- | --- | --- | --- |
| Skeleton (symbols, signatures, imports) | tree-sitter, no AI | free, milliseconds | blob hash change |
| Summary (file and folder, 1–3 sentences) | pluggable LLM, lazily | one call per new content | blob/tree hash or generator version change |
| Source (exact lines) | the working tree | full tokens | never cached |

### On-disk layout

```
repo/
├── .git/
│   └── refs/cairn/records        # why-notes + lifecycle records, commit-independent (record schema 2)
├── .cairn/                       # gitignored, safe to delete
│   ├── config.toml
│   ├── cache/<2 hex>/<62 hex>.json   # skeleton + summary entries
│   ├── sessions/<agent-id>.json      # session cursors
│   ├── consent.json                  # per-repo consent to send code to an external API (v0.2)
│   ├── tmp-index                     # scratch index for snapshots
│   └── stats.jsonl                   # token accounting log (schema 1, see §stats.jsonl)
└── .cairnignore                  # extra exclusions (gitignore syntax)
```

### Source layout

```
src/
├── core/        # snapshot, cache, skeleton, summarize, context, pack, records
├── git/         # thin typed wrapper over the git binary
├── cli/         # commander commands, one file per command
├── mcp/         # MCP server exposing core as tools
├── adapters/    # claude-code, opencode, codex, cursor, gemini, generic
├── summarizers/ # ollama, anthropic, openai-compatible
└── ui/          # dashboard (v0.5), separate build
```

### Tech stack

| Concern | Choice | Why |
| --- | --- | --- |
| Language / runtime | TypeScript, Node 22+, ESM | Same language for CLI, MCP and UI |
| Package manager | pnpm | Fast, strict |
| CLI | commander | Small, standard |
| Parsing | web-tree-sitter (WASM grammars) | No native builds; TS, JS, Python, Swift, Dart, Go first |
| Git access | `git` binary via `execa` | Fast, correct, respects user config |
| MCP | `@modelcontextprotocol/sdk` (stdio) | Works with every target agent |
| Token counting | `chars / 4` estimate × per-model factor; actual `usage` from API responses for spend | Instant, no dependency; tiktoken isn't Claude's tokenizer anyway, and Claude's exact counter is an API call that can't run before consent |
| Storage | JSON files (v0.1–v0.4), SQLite optional later | Debuggable, no deps |
| Tests | vitest + temp-repo fixtures | Fast |
| Dashboard | Vite + React, served by `cairn ui` | Lightweight, local |

## Data model

All formats are versioned JSON with a top-level `"schema"` integer. Readers must reject a higher schema than they know and migrate lower ones. Define every type once in `src/core/types.ts` with zod schemas and derive TS types from them.

### Cache key

```
cache_key = sha256( object_kind + ":" + git_object_hash + ":" + layer + ":" + generator_id )
```

- `object_kind`: `blob` (file) or `tree` (folder).
- `git_object_hash`: the hash git itself assigns (`git rev-parse <rev>:<path>`, or from a snapshot tree).
- `layer`: `skeleton` or `summary`.
- `generator_id`: for file skeletons `ts:<lang>@<grammar-pkg-version>+x<extractor-version>` (e.g. `ts:typescript@0.1.13+x1`), so a grammar or extraction-query change, or the same bytes parsed as a different language, gets a new key; for folder skeletons `ts-dir@<grammar-pkg-version>+x<extractor-version>`; for summaries `<provider>/<model>@p<prompt-version>`.
- Stored at `.cairn/cache/<key[0:2]>/<key[2:]>.json`. Same content at two paths shares one entry.

### Cache entry

```json
{
  "schema": 2,
  "key": "5e1b…",
  "object": { "kind": "blob", "hash": "9f2c4e…" },
  "layer": "summary",
  "path_hint": "src/auth/session.ts",
  "lang": "typescript",
  "skeleton": [
    { "sym": "login", "kind": "function", "sig": "(email: string, pw: string) => Promise<Session>", "lines": [12, 48], "exported": true }
  ],
  "imports": ["../lib/supabase"],
  "summary": "Creates and refreshes user sessions via Supabase auth. Throws AuthError on invalid credentials.",
  "children": null,
  "files": null,
  "tokens": { "source": 4210, "skeleton": 180, "summary": 45 },
  "generator": "anthropic/claude-haiku-5-5@p3",
  "created": "2026-11-27T08:20:00Z"
}
```

`imports` holds raw import specifiers exactly as written in the source. Entries are keyed by content, not path, so resolving specifiers to repo paths happens when a command reads the entry, using the path it is being read for. All `tokens.*` fields, and every count of text CAIRN serves, are `chars / 4` estimates (× the model factor where a budget applies). Exact tokenization of 10,000 skeletons took about 5 s, and no local tokenizer matches every provider. Summarizer spend in `stats.jsonl` uses the actual `usage` each API response reports.

Fields that don't apply to an entry are `null`, never omitted. A `skeleton`-layer entry has `summary: null` and `tokens.summary: null`; a `summary`-layer entry carries the skeleton it was built from. For `tree` entries, `tokens.source` is the sum over its children.

For `tree` entries, `skeleton` is null and `children` lists `{ "name", "kind", "hash" }` for each child, so a folder summary can be traced to exactly the child content it was built from.

**Folder skeletons** (schema 2). A `tree`-layer `skeleton` entry holds the skeletons of the folder's *direct* files, so `cairn map` reads one entry per folder it shows instead of one per file (on a 10,000-file repo, ~350 reads instead of 9,000; per-file reads cost ~2 s on CI macOS). It is keyed by the folder's tree hash with generator `ts-dir@…`, lists `children` as above, and has `files`: one item per direct file in a supported language, sorted by name. Subfolders are not included; they have their own entries.

```json
"files": [
  { "name": "session.ts", "hash": "9f2c4e…", "lang": "typescript",
    "skeleton": [ … ], "imports": ["../lib/supabase"],
    "tokens": { "source": 4210, "skeleton": 180 }, "skipped": null }
]
```

`skipped` is `"too-large"`, `"binary"` or `"secret"` when a file gets no skeleton (then `skeleton` and `imports` are null); the matched text of a secret is never stored. `files` is `null` on every other entry. A change anywhere below a folder changes its tree hash, so an edit rebuilds the entries of the edited file's folder and its ancestors; files in those folders are re-parsed unless a per-file entry for their blob exists. Per-file (`blob`) entries remain for `cairn read` and `cairn context`.

Schema 1 entries are migrated on read by adding `files: null`.

**Summary entries** (schema 3). A `summary`-layer entry's generator is `<provider>/<model>@p<prompt-version>`.
- A file (`blob`) summary entry carries the skeleton it was built from.
- A folder (`tree`) summary entry lists `children` as above, and each child also has `summary`: the child's own summary text, or `null` if the child has none (unsupported, skipped for size, binary or a secret, or a subfolder without code).
- Folder summaries carry their children's text so `cairn map` reads one entry per folder for both the folder and its files, instead of one per file.
- A folder summary is cached only when every summarizable child has a summary, so it is never stored missing one.

Schema 2 entries migrate to 3 unchanged (no summary entries existed before schema 3).

Summaries stay local: the cache lives only in `.cairn/cache` and is never pushed or shared (decided 2026-11-28). Each clone builds its own summaries with its own key.

### Session cursor

`.cairn/sessions/<agent-id>.json`, one per agent identity (`claude-code`, `opencode`, `codex`, `cursor`, `gemini`, or a user-chosen id).

```json
{
  "schema": 1,
  "agent": "claude-code",
  "last_snapshot_tree": "7a1f9b…",
  "last_head": "c03e11…",
  "last_seen": "2026-11-27T07:55:00Z",
  "active_task": "rec_01JDX…"
}
```

`last_head` is `null` in a repo with no commits, and `active_task` is `null` when no task is active. The agent id becomes a file name, so it must match `^[A-Za-z0-9][A-Za-z0-9._-]{0,63}$`.

### Records (why-notes and lifecycle)

Every piece of project memory is a record. Records live in a commit-independent store, the ref `refs/cairn/records`, keyed by record id. A record is never attached to a commit; it refers to commits only through `links.commits`. Squash merges, rebase merges, `rebase` and `commit --amend` replace commits but never touch the store, so they never lose a record (decided 2026-11-28).

```json
{
  "schema": 2,
  "id": "rec_01JDXK3V…",
  "type": "decision",
  "title": "Refresh tokens proactively",
  "body": "Refresh 60s before expiry instead of on 401.",
  "intent": "Fix login loop when refresh token expires",
  "prompt": null,
  "rejected": ["Longer token TTL – security concern"],
  "links": { "commits": ["9f2c…"], "paths": ["src/auth/"], "records": ["rec_01JDX…"] },
  "author": { "kind": "agent", "id": "claude-code", "model": "claude-opus-5-5" },
  "human_approved": true,
  "created": "2026-11-27T08:30:00Z"
}
```

- `prompt` is `null` unless the user opted in (see §Security): `cairn note --prompt "…"` for one record, or `[records] store_prompts = true` for adapters. Prompts are not stored by default (decided 2026-11-28).
- `links.commits` holds full commit hashes. They are hints, not anchors: a linked commit may later be squashed away or never pushed. Readers show such a commit as "not on any branch" and keep the record. `cairn why <path>` matches records by `links.paths`, not by commits.
- Fields that don't apply are `null` or `[]`, never omitted.
- Records are immutable: a record is written once and never edited. A change of state (a task done, a decision reversed) is a new record that lists the old one in `links.records`.

| `type` | Written by | Purpose |
| --- | --- | --- |
| `decision` | agent or human, `cairn note` | Why something is the way it is |
| `session` | adapters, `cairn handoff` | What an agent did, what's unfinished |
| `plan` | `cairn plan add` | A goal or spec; agents see why a feature exists |
| `task` | `cairn plan task` | A unit of work linked to a plan |
| `release` | `cairn release` | Version, date, linked decisions |
| `asset` | `cairn promote` | Launch post, store text, tweet drafted from a release |

IDs are `rec_` plus a ULID, so they sort by time.

**Store layout** (record schema 2). `refs/cairn/records` points to a chain of commits that only CAIRN writes. Each commit's tree holds one file per record:

```
r/<last 2 chars of the ULID>/<id>.json    # one record, compact JSON + "\n"
```

- The last two ULID characters are random, so records spread over up to 1,024 small subtrees and a write rewrites only one of them. (The first characters are a timestamp and would put every record in one folder.)
- Writes use plumbing only, through `src/git/`: `hash-object -w`, `mktree`, `commit-tree`, then `update-ref refs/cairn/records <new> <old>`, so two concurrent writers can't overwrite each other (the loser retries). The user's index, HEAD and branches are never touched.
- Store commits use the fixed identity `cairn <cairn@invalid>`, so writing works without `user.name` set and never copies the user's email into history. Who wrote a record is in its `author` field.
- **Merging** two stores (another machine's, after a fetch) makes a merge commit whose tree is the union of both trees by path. The same id on both sides is the same immutable record, so the union never conflicts. If the bytes differ anyway, the lexically smaller blob hash wins and `cairn doctor` reports it.
- Sharing the store with a remote: see §Open questions (v0.3 Q1). Plain `git push` does not push refs outside `refs/heads/` and `refs/tags/`.

Record schema 1 (JSON lines in `refs/notes/cairn`) was specified but never written by any release. Readers treat a schema-1 record as schema 2, and the store never contains one.

## Core algorithms

Four algorithms carry the product; each must be deterministic given the same repo state and config.

### 1. Snapshot the working tree

Goal: a tree hash for the current state, including uncommitted and untracked (non-ignored) files, without touching the user's index.

```bash
GIT_INDEX_FILE=.cairn/tmp-index git read-tree HEAD   # or --empty on a repo with no commits
GIT_INDEX_FILE=.cairn/tmp-index git add -A
GIT_INDEX_FILE=.cairn/tmp-index git write-tree       # → snapshot tree hash
```

- Then apply `.cairnignore` by removing matching paths from the tmp index before `write-tree`.
- In practice `read-tree --reset HEAD` is used: same resulting index, but it keeps cached stat info for unchanged files so `add -A` only rehashes what changed. (`-m` would too, but refuses with "not uptodate" when a scratch-index entry differs from both HEAD and the work tree.) Name-based built-in denies are passed to `add` as exclude pathspecs so untracked secrets are never hashed into `.git/objects`; tracked denied files are removed from the tmp index like `.cairnignore` matches.
- CAIRN's own lock is `.cairn/snapshot.lock` (git itself uses `tmp-index.lock` while writing the tmp index).
- Must never modify `.git/index`, `HEAD`, or any ref outside `refs/cairn/`.
- Target: under 300 ms on a 10,000-file repo after the first run (git's stat cache does the work).

### 2. Build skeletons and summaries bottom-up

1. Walk the snapshot tree (`git ls-tree -r -t`), collecting `(path, kind, hash)`.
2. For each blob of a supported language: if no skeleton entry exists for its key, parse with tree-sitter and write one.
3. Summaries are lazy: only `cairn summarize [path]` makes LLM calls. `map` and `context` show summaries already in the cache and print a one-line hint when some are missing; they never call, prompt or spend. What gets a summary: files in the supported languages, and Markdown files named `README*` (from their first N lines). Other files appear in folder prompts by name only; nothing is sent for them.
4. A file summary is made from its skeleton plus the first N lines of source (config, default 200).
5. A folder summary is made only from its children's summaries and skeleton names, never from raw source.
6. Recursion is memoized by key, so an unchanged subtree costs one cache lookup.

Cost of one edited file at depth d: 1 file summary + d folder summaries, independent of repo size.

Summaries run with bounded concurrency (default 4) and a hard per-run cap on LLM calls (default 200). Before **any** summarize run that would make at least one call, the CLI shows the number of files, the estimated input and output tokens and the estimated cost, and asks for confirmation (see §Summarizer: bring your own key).

### 3. Context since last session

`cairn context --agent <id>`:

1. Snapshot the working tree → `now_tree`.
2. Load the agent's cursor. No cursor → return the repo map (step 5) and stop after step 6.
3. `git diff-tree -r --name-status <last_snapshot_tree> <now_tree>` → changed paths.
4. For each changed path: the unified diff if it is under a size limit (default 150 lines), else its new skeleton plus a note to read it.
5. Repo map: top-level folder summaries plus skeleton names for folders the agent touched recently.
6. Append open `session` and `task` records and the latest `decision` records for changed paths.
7. Update the cursor to `now_tree` only after the output is delivered.

### 4. Pack within a token budget

`cairn pack "<task>" --budget 8000 --model <id>`:

1. **Score** every file: keyword matches against skeleton symbol names and summaries (BM25), plus boosts for recently changed files, files linked to matching records, and one-hop import neighbours of top hits.
2. **Fill greedily** in score order with the cheapest form that still helps: full source (or only matching symbols' line ranges) for the top items, skeleton for the next, folder summary for the rest.
3. Stop when the next item would exceed the budget; always reserve 10% for records.
4. Output Markdown with a header listing what was included, at which layer, and the estimated tokens.

## Multi-agent support

Memory belongs to the repo, so any agent can continue another's work; this is CAIRN's main differentiator and lands in v0.3.

### Three integration levels

| Level | What the agent gets | How | Works with |
| --- | --- | --- | --- |
| 1. Instructions | Knows to call CAIRN before reading files | `cairn sync` writes a managed section into each agent's instruction file | All |
| 2. MCP tools | Can query context, why, pack, symbols | `cairn mcp` (stdio), registered by `cairn install <agent>` | All MCP-capable agents |
| 3. Auto-capture | Sessions and decisions recorded without asking | Agent-specific hooks or plugins | Where the tool offers hooks |

### Instruction sync

`cairn sync` writes or updates a block delimited by `<!-- cairn:start -->` and `<!-- cairn:end -->` in each existing instruction file: `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, `.cursor/rules/cairn.mdc`. It never touches text outside the markers. The block tells the agent to call `cairn_context` at session start, prefer `cairn_read_symbol` over whole-file reads, and record decisions with `cairn_note`.

### Adapters

Each adapter in `src/adapters/<agent>.ts` implements one interface:

```ts
interface Adapter {
  id: string;                          // "claude-code"
  detect(repo: string): Promise<boolean>;
  install(repo: string): Promise<InstallReport>;   // MCP config + hooks + instruction file
  uninstall(repo: string): Promise<void>;
  onSessionStart?(ctx: HookCtx): Promise<string>; // returns text injected into the agent's context
  onSessionEnd?(ctx: HookCtx): Promise<void>;     // writes a session record
}
```

- **Claude Code:** project MCP config plus hooks for session start (inject `cairn context`) and session end (write the session record).
- **OpenCode:** MCP config plus a plugin for the same two events.
- **Codex, Cursor, Gemini CLI:** MCP config and instruction file; add hooks where the tool supports them.
- **Generic fallback:** a git `post-commit` hook that writes a `session` record from the commit message and diff stats when no agent recorded one.

Before implementing each adapter, Claude Code must check that agent's current docs for config file locations and hook names, because they change often. Record what was verified in the adapter's header comment.

### Handoff

`cairn handoff [--to <agent>]` writes a `session` record and prints a briefing under 2,000 tokens:

- Active plan and task, and what's done
- Unfinished work: uncommitted files with one-line descriptions
- Decisions made this session
- Suggested next step, taken from the last session record

The next agent's `cairn context` includes the latest handoff automatically. The flow: work in Claude Code → run out of quota → `cairn handoff` → open OpenCode → it calls `cairn_context` and continues.

### Identity and tokens

- Agent id comes from `--agent`, the `CAIRN_AGENT` env var, or the adapter; with none of these it is `default`, and output includes a one-line hint to set one.
- `author.model` is filled when the agent reports it.
- Budgets are converted per model with a factor table in config (default 1.0 for the tiktoken estimate), because tokenizers differ.

## CLI and MCP interface

The CLI and MCP server call the same core functions; every MCP tool has a CLI equivalent so behaviour can be tested from the shell. All commands accept `--json` for machine output and `--agent <id>`.

### CLI

| Command | Does | Milestone |
| --- | --- | --- |
| `cairn init` | Create `.cairn/`, add it to `.gitignore`, write default config | v0.1 |
| `cairn map [path] [--depth n]` | Tree of folders with skeleton names, plus summaries when available | v0.1 |
| `cairn context` | Changes since this agent's last session, plus repo map and records | v0.1 |
| `cairn read <path>[#symbol]` | One symbol's source by line range, or the whole file | v0.1 |
| `cairn summarize [path]` | Build or refresh summaries for a path; shows files, estimated tokens and cost first, and asks to confirm | v0.2 |
| `cairn stats [--since 7d]` | Tokens served vs. estimated full-read tokens | v0.2 |
| `cairn note "<intent>" [--decision …] [--rejected …] [--prompt …]` | Write a decision record, linked to HEAD | v0.3 |
| `cairn why <path>` | Decision history for a path, newest first | v0.3 |
| `cairn sync` | Update managed sections in agent instruction files | v0.3 |
| `cairn install <agent>` / `uninstall` | Set up MCP config, hooks and instructions for one agent | v0.3 |
| `cairn handoff [--to <agent>]` | Write a session record and print the briefing | v0.3 |
| `cairn mcp` | Start the MCP server on stdio | v0.3 |
| `cairn pack "<task>" --budget n` | Budgeted context bundle in Markdown | v0.4 |
| `cairn bench <task-file>` | Run the token benchmark (see Testing) | v0.4 |
| `cairn ui [--port 4747]` | Start the local dashboard | v0.5 |
| `cairn plan add\|task\|list` | Plan and task records | v0.6 |
| `cairn release <version>` | Release record plus generated changelog | v0.6 |
| `cairn promote <release> --format post\|store\|tweet` | Draft launch copy from a release | v0.6 |
| `cairn doctor` | Check git version, config, summarizer key (env var name only, never the value) and consent, cache integrity, adapters | v0.1 (summarizer checks v0.2) |

### MCP tools

| Tool | Input | Returns |
| --- | --- | --- |
| `cairn_context` | `{ agent? }` | Same as `cairn context` |
| `cairn_overview` | `{ path?, depth? }` | Same as `cairn map` |
| `cairn_read_symbol` | `{ path, symbol? }` | Source of one symbol, with line numbers |
| `cairn_why` | `{ path }` | Decision records for the path |
| `cairn_note` | `{ intent, decision?, rejected?, paths? }` | The created record id |
| `cairn_pack` | `{ task, budget, model? }` | Markdown bundle |
| `cairn_handoff` | `{ summary?, next_step? }` | The briefing |

Every MCP response ends with a one-line footer such as `cairn: served 2,140 tokens (est. full read 38,900)`, which also feeds `stats.jsonl`.

### stats.jsonl

`.cairn/stats.jsonl`: one JSON object per line, each with `"schema": 1`. It never holds keys, source or prompt text, and rotates to `stats.1.jsonl` at 10 MB.

- **`serve` events** are written by `map`, `read` and `context`: `{ "type": "serve", ts, agent, command, served_tokens, full_read_tokens }`. `full_read_tokens` is the estimated source tokens of the files the output covers, i.e. what reading them whole would cost.
- **`summarize` events** are written once per LLM call: `{ "type": "summarize", ts, agent, provider, model, input_tokens, output_tokens, cost_usd }`, from the response's actual `usage`. `cost_usd` is `null` when the price is unknown.

`cairn stats [--since 7d] [--agent id] [--json]` totals them per command, agent and day.

### Config (`.cairn/config.toml`)

```toml
[summarizer]
provider = "off"               # off | anthropic | openai-compatible | ollama
# model = "claude-haiku-5-5"   # required when provider is not off; no default
# base_url = "https://api.openai.com/v1"   # openai-compatible and ollama only
# api_key_env = "OPENAI_API_KEY"           # name of the env var holding the key
max_calls_per_run = 200        # a run that needs more is refused before it starts
source_lines = 200             # lines of source sent with a file's skeleton
concurrency = 4

[context]
max_diff_lines = 150

[models.factors]               # tokenizer correction per model family
"claude" = 1.0
"gpt" = 1.0

[records]
store_prompts = false          # true lets adapters store the user's prompt in records, which are shared when pushed
```

### Summarizer: bring your own key

Summaries are off until the user turns them on. CAIRN ships no model and has no default model. The providers are implemented in v0.2; v0.1 only accepts and validates these settings.

| Provider | Endpoint | Key from |
| --- | --- | --- |
| `anthropic` | Anthropic Messages API | `ANTHROPIC_API_KEY` |
| `openai-compatible` | `base_url` (default `https://api.openai.com/v1`); any server speaking the OpenAI chat completions API | the env var named by `api_key_env` (default `OPENAI_API_KEY`) |
| `ollama` (optional) | `base_url` (default `http://127.0.0.1:11434`) | none |

- **Keys only from environment variables.** `config.toml` never holds a key: any key-like setting there (`api_key`, `key`, `token`, `secret`) is a config error that says which env var to set instead. Keys are never written to `.cairn/`, records, logs or `stats.jsonl`.
- **Consent once per repo.** The first summarize run in a repo that would send code to an external API asks: "Send source from this repo to <provider> at <host>? [y/N]". The answer, provider and host are stored in `.cairn/consent.json` (`{ "schema": 1, "grants": [{ provider, host, granted_at }] }`). Changing the provider or host asks again. Deleting `.cairn/` revokes it. An `ollama` or `openai-compatible` URL on `localhost`/`127.0.0.1`/`::1` is not external and needs no consent.
- **Estimate and confirm every run.** Before making calls, `cairn summarize` prints:
  - the files to summarize
  - estimated input and output tokens, computed locally as `chars / 4` (never `count_tokens`, which would send code before consent)
  - estimated cost in USD: from a built-in price table for current Anthropic models (dated with the price list it was taken from), or from `price_input_per_mtok` / `price_output_per_mtok` in `[summarizer]`; "cost unknown" otherwise

  It then asks to confirm. `--yes` confirms the run in scripts but never grants consent. `--dry-run` prints the plan and estimate without consent or calls.
- **Call cap.** If a run needs more calls than `max_calls_per_run`, it is refused before asking, with a hint to summarize a narrower path or pass `--max-calls <n>`. A partial tree is never summarized.
- **Non-interactive callers can't consent.** Without a TTY (agents, the MCP server, CI), a run that lacks consent fails with a message saying to run `cairn summarize` once in a terminal. The MCP server never starts summarization by itself.
- All other rules in §Security (ignore rules, built-in denies, secret scan) apply before anything is sent.

## Dashboard (`cairn ui`)

`cairn ui` serves a read-only local web app on `localhost:4747` that draws only data CAIRN already stores; it never calls an LLM.

| View | Shows | Built from |
| --- | --- | --- |
| Timeline | Sessions as bars per agent, handoffs as markers, commits as ticks | `session` records, git log |
| Codebase map | Treemap of folders sized by source tokens, coloured by recent change or summary coverage | snapshot tree, cache entries |
| Decisions | Records linked to files and commits; click a file to see its history | records, links |
| Savings | Tokens served vs. estimated full reads, per day and per agent | `stats.jsonl` |

- The server exposes a small JSON API (`/api/timeline`, `/api/map`, `/api/records`, `/api/stats`) that reuses core functions.
- Built with Vite + React, bundled into the npm package, so there's no separate install.
- Design: minimal, neutral palette, one accent colour per agent, light and dark themes.

## Lifecycle records: plan, release, promote

Lifecycle features are thin commands that write and read records; they add no new storage and no external integrations.

| Stage | Command | Reads | Writes |
| --- | --- | --- | --- |
| Plan | `cairn plan add "<goal>"`, `cairn plan task "<task>" --plan <id>` | — | `plan`, `task` |
| Build | `context`, `why`, `pack`, `note` | everything | `decision`, `session` |
| Ship | `cairn release 1.2.0` | `decision` and `task` records since the last release | `release` + `CHANGELOG.md` section |
| Promote | `cairn promote 1.2.0 --format post` | the `release` record and its linked decisions | `asset` + a Markdown file in `marketing/` |

- Plans and tasks appear in `cairn context`, so agents see why a feature exists and what's left.
- `release` groups decisions into Added, Changed and Fixed from their intent text; with the summarizer off it lists titles only.
- `promote` uses the configured summarizer with a format-specific prompt and writes a draft for the user to edit. It never posts anything anywhere.

## Security, privacy and failure modes

Nothing leaves the machine unless the user configures a summarizer with their own key and consents for the repo, and even then secrets and ignored files are never sent.

### Rules

- Never index or summarize anything git ignores, anything in `.cairnignore`, or built-in denies: `.env*`, `*.pem`, `*.key`, `*.p12`, `secrets.*`, the SSH key files `id_rsa`, `id_dsa`, `id_ecdsa` and `id_ed25519` (each also with `.pub` and `-cert.pub` suffixes), files over 1 MB, and binaries. Name-based denies match at any depth.
- Content beats file names: any file whose content contains a private key header (`-----BEGIN … PRIVATE KEY-----`, including OpenSSH, RSA, EC, DSA, encrypted and PGP private key blocks) is never skeletoned, cached or summarized, whatever it is called. This scan runs before skeleton extraction from v0.1 on.
- Before any summarizer call, also scan content for other common secret patterns (API keys, connection strings). On a hit, skip the file and log a warning without the matched text.
- Records never contain prompts unless the user opts in: `cairn note --prompt "…"` for one record, or `records.store_prompts = true` to let adapters capture them. Opting in prints a one-time warning that records are shared when pushed.
- Record text (title, body, intent, rejected, prompt) is scanned for secrets before it is written; a hit refuses the write and names the field and pattern, never the text. Records are git objects, so one that was pushed can't be taken back.
- The MCP server is read-only except `cairn_note` and `cairn_handoff`, which only write records.
- The dashboard binds to `127.0.0.1` only.

### Failure modes

| Situation | Behaviour |
| --- | --- |
| Summarizer down or not configured | Fall back to skeletons; say so in one line |
| Cache entry corrupt or wrong schema | Delete and rebuild that entry; `cairn doctor` reports it |
| Not a git repo, or git older than 2.38 | Clear error with the fix |
| Repo with no commits | Snapshot from an empty tree |
| Detached HEAD, rebase in progress, shallow clone | Works from the snapshot tree; records are independent of HEAD and still readable |
| Summary contradicts the code | Every summary is labelled as a summary with its source hash; agents are told to verify with `cairn_read_symbol` before editing |
| Records diverge between machines | `cairn records pull` merges by record id (union of both sides); never conflicts |
| Squash, rebase or amend replaces linked commits | Records survive (they are not attached to commits); `cairn why` still finds them by `links.paths` and marks commits no longer on any branch |

## Testing and benchmark

Every core function is tested against real temporary git repos, and the token-savings claim is proven by a reproducible benchmark before it goes in the README.

### Tests

- `test/fixtures/` builds repos from small scripts: TS app, Python package, Flutter/Dart app, Swift package, and a monorepo with 2,000 generated files.
- Unit tests for the cache key, snapshot, skeleton extraction per language, diff-to-context, and pack budgeting.
- Property test: for random edits, a cache lookup never returns an entry whose hash differs from the current content.
- Safety test: after every command, `.git/index`, `HEAD` and all refs outside `refs/cairn/` are byte-identical.
- MCP tests: start the server, call each tool over stdio, and snapshot the output.
- Summarizer tests use a fake provider that returns deterministic text.

### Benchmark (`cairn bench`)

1. Pick three public repos of different sizes (for example a small Next.js app, a medium Python library, and a large TypeScript monorepo).
2. Write 10 task files per repo: questions ("where is X handled") and small changes ("add a flag to Y").
3. Run each task with the same agent and model twice: with CAIRN installed and without.
4. Record input tokens, tool calls, wall time, and whether the task succeeded (a human checks a sample).
5. Publish raw results in `bench/results/` and the method in `bench/README.md`.

The README headline uses the median saving across all tasks, never the best case.

## Roadmap and acceptance criteria

Six milestones, each shippable on its own; a milestone is done only when every box below it is ticked. v0.1 needs no LLM and should take a couple of weekends.

### v0.1 — Core memory, no AI

- [ ] Repo scaffolded: pnpm, TS strict, ESM, vitest, eslint, `bin/cairn`, CI on GitHub Actions (Linux + macOS)
- [ ] `src/git/` wrapper with typed helpers for rev-parse, ls-tree, diff-tree, notes, and the tmp-index snapshot
- [ ] `cairn init`, `cairn doctor`
- [ ] Skeletons for TypeScript/JavaScript, Python, Dart, Swift via web-tree-sitter, cached by blob hash
- [ ] `cairn map`, `cairn read <path>#<symbol>`
- [ ] `cairn context` with session cursors, working on uncommitted changes
- [ ] Safety test passes: user's index, HEAD and refs untouched
- [ ] `cairn map` on a 10,000-file repo: under 5 s cold, under 1 s warm

### v0.2 — Summaries

- [ ] Summarizer interface with Anthropic and OpenAI-compatible (configurable base URL) providers, optional Ollama, plus a fake provider for tests; keys only from env vars
- [ ] Lazy bottom-up file and folder summaries keyed by content hash and generator id
- [ ] LLM-call cap; file count, token and cost estimate with confirmation before every run; per-repo consent for external APIs
- [ ] Secret scan before every summarizer call
- [ ] `cairn stats` reads `stats.jsonl`
- [ ] Editing one file at depth 3 triggers exactly 4 summary calls

### v0.3 — Multi-agent

- [ ] Records in the commit-independent store `refs/cairn/records`, with `cairn note` and `cairn why`; records survive squash and rebase merges
- [ ] MCP server with all v0.3 tools and the savings footer
- [ ] `cairn sync` with managed instruction blocks
- [ ] Adapters: Claude Code and OpenCode with hooks; Codex, Cursor and Gemini CLI with MCP and instructions; generic post-commit fallback
- [ ] `cairn handoff`, and the next agent's `cairn context` includes it
- [ ] End-to-end test: a session in Claude Code, handoff, continued in OpenCode on a sample repo

### v0.4 — Pack and proof

- [ ] `cairn pack` with scoring, greedy fill and budget
- [ ] `cairn bench` and published results on three public repos
- [ ] README with the median saving and install in under 60 seconds
- [ ] First public npm release

### v0.5 — Dashboard

- [ ] `cairn ui` with the four views and JSON API
- [ ] Bound to localhost, works offline, light and dark themes

### v0.6 — Lifecycle

- [ ] `plan`, `task`, `release`, `promote` records and commands
- [ ] Plans and tasks shown in `cairn context`
- [ ] Generated `CHANGELOG.md` section and promotion drafts

## Open questions

Decide these before the milestone that needs them; Claude Code adds new ones here instead of guessing.

- [x] Is the name CAIRN free on npm, GitHub and a domain? (before v0.1) — **npm package `@emirucgun/cairn`, CLI command stays `cairn`** (decided 2026-11-27)
  - GitHub: free (repo `Emirucgun/CAIRN`). npm: unscoped `cairn` is taken, as are `cairn-cli`, `cairn-ai`, `cairn-mcp`, `cairn-memory`, `cairn-dev` and `cairnkit`, so we publish scoped. Install: `npm i -g @emirucgun/cairn`. Domain: not checked yet.
- [x] License: MIT, or Apache-2.0 for the patent grant? (before v0.1) — **MIT** (decided 2026-11-27; see `LICENSE`)
- [x] Cache entry `imports`: the cache is keyed by blob hash (path-independent), but resolved import paths depend on the file's location. Store raw specifiers and resolve at read time? (before v0.1, see docs/plans/v0.1.md Q1) — **Raw specifiers, resolved at read time** (decided 2026-11-27)
- [x] Skeleton `generator_id`: include language and extractor version, e.g. `ts:typescript@0.1.13+x1`, so query changes and .ts/.js differences invalidate the cache? (before v0.1, Q2) — **Yes, `ts:<lang>@<grammar-pkg-version>+x<extractor-version>`** (decided 2026-11-27)
- [x] Token counting: tiktoken over every source file is too slow for a cold 10k-file map. Use a chars/4 estimate for `tokens.source` and exact counts only for served text? (before v0.1, Q3) — **Yes: chars/4 for `tokens.source`, exact tiktoken for served text** (decided 2026-11-27); amended during v0.1 step 6: `tokens.skeleton` is also chars/4, after measuring tiktoken at ~5 s per 10k skeletons (confirmed 2026-11-27)
- [x] Default agent id when no `--agent`, `CAIRN_AGENT` or adapter is present: `default`? (before v0.1, Q4) — **`default`, with a hint** (decided 2026-11-27)
- [x] Default local model for summaries, chosen after testing 2–3 small coding models on quality vs. speed (before v0.2) — **No default model: summaries are BYOK and off by default** (decided 2026-11-27; see §Summarizer: bring your own key)
- [x] v0.2 Q1: add `@anthropic-ai/sdk` for the Anthropic provider, plain `fetch` for OpenAI-compatible and Ollama? (before v0.2, see docs/plans/v0.2.md) — **Yes: `@anthropic-ai/sdk`; `fetch` for the others** (decided 2026-11-27)
- [x] v0.2 Q2: drop `js-tiktoken`; use `chars / 4` × model factor for all estimates and `stats.jsonl`, and actual API `usage` for summarizer spend? (before v0.2) — **Yes: no `js-tiktoken`** (decided 2026-11-27)
- [x] v0.2 Q3: summarize supported-language files and `README*` Markdown only; name everything else without sending content? (before v0.2) — **Yes** (decided 2026-11-27)
- [x] v0.2 Q4: only `cairn summarize` calls the LLM; `map`/`context` show cached summaries only? (before v0.2) — **Yes** (decided 2026-11-27)
- [x] v0.2 Q5: folder summary entries carry their children's summary text (cache schema 3), so `map` reads one entry per folder? (before v0.2) — **Yes: cache schema 3** (decided 2026-11-27)
- [x] v0.2 Q6: built-in price table for current Anthropic models only (dated), other providers via `price_*` settings? (before v0.2) — **Yes** (decided 2026-11-27)
- [x] v0.2 Q7: refuse a run whose planned calls exceed `max_calls_per_run`, rather than summarizing part of a tree? (before v0.2) — **Yes** (decided 2026-11-27)
- [x] Should summaries be shareable (pushed in a ref) so a team builds the cache once, or stay local? (before v0.3) — **Stay local in `.cairn/cache`, never pushed** (decided 2026-11-28)
- [x] Should prompts be stored in records by default, given they are shared with the repo? (before v0.3) — **No: opt-in only** (`cairn note --prompt`, or `records.store_prompts = true`); `prompt` is `null` otherwise. Record schema 2 (decided 2026-11-28)
- [x] Records live in git notes attached to commits, but squash and rebase merges replace branch commits with new ones, which orphans the notes on them (GitHub's squash-merge is the common case). How should records survive? (before v0.3) — **A commit-independent store, `refs/cairn/records`, keyed by record id; commits are referenced only through `links.commits`**, so squash and rebase merges never lose a record. Record schema 2; see §Records (decided 2026-11-28)
- [ ] v0.3 Q1: how is `refs/cairn/records` shared? Plain `git push` and `git fetch` skip refs outside `refs/heads/` and `refs/tags/`, and adding a `remote.<name>.push` refspec would change what a bare `git push` does. Proposal: explicit `cairn records push [remote]` and `cairn records pull [remote]` (fetch into `refs/cairn/remotes/<remote>/records`, then union-merge), no change to the user's git config, and a one-line hint in `context` and `doctor` when local records aren't on the remote yet. (before v0.3, see docs/plans/v0.3.md)
- [ ] v0.3 Q2: which commits does `cairn note` link? Proposal: HEAD at write time by default (none in a repo with no commits), `--commit <rev>` (repeatable) to choose, `--no-commit` for none. (before v0.3)
- [ ] v0.3 Q3: add `@modelcontextprotocol/sdk` (already named in §Tech stack) for `cairn mcp`? Proposal: yes. (before v0.3)
- [ ] v0.3 Q4: ULIDs from a small in-house function (`crypto.randomBytes`, monotonic within a millisecond) rather than a `ulid` dependency? Proposal: yes. (before v0.3)
- [ ] v0.3 Q5: the end-to-end test can't drive real Claude Code and OpenCode in CI. Proposal: the test runs the hook commands `cairn install` registers, with each agent's documented hook input, plus the MCP tools over stdio; a manual run with the real agents is in the acceptance checklist. (before v0.3)
- [ ] v0.3 Q6: `src/git/notes.ts` (`refs/notes/cairn`) has no user once records move to `refs/cairn/records`. Delete it in v0.3? Proposal: yes. (before v0.3)
- [ ] Pricing or sponsorship model, if any, after the first public release
