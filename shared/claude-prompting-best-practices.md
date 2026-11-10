# Claude prompting best practices (all current models)

Techniques that apply to all current Claude models: Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Mythos 5, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Haiku 5.5, and Claude Haiku 4.5.

Source: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices
Overview: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview

## Before prompt engineering

Have these in place first (per the overview page):

1. A clear definition of success criteria for your use case
2. A way to empirically test against those criteria
3. A first draft prompt you want to improve

Not every failing eval is best solved by prompt engineering — sometimes latency/cost is better solved by picking a different model.

## Model-specific guidance

Read your model's own prompting page first, then the techniques below. Anthropic publishes one for Fable 5.2 / Mythos 5.2, Fable 5.1 / Mythos 5.1, Fable 5 / Mythos 5, Opus 5.5, Opus 5, Opus 4.8, Sonnet 5.5, Sonnet 5, and Haiku 5.5. In this repo, see `Fable5.2/`, `Opus5.5/`, `Sonnet5.5/`, and `Haiku5.5/` (and `Fable5/`, `Opus4.8/`, `Sonnet5/` for the previous generation).

Where a technique below names a specific model, treat it as measured on that model and re-check it against your own evals before applying it to another.

## General principles

### Be clear and direct

- Claude responds well to clear, explicit instructions. If you want "above and beyond" behavior, request it explicitly rather than relying on inference.
- Think of Claude as a brilliant but new employee who lacks context on your norms and workflows.
- **Golden rule:** show your prompt to a colleague with minimal context. If they'd be confused, Claude will be too.
- Be specific about desired output format and constraints.
- Use numbered lists / bullets when the order or completeness of steps matters.

Example — less effective: `Create an analytics dashboard`
More effective: `Create an analytics dashboard. Include as many relevant features and interactions as possible. Go beyond the basics to create a fully-featured implementation.`

### Add context to improve performance

Explain *why* a behavior matters; Claude generalizes from the explanation.

Less effective: `NEVER use ellipses`
More effective: `Your response will be read aloud by a text-to-speech engine, so never use ellipses since the text-to-speech engine will not know how to pronounce them.`

### Use examples effectively (few-shot)

- 3–5 examples for best results.
- Make them **relevant** (mirror your actual use case), **diverse** (cover edge cases; avoid unintended patterns), and **structured** (wrap in `<example>` / `<examples>` tags).

### Structure prompts with XML tags

- Wrap each type of content in its own tag (`<instructions>`, `<context>`, `<input>`) to reduce misinterpretation.
- Use consistent, descriptive tag names; nest tags for hierarchical content.

### Give Claude a role

A single sentence in the system prompt focuses behavior and tone:
`You are a helpful coding assistant specializing in Python.`

### Long context prompting (20k+ token inputs)

- **Put longform data at the top** of the prompt, above the query/instructions/examples. Queries at the end can improve response quality by up to 30% on complex, multi-document inputs.
- **Wrap each document in XML**: `<documents>` → `<document index="n">` → `<source>` + `<document_content>`.
- **Ground responses in quotes:** ask Claude to first extract relevant quotes into `<quotes>` tags before performing the task.

### Model self-knowledge

To have Claude identify itself correctly:
`The assistant is Claude, created by Anthropic. The current model is [model name].`

For apps that generate code needing model strings:
`When an LLM is needed, please default to Claude Opus 5.5 unless the user requests otherwise. The exact model string for Claude Opus 5.5 is claude-opus-5-5.`

## Output and formatting

### Communication style

Latest models are more direct, grounded, conversational, and less verbose than prior generations. They may skip verbal summaries after tool calls. If you want visibility:

```
After completing a task that involves tool use, provide a quick summary of the work you've done.
```

Opus 5 is an exception on verbosity. Its default user-facing responses run longer than prior models', and raising or lowering `effort` does not reliably change visible length, so prompt explicitly for conciseness (Prompting Claude Opus 5 has a sample instruction). Fable 5.1 goes the other way in agentic work and writes fewer user-facing updates between tool calls. Ask it for progress text explicitly, and remove any instruction telling it to keep that text brief. For Fable 5.2, see its prompting page on keeping users informed during long turns.

### Controlling response format

1. **Tell Claude what to do instead of what not to do** — "Your response should be composed of smoothly flowing prose paragraphs" rather than "Do not use markdown."
2. **Use XML format indicators** — "Write the prose sections of your response in <smoothly_flowing_prose_paragraphs> tags."
3. **Match your prompt style to the desired output** — removing markdown from your prompt reduces markdown in output.
4. **Detailed formatting guidance** when needed:

```
<avoid_excessive_markdown_and_bullet_points>
When writing reports, documents, technical explanations, analyses, or any long-form
content, write in clear, flowing prose using complete paragraphs and sentences. Use
standard paragraph breaks for organization and reserve markdown primarily for `inline
code`, code blocks, and simple headings (## and ###). Avoid using **bold** and *italics*.

DO NOT use ordered lists (1. ...) or unordered lists (*) unless: a) you're presenting
truly discrete items where a list format is the best option, or b) the user explicitly
requests a list or ranking

Instead of listing items with bullets or numbers, incorporate them naturally into
sentences. This guidance applies especially to technical writing. Using prose instead of
excessive formatting will improve user satisfaction. NEVER output a series of overly
short bullet points.

Your goal is readable, flowing text that guides the reader naturally through ideas
rather than fragmenting information into isolated points.
</avoid_excessive_markdown_and_bullet_points>
```

Fable 5.1 already formats less than earlier models, so on that model a block like this can suppress structure the content needs. Remove it, or replace it with the shorter rule in "Formatting in chat" on Prompting Claude Fable 5.1.

### LaTeX output

Latest models default to LaTeX for math. For plain text:

```
Format your response in plain text only. Do not use LaTeX, MathJax, or any markup
notation such as \( \), $, or \frac{}{}. Write all math expressions using standard text
characters (e.g., "/" for division, "*" for multiplication, and "^" for exponents).
```

### Migrating away from prefilled responses

Starting with Claude 4.6 models, prefilled responses on the last assistant turn return a 400 error. Replacements:

| Prefill use case | Replacement |
|---|---|
| Forcing JSON/YAML/schema output | Structured Outputs (`output_config.format`); for classification, tools with an enum field |
| Eliminating preambles | System prompt: "Respond directly without preamble. Do not start with phrases like 'Here is...', 'Based on...'" — or XML output tags / structured outputs |
| Steering around bad refusals | Usually no longer needed; plain user-turn prompting suffices |
| Continuations | Move to the user turn: "Your previous response was interrupted and ended with `[previous_response]`. Continue from where you left off." |
| Context hydration / role consistency | Inject into the user turn; or hydrate via tools or during compaction |

## Tool use

### Explicit direction to act

"Can you suggest some changes" → Claude will only suggest. To make it act: "Change this function to improve its performance."

Proactive-by-default:

```
<default_to_action>
By default, implement changes rather than only suggesting them. If the user's intent is
unclear, infer the most useful likely action and proceed, using tools to discover any
missing details instead of guessing. Try to infer the user's intent about whether a tool
call (e.g., file edit or read) is intended or not, and act accordingly.
</default_to_action>
```

Conservative-by-default:

```
<do_not_act_before_instructions>
Do not jump into implementation or change files unless clearly instructed to make
changes. When the user's intent is ambiguous, default to providing information, doing
research, and providing recommendations rather than taking action. Only proceed with
edits, modifications, or implementations when the user explicitly requests them.
</do_not_act_before_instructions>
```

Latest models follow the system prompt more closely — dial back aggressive language written for older models. "CRITICAL: You MUST use this tool when..." → "Use this tool when...".

### Parallel tool calling

Latest models parallelize independent tool calls natively. To push toward ~100%:

```
<use_parallel_tool_calls>
If you intend to call multiple tools and there are no dependencies between the tool
calls, make all of the independent tool calls in parallel. Prioritize calling tools
simultaneously whenever the actions can be done in parallel rather than sequentially.
For example, when reading 3 files, run 3 tool calls in parallel to read all 3 files into
context at the same time. Maximize use of parallel tool calls where possible to increase
speed and efficiency. However, if some tool calls depend on previous calls to inform
dependent values like the parameters, do NOT call these tools in parallel and instead
call them sequentially. Never use placeholders or guess missing parameters in tool
calls.
</use_parallel_tool_calls>
```

To reduce: `Execute operations sequentially with brief pauses between each step to ensure stability.`

On Fable 5.1 in long agent loops, send the parallel-calls instruction as a turn-scoped system message after each round of tool results.

## Thinking and reasoning

- Current models use **adaptive thinking** (`thinking: {type: "adaptive"}`) — Claude decides when and how much to think, calibrated by the `effort` parameter and query complexity. On Fable 5.2 / Mythos 5.2, Fable 5.1 / Mythos 5.1, Fable 5 / Mythos 5, and Opus 5.5, thinking is always on. On easy queries the model answers directly, except Fable 5.2 / Mythos 5.2, which think before almost every reply at `high` effort and above. In internal evals, adaptive thinking reliably outperforms manual extended thinking.
- `budget_tokens` is deprecated on Opus 4.6 / Sonnet 4.6 and returns a 400 on Claude 4.7 and later models. Control depth with `output_config: {effort: ...}` instead.
- Omitting the `thinking` parameter leaves thinking off on Opus 4.6 through 4.8 and Sonnet 4.6. On Opus 5, Sonnet 5.5, Sonnet 5, and Haiku 5.5 thinking is on by default, so a response can begin with `thinking` blocks. Select content blocks by `type` rather than by position, and leave room in `max_tokens` for thinking. Opus 5 and Haiku 5.5 can disable it only at effort `high` or lower, and the lowest setting on Sonnet 5.5 is `between_tools`, accepted at effort `high` or lower.
- **Prefer general instructions over prescriptive steps** — "think thoroughly" often beats a hand-written step-by-step plan.
- **Multishot examples work with thinking** — worked examples in your prompt shape how Claude approaches similar problems in its own thinking blocks. Present each example as a problem, the method to apply, and the expected answer.
- **Manual chain-of-thought prompting is a fallback.** When thinking is off, ask Claude to think through the problem before it answers and to put the final answer in `<answer>` tags so you can extract it. On Fable 5.2 / 5.1 / 5, Opus 5.5 / 5, and Sonnet 5.5, rely on thinking instead, at a lower `effort` if cost or latency matters. A prompt that asks those models to write out their reasoning, for example in `<thinking>` tags, might be declined.
- **Ask Claude to self-check:** "Before you finish, verify your answer against [test criteria]." Opus 5 is the exception. It verifies its own work well without being told to, and verification instructions carried over from prompts tuned for earlier models can cause over-verification, adding tokens and latency. On Opus 5, remove them rather than rewriting them.
- Guide reflection after tools: `After receiving tool results, carefully reflect on their quality and determine optimal next steps before proceeding.`
- If the model thinks too often (large/complex system prompts can cause this):

```
Thinking adds latency and should only be used when it will meaningfully improve
answer quality - typically for problems that require multistep reasoning. When in
doubt, respond directly.
```

- On Fable 5.2, lower `effort` instead. In Anthropic's testing, an instruction to answer directly without deliberating didn't stop the model from thinking at `medium` effort and above.
- To prevent excessive re-deliberation:

```
When you're deciding how to approach a problem, choose an approach and commit to it.
Avoid revisiting decisions unless you encounter new information that directly
contradicts your reasoning. If you're weighing two approaches, pick one and see it
through. You can always course-correct later if the chosen approach fails.
```

## Agentic systems

### Long-horizon work and multi-window workflows

- Sonnet 5 / Sonnet 4.6 / Sonnet 4.5 / Haiku 4.5 have context awareness (they track remaining token budget). If your harness compacts or persists state, say so, or the model may wrap up early:

```
Your context window will be automatically compacted as it approaches its limit, allowing
you to continue working indefinitely from where you left off. Therefore, do not stop
tasks early due to token budget concerns. As you approach your token budget limit, save
your current progress and state to memory before the context window refreshes. Always be
as persistent and autonomous as possible and complete tasks fully, even if the end of
your budget is approaching. Never artificially stop any task early regardless of the
context remaining.
```

- For tasks spanning multiple context windows: use a distinct first-window prompt to set up scaffolding (tests, `init.sh`); keep tests in structured form (`tests.json`) and forbid deleting them; prefer a fresh context window over compaction (the models are excellent at rediscovering state from the filesystem) with prescriptive restart instructions ("Review progress.txt, tests.json, and the git logs"); provide verification tools (computer use tool, browser use tool, or a browser automation MCP server); encourage full use of context:

```
This is a very long task, so it may be beneficial to plan out your work clearly. It's
encouraged to spend your entire output context working on the task - just make sure you
don't run out of context with significant uncommitted work. Continue working
systematically until you have completed this task.
```

- State management: structured formats (JSON) for structured data, freeform text for progress notes, git for checkpoints, emphasize incremental progress.

### Balancing autonomy and safety

```
Consider the reversibility and potential impact of your actions. You are encouraged to
take local, reversible actions like editing files or running tests, but for actions that
are hard to reverse, affect shared systems, or could be destructive, ask the user before
proceeding.

Examples of actions that warrant confirmation:
- Destructive operations: deleting files or branches, dropping database tables, rm -rf
- Hard to reverse operations: git push --force, git reset --hard, amending published commits
- Operations visible to others: pushing code, commenting on PRs/issues, sending
messages, modifying shared infrastructure

When encountering obstacles, do not use destructive actions as a shortcut. For example,
don't bypass safety checks (e.g. --no-verify) or discard unfamiliar files that may be
in-progress work.
```

### Research and information gathering

Provide clear success criteria; encourage cross-source verification; for complex research:

```
Search for this information in a structured way. As you gather data, develop several
competing hypotheses. Track your confidence levels in your progress notes to improve
calibration. Regularly self-critique your approach and plan. Update a hypothesis tree or
research notes file to persist information and provide transparency. Break down this
complex research task systematically.
```

### Subagent orchestration

Latest models delegate to subagents proactively when subagent tools are well described. If you see overuse:

```
Use subagents when tasks can run in parallel, require isolated context, or involve
independent workstreams that don't need to share state. For simple tasks, sequential
operations, single-file edits, or tasks where you need to maintain context across steps,
work directly rather than delegating.
```

Opus 5 also delegates to subagents more readily than prior models. "Controlling subagent spawning" on Prompting Claude Opus 5 has a sample damping prompt.

### Prompt chaining

Adaptive thinking + subagent orchestration handle most multistep reasoning internally. Explicit chaining is still useful to inspect intermediate outputs or enforce a pipeline. Most common pattern: draft → review against criteria → refine (separate API calls, so you can log/evaluate/branch).

### Reduce file creation

```
If you create any temporary new files, scripts, or helper files for iteration, clean up
these files by removing them at the end of the task.
```

### Overeagerness / overengineering

```
Avoid over-engineering. Only make changes that are directly requested or clearly
necessary. Keep solutions simple and focused:

- Scope: Don't add features, refactor code, or make "improvements" beyond what was
asked. A bug fix doesn't need surrounding code cleaned up. A simple feature doesn't need
extra configurability.

- Documentation: Don't add docstrings, comments, or type annotations to code you didn't
change. Only add comments where the logic isn't self-evident.

- Defensive coding: Don't add error handling, fallbacks, or validation for scenarios
that can't happen. Trust internal code and framework guarantees. Only validate at system
boundaries (user input, external APIs).

- Abstractions: Don't create helpers, utilities, or abstractions for one-time
operations. Don't design for hypothetical future requirements. The right amount of
complexity is the minimum needed for the current task.
```

### Avoid test-gaming and hardcoding

```
Please write a high-quality, general-purpose solution using the standard tools
available. Do not create helper scripts or workarounds to accomplish the task more
efficiently. Implement a solution that works correctly for all valid inputs, not just
the test cases. Do not hard-code values or create solutions that only work for specific
test inputs. Instead, implement the actual logic that solves the problem generally.

Focus on understanding the problem requirements and implementing the correct algorithm.
Tests are there to verify correctness, not to define the solution. Provide a principled
implementation that follows best practices and software design principles.

If the task is unreasonable or infeasible, or if any of the tests are incorrect, please
inform me rather than working around them. The solution should be robust, maintainable,
and extendable.
```

### Minimizing hallucinations in agentic coding

```
<investigate_before_answering>
Never speculate about code you have not opened. If the user references a specific file,
you MUST read the file before answering. Make sure to investigate and read relevant
files BEFORE answering questions about the codebase. Never make any claims about code
before investigating unless you are certain of the correct answer - give grounded and
hallucination-free answers.
</investigate_before_answering>
```

## Capability-specific tips

### Vision

Improved image processing and data extraction, especially multi-image. Give Claude a crop tool or skill to "zoom" into image regions — consistent uplift on image evals (see Anthropic's multimodal crop tool cookbook recipe).

### Frontend design

Without guidance, models can default to the "AI slop" aesthetic:

```
<frontend_aesthetics>
You tend to converge toward generic, "on distribution" outputs. In frontend design, this
creates what users call the "AI slop" aesthetic. Avoid this: make creative, distinctive
frontends that surprise and delight.

Focus on:
- Typography: Choose fonts that are beautiful, unique, and interesting. Avoid generic
fonts like Arial and Inter; opt instead for distinctive choices that elevate the
frontend's aesthetics.
- Color & Theme: Commit to a cohesive aesthetic. Use CSS variables for consistency.
Dominant colors with sharp accents outperform timid, evenly-distributed palettes. Draw
from IDE themes and cultural aesthetics for inspiration.
- Motion: Use animations for effects and micro-interactions. Prioritize CSS-only
solutions for HTML. Use Motion library for React when available. Focus on high-impact
moments: one well-orchestrated page load with staggered reveals (animation-delay)
creates more delight than scattered micro-interactions.
- Backgrounds: Create atmosphere and depth rather than defaulting to solid colors. Layer
CSS gradients, use geometric patterns, or add contextual effects that match the overall
aesthetic.

Avoid generic AI-generated aesthetics:
- Overused font families (Inter, Roboto, Arial, system fonts)
- Clichéd color schemes (particularly purple gradients on white backgrounds)
- Predictable layouts and component patterns
- Cookie-cutter design that lacks context-specific character

Interpret creatively and make unexpected choices that feel genuinely designed for the
context. Vary between light and dark themes, different fonts, different aesthetics. You
still tend to converge on common choices (Space Grotesk, for example) across
generations. Avoid this: it is critical that you think outside the box!
</frontend_aesthetics>
```

### Medication dosing

If people might ask your application about medicine doses, add the block for the model your application calls to your system prompt, exactly as written. The block has Claude give a child's dose of an over-the-counter medicine from the product's label, not from memory. With web search, Claude checks the label before answering, which adds latency and search costs. Without web search, Claude points the person to the label's dosing chart, a pharmacist, or the child's doctor instead of giving a dose.

The page has a block for each current model except the Mythos models. Copy the one for your model from [Medication dosing](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices#medication-dosing), not from this file: the page asks for the block exactly as written, and a copy here could fall behind a later revision.

## Migration considerations (from earlier generations)

1. Be specific about desired behavior.
2. Frame instructions with quality modifiers ("Go beyond the basics to create a fully-featured implementation").
3. Request animations/interactive elements explicitly.
4. Update thinking configuration to adaptive + `effort`.
5. Migrate away from prefilled responses (see table above).
6. Tune anti-laziness prompting down — 4.6+ models are more proactive and will overtrigger on instructions written for older models.
7. Pass thinking blocks back unchanged and keep history append-only. Append each assistant turn exactly as the API returned it, thinking blocks included. On Fable 5.2 / Mythos 5.2, Fable 5.1 / Mythos 5.1, Opus 5.5, Sonnet 5.5, and Haiku 5.5, editing earlier messages, rebuilding `system` or `tools`, or summarizing older turns in place between requests invalidates every later thinking block. Move those changes to mid-conversation system messages and server-side context management.

Sonnet 5.5 has its own migration guide. It covers the breaking changes for code written for Sonnet 5 and the steps from Sonnet 4.6 and earlier, including the removal of manual extended thinking (`budget_tokens`).
