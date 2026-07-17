# OpenAI prompt engineering (all GPT / reasoning models)

Techniques that apply across OpenAI models. Counterpart to `claude-prompting-best-practices.md`.

Source: https://developers.openai.com/api/docs/guides/prompt-engineering
Model-specific guides: `../GPT5.6/AGENTS.md`, `../GPT5/AGENTS.md`, `../o-series/AGENTS.md`.

## Message roles and instruction hierarchy

- Three roles with different priority levels: `developer` > `user` > `assistant`. The `instructions` API parameter takes precedence over `input`.
- OpenAI's analogy: a developer message is like a function definition; the user message is its arguments.
- On o-series models since `o1-2024-12-17`, developer messages replace system messages.

## Message formatting

Structure prompts into sections — identity, instructions, examples, context — using Markdown headers/lists and XML tags. (Same XML-structuring advice as Anthropic's docs.)

## Few-shot learning

Include a handful of input/output examples so the model picks up patterns without fine-tuning. On reasoning models, try zero-shot first — examples that don't align tightly with instructions can hurt (see `../o-series/AGENTS.md`).

## Context inclusion (RAG)

Add proprietary/relevant data to prompts, watching context-window limits.

## Prompt caching

Place reusable content at the **start** of prompts (stable prefix) to save cost and latency — same prefix-match principle as Anthropic's caching. On GPT-5.6, cache writes bill at 1.25× the uncached input rate; track `cached_tokens` and `cache_write_tokens`; use explicit breakpoints or `prompt_cache_options.mode: "explicit"` when it measurably helps.

## Version prompts in code

OpenAI is deprecating reusable prompt objects (`v1/prompts` shuts down Nov 30, 2026). Keep prompts in application code, with tests and typed inputs.

## Production practices

- Pin model snapshots (behavior can change across snapshot updates).
- Build eval suites before tuning prompts; re-run them after every prompt or parameter change.

## Choosing a model family

- **GPT-5-class** (`gpt-5.6`, `gpt-5`): benefit from precise, explicit instructions; contradictions in the prompt actively burn reasoning tokens. Best for coding, agentic tasks, frontend work.
- **Reasoning models (o-series)**: work best with high-level goals rather than detailed steps; don't prompt chain-of-thought. Best for planning, ambiguity, dense-document analysis, LLM-as-judge.
- Common architecture: o-series plans, GPT-class executes.

## Cross-vendor notes (vs the Claude guidance in this repo)

Where OpenAI's guidance diverges from Anthropic's — useful when maintaining prompts for both:

| Topic | OpenAI (GPT-5.x / o-series) | Anthropic (Claude 4.6+ / Fable 5) |
|---|---|---|
| Effort/reasoning control | `reasoning.effort`: `none`→`max`, plus `reasoning.mode: "pro"`; establish baseline then test one level *lower* | `output_config.effort`: `low`→`max`; guidance skews toward raising effort for hard tasks |
| Verbosity | Dedicated `text.verbosity` API parameter + prompt overrides | Prompt-only (models calibrate length to task complexity) |
| Chain-of-thought prompting | Anti-recommended on o-series ("can hinder") | "Think thoroughly" style general instructions still recommended |
| Prompt length | Aggressive trimming quantified (10–15% better, 41–66% fewer tokens on GPT-5.6) | Same direction ("de-prescribe" for Fable 5) but less quantified |
| State between calls | `previous_response_id` (Responses API) persists reasoning | Pass thinking blocks back verbatim in `messages` |
| Sampling params | Still available on most models | Removed on Opus 4.7+/Sonnet 5/Fable 5 (400) |
| Data placement in long context | (no strong guidance) | Long documents at the *top*, query at the end (up to 30% better) |
| Contradiction sensitivity | Heavily emphasized — GPT-5 burns tokens reconciling conflicts | Emphasized for literal instruction following, less for token burn |

Both vendors converge on: XML/delimiter structuring, few-shot with tight example alignment, stable prompt prefixes for caching, outcome-first prompts over prescriptive steps for frontier models, explicit autonomy/approval boundaries for agents, and eval-gated prompt changes.
