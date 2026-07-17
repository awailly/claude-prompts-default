# Prompting Claude Sonnet 5

Model ID: `claude-sonnet-5`.

Source: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5
General techniques for all models: see `../shared/claude-prompting-best-practices.md`.

Claude Sonnet 5 has particular strengths in coding and agentic tasks. It performs well out of the box on existing Claude Sonnet 4.6 prompts.

## API notes (migrating from Sonnet 4.6)

- Adaptive thinking is **on by default** (requests without a `thinking` field run adaptive — a change from 4.6). Disable with `thinking: {type: "disabled"}`.
- Manual extended thinking (`budget_tokens`) removed (400); non-default `temperature`/`top_p`/`top_k` rejected (400).
- New tokenizer: ~30% more tokens for the same text — revisit `max_tokens` limits tuned for Sonnet 4.6.

## Response length and verbosity

Sonnet 5 calibrates response length to task complexity. To decrease verbosity:

```
Provide concise, focused responses. Skip non-essential context, and keep examples minimal.
```

Positive examples of the right concision beat negative instructions.

## Calibrating effort and thinking depth

Effort defaults to `high` (same as Sonnet 4.6). Raise to `xhigh` for the hardest coding and agentic tasks.

| Level | Use |
|---|---|
| `max` | Absolute maximum capability, no token-spend constraints |
| `xhigh` | Recommended for the hardest coding and agentic use cases |
| `high` | The default; balances token usage and intelligence |
| `medium` | Cost-sensitive use cases trading off intelligence |
| `low` | Short, scoped, latency-sensitive, non-intelligence-sensitive tasks |

Rough cross-model mapping: Sonnet 5 at `medium` ≈ Sonnet 4.6 at `high`; Sonnet 5 at `high` ≈ Sonnet 4.6 at `max`. When benchmarking, match by observed thinking length, not effort name.

Sonnet 5 respects effort strictly, especially at the low end — at `low`/`medium` it scopes work to what was asked. If you see shallow reasoning on complex problems, raise effort rather than prompting around it. If effort must stay `low`:

```
This task involves multistep reasoning. Think carefully through the problem before responding.
```

If previously running Sonnet 4.6 with thinking off, try thinking on with lower effort instead of `disabled`. If the model emits thinking more often than you'd like:

```
Thinking adds latency and should only be used when it will meaningfully improve answer quality, typically for problems that require multistep reasoning. When in doubt, respond directly.
```

At `high`/`xhigh`/`max`, leave headroom in `max_tokens` — adaptive thinking can use a large share of the budget; a tight budget yields mostly-thinking output truncated with `stop_reason: "max_tokens"`. Remember the ~30% tokenizer increase when reusing 4.6-tuned limits.

## Tool use triggering

Sonnet 5 is more agentic than 4.6 by default — reaches for tools and self-verification loops more readily. With thinking **disabled** it is less likely to reach for tools or search; add an explicit nudge if you rely on tool calls with thinking off. `high`/`xhigh` effort shows substantially more tool usage. For under-used tools, explicitly describe when and how to use them.

## User-facing progress updates

Regular, higher-quality updates by default — try removing scaffolding that forces interim status messages. If updates aren't calibrated to your use case, describe what they should look like and give examples.

## More literal instruction following

Sonnet 5 interprets prompts literally, especially at lower effort. It won't silently generalize instructions or infer unasked requests. State scope explicitly: "Apply this formatting to every section, not just the first one."

## Tone and writing style

Prose style may shift from 4.6 — re-evaluate style prompts against the new baseline. For a warmer voice:

```
Use a warm, collaborative tone. Acknowledge the user's framing before answering.
```

`temperature`-driven stylistic variety is no longer available (400 on non-default values) — steer tone and variety via system-prompt instructions instead.

## Design and frontend defaults

Sonnet 5 may settle into a consistent default visual style on open-ended briefs. Generic instructions ("don't use that color") shift it to a different fixed palette rather than producing variety. Two reliable approaches:

1. **Specify a concrete alternative** — full explicit spec (palette hexes, typography, layout, spacing, motion); the model follows explicit specs precisely.
2. **Have the model propose options before building** (the recommended substitute for `temperature`-driven variety):

```
Before building, propose 4 distinct visual directions tailored to this brief (each as: bg hex / accent hex / typeface, plus a one-line rationale). Ask the user to pick one, then implement only that direction.
```

Anti-slop snippet:

```
<frontend_aesthetics>
NEVER use generic AI-generated aesthetics like overused font families (Inter, Roboto, Arial, system fonts), cliched color schemes (particularly purple gradients on white or dark backgrounds), predictable layouts and component patterns, and cookie-cutter design that lacks context-specific character. Use unique fonts, cohesive colors and themes, and animations for effects and micro-interactions.
</frontend_aesthetics>
```

## Interactive coding products

To maximize performance and token efficiency: use `xhigh`/`high` effort, add autonomous features (auto mode), reduce required user interactions, and specify task/intent/constraints upfront in the first turn. Ambiguous prompts revealed progressively over turns reduce token efficiency and sometimes performance.

## Code review harnesses

Harnesses tuned for earlier models may show lower recall — a harness effect, not a regression. With "only report high-severity" / "be conservative" instructions, Sonnet 5 investigates just as thoroughly but declines to report findings below the stated bar. Recommended language:

```
Report every issue you find, including ones you are uncertain about or consider low-severity. Do not filter for importance or confidence at this stage - a separate verification step will do that. Your goal here is coverage: it is better to surface a finding that later gets filtered out than to silently drop a real bug. For each finding, include your confidence level and an estimated severity so a downstream filter can rank them.
```

For single-pass self-filtering, define the bar concretely: "report any bugs that could cause incorrect behavior, a test failure, or a misleading result; only omit nits like pure style or naming preferences." Validate recall/F1 against a subset of your evals.

## Computer use

Supports the `computer_20251124` tool version, up to 2576px / 3.75MP. 1080p screenshots balance performance and cost; 720p or 1366×768 for cost-sensitive workloads. Experiment with effort settings too.
