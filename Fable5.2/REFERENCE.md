# Prompting Claude Fable 5.2 (and Claude Mythos 5.2)

Model ID: `claude-fable-5-2` (Claude Mythos 5.2: `claude-mythos-5-2`, for verified organizations only). See [What's new in Claude Fable 5.2](https://platform.claude.com/docs/en/models/fable-5-2/whats-new-fable-5-2), the [migration guide](https://platform.claude.com/docs/en/models/fable-5-2/migration-guide), and the [Claude Mythos 5.2 overview](https://platform.claude.com/docs/en/models/mythos-5-2/overview).

Source: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2
Source for items marked *Fable 5.1 page*: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-1
General techniques for all models: see `../shared/claude-prompting-best-practices.md`.

The vendor page covers only where Claude Fable 5.2 differs from earlier models. Its snippets mostly depend on an observed behavior, a harness feature, or code ownership, so the drop-in `CLAUDE.md` holds only the [report text](#make-reports-easy-to-follow) plus the coding-agent baseline from [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) (grounding, safety, tests, cleanup). Items marked *Fable 5.1 page* still apply but were measured on Claude Fable 5.1.

## API notes (differences from Claude Fable 5.1)

- The [prefix check](https://platform.claude.com/docs/en/build-with-claude/preserved-thinking#prefix-check) is enforced for every account, so thinking blocks sent back after `system`, `tools`, or an earlier message changed can return a 400 error. Make the prompt changes below in new conversations only. Mid-conversation, use [the newest turn](https://platform.claude.com/docs/en/build-with-claude/preserved-thinking#changing-context) or, where available, an [appended system message](https://platform.claude.com/docs/en/build-with-claude/preserved-thinking#new-instructions).
- When a harness edits earlier turns, the Messages API rejects the request by default and the Message Batches API drops the invalid blocks. `thinking.block_binding.prefix_mismatch_behavior: "drop_block"` (beta, `thinking-binding-controls-2026-08-01` header) drops them on the Messages API too, but with thinking dropped on every turn, the model thought again and used more output tokens. Measure before relying on it. Prefer [context editing](https://platform.claude.com/docs/en/build-with-claude/context-editing), [compaction](https://platform.claude.com/docs/en/build-with-claude/compaction) that keeps no earlier turns after the summary, and append-only history.
- Rerun your effort sweep rather than reuse a Claude Fable 5.1 setting, since each level's thinking can differ by model.

## Calibrate effort

Start at `high`, the Claude API default, and test changes against your evals.

| Level | Suits | Notes |
|---|---|---|
| `low` | Quick back-and-forth, well-specified tasks, high-volume work such as fast, intelligent subagents | Scores close to Claude Fable 5.1's at higher effort |
| `medium` | Interactive coding, chat, everyday knowledge work | |
| `high` | Hard coding, research, agentic work, long unattended runs | Noticeably longer turns than `medium` |
| `xhigh` | Hardest long-running coding and agentic work, where you've measured a gain | Slightly higher internal coding scores, many more tokens |
| `max` | Measuring the ceiling, rare tasks where time and tokens don't matter; best for open-ended problems such as scientific discovery and mathematics | Slow, many more tokens than `xhigh` |

Most of the gain is present at `high`. The step up from `medium` raised scores on most coding and knowledge-work evaluations but costs tokens and time, so use `medium` where your evals show quality holds. Above `high`, gains are uneven and depend on the task.

- Early stops are more likely at lower effort.
- At `high` and above, the model thinks before almost every reply, even a greeting. Use lower effort for easy turns.
- Effort barely changes reply length. Set length and tone in the prompt.
- A [per-message effort change](https://platform.claude.com/docs/en/build-with-claude/effort#change-effort-mid-conversation-beta) (beta, `mid-conversation-output-config-2026-07-01` header) lets you mix levels while keeping the prompt cache; a change holds until replaced. Elsewhere, a new top-level `effort` starts the cache over.

## Finish the whole task

On long, multistep tasks, turns sometimes end early with a list of what remains, an offer to continue, or a stop at an ordinary obstacle such as a timeout. Add this when you see such stops, and for agentic work at `low` or `medium`:

```text
# Finishing work
Please avoid stopping while you still owe work the user asked for. Be persistent and do not stop unless needed.

While status notes are welcome, as is clarifying with the user on open decisions, carry on with work that does not depend on the user's answer without unnecessary stops.

If you notice yourself inviting the user to redirect you or offering to wait, instead proceed on the next part of the task. You may meet ordinary obstacles like errors, timeouts, locked files, empty results or failing tools. Diagnose them first, and when they are not real blockers, work through them with the access you have (wait and retry, fix the request, use another tool or source) rather than stopping unnecessarily.

If someone clearly decided something is a hard blocker, such as a file marked not to be touched, access that was intentionally withheld, or a safety guardrail, leave it alone, say plainly what you found, and look for another safe way to finish the task. Stopping before the task is complete is very rarely merited, as in when the task can't move forward without user input, or where the blocker is deliberate and should not be worked past. This does not override the need for confirmation on risky or destructive actions.
```

It separates ordinary obstacles, which the model should work through, from deliberate blockers such as a file marked not to be touched, which it should leave alone and report. Keep that split when adapting it. With a version of it, about half as many replayed sessions from an agentic coding product at `medium` ended with doable work left. It removed most endings that ask permission or offer to continue, but not those that list what remains and stop, and output tokens rose by about 30 percent. Since the model asks less, keep your own confirmation for risky or irreversible actions. It stands in for the Fable 5.1 page's finishing blocks.

### Approvals

- Instead of a bare "continue", say what you want, such as "Yes, run the migration on the staging database".
- Approval rules are applied as written, so name the exact actions they cover. On simulated tasks with nobody to approve, a rule listing "sending messages to people outside this conversation" made the model hold back roughly half of its routine requests to colleagues and other teams.

## Say who owns the code

On small coding tasks, with no ownership statement or with the code presented as someone else's, the model tended to add to the existing structure even when that repeated code, and to report nearby problems instead of fixing them. Add this to have it improve the structure as it works, and leave it out where the user owns the code and wants it changed as little as possible.

```text
This codebase is yours: what it's for and how it's built are your call, and you'll keep building on it.
```

- With it, the model merged repeated code in about half of the tries, against under a tenth without, and the requested feature worked in nearly every try either way. Results varied by task.
- It used about 1.5 times the output tokens and made several unrequested changes, many of them new tests and documentation. Apart from bug fixes, it changed an existing feature's behavior in one try in six to ten, more often at higher effort. Summaries often left out small changes, so review the diff.
- A scope rule doesn't cancel it. With "No drive-by refactors, renames or cleanups" earlier in the prompt, the model still merged repeated code in about a third of the tries.

## Keep users informed during long turns

The model sometimes writes little user-facing text during long tool-call runs and may make its first tool call unannounced. First check that your client receives the updates, which arrive as [progress-update `thinking` blocks](https://platform.claude.com/docs/en/build-with-claude/thinking#progress-updates) that are empty at the default `thinking.display` of `"omitted"`. Set `display: "updates"` (beta, `thinking-display-updates-2026-08-18` header) or `"summarized"` and render the non-empty blocks. *Fable 5.1 page*: also remove narration suppressors such as "hold all findings for the final response".

If users watching in real time, as in interactive coding, still get too few updates, use one or more of these.

**Harness reminder**, if you can change the harness and your platform supports mid-conversation system messages. After several tool-calling steps in a row with nothing for the user to read (count with `display` at `"updates"` or `"summarized"`), append it after the latest tool results as a [turn-scoped system message](https://platform.claude.com/docs/en/build-with-claude/mid-conversation-system-messages#turn-scoped-system-messages) (`clear_at: "next_user_message"`, beta, `mid-conversation-system-clear-at-2026-08-21` header). It roughly halved the longest silent stretch on multi-turn coding tasks, with no noticeable increase in tokens or time. Leave each copy in `messages`, since removing or rewording one invalidates later thinking blocks.

```text
The user hasn't heard from you in a while: say in a few words what you're doing, then continue.
```

**Opening line, updates, and recap**, for the system prompt where a human is directly in the loop, paired with the reminder for the most updates. On coding tasks the model spoke before its first tool call every time, and output tokens per task rose by roughly 20 percent.

```text
Before you start, say in a line what you're about to do; brief updates while you work help the user follow along. Close with a short recap that stands on its own (what you found, what you did, and what's next), so a reader who only sees the last message has the full picture.
```

**One-line updates**, if you can't change the harness or lack mid-conversation system messages. It cut most long silent stretches on workflow automation tasks.

```text
Every few tool calls, give the user a one-line update on where things stand.
```

## Set expectations for subagents

With a minimal subagent tool on short tasks, the model rarely started one. In an agentic coding product whose prompts invite delegation, it delegates readily.

- Review delegation lines in system prompts, skills, and agent files first, and rewrite the subagent tool's description only if the model still over-delegates.
- A new description should state what a subagent adds to session cost, when delegation is worth it and when not, and how to brief a subagent. The tested one (not printed on the page) does all three, cost first. On short tasks, the model delegated about a third less often with it than with one that mostly listed reasons to delegate, at the same task success.
- The cost sentences hold delegation back. Say less about cost if the model delegates too little, more if it still delegates too much, and test.

At `xhigh` and `max` in an agentic coding product, the model used subagents to review its own work, which Claude Fable 5.1 didn't. Early testers had good results with it as planner and orchestrator for other models. Subagents can be a large share of session cost, so check which model your harness runs them on by default.

## Keep caution from piling up

Cautious instructions build up wherever context carries over (memory, notes, instruction files, messages between agents), and the model follows them closely. A few early testers saw it ask for approvals it didn't need or hold back routine work, mostly with several agents. If you see this, clean up what agents carry. Figures are from simulated tasks.

- **Remove notes you no longer need.** With a dozen earlier-session notes in context, one saying never to retry, and nothing allowing retries, the model retried after a busy tool in about four in ten tries, down from nearly all.
- **Name the steps that need no approval.** Amid "never" rules, notes, and a reviewer's conditions, a closing line listing retries as needing no approval raised retries from almost none to about half of the tries, while a general instruction to act more freely changed nothing. Name retries only for calls safe to repeat.
- **Check what reviewer agents attach.** With that line plus a reviewer's "stop at the first error", Claude Fable 5.2 didn't retry in about a third of the tries. Claude Fable 5.1 and Claude Opus 5.5 retried.
- **Write the exception into the rule.** The model took an approved step in about one try in ten under a "never" rule, little changed by a separate go-ahead line, and in about nine tries in ten when the rule itself said to get a go-ahead first.

## Review instructions written for earlier models

Reconsider these in prompts, skills, and harnesses written for Claude Fable 5.1 or Claude Opus 5.5:

- **Standing instructions to delegate**, covered [above](#set-expectations-for-subagents). The drop-in omits the one in `../Fable5/CLAUDE.md`.
- **Harness code that edits earlier turns**, covered in [API notes](#api-notes-differences-from-claude-fable-51).
- **Instructions to think less**, such as "answer directly without deliberating". Claude Fable 5.1 usually follows them, but Claude Fable 5.2 kept thinking at `medium` and above. Remove them and lower effort.
- **A token budget the harness writes into the prompt.** Removing a large one lowered cost on coding tasks at `high` and `xhigh`, with equivalent performance. The API's [task budgets](https://platform.claude.com/docs/en/build-with-claude/task-budgets) beta wasn't tested.
- **The "treat that answer as done" lines** from [Prompting Claude Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5#thinking-instructions-in-chat-system-prompts). At `high`, they cut thinking on follow-ups but made the model far less likely to point out mistakes in earlier answers. Leave them out where you want re-examination, and test them first elsewhere.
- **Style rules for writing.** Because the model follows them closely, a hard limit such as "one instruction per sentence, in 20 words or fewer" can make its prose choppy. Remove those you no longer need before adding the report text, as the drop-in does with the communication block of `../Fable5/CLAUDE.md`.
- **Rules, notes, and memories that have built up**, some possibly written by the model. Delete cautions whose reason no longer holds and make absolute rules state their scope and reason. Consider restarting a stuck system with trimmed memory and notes, keeping the originals.

## Make reports easy to follow

If the model writes final reports or handoffs for readers who haven't seen the tool calls behind them, add this and adjust it to your readers and product. The drop-in `CLAUDE.md` carries it verbatim under a `##` heading.

```text
# Communicating clearly
Write for an intelligent but low-context reader. The person reading has not seen your tool calls, your reasoning or the files you opened, and may be switching in from other work. Messages should generally be self-contained: the reader should understand what you mean without having to dig for other context. Put the key points in the first few sentences. Practice progressive disclosure in your sentence order, and do not use undefined references and ideas in line 1 that won't make sense until the reader reaches line 12.

Use plain words, and write in clear, understandable full sentences. Do not use a term or abbreviation that you made up during the work. Say what the thing is in a way any reader would understand. Write mostly in the style of ASD-STE100 Simplified Technical English: short sentences, one idea per sentence, active voice, and consistently using the same word for the same thing. Use a paragraph of flowing prose where ideas connect, and keep bullets for lists of separate items. Leave out unnecessary details unless the reader asks and practice concision, but do ensure that your messages have the key context. Aim to make your user-facing text as human-readable and clear as possible.
```

On agentic tasks it made final reports less dense, with fewer semicolons. On workflow automation tasks it also shortened sentences. It stands in for the Fable 5.1 page's mannered-prose fix.

## Safeguard refusals

A declined request returns `stop_reason: "refusal"`, and `stop_details.category` names the [refusal category](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback#refusal-response): `cyber` (cyber harm, such as malware or exploit development), `bio` (biological harm, such as dangerous lab methods), `frontier_llm` (helping develop competing AI models), `reasoning_extraction` (reproducing internal reasoning in the response text), or `general_harms` (another usage-policy area).

Benign cybersecurity and life sciences work can also trigger `cyber` and `bio`. If they block legitimate work, see the [Cyber Verification Program](https://support.claude.com/en/articles/14604842) and [Life Sciences Verification Program](https://www.anthropic.com/news/life-sciences-verification-program). The page says [Claude Mythos 5.2](https://platform.claude.com/docs/en/models/mythos-5-2/overview) "offers the same capabilities as Claude Fable 5.2 only to organizations verified through these programs."

Remove instructions that ask for reasoning in the response, and read the thinking blocks with `display: "summarized"` instead ([details](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback#keep-reasoning-in-thinking-blocks)). To retry on another model, see [Refusals, fallback, and billing](https://platform.claude.com/docs/en/models/fable-5-2/whats-new-fable-5-2#refusals-fallback-and-billing).

## Carried over from the Fable 5.1 page

Not covered on the 5.2 page and still applicable: [hidden tool output](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-1#ask-for-user-facing-progress-updates), [batching tool calls](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-1#batch-independent-tool-calls-in-agent-loops), [targeted edits](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-1#prefer-targeted-edits-over-whole-file-rewrites), [lead agent keeps working](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-1#let-the-lead-agent-keep-working-while-subagents-run), [safeguard false positives](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-1#reduce-safeguard-false-positives), [search at low effort](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-1#search-triggering-at-low-effort), [formatting in chat](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-1#formatting-in-chat), [quoting retrieved sources](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-1#quoting-retrieved-sources), [compaction summaries](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-1#tell-the-model-what-to-preserve-in-compaction-summaries), [crop tools for vision](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-1#give-vision-work-tools-to-crop-and-zoom), and [scope and tests](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-1#keep-changes-and-tests-to-what-the-task-asks-for) (written for the opposite default). From [long outputs](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-1#leave-room-for-long-outputs-at-xhigh-and-max-effort), keep the `max_tokens` headroom advice. Its note against drafting in thinking is left out as an instruction to think less.

## Where to start

When you migrate, in order:

1. Set `effort` to `high` explicitly, then also run your evals at `medium` and `xhigh`.
2. Read the prompts, skills, agent files, memory files, notes, and harness text you carry over, and remove or test the instructions [listed above](#review-instructions-written-for-earlier-models).
3. Run your longest agentic tasks. Note where the model stops early, asks for approvals it doesn't need, goes quiet, delegates more than needed, or adds to code you wanted restructured.
4. Apply the guidance for each behavior you observed, one at a time, and measure its effect and token cost on your own tasks.
