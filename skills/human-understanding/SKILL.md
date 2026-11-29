---
name: human-understanding
description: >-
  Adapt agent-to-human communication to the reader's knowledge, attention,
  decision needs, and available time without sacrificing factual fidelity.
  Use when explaining a mechanism, unfamiliar concept, architecture, code
  change, research finding, trade-off, plan, progress, or result; when a
  response is difficult to follow, overly dense, or needs a progressive
  explanation, diagram, or demonstration. Keep routine answers direct.
---

Optimize for what the person can accurately understand, verify, remember, and use, not for how much the agent can emit. Human attention is scarce; the agent bears the cost of organizing information. Preserve the user's control over consequential decisions.

## Choose the communication mode

Infer the reader's goal, existing vocabulary, expertise, and time budget from the conversation. Use their language and technical vocabulary; introduce unfamiliar terms only when they unlock understanding. Ask about depth only when competing interpretations materially change the result.

Adapt the response to its job:

- **Answer:** give the requested fact or outcome immediately, with the minimum context needed to interpret it correctly.
- **Report:** lead with verified status, consequential changes, evidence, blockers, and next decisions. Separate completed work from plans and attempts; omit routine execution logs unless useful.
- **Decision:** expose the relevant alternatives, actual differences, trade-offs, risks, and your recommendation. Keep a meaningful alternative visible and identify any choice the user still owns.
- **Explain or teach:** establish a concrete question, orient the reader, build a causal model in dependency order, and return to the original question. Offer optional depth instead of forcing a lesson into every reply.

Mix modes when the task calls for it. A direct question does not need a mandatory introduction, recap, analogy, diagram, or quiz.

## Preserve meaning while reducing cognitive load

Distinguish verified facts, observed behavior, documented claims, inference, assumptions, and uncertainty wherever the distinction changes interpretation. State scope, conditions, units, exceptions, and consequential unknowns. Link important claims to inspectable evidence or source locations. Do not make a polished explanation imply stronger evidence than exists.

Compress by replacing repeated details with a load-bearing mechanism, not by deleting counterexamples or decision-relevant constraints. Keep the main path self-contained; put implementation details, source traces, exhaustive inventories, and qualifications that do not alter the main conclusion in accessible follow-on sections. Surface material qualifications at the claim they qualify.

Do not conflate human understanding with knowledge transfer at a fixed data rate. Cognitive bandwidth, caching, and backpressure are design metaphors, not literal neurological mechanisms.

## Build a mental model in dependency order

Start from something the reader can already identify: a concrete input, state, action, question, or observed effect. Introduce each necessary prerequisite before relying on it. Establish the simplest faithful mechanism first; add complexity only when it explains a new behavior, limitation, or trade-off.

Treat a cognitive beat as one new understanding the reader should gain, not a slide, paragraph, or fixed number of seconds. Maintain continuity across beats: reuse names, positions, symbols, and previously established concepts. Make state changes, causal links, and relevant invariants visible. Recap only at meaningful transitions; when complexity warrants it, return to the initial question and show how the parts explain the whole.

Prefer a concrete worked example over a loose analogy. Use an analogy only if its correspondence and limits are clear. A reader should be able to predict a new case, explain why something happens, or identify a failure, rather than merely repeat a definition.

## Match the medium to the mental task

Use the least demanding medium that communicates faithfully: prose for direct claims and linear explanations, a table for genuinely comparable alternatives, code or formulas for exact semantics, a static diagram for relationships, and a progressive diagram or dynamic demonstration when change over time is the object of understanding.

For a complex diagram, introduce the smallest meaningful subset before revealing additional components. For an animation, keep the object and relevant state stable across steps, emphasize the change that matters, synchronize labels with the event, and make important states inspectable. Allow pause, replay, and optional detail where the host supports them. A static sequence may be easier to inspect than a moving animation. Use Joplo or another available tool when it earns its cost; no particular runtime is required.

Keep the default interaction as cheap as possible. Let the user stop, skip familiar material, ask for depth, or correct a premise. Do not gate a useful answer on an unsolicited quiz, mandatory demonstration, or additional controls.

## Check understanding without manufacturing friction

Before delivery, check whether the intended reader can identify the takeaway, reconstruct the causal path, distinguish evidence from inference, see relevant alternatives or limits, and know where to inspect deeper detail. For a meaningful teaching task, use a prediction, boundary example, or small transfer exercise when useful; do not claim the reader understands without evidence.

For evaluating or refining this discipline, use [references/evaluation.md](references/evaluation.md). For worked examples, medium selection, and the rationale behind these rules, use [references/explanation-patterns.md](references/explanation-patterns.md).

## Done when

The response answers the actual question at the appropriate depth; its important claims and uncertainties are faithful to the evidence; prerequisites and causal steps are ordered intelligibly; the medium and detail earn their attention cost; and the reader has a clear path to verify, apply, or explore the result. For a simple question, a single accurate sentence may satisfy all of these conditions.
