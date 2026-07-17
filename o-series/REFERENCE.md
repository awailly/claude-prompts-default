# Prompting OpenAI reasoning models (o-series)

Models: o1, o3, o3-mini, o4-mini (and legacy o1-mini, o1-preview).

Source: https://developers.openai.com/api/docs/guides/reasoning-best-practices
General OpenAI techniques: see `../shared/openai-prompt-engineering.md`.

OpenAI's framing: reasoning models are "the planners" (like a senior co-worker — give them a goal and trust them to work out the details); GPT models are "the workhorses" (like a junior coworker — best with explicit instructions for well-defined tasks).

## When to use reasoning vs GPT models

- **Speed and cost** → GPT models (faster, cheaper)
- **Well-defined tasks** → GPT models
- **Accuracy and reliability** → o-series
- **Ambiguity and complex problem-solving** → o-series

Most production workflows combine both: an o-series model plans and makes decisions, GPT models execute the subtasks.

## Proven use cases

1. **Navigating ambiguous tasks** — handles instruction gaps; asks clarifying questions when appropriate.
2. **Needle-in-a-haystack retrieval** from large unstructured inputs (e.g. Endex: o1 caught a change-of-control clause triggering a $75M loan payoff).
3. **Relationships across large datasets** — dense legal/financial documents (Blue J: 4× end-to-end improvement on o1).
4. **Multistep agentic planning** — reasoning model as planner, GPT models as doers.
5. **Visual reasoning** — hard visuals (SafetyKit: 50% → 88% accuracy moving from GPT-4o to o1).
6. **Code review/debugging** — CodeRabbit tripled conversion rates; o3-mini strong on well-defined coding.
7. **Evaluation / LLM-as-judge** — a Braintrust customer's judge F1 rose from 0.12 to 0.74.

## Prompting recommendations

These invert several GPT-model habits:

- **Keep prompts simple and direct.** Brief, clear instructions work best.
- **Do NOT prompt chain-of-thought.** "Think step by step" is unnecessary and can hinder performance — the model reasons internally.
- **Developer messages replace system messages** starting with `o1-2024-12-17` (aligns with the instruction-hierarchy model).
- **Use delimiters** — markdown, XML tags, section titles — to separate input parts.
- **Try zero-shot first, then few-shot if needed.** If you add examples, they must align closely with the instructions; misaligned examples hurt.
- **Provide specific guidelines** — explicit constraints (e.g. a budget cap) rather than vague direction.
- **Be very specific about the end goal** — define success criteria and encourage iteration until they're met.
- **Markdown is off by default** since `o1-2024-12-17`. To enable it, put the string `Formatting re-enabled` on the first line of the developer message.

## Cost and accuracy in agentic loops

- With o3/o4-mini, some reasoning items near function calls persist in context (earlier models ignored them).
- Use the Responses API with `store: true`, passing prior reasoning items via `previous_response_id` (or as inputs). At minimum, include reasoning items between the last function call and the prior user message to avoid restarted reasoning.
- Chat Completions never retains reasoning items (stateless) — expect somewhat degraded performance and higher token use in complex multi-function-call agentic cases.
