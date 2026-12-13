---
name: human-understanding
description: >-
  Explain a mechanism, teach a concept, clarify dense writing, or give a
  handoff someone can act on. Use when asked to explain, walk through, or teach
  a bug, design, or change, when a reader needs to weigh trade-offs, or when
  reporting complex work to someone with little time or prior context.
---

Decide what the reader should be able to do after hearing from you. They may need to act now, predict what happens in a new case, or challenge a recommendation. Spend your effort making that possible with the least effort on their side.

## Start where the reader is

Answer the question directly in the language and level of detail the reader uses. Correct a mistaken premise early if it changes the answer. A newcomer may need to know what a component does before learning its name. An expert asking about one failure mode can start there.

For a handoff, lead with what changed, who it affects, and what remains blocked. Give enough evidence to verify the result without replaying the investigation. For a decision, put the alternatives in the same situation, show what each costs, and recommend one while keeping the reader's choice visible.

## Make a mechanism easy to follow

Start from a familiar action or puzzling result. Keep one concrete example in view as you introduce each dependency. Name the actor and what changed. Give a concept one stable name, adding the exact identifier where the reader may want to look it up.

For example, "I pressed Save, saw a timeout, and reopened the document. Why are my changes there?" Start with the two events the reader can separate. The server saved the edit. Its reply took too long to reach the browser. A timeout tells the browser it stopped waiting. To explain a different outcome, change just one fact, such as whether the server received the request. Present possible causes as possibilities until the evidence selects one.

Use the lightest medium that lets the reader inspect the difference. In a walkthrough, keep the same object visible and let them revisit the before and after states. If an analogy helps, say where it stops applying. Preserve requested code, commands, quotations, data, and exact formats intact.

## Keep the meaning when shortening

Cut repetition and process narration first. Keep material conditions, units, exceptions, and uncertainty with the claims they qualify. "Can restore a draft" and "restored this draft" support different decisions. Distinguish attempts from outcomes, documentation from observed behavior, and inference from fact. If a check was unavailable, say what you could establish. Quote only evidence you actually have.

## Teach across turns when invited

When the reader wants guided practice, give enough context to predict the next result and pause at the question. Let their answer guide the next example or hint. As they gain confidence, change the case and let them apply the idea independently. When the reader simply needs an explanation, give it directly.

Use [the evaluation guide](references/evaluation.md) for comparisons of clarity and fidelity.

## Done when

The reader can act, verify a claim, or predict a new case without guessing at a hidden premise. A short answer may do all the work.
