# Prompting GPT-5.6 (Sol family)

Model IDs: `gpt-5.6` (alias routing to `gpt-5.6-sol`, flagship), `gpt-5.6-terra` (balanced intelligence/cost), `gpt-5.6-luna` (efficient, high-volume).

Sources:
- https://developers.openai.com/api/docs/guides/prompt-guidance-gpt-5p6.md (prompting guidance)
- https://developers.openai.com/api/docs/guides/latest-model (model guide: API details, limits, pricing)

General OpenAI techniques: see `../shared/openai-prompt-engineering.md`.

GPT-5.6 works best when prompts define the outcome, important constraints, available evidence, and completion bar — then leave room for the model to choose an efficient path.

## Simplify prompts first

In internal coding-agent evals, leaner system prompts improved scores ~10–15% while reducing total tokens 41–66% and cost 33–67%. Remove one group of instructions/examples/tools at a time and re-run the same evals.

Trim: repeated statements of the same rule; repeated style/process instructions that don't change behavior; examples that don't change behavior; process instructions for behavior the model already performs reliably; tools and tool descriptions unrelated to the task.

Keep: the user-visible outcome; success criteria and stopping conditions; safety/business/evidence/permission constraints; tool-routing rules when the route depends on context; required output shape and validation requirements.

Review remaining instructions for contradictions — GPT-5-class models follow prompt contracts closely, so conflicting rules create more instability than missing detail.

## Outcome-first prompts and stopping conditions

Describe the destination, not every step. Prefer:

```
Resolve the customer's issue end to end.

Success means:
- make the eligibility decision from available policy and account evidence
- complete any allowed action before responding
- return completed_actions, customer_message, and blockers
- if required evidence is missing, ask for the smallest missing field
```

Reserve ALWAYS / NEVER / must / only for true invariants (safety rules, required fields, actions that should never happen). For judgment calls, prefer decision rules. Add stopping conditions:

```
Resolve the request in the fewest useful tool loops, but do not let loop
minimization outrank correctness, required evidence, calculations, or
required citations.

After each result, ask whether the core request can now be answered with
useful evidence. If yes, answer. If required evidence is still missing,
name the missing fact and use the smallest useful fallback.
```

## Personality, collaboration, and response length

GPT-5.6 is more concise by default than GPT-5.5 — re-test blanket "Be concise" instructions; they may over-shorten. Use `text.verbosity` (`low`/`medium`/`high`) for the default detail level, and the prompt for task-specific requirements.

Define personality (tone, warmth, directness) and collaboration style (when to ask, assume, take initiative, check work) separately; keep both short.

Short-answer snippet:

```
Lead with the conclusion. Include the evidence needed to support it, any material
caveat, and the next action. Omit secondary detail and repetition.

Keep all required facts, decisions, caveats, and next steps. Trim introductions,
repetition, generic reassurance, and optional background first.
```

Tone — describe concrete writing choices, not labels like "friendly":

```
State the answer directly. If the user reports a problem, acknowledge the
specific issue before giving the next step. Use reassurance only when it is
relevant. Omit generic praise and unnecessary sign-offs.
```

For editing/rewriting/summaries:

```
Preserve the requested artifact, length, structure, genre, and factual claims
first. Improve clarity, flow, and correctness without adding new claims,
sections, or a more promotional tone unless requested.
```

## Autonomy and approval boundaries

GPT-5.6 is proactive and persistent. A compact policy is usually sufficient:

```
For requests to answer, explain, review, diagnose, or plan, inspect the
relevant materials and report the result. Do not implement changes unless
the request also asks for them.

For requests to change, build, or fix, make the requested in-scope local
changes and run relevant non-destructive validation without asking first.

Require confirmation for external writes, destructive actions, purchases,
or a material expansion of scope.
```

Name safe local actions explicitly (reading files, inspecting logs, editing in-scope code, running tests). State each rule once — repeating "ask first" / "do not mutate" causes unnecessary approval requests. For long-running work, define the current layer (research, design, implementation, review, external coordination) so the model doesn't silently move between layers.

## Tool routing

Expose only task-relevant tools. Descriptions should state what the tool does, when to use it, important return fields, and error behavior. When correctness depends on prerequisite retrieval:

```
Before taking an action, resolve required discovery, retrieval, and
validation steps. Do not skip a prerequisite because the intended final
state seems obvious.
```

Parallelize independent reads; keep dependent work sequential; synthesize after parallel retrieval. On empty/partial/suspiciously narrow results, try one or two meaningful fallbacks before concluding no result exists.

## Programmatic Tool Calling (PTC)

The model writes JavaScript to orchestrate tools in a hosted runtime. Use for bounded workflows that reduce many/large tool results to a small structured output: filtering, joining, sorting, ranking, dedup, aggregation; batching similar records; repeated deterministic validation. Prefer direct calls when one call suffices, outputs are small, each result shapes the next decision, approval is needed, citations/artifacts must survive, or semantic judgment is required between calls.

Route explicitly — don't rely on "use PTC efficiently":

```
Use Programmatic Tool Calling only for the bounded record-reduction stage.
Call only the documented read-only tools. Filter and deduplicate the
intermediate results, then emit exactly the required compact schema with
evidence fields. Retry transient failures at most twice. Use direct tool
calls for approval, semantic judgment, citations, and final validation.
```

`program_output` and the final assistant `message` are separate outputs — test both; a correct program can still yield a message missing a required field, citation, or caveat.

## Grounding, citations, and retrieval budgets

```
For ordinary Q&A, start with one broad search using short, discriminative
keywords. If the top results contain enough support for the core request,
answer from those results.

Make another retrieval call only when a required fact, owner, date, ID, or
source is missing; the user asked for exhaustive coverage or comparison; a
specific artifact must be read; or an important claim would otherwise be
unsupported.

Do not search again only to improve phrasing, add examples, or support
nonessential detail.
```

For research/synthesis: cite only retrieved sources; attach citations to the claims they support; label inference separately from supported facts; state conflicts; report missing evidence instead of guessing. Absence of evidence should not automatically become a factual "no."

## Long-running workflows and state

Prompt for a short visible preamble before the first tool call, then sparse outcome-based updates at phase changes — don't narrate routine tool calls:

```
Before tool calls for a multi-step task, send a one- or two-sentence
user-visible update that states the first step. During the task, update only
when a major phase begins or a finding changes the plan. Each update should
state one concrete outcome and the next step.
```

- Use `previous_response_id` to preserve reasoning/state automatically; if replaying history manually, preserve each original phase value unchanged.
- Compact after major milestones, not every turn; treat compacted items as opaque state.
- `reasoning.context`: `auto` (default), `all_turns` (stable goals; pair with `previous_response_id`), `current_turn` (prior reasoning irrelevant). Stale persisted reasoning can add tokens and anchor the model to an outdated approach.
- Keep reusable prompt prefixes stable for prompt caching (writes billed at 1.25× uncached input rate).

## Reasoning effort

`reasoning.effort` supports `none`, `low`, `medium`, `high`, `xhigh`, `max`.

- Establish a baseline with your current effort before changing it; when migrating from 5.4/5.5, test the same setting and one level lower.
- `low` for latency-sensitive work when quality holds; `medium` as balanced start; `high`/`xhigh` only when evals show meaningful gain; reserve `max` for the hardest quality-first workloads (compare against `xhigh`).
- Before increasing effort, check whether the prompt is missing a success criterion, dependency rule, tool-routing rule, or verification loop.
- `reasoning.mode: "pro"` — extra model work for one final answer; higher latency, standard token rates; effort is independent (defaults `medium`).

## Frontend and visual tasks

Stronger layout, visual hierarchy, and design judgment than predecessors, but still provide product context. For incremental changes: inspect and preserve existing design tokens/components/patterns; no extra features or decorative UI unless requested; preserve responsive behavior and states; render and inspect before finalizing. For spatially precise vision/OCR/computer-use, choose image detail intentionally (`original` for dense or coordinate-sensitive images, at higher token cost).

## Check work before finishing

Coding:

```
After making changes, run the most relevant validation available:
- targeted tests for changed behavior
- type checks or lint checks when applicable
- build checks for affected packages
- a minimal smoke test when full validation is too expensive

If validation cannot be run, explain why and describe the next best check.
```

Visual artifacts:

```
Render the artifact before finalizing. Inspect layout, clipping, spacing,
missing content, and visual consistency. Revise until the rendered output
matches the requirements.
```

## Suggested prompt structure

```
Role: [the model's function and context]

Personality: [tone and collaboration style]

Goal: [user-visible outcome]

Success criteria: [what must be true before the final answer]

Constraints: [policy, safety, business, evidence, and side-effect limits]

Tools: [which tools to use, when, and what not to use]

Output: [sections, length, format, and tone]

Stop rules: [when to retry, fallback, abstain, ask, or stop]
```

## Prompt migration workflow

1. Switch the model, preserve the current reasoning effort.
2. Run representative evals before changing the prompt.
3. Remove obsolete scaffolding, repeated instructions, irrelevant tools.
4. Add only the smallest targeted instruction that fixes a measured regression.
5. Re-run evals after each change.

Don't rewrite a working prompt stack all at once — you won't know whether a behavior change came from the model, effort setting, prompt, tool set, or runtime. Debug regressions with a small set of real traces: identify the failure mode, find the causing instruction or contradiction, make a surgical edit, re-run the same cases.
