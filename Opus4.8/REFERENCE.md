# Prompting Claude Opus 4.8

Model ID: `claude-opus-4-8`.

Source: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-4-8
General techniques for all models: see `../shared/claude-prompting-best-practices.md`.

Claude Opus 4.8 has particular strengths in long-horizon agentic work, knowledge work, vision, and memory tasks. It performs well out of the box on existing Claude Opus 4.7 prompts.

## API notes (migrating from Opus 4.7)

- Sampling parameters (`temperature`/`top_p`/`top_k`) removed (400); adaptive thinking only (`budget_tokens` 400s); no last-assistant-turn prefill.
- Thinking is **off unless** you explicitly set `thinking: {type: "adaptive"}`.
- 1M context window default; mid-conversation `{"role": "system"}` messages supported (no beta header).
- Handle `stop_reason: "refusal"` with `stop_details`.

## Response length and verbosity

Opus 4.8 calibrates response length to task complexity — shorter on simple lookups, much longer on open-ended analysis. To decrease verbosity:

```
Provide concise, focused responses. Skip non-essential context, and keep examples minimal.
```

Positive examples showing the right level of concision beat negative instructions.

## Calibrating effort and thinking depth

Start with `xhigh` effort for coding and agentic use cases; a minimum of `high` for intelligence-sensitive work. Effort matters more on this model than any prior Opus — experiment actively.

| Level | Use |
|---|---|
| `max` | Intelligence-demanding tasks; can show diminishing returns and overthinking — test first |
| `xhigh` | Best setting for most coding and agentic use cases |
| `high` | Balances token usage and intelligence; the minimum for intelligence-sensitive work |
| `medium` | Cost-sensitive use cases trading off intelligence |
| `low` | Short, scoped, latency-sensitive tasks that aren't intelligence-sensitive |

Opus 4.8 respects effort levels strictly, especially at the low end — at `low`/`medium` it scopes work to what was asked. If you see shallow reasoning on complex problems, raise effort rather than prompting around it. If effort must stay `low` for latency:

```
This task involves multistep reasoning. Think carefully through the problem before responding.
```

If the model thinks more often than you'd like (large/complex system prompts can cause this):

```
Thinking adds latency and should only be used when it will meaningfully improve answer quality — typically for problems that require multistep reasoning. When in doubt, respond directly.
```

At `max`/`xhigh` effort, set a large `max_tokens` (start at 64k) so the model has room to think and act across subagents and tool calls.

## Tool use triggering

Opus 4.8 favors reasoning over tool calls — better results in most cases, but if you want more tool use: raise effort (`high`/`xhigh` show substantially more tool usage in agentic search and coding), and explicitly instruct when and how to use each tool (e.g. if web search is under-used, describe why and how it should be called).

## User-facing progress updates

Opus 4.8 provides regular, higher-quality interim updates by default. Remove scaffolding that forces status messages ("After every 3 tool calls, summarize progress"). If updates aren't calibrated to your use case, describe what they should look like and give examples.

## More literal instruction following

Opus 4.8 interprets prompts literally, especially at lower effort. It won't silently generalize an instruction or infer unasked requests. State scope explicitly when an instruction should apply broadly: "Apply this formatting to every section, not just the first one."

## Tone and writing style

Direct, opinionated style with minimal validation-forward phrasing and sparing emoji. For a warmer voice:

```
Use a warm, collaborative tone. Acknowledge the user's framing before answering.
```

## Controlling subagent spawning

Opus 4.8 spawns fewer subagents by default — steerable with explicit guidance:

```
Do not spawn a subagent for work you can complete directly in a single response (e.g. refactoring a function you can already see).

Spawn multiple subagents in the same turn when fanning out across items or reading multiple files.
```

## Design and frontend defaults

Opus 4.8 has a persistent default house style: warm cream/off-white backgrounds (~`#F4F1EA`), serif display type (Georgia, Fraunces, Playfair), italic word-accents, terracotta/amber accent. Good for editorial/hospitality/portfolio briefs; wrong for dashboards, dev tools, fintech, healthcare, enterprise apps — and it appears in slide decks as well as web UIs.

Generic instructions ("don't use cream") shift it to a different fixed palette rather than producing variety. Two reliable approaches:

1. **Specify a concrete alternative** — exact hex values, typefaces, layout constraints; the model follows explicit specs precisely.
2. **Have the model propose options before building** (also the replacement for `temperature`-driven variety):

```
Before building, propose 4 distinct visual directions tailored to this brief (each as: bg hex / accent hex / typeface — one-line rationale). Ask the user to pick one, then implement only that direction.
```

Opus 4.8 needs less anti-slop prompting than prior models; this short snippet suffices:

```
<frontend_aesthetics>
NEVER use generic AI-generated aesthetics like overused font families (Inter, Roboto, Arial, system fonts), cliched color schemes (particularly purple gradients on white or dark backgrounds), predictable layouts and component patterns, and cookie-cutter design that lacks context-specific character. Use unique fonts, cohesive colors and themes, and animations for effects and micro-interactions.
</frontend_aesthetics>
```

## Interactive coding products

Opus 4.8 uses more tokens in interactive multi-turn settings (it reasons more after user turns) than in single-turn autonomous runs. To maximize performance and token efficiency: use `xhigh` or `high` effort, add autonomous features (auto mode), reduce required user interactions, and specify task/intent/constraints upfront in the first turn. Ambiguous prompts revealed progressively over turns reduce token efficiency and sometimes performance.

## Code review harnesses

Opus 4.8 is meaningfully better at finding bugs (higher recall and precision), but harnesses tuned for earlier models may show *lower* measured recall: with "only report high-severity" / "be conservative" / "don't nitpick" instructions, it investigates just as thoroughly but declines to report findings below the stated bar. Recommended language:

```
Report every issue you find, including ones you are uncertain about or consider low-severity. Do not filter for importance or confidence at this stage - a separate verification step will do that. Your goal here is coverage: it is better to surface a finding that later gets filtered out than to silently drop a real bug. For each finding, include your confidence level and an estimated severity so a downstream filter can rank them.
```

Works even without an actual second step. For single-pass self-filtering, be concrete about the bar: "report any bugs that could cause incorrect behavior, a test failure, or a misleading result; only omit nits like pure style or naming preferences." Validate recall/F1 against a subset of your evals.

## Computer use

Works up to 2576px / 3.75MP. 1080p screenshots balance performance and cost; 720p or 1366×768 for cost-sensitive workloads. Experiment with effort settings too.
