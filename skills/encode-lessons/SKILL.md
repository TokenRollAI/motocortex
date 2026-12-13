---
name: encode-lessons
description: >-
  Apply corrections and prevent recurring mistakes. Use when the user rejects
  or revises work, repeats an instruction, states a lasting preference, or when
  repeated failures or a retrospective suggest a change to project structure,
  checks, tests, or guidance.
---

Fix the result in front of the user. Then consider what would help someone working tomorrow, without this conversation, get the same judgment right.

## Work out how far the lesson travels

"This button is too loud" might be about one screen. If the user explains that saturated color is reserved for urgent states throughout the product, the wider lesson is about where attention belongs. Preserve that reason so a future designer can apply it to a badge as well as a button.

Use the user's wording, repeated examples, and the scope of the cause to distinguish a one-off correction from a standing preference or a recurring structural problem. Apply one-off feedback locally. If extending it would affect other work and the intended reach is genuinely unclear, ask about that difference while continuing the current fix.

## Put the lesson where the next mistake would happen

Prefer to remove the cause. If two copies of a schema drift, one authoritative source may solve the problem entirely. Where a mistake is still possible, choose the strongest practical protection. Types, lint rules, hooks, or CI can reject an invalid change with a useful message. A regression test can capture behavior that depends on several moving parts.

For judgment that needs context, write a short explanation where future work will encounter it. Include when it applies, why it matters, and what to do. If the same mistake recurs despite written guidance, investigate what made the wrong action easier and strengthen the protection there.

Proceed with reversible project-local fixes within scope. Changes to shared instructions, user configuration, CI gates, or published skills need approval covering that change. Where it is missing, present the proposed diff and wait before applying it. Keep private details and secrets out of durable records.

## Check that the lesson works

Replay the original failure against a new check, then show the corrected case passes. For a written preference, compare a case where it applies with one where it would overreach. Keep [the rule table](templates/RULE-TABLE.md) in the project instructions when maintaining a durable record. Retire guidance once the structure prevents the mistake.

## Done when

The current issue is fixed. Any lasting change has evidence for its scope, appropriate authorization, and a demonstrated way to prevent or detect the repeat. A one-time correction leaves no standing obligation.
