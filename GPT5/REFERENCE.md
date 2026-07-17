# Prompting GPT-5

Model ID: `gpt-5` (guide published Aug 2025; superseded as flagship by the GPT-5.6 family — see `../GPT5.6/AGENTS.md` — but the patterns here remain the reference for GPT-5-class agentic prompting).

Source: https://developers.openai.com/cookbook/examples/gpt-5/gpt-5_prompting_guide
General OpenAI techniques: see `../shared/openai-prompt-engineering.md`.

## Use the Responses API

For agentic and tool-calling flows, use the Responses API with `previous_response_id` so reasoning persists between tool calls — OpenAI observed Tau-Bench Retail rising from 73.9% to 78.2% from this switch alone. Available to all Responses API users, including ZDR organizations.

## Controlling agentic eagerness

### Less eagerness

Lower `reasoning_effort`, and define explicit exploration criteria:

```
<context_gathering>
Goal: Get enough context fast. Parallelize discovery and stop as soon as you can act.

Method:
- Start broad, then fan out to focused subqueries.
- In parallel, launch varied queries; read top hits per query. Deduplicate paths and cache; don't repeat queries.
- Avoid over searching for context. If needed, run targeted searches in one parallel batch.

Early stop criteria:
- You can name exact content to change.
- Top hits converge (~70%) on one area/path.

Escalate once:
- If signals conflict or scope is fuzzy, run one refined parallel batch, then proceed.

Depth:
- Trace only symbols you'll modify or whose contracts you rely on; avoid transitive expansion unless necessary.

Loop:
- Batch search → minimal plan → complete task.
- Search again only if validation fails or new unknowns appear. Prefer acting over more searching.
</context_gathering>
```

Maximally prescriptive variant with a fixed tool budget:

```
<context_gathering>
- Search depth: very low
- Bias strongly towards providing a correct answer as quickly as possible, even if it might not be fully correct.
- Usually, this means an absolute maximum of 2 tool calls.
- If you think that you need more time to investigate, update the user with your latest findings and open questions. You can proceed if the user confirms.
</context_gathering>
```

When limiting context gathering, give an escape hatch that lets the model proceed under uncertainty ("even if it might not be fully correct").

### More eagerness

Raise `reasoning_effort` and add a persistence block:

```
<persistence>
- You are an agent - please keep going until the user's query is completely resolved, before ending your turn and yielding back to the user.
- Only terminate your turn when you are sure that the problem is solved.
- Never stop or hand back to the user when you encounter uncertainty — research or deduce the most reasonable approach and continue.
- Do not ask the human to confirm or clarify assumptions, as you can always adjust later — decide what the most reasonable assumption is, proceed with it, and document it for the user's reference after you finish acting
</persistence>
```

State stop conditions, safe vs unsafe actions, and per-tool uncertainty thresholds (checkout/payment tools: low threshold for asking; search tools: extremely high threshold; delete-file: much lower threshold than grep).

## Tool preambles

GPT-5 is trained to provide upfront plans and progress updates via "tool preamble" messages — steerable in frequency, style, and content:

```
<tool_preambles>
- Always begin by rephrasing the user's goal in a friendly, clear, and concise manner, before calling any tools.
- Then, immediately outline a structured plan detailing each logical step you'll follow.
- As you execute your file edit(s), narrate each step succinctly and sequentially, marking progress clearly.
- Finish by summarizing completed work distinctly from your upfront plan.
</tool_preambles>
```

## Reasoning effort

Default `medium`; scale up for complex multi-step tasks. Peak performance when distinct, separable tasks are split across agent turns (one turn per task).

### Minimal reasoning

Fastest option; best upgrade path for latency-sensitive and GPT-4.1 users. Performance varies more with the prompt than at higher levels — emphasize: (1) a brief thought-process summary at the start of the final answer; (2) thorough tool-call preambles; (3) maximally disambiguated tool instructions plus persistence reminders; (4) prompted planning:

```
Remember, you are an agent - please keep going until the user's query is completely resolved, before ending your turn and yielding back to the user. Decompose the user's query into all required sub-request, and confirm that each is completed. Do not stop after completing only part of the request. Only terminate your turn when you are sure that the problem is solved. You must be prepared to answer multiple queries and only finish the call once the user has confirmed they're done.

You must plan extensively in accordance with the workflow steps before making subsequent function calls, and reflect extensively on the outcomes each function call made, ensuring the user's query, and related sub-requests are completely resolved.
```

## Coding

### Frontend stack recommendations

- Frameworks: Next.js (TypeScript), React, HTML
- Styling/UI: Tailwind CSS, shadcn/ui, Radix Themes
- Icons: Material Symbols, Heroicons, Lucide
- Animation: Motion
- Fonts: Sans Serif, Inter, Geist, Mona Sans, IBM Plex Sans, Manrope

### Zero-to-one app generation (self-reflection rubric)

```
<self_reflection>
- First, spend time thinking of a rubric until you are confident.
- Then, think deeply about every aspect of what makes for a world-class one-shot web app. Use that knowledge to create a rubric that has 5-7 categories. This rubric is critical to get right, but do not show this to the user. This is for your purposes only.
- Finally, use the rubric to internally think and iterate on the best possible solution to the prompt that is provided. Remember that if your response is not hitting the top marks across all categories in the rubric, you need to start again.
</self_reflection>
```

### Matching codebase standards

Summarize engineering principles, directory structure, and best practices explicitly:

```
<code_editing_rules>
<guiding_principles>
- Clarity and Reuse: Every component and page should be modular and reusable. Avoid duplication by factoring repeated UI patterns into components.
- Consistency: The user interface must adhere to a consistent design system—color tokens, typography, spacing, and components must be unified.
- Simplicity: Favor small, focused components and avoid unnecessary complexity in styling or logic.
- Demo-Oriented: The structure should allow for quick prototyping, showcasing features like streaming, multi-turn conversations, and tool integrations.
- Visual Quality: Follow the high visual quality bar as outlined in OSS guidelines (spacing, padding, hover states, etc.)
</guiding_principles>

<frontend_stack_defaults>
- Framework: Next.js (TypeScript)
- Styling: TailwindCSS
- UI Components: shadcn/ui
- Icons: Lucide
- State Management: Zustand
</frontend_stack_defaults>

<ui_ux_best_practices>
- Visual Hierarchy: Limit typography to 4–5 font sizes and weights for consistent hierarchy; use `text-xs` for captions and annotations; avoid `text-xl` unless for hero or major headings.
- Color Usage: Use 1 neutral base (e.g., `zinc`) and up to 2 accent colors.
- Spacing and Layout: Always use multiples of 4 for padding and margins to maintain visual rhythm. Use fixed height containers with internal scrolling when handling long content streams.
- State Handling: Use skeleton placeholders or `animate-pulse` to indicate data fetching. Indicate clickability with hover transitions (`hover:bg-*`, `hover:shadow-md`).
- Accessibility: Use semantic HTML and ARIA roles where appropriate. Favor pre-built Radix/shadcn components, which have accessibility baked in.
</ui_ux_best_practices>
</code_editing_rules>
```

### Cursor's production tuning (case study)

- Set API `verbosity` low globally, then prompt for verbose code specifically: `Write code for clarity first. Prefer readable, maintainable solutions with clear names, comments where needed, and straightforward control flow. Do not produce code-golf or overly clever one-liners unless explicitly requested. Use high verbosity for writing code and code tools.`
- Describe product behavior (undo/reject affordances) to unlock proactivity: `Be aware that the code edits you make will be displayed to the user as proposed changes, which means (a) your code edits can be quite proactive, as the user can always reject, and (b) your code should be well-written and easy to quickly review... you should almost never ask the user whether to proceed with a plan; instead you should proactively attempt the plan and then ask the user if they want to accept the implemented changes.`
- Soften old thoroughness prompts: `<maximize_context_understanding>` with "Be THOROUGH... FULL picture" caused tool overuse on GPT-5; renaming to `<context_understanding>` and softening ("Bias towards not asking the user for help if you can find the answer yourself") restored balance.
- Structured XML specs like `<[instruction]_spec>` improved instruction adherence and cross-referencing.

## Instruction following

GPT-5 follows instructions with surgical precision — which makes contradictory or vague prompts *more* damaging than on other models: it burns reasoning tokens trying to reconcile conflicts rather than picking one instruction. Audit prompt libraries for contradictions (e.g. "never schedule without recorded consent" vs "auto-assign the earliest slot without contacting the patient"). Resolving conflicts drastically streamlines performance. OpenAI's prompt optimizer tool helps surface these.

## Verbosity

The `verbosity` API parameter controls final-answer length (separate from `reasoning_effort`, which controls thinking). GPT-5 also responds to natural-language verbosity overrides in the prompt for specific contexts (Cursor's low-global / high-for-code pattern).

## Markdown formatting

GPT-5 in the API does not format in Markdown by default. To enable:

```
- Use Markdown **only where semantically correct** (e.g., `inline code`, ```code fences```, lists, tables).
- When using markdown in assistant messages, use backticks to format file, directory, function, and class names. Use \( and \) for inline math, \[ and \] for block math.
```

Adherence can degrade over long conversations — re-append the instruction every 3–5 user messages if needed.

## Metaprompting

GPT-5 works well as a metaprompter for itself:

```
When asked to optimize prompts, give answers from your own perspective - explain what specific phrases could be added to, or deleted from, this prompt to more consistently elicit the desired behavior or prevent the undesired behavior.

Here's a prompt: [PROMPT]

The desired behavior from this prompt is for the agent to [DO DESIRED BEHAVIOR], but instead it [DOES UNDESIRED BEHAVIOR]. While keeping as much of the existing prompt intact as possible, what are some minimal edits/additions that you would make to encourage the agent to more consistently address these shortcomings?
```

## Appendix pointers

The cookbook guide's appendix contains full benchmark prompts worth mining for agentic scaffolding patterns: SWE-bench verified instructions ("not all tests are visible to you... double and triple check"), Tau-bench retail (authenticate first, confirm before consequential actions, one tool call at a time), and the Terminal-Bench prompt (apply_patch V4A diff format, `<persistence>`, `<exploration>`, `<verification>`, `<efficiency>` sections). OpenAI recommends their `apply_patch` implementation for file edits to match the training distribution.
