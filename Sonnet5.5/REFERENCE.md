# Prompting Claude Sonnet 5.5

Model ID: `claude-sonnet-5-5`. API changes: [What's new in Claude Sonnet 5.5](https://platform.claude.com/docs/en/models/sonnet-5-5/whats-new-sonnet-5-5).

Source: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5
Source (sections marked "Sonnet 5 page"): https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5
Source (drop-in Grounding, Safety, Tests, Cleanup): https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices
General techniques for all models: see `../shared/claude-prompting-best-practices.md`.

Existing Claude Sonnet 5 prompts should perform well on Claude Sonnet 5.5 without changes, and the Sonnet 5 page's patterns remain a reasonable starting point. For the hardest long-horizon work, the page points to an Opus model.

## API notes (differences from Claude Sonnet 5)

Full lists: five breaking changes in the [migration guide](https://platform.claude.com/docs/en/models/sonnet-5-5/migration-guide#migrating-from-claude-sonnet-5), API changes in [What's new](https://platform.claude.com/docs/en/models/sonnet-5-5/whats-new-sonnet-5-5). The page states:

- Effort levels are recalibrated versus Claude Sonnet 5; `high` is the Claude API default.
- Lowest thinking setting: `thinking: {"type": "between_tools"}`, accepted at `high` effort or below. It returns a 400 error at `xhigh`/`max` or with `display`, `budget_tokens`, or `block_binding`.
- Thinking counts toward `max_tokens` even when it isn't returned.
- A response can start with a `thinking` block (with adaptive thinking, empty under the default `display: "omitted"`; with `between_tools`, a progress update). Select blocks by type.
- Changing top-level `effort` between requests invalidates the prompt cache; a [per-message effort change](https://platform.claude.com/docs/en/build-with-claude/effort#change-effort-mid-conversation-beta) (beta) keeps it but needs adaptive thinking.

## Calibrate effort

Effort is the main control for thinking, quality, latency, and cost; re-sweep it on your evals instead of reusing your Claude Sonnet 5 setting.

| Workload | Start at |
|---|---|
| Not agentic, not latency-sensitive | `high` |
| Agentic coding, multistep tool use | `medium` if well-specified, `high` if harder or longer |
| Chat, latency-sensitive work | `medium` or `low` (higher effort delays the reply) |
| `xhigh`, `max` | Only for measured quality gains; thinking and replies get much longer |

Raise effort if quality needs it. At `low` the model keeps thinking short and can skip verifying a change; at `low` and `medium` it's more likely to check in before finishing long agentic tasks. For agentic coding, set `max_tokens` to 128,000, the model's maximum, and [stream](https://platform.claude.com/docs/en/build-with-claude/streaming). To get less thinking, lower effort: asking the model in the system prompt to think less doesn't reliably reduce its thinking. To switch effort mid-conversation, use a per-message effort change; it holds until replaced.

## Steer initiative and scope

**Carrying work through.** At `low` and `medium` on coding tasks, the model may pause to confirm a plan, ask a question it could answer itself, or stop after one part of a multipart task. Try higher effort first. Condition: add the full prompt to keep it working at that effort.

```text
Keep working until everything the user asked for is done, and only stop to ask when you can't go on without the user or before a risky step.

When the work the user asked for is done and checked, stop and report. Don't add features, tests, files, docs or refactors that weren't asked for. If you think one would help, mention it at the end instead of doing it.
```

Sessions then run longer and cost more. It doesn't replace your rules on risky or irreversible actions, which belong in the system prompt (hence the drop-in's reversibility section).

**Unrequested additions.** At every effort level, more at higher effort, the model adds tests, docs, and small supporting files that fit the repository's conventions; most teams will welcome this. To limit changes to what was explicitly requested, add only the second paragraph (the drop-in does). At `xhigh` and `max`, it reduces these additions and makes changes smaller overall.

**Thoroughness at `xhigh` and `max`.** The model can start its own review and verification rounds after a task, sometimes with subagents, and make related fixes (rare at `high` or below). Condition: add this to direct that thoroughness to the task.

```text
When the work the user asked for is done and its checks pass, stop and report. Don't start extra rounds of review or hardening on your own, and don't launch reviewer sub-agents unless the user asked for a review. If you think a deeper review is worth doing, say so at the end.
```

In testing on coding tasks at `max`, it stopped reviewer subagent launches and cut session cost by about a third, with no change in quality; main-agent review rounds become less frequent but remain.

**Open-ended requests.** Asked to "show me what you can do with this", the model may start building a presentation, report, or video when you only wanted ideas. Say so, or add this (in the drop-in):

```text
When the user asks for ideas, options or a plan, give them that and stop. Don't start building or changing anything until they say to go ahead.
```

## Running without up-front thinking

When switching an integration from thinking off to `between_tools`:

- Stay at `high` or below, at a fixed level (a differing per-message `output_config.effort` returns a 400 error); to vary effort per turn, use adaptive thinking.
- Remove any instruction telling the model not to think; it makes internal XML tags in the visible output more likely.
- Read responses by block type, and pass `thinking` blocks back unchanged: between-tool notes longer than a sentence or two come back as `thinking` blocks carrying a summary, and a returned block gives the model its full note.
- Without tools, the model answers without thinking first; use adaptive thinking for tasks that need a few steps of working out.

## Reasoning tasks with JSON output

For JSON answers to tasks that need a few steps of working out (totaling figures, applying a rule, ranking items), the model often skips thinking, particularly at `low` and `medium`. With [structured outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs) (use them where available), it can work the problem out only in its thinking, so skipping thinking costs accuracy. Condition: with adaptive thinking, add this line to the end of the system prompt.

```text
Think the problem through before you answer.
```

At `high`, the line brings accuracy close to `xhigh` for a modest token increase; at `low` and `medium`, it raises accuracy, though not to `high`, for a larger one. `xhigh` gives the highest accuracy even without the line, at more tokens than `high`. Under `between_tools` the line has no effect and accuracy is lower. Two requests (answer, then JSON) reached high accuracy and compliance in testing, at very high cost and latency. At `low` and `medium` the model occasionally thinks until `max_tokens` (almost never at `high` and above): treat `stop_reason: "max_tokens"` as failed even with valid JSON, retry, and set `max_tokens` no higher than one attempt is worth.

Without structured outputs, the model often works the problem out in the text and writes the JSON last. Parse the last JSON value in the `text` blocks, not the span from the first `{` to the last `}` (the model occasionally writes a draft first); check the fields and retry once. In testing, this made nearly every response usable without changing accuracy. Or use `xhigh` with adaptive thinking: the JSON nearly always comes alone, at about `high`'s total output tokens.

## User-facing progress updates

Notes between tool calls longer than a sentence or two come back as [progress-update `thinking` blocks](https://platform.claude.com/docs/en/build-with-claude/thinking#progress-updates), empty at the default `thinking.display`, so text-only clients can look silent.

- Show them with `display: "updates"` (beta, `thinking-display-updates-2026-08-18` header); under `between_tools` they already carry summary text ([rendering](https://platform.claude.com/docs/en/models/sonnet-5-5/migration-guide#text-between-tool-calls)).
- For exact text mid-turn (a code snippet, a question), give the model a simple tool for messaging the user, reserved for that and declared in the first request.
- Remove instructions such as "hold all findings for the final response." For updates at set points (before the first tool call, a recap at the end), say so in the system prompt; this helps most in human-in-the-loop work.
- Condition: if turns still go quiet, have the harness append this after the latest tool results, as a [turn-scoped system message](https://platform.claude.com/docs/en/build-with-claude/mid-conversation-system-messages#turn-scoped-system-messages) (beta), once several consecutive tool-calling steps (for example, five) send no text or update.

```text
The user hasn't heard from you in a while — say in a few words what you're doing, then continue.
```

If the turn stays quiet, stop after the second or third reminder (frequent harness text after tool results can read as prompt injection); leave reminders in `messages` to keep the prompt cache and [preserved thinking](https://platform.claude.com/docs/en/build-with-claude/preserved-thinking) intact. At `high`, with a messaging tool, the reminder led to more frequent updates and shorter longest silences, with no measurable change in task quality.

## Tool use in chat and knowledge work

The model sometimes answers from training knowledge where a web search would catch changed details (what is allowed, required, or charged). First remove language like "only use tools when strictly necessary" or "minimize tool calls". Condition: then add this if your product gives the model a search tool, especially for research and support products.

```text
Use the search tool to check specifics that may have changed since your training, such as what is allowed, required or charged, even when you feel confident. For researched work such as a report or a comparison, gather current sources rather than writing from your training knowledge.
```

## Mid-turn user messages

Trained against indirect prompt injection, the model may mistake a genuine user message for one when it arrives as a [mid-conversation system message](https://platform.claude.com/docs/en/build-with-claude/mid-conversation-system-messages) right after a tool result, or inside a `tool_result` block, then ignore it or ask for confirmation. Causes: token countdowns after every tool result, users typing mid-turn, harness text after each step's tool results. If your occasional reminder triggers it, send it less often.

- Never put user text inside a `tool_result` block, the placement misread most often.
- Append mid-turn input as a text block after the last `tool_result` in the same user message.
- Keep harness notices in a separate mid-conversation system message after the user's words.
- Where users can type mid-turn, add no token or budget countdown after tool results; [task budgets](https://platform.claude.com/docs/en/build-with-claude/task-budgets) (beta) haven't been seen to cause the misread (if you see it with one set, try without).

## Verification on coding tasks

At `low` effort the model sometimes reports a change as done without a check that exercises it, for example skipping tests because dependencies aren't installed. Condition: add this if transcripts show changes reported complete without test or build output.

```text
When you change code that can be run, built, or type-checked, run a real check that exercises the change before reporting it done: the project's tests, type-checker, or build, or the changed command itself. A syntax-only check, or a check command that failed to start, does not count; if all that is missing is the project's declared dependencies, install them with its own package manager and lockfile (e.g. npm install, pip install -r requirements.txt), never via sudo or the system package manager, unless told not to. Only if no real check can run here, say which one you did not run and why instead of reporting the change as done.
```

At `low`, it makes skipped or superficial checks rare, with no measurable change in task quality and only a slightly higher cost per task. It permits installing declared dependencies unless told not to.

## Tolerant tool-call handling

The model occasionally miscases a declared tool name (`bash` for `Bash`) or passes a known parameter under a slightly different name. Instead of failing, accept unambiguous matches, or return a `tool_result` with `is_error: true` stating the expected name; the model usually corrects it next turn ([handling errors](https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls#handling-errors-with-is-error)).

## Tools for complex visual inputs

Tools to crop, zoom, or run code on dense charts and technical drawings make the model read them markedly more accurately: charts at every effort level, drawings only from `high` up, most at `xhigh` and `max`. In testing, with tools at `high` it read charts more accurately than without tools at `max`, at a fraction of the cost ([crop tool recipe](https://platform.claude.com/cookbook/multimodal-crop-tool)).

## Safeguard refusals

A decline is a normal response with `stop_reason: "refusal"`; `stop_details.category` names the [category](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback#refusal-response): `cyber` (malware, exploit development; finding vulnerabilities in source code is allowed, high-risk dual-use work isn't), `bio` (dangerous lab methods; everyday health and educational questions aren't affected), `frontier_llm` (helping develop competing AI models), `reasoning_extraction` (reproducing internal reasoning in the response text), `general_harms` (other usage-policy areas; benign work can trigger it).

Blocked legitimate work: apply to the [Cyber Verification Program](https://support.claude.com/en/articles/14604842) or the [Life Sciences Verification Program](https://www.anthropic.com/news/life-sciences-verification-program). [Server-side fallback](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback#server-side-fallback) (beta) retries only `cyber` and `frontier_llm` declines, on Claude Sonnet 5 ([billing](https://platform.claude.com/docs/en/models/sonnet-5-5/whats-new-sonnet-5-5#refusals-fallback-and-billing)). Remove instructions asking for reasoning in the response (they invite `reasoning_extraction` declines); with adaptive thinking, read [summarized thinking](https://platform.claude.com/docs/en/build-with-claude/thinking#summarized-thinking) instead. A short explanation or action summary is fine ([details](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback#keep-reasoning-in-thinking-blocks)).

## Response length and verbosity (Sonnet 5 page)

Condition: add this if your product needs less verbosity; positive examples of the right concision tend to work better than negative instructions.

```text
Provide concise, focused responses. Skip non-essential context, and keep examples minimal.
```

## Tone and writing style (Sonnet 5 page)

Condition: add this if your product voice is warmer or more conversational; re-evaluate style prompts against the new baseline.

```text
Use a warm, collaborative tone. Acknowledge the user's framing before answering.
```

## Design and frontend defaults (Sonnet 5 page)

On open-ended briefs, Claude Sonnet 5 can settle into a default visual style; generic instructions ("don't use that color") just swap in another fixed palette. Give an explicit spec (palette, typography, layout), or have the model propose options first. Condition: use this for distinct directions across runs (recommended because `temperature` isn't accepted on Claude Sonnet 5).

```text
Before building, propose 4 distinct visual directions tailored to this brief (each as: bg hex / accent hex / typeface, plus a one-line rationale). Ask the user to pick one, then implement only that direction.
```

Condition: add this to avoid the generic "AI slop" aesthetic (the [Frontend design](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices#frontend-design) section of Prompting best practices has more).

```text
<frontend_aesthetics>
NEVER use generic AI-generated aesthetics like overused font families (Inter, Roboto, Arial, system fonts), cliched color schemes (particularly purple gradients on white or dark backgrounds), predictable layouts and component patterns, and cookie-cutter design that lacks context-specific character. Use unique fonts, cohesive colors and themes, and animations for effects and micro-interactions.
</frontend_aesthetics>
```

## Interactive coding products (Sonnet 5 page)

Specify the task, intent, and relevant constraints upfront in the first human turn; ambiguous prompts conveyed over several turns tend to reduce token efficiency and sometimes performance. Its effort advice gives way to [Calibrate effort](#calibrate-effort).

## Code review harnesses (Sonnet 5 page)

Told "only report high-severity issues" or "be conservative", Claude Sonnet 5 may investigate as thoroughly but not report findings below the bar, lowering measured recall (likely a harness effect). Condition: use this at the finding stage; if verification or ranking follows, tell the model its job there is coverage.

```text
Report every issue you find, including ones you are uncertain about or consider low-severity. Do not filter for importance or confidence at this stage - a separate verification step will do that. Your goal here is coverage: it is better to surface a finding that later gets filtered out than to silently drop a real bug. For each finding, include your confidence level and an estimated severity so a downstream filter can rank them.
```

For single-pass self-filtering, set a concrete bar: "report any bugs that could cause incorrect behavior, a test failure, or a misleading result; only omit nits like pure style or naming preferences." Validate recall or F1 on a subset of your evals.

## Not carried over from Claude Sonnet 5

The 5.5 page's effort, thinking, tool-use, and progress-update guidance takes precedence over the Sonnet 5 page's (effort table, cross-model mapping, `thinking: {type: "disabled"}`, low-effort "think carefully" line). Its literal-instruction note (the 5.5 page reports the model doing more than asked) and Sonnet 5 computer-use notes aren't carried over. Dropped from `Sonnet5/CLAUDE.md`:

- **Reasoning** ("Thinking adds latency…"): instructions to think less don't reliably reduce thinking, and under `between_tools` they make internal XML tags in visible output more likely.
- **Context limits**: the best-practices page lists context awareness for Claude Sonnet 5 but not Claude Sonnet 5.5, and the 5.5 page handles early stops through effort and the carry-through prompt.

## Where to start

The page's order of work: keep your Claude Sonnet 5 prompts, then go to the section matching what you observe.

- Effort unclear, or turn length changed: [Calibrate effort](#calibrate-effort)
- Early check-ins, or more than you asked: [Steer initiative and scope](#steer-initiative-and-scope)
- Thinking off today: [Running without up-front thinking](#running-without-up-front-thinking)
- Wrong or unparseable JSON: [Reasoning tasks with JSON output](#reasoning-tasks-with-json-output)
- Silent agentic turns: [User-facing progress updates](#user-facing-progress-updates)
- Answers from training knowledge, not search: [Tool use in chat and knowledge work](#tool-use-in-chat-and-knowledge-work)
- Mid-task messages ignored or flagged: [Mid-turn user messages](#mid-turn-user-messages)
- Changes reported done untested: [Verification on coding tasks](#verification-on-coding-tasks)
- Miscased tool names, near-miss parameters: [Tolerant tool-call handling](#tolerant-tool-call-handling)
- Charts or drawings misread: [Tools for complex visual inputs](#tools-for-complex-visual-inputs)
- `stop_reason: "refusal"`: [Safeguard refusals](#safeguard-refusals)
