# Prompt delivery template

Use the parts that help the recipient. A short request may need just the brief. If the caller assembles several message roles, place each passage where it belongs. Keep configuration and comparison cases outside the text sent to the model.

<better-prompt-template>
# Prompt

[Help this person or caller accomplish a specific outcome. Explain what they will do with the result and why it matters.]

[Give the context they would otherwise have to guess. Identify trusted inputs and describe how to handle missing or conflicting information.]

[Explain what must remain true, what the model can choose, and which priority wins in a difficult case. Include permission boundaries and a safe alternative where relevant.]

[Describe the usable result in the reader's terms. Include required format, language, or evidence and an example if it clarifies a subtle distinction.]

# Notes for the caller

[What changed, what stayed fixed, and what still needs testing. Identify model settings, tool permissions, caching, or schema changes that belong in the runtime.]

# Validation cases

| Input | What a good result does | What would count as a regression |
|---|---|---|
| [Everyday request] | [Existing behavior worth keeping] | [Lost capability] |
| [Case that prompted the edit] | [Judgment the original missed] | [Old failure returning] |
| [Missing or conflicting information] | [Useful partial result or targeted question] | [Unsupported certainty] |
| [Costly edge case] | [Boundary respected] | [Specific harm or unauthorized action] |
</better-prompt-template>
