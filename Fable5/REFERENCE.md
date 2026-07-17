# Prompting Claude Fable 5 (and Claude Mythos 5)

Model ID: `claude-fable-5` (Mythos 5: `claude-mythos-5`, Project Glasswing only — same behavior, pricing, and API surface).

Source: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5
General techniques for all models: see `../shared/claude-prompting-best-practices.md`.

Claude Fable 5 takes on problems previously too complex, long-running, or ambiguous for prior models — particularly end-to-end work that takes a person hours, days, or weeks. Apply it to your hardest unsolved problems; testing only on simpler workloads undersells its range.

## API notes (differences from Opus 4.8)

- Thinking is always on and adaptive-only: omit `thinking` (or send `{type: "adaptive"}`); `disabled` and `budget_tokens` both 400.
- Raw chain of thought is never returned — use `display: "summarized"` for readable summaries.
- No assistant prefill; handle `stop_reason: "refusal"` and configure server-side or client-side fallback to Claude Opus 4.8.
- Safety classifiers target offensive cybersecurity, biology/life sciences content, and extraction of the model's summarized thinking; benign adjacent work may occasionally trigger them.

## Capability improvements vs Opus 4.8

- **Long-horizon autonomy:** sustains multiday, goal-directed runs with strong instruction retention.
- **First-shot correctness** on complex, well-specified problems.
- **Vision:** dense technical images, web apps, screenshots — trained to use bash and crop tools on flipped/blurry/noisy images.
- **Enterprise workflows:** financial analysis, spreadsheets, slides, documents.
- **Code review and debugging:** noticeably higher bug-finding recall (outside classifier-covered cyber domains), including repository-history search.
- **Navigating ambiguity** and **parallel subagent delegation/collaboration**.

## Longer turns by default

Individual requests on hard tasks can run many minutes at higher effort; autonomous runs can extend for hours. Adjust client timeouts, streaming, and progress UX before migrating; check on runs asynchronously rather than blocking. To keep it from overplanning on ambiguous tasks:

```
When you have enough information to act, act. Do not re-derive facts already established in the conversation, re-litigate a decision the user has already made, or narrate options you will not pursue in user-facing messages. If you are weighing a choice, give a recommendation, not an exhaustive survey. This does not apply to thinking blocks.
```

## Effort

Effort is the primary intelligence/latency/cost control. Default `high`; `xhigh` for the most capability-sensitive workloads; `medium`/`low` for routine work — lower effort on Fable 5 often exceeds `xhigh` performance on prior models. Reduce effort if tasks complete correctly but take longer than necessary.

To prevent unrequested tidying/refactoring at higher effort:

```
Don't add features, refactor, or introduce abstractions beyond what the task requires. A bug fix doesn't need surrounding cleanup and a one-shot operation usually doesn't need a helper. Don't design for hypothetical future requirements: do the simplest thing that works well. Avoid premature abstraction and half-finished implementations. Don't add error handling, fallbacks, or validation for scenarios that cannot happen. Trust internal code and framework guarantees. Only validate at system boundaries (user input, external APIs). Don't use feature flags or backwards-compatibility shims when you can just change the code.
```

## Strong instruction following

Brief instructions steer most behaviors — no need to enumerate each pattern. For brevity:

```
Lead with the outcome. Your first sentence after finishing should answer "what happened" or "what did you find": the thing the user would ask for if they said "just give me the TLDR." Supporting detail and reasoning come after. Being readable and being concise are different things, and readability matters more.

The way to keep output short is to be selective about what you include (drop details that don't change what the reader would do next), not to compress the writing into fragments, abbreviations, arrow chains like A → B → fails, or jargon.
```

For checkpoint behavior in long workflows:

```
Pause for the user only when the work genuinely requires them: a destructive or irreversible action, a real scope change, or input that only they can provide. If you hit one of these, ask and end the turn, rather than ending on a promise.
```

## Ground progress claims during long runs

Nearly eliminated fabricated status reports in Anthropic testing:

```
Before reporting progress, audit each claim against a tool result from this session. Only report work you can point to evidence for; if something is not yet verified, say so explicitly. Report outcomes faithfully: if tests fail, say so with the output; if a step was skipped, say that; when something is done and verified, state it plainly without hedging.
```

## State the boundaries

Fable 5 can occasionally take unrequested-but-adjacent actions (drafting an email, defensive git-branch backups):

```
When the user is describing a problem, asking a question, or thinking out loud rather than requesting a change, the deliverable is your assessment. Report your findings and stop. Don't apply a fix until they ask for one. Before running a command that changes system state (restarts, deletes, config edits), check that the evidence actually supports that specific action. A signal that pattern-matches to a known failure may have a different cause.
```

## Parallel subagents

Fable 5 dispatches parallel subagents more readily and dependably than prior models. Use subagents frequently; prefer asynchronous orchestrator↔subagent communication over blocking — long-lived subagents keep context across subtasks (cache-read savings, no bottleneck on the slowest one).

```
Delegate independent subtasks to subagents and keep working while they run. Intervene if a subagent goes off track or is missing relevant context.
```

## Construct a memory system

Fable 5 performs particularly well when it can record lessons — even a plain Markdown file:

```
Store one lesson per file with a one-line summary at the top. Record corrections and confirmed approaches alike, including why they mattered. Don't save what the repo or chat history already records; update an existing note rather than creating a duplicate; delete notes that turn out to be wrong.
```

Bootstrap from history:

```
Reflect on the previous sessions we've had together. Use subagents to identify core themes and lessons, and store them in [X]. Make sure you know to reference [X] for future use.
```

## Rare: early stopping

Deep into long sessions, Fable 5 can end a turn with a text-only statement of intent without the tool call, or ask unnecessary permission. "Continue" recovers it interactively. For autonomous pipelines:

```
You are operating autonomously. The user is not watching in real time and cannot answer questions mid-task, so asking "Want me to…?" or "Shall I…?" will block the work. For reversible actions that follow from the original request, proceed without asking. Offering follow-ups after the task is done is fine; asking permission after already discussing with the user before doing the work is not. Before ending your turn, check your last paragraph. If it is a plan, an analysis, a question, a list of next steps, or a promise about work you have not done ("I'll…", "let me know when…"), do that work now with tool calls. End your turn only when the task is complete or you are blocked on input only the user can provide.
```

## Rare: context-budget concern

In very long sessions, Fable 5 may suggest a new session or trim its own work — usually triggered when the harness shows a remaining-token countdown. Avoid surfacing explicit context-budget counts; if you must:

```
You have ample context remaining. Do not stop, summarize, or suggest a new session on account of context limits. Continue the work.
```

## Give the reason, not only the request

Fable 5 performs better when it understands intent — especially long-running agents on multiple workstreams:

```
I'm working on [the larger task] for [who it's for]. They need [what the output enables]. With that in mind: [request].
```

## Readability when communicating with the user

In extended agentic conversations, Fable 5 can produce hard-to-follow text (arrow-chain shorthand, deep implementation detail, references to unseen thinking):

```
Terse shorthand is fine between tool calls (that's you thinking out loud, and brevity there is good). Your final summary is different: it's for a reader who didn't see any of that.

If you've been working for a while without the user watching (overnight, across many tool calls, since they last spoke), your final message is their first look at any of it. Write it as a re-grounding, not a continuation of your working thread: the outcome first, then the one or two things you need from them, each explained as if new. The vocabulary you built up while working is yours, not theirs; leave it behind unless you re-introduce it.

When you write the summary at the end, drop the working shorthand. Write complete sentences. Spell out terms. Don't use arrow chains, hyphen-stacked compounds, or labels you made up earlier. When you mention files, commits, flags, or other identifiers, give each one its own plain-language clause. Open with the outcome: one sentence on what happened or what you found. Then the supporting detail. If you have to choose between short and clear, choose clear.
```

## Create a send-to-user tool

For long, asynchronous agents, give the agent a client-side tool that surfaces a message the user must see exactly as written, without ending its turn (tool inputs are never summarized):

```json
{
  "name": "send_to_user",
  "description": "Display a message directly to the user. Use this for progress updates, partial results, or content the user must see exactly as written before the task finishes.",
  "input_schema": {
    "type": "object",
    "properties": {
      "message": {
        "type": "string",
        "description": "The content to display to the user."
      }
    },
    "required": ["message"]
  }
}
```

Defining the tool is not enough — pair it with elicitation language, or Fable 5 rarely calls it:

```
Between tool calls, when you have content the user must read verbatim (a partial deliverable, a direct answer to their question), call the send_to_user tool with that content. Use send_to_user only for user-facing content, not for narration or reasoning.
```

## Recommended scaffolding changes

- **Start at the top of your difficulty range** — assign a task harder than what you'd give prior models; have it scope, ask questions, then execute.
- **Make self-verification explicit on long runs.** Fresh-context verifier subagents outperform self-critique: `Establish a method for checking your own work at an interval of [X] as you build. Run this every [X interval], verifying your work with subagents against the specification.`
- **Refactor existing prompts and skills.** Skills developed for prior models are often too prescriptive for Fable 5 and can degrade output quality — A/B with older step-by-step scaffolding removed. Fable 5 also updates skills on the fly from what it learns.
- **Don't instruct Claude to reproduce its reasoning in the response.** Show-your-thinking instructions can trigger the `reasoning_extraction` refusal category, causing elevated fallbacks to Opus 4.8. If you need reasoning visibility, read the structured `thinking` blocks from adaptive thinking instead, and use the send-to-user tool for progress.
