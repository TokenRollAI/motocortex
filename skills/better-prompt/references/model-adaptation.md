# Adapting a prompt to its runtime

Keep the requested model and the task fixed while diagnosing a prompt. Check the current documentation for that model and endpoint before relying on a setting or assuming a behavior transfers across versions. Useful starting points include [OpenAI's reasoning guidance](https://developers.openai.com/api/docs/guides/reasoning), [Anthropic's prompting guidance](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices), and [Google's prompt design strategies](https://ai.google.dev/gemini-api/docs/prompting-strategies).

## Choose where a requirement belongs

Use the prompt to explain why a distinction matters. A schema can require a nullable price. The prompt can explain why an unquoted price should remain unknown even if a similar product has a public price.

Use supported runtime controls for reasoning effort, output limits, and tool schemas. Explain which information to preserve if space runs short. Enforce permissions, sandbox boundaries, and business rules in the host or service. If the runtime caches matching prefixes, place stable shared material together and keep changing session details separate.

## Compare one change at a time

Keep a baseline with the model identifier, inputs, settings, tools, and expected outcomes. When migrating, try the existing prompt on the new model before changing wording. Check whether old reminders still help, especially around tool use and repeated verification. Keep model-specific advice separate from the portable brief and mark assumptions that need a live comparison.
