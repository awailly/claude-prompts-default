# claude-prompts-default

Per-model prompting files distilled from the vendors' official prompt-engineering docs — Anthropic (Claude) and OpenAI (GPT / o-series).

## Quick start

1. Find the folder for the model you're running (see Layout below).
2. Copy its `CLAUDE.md` (Claude Code) or `AGENTS.md` (Codex) into your project root.
3. Read the folder's `REFERENCE.md` to tune it — trim sections that don't apply, add situational snippets that do.

Or let Claude Code do all three — run this from your project root (no clone needed; Claude picks the folder matching the model it's running as):

```sh
claude "Check which Claude model you are, then fetch the matching model folder's CLAUDE.md from https://github.com/awailly/claude-prompts-default (raw.githubusercontent.com/awailly/claude-prompts-default/main/<ModelFolder>/CLAUDE.md) and save it as CLAUDE.md in this project. Trim the sections that don't apply to this codebase, then fetch the same folder's REFERENCE.md and add any situational snippets that do apply. If no folder matches your model exactly, use the nearest one in your tier."
```

## The two files per folder

Each model folder contains two files with different jobs:

- **`CLAUDE.md` / `AGENTS.md`** — a drop-in instruction file written *to* the model. Direct directives only, assembled from the vendor's verbatim recommended snippets. Usable as-is in a project.
- **`REFERENCE.md`** — the distilled vendor guidance *about* the model: API notes, behavioral shifts vs the prior model in its tier, effort tables, and the full snippet library (including situational snippets not in the drop-in file, e.g. code-review harness prompts, frontend variety prompts, send-to-user tool). Read this to tune the drop-in file for your use case; don't feed it to the model.

The `shared/` files play the same role as `REFERENCE.md`, but across all of a vendor's models: background reading and a snippet source for humans. Never copy or import them into a model's context.

## Layout

### Claude (drop-in files named `CLAUDE.md` — auto-loaded by Claude Code)

| Folder | Covers | Source |
|---|---|---|
| `Fable5/` | Claude Fable 5 / Claude Mythos 5 (`claude-fable-5`, `claude-mythos-5`) | [Prompting Claude Fable 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5) |
| `Opus4.8/` | Claude Opus 4.8 (`claude-opus-4-8`) | [Prompting Claude Opus 4.8](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-4-8) |
| `Sonnet5/` | Claude Sonnet 5 (`claude-sonnet-5`) | [Prompting Claude Sonnet 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5) |
| `shared/claude-prompting-best-practices.md` | Reference for **all** current Claude models (Fable 5, Mythos 5, Opus 4.8/4.7/4.6, Sonnet 5, Sonnet 4.6, Haiku 4.5) | [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices), [Overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) |

Anthropic publishes dedicated prompting pages only for Fable 5, Sonnet 5, and Opus 4.8. For other current models (Opus 4.7, Opus 4.6, Sonnet 4.6, Haiku 4.5), start from the nearest model's drop-in file plus `shared/claude-prompting-best-practices.md`, and check the [migration guide](https://platform.claude.com/docs/en/about-claude/models/migration-guide) for API-level differences.

### OpenAI (drop-in files named `AGENTS.md` — the convention Codex loads)

| Folder | Covers | Source |
|---|---|---|
| `GPT5.6/` | GPT-5.6 family (`gpt-5.6` → `gpt-5.6-sol`, `gpt-5.6-terra`, `gpt-5.6-luna`) | [GPT-5.6 prompting guidance](https://developers.openai.com/api/docs/guides/prompt-guidance-gpt-5p6), [model guide](https://developers.openai.com/api/docs/guides/latest-model) |
| `GPT5/` | GPT-5 (`gpt-5`) — superseded flagship; patterns still apply to GPT-5-class agents | [GPT-5 prompting guide (Cookbook)](https://developers.openai.com/cookbook/examples/gpt-5/gpt-5_prompting_guide) |
| `o-series/` | Reasoning models (o1, o3, o3-mini, o4-mini) | [Reasoning best practices](https://developers.openai.com/api/docs/guides/reasoning-best-practices) |
| `shared/openai-prompt-engineering.md` | Reference across OpenAI models + a cross-vendor comparison table vs the Claude guidance | [Prompt engineering guide](https://developers.openai.com/api/docs/guides/prompt-engineering) |

## How to use this in a project

### Option 1: New Claude Code project (no CLAUDE.md yet)

Copy the drop-in file for the model you're running into your project root:

```sh
cp path/to/claude-prompts-default/Opus4.8/CLAUDE.md my-project/CLAUDE.md
```

Claude Code loads `CLAUDE.md` from the project root automatically at the start of every session. Then trim it: delete the sections that don't apply to your project (e.g. drop the frontend section for a backend service) and append your own project-specific instructions below. A shorter, relevant CLAUDE.md outperforms a complete one.

For OpenAI Codex projects, the same applies with `AGENTS.md`:

```sh
cp path/to/claude-prompts-default/GPT5.6/AGENTS.md my-project/AGENTS.md
```

### Option 2: Existing CLAUDE.md — import instead of copying

If your project already has a `CLAUDE.md`, reference the drop-in file with an `@` import so it stays in sync with this repo instead of forking:

```markdown
# My Project

@../claude-prompts-default/Opus4.8/CLAUDE.md

## Project-specific instructions
...
```

Imports resolve relative to the importing file; absolute paths also work. Keep this repo cloned somewhere stable and point the import there. Import only the drop-in file — never `REFERENCE.md` or the `shared/` files, which are written for humans. (Codex `AGENTS.md` files don't support `@` imports — copy and trim instead.)

### Option 3: API applications (system prompts)

Paste the drop-in file's sections (or individual snippets from `REFERENCE.md`) into your `system` / `instructions` parameter:

```python
system = f"""You are a code-review assistant.

{COVERAGE_FIRST_SNIPPET}   # from Opus4.8/REFERENCE.md § Code review harnesses
"""
```

Use `REFERENCE.md` prose (effort tables, behavioral notes) to make configuration decisions — which `effort` level to set, whether to enable adaptive thinking, how much `max_tokens` headroom to leave — rather than sending it to the model.

### Tuning the drop-in files

The drop-in files are a conservative baseline for coding-agent use. `REFERENCE.md` in each folder contains situational snippets to add when they match your product: proactive-vs-conservative action defaults, code-review coverage prompts, frontend variety prompts, verbosity and tone overrides, autonomous-pipeline reminders (Fable 5), and multi-window state management (Sonnet 5). Several defaults conflict by design (e.g. "ask before destructive actions" vs full autonomy) — pick the side that matches your deployment.

Snapshotted 2026-07-16 from platform.claude.com and developers.openai.com; re-fetch the source pages when a new model ships.
