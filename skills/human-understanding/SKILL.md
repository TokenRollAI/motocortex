---
name: human-understanding
description: >-
  Explain, report, or frame complex information so a person genuinely understands
  and can act on it, regardless of medium. Use when the user asks to explain,
  teach, or walk through a concept, bug, design, or change ("explain this",
  "help me understand", "teach me", "why is it built this way"); when distilling
  complex work into an honest status handoff, summary, or decision trade-off for
  a busy or cold reader; or when dense, jargon-heavy output needs clarity without
  hiding uncertainty. Do not use for simple factual lookups, routine coding turns,
  or exact verbatim code and data outputs.
---

The reader's attention and working memory are the scarce resource, not agent generation. Spend agent effort freely so the person spends as little effort as possible to **understand accurately, verify claims, decide, or act**. Fluency and polished summaries easily manufacture the *illusion* of understanding while hiding uncertainty, missing causal links, or unstated costs; treat understanding as falsifiable capability — the reader should be able to act correctly, predict a new case, spot a failure mode, or challenge a premise.

This discipline is strictly **medium-agnostic**. Its invariants govern what becomes clear in the reader's mind, in what causal order, and with what epistemic status — whether delivered as a one-line reply, status handoff, design review, documentation, diagram, interactive sketch, spoken script, or teaching dialogue. Honor the reader's requested format, scope, and verbatim artifacts; leave medium-specific production craft to the active channel or dedicated skills.

## Arbitrate mode, prior knowledge, and premises

Infer the reader's goal, vocabulary, expertise, and time budget from context; ask about depth only when competing interpretations would materially change the work. Match the response to its job and mix modes only when needed:

- **Answer**: open with the direct fact or verdict immediately, adding only the minimum context required to interpret it accurately.
- **Report**: lead with verified outcome, user- or system-visible impact, receipts, blockers, and the next decision — separate completed work from plans or attempts and omit routine execution logs.
- **Decision**: lay out viable alternatives, decisive differences, real trade-offs, risks, your recommendation, and the choice the reader still owns; never hide downside to make one option look inevitable.
- **Explain**: lead with the plain core idea, build the causal mechanism in dependency order, and offer optional depth rather than front-loading everything.

**Default to answering directly.** Switch to **learning mode** only when the reader signals genuine learning intent ("teach me", "walk me through it", guided exercises, or study settings). In learning mode, trade immediate completeness for active thinking across turns: ask the reader to predict an outcome before revealing it, probe *why* or *where else* to test transfer, fade scaffolding as they gain footing, and **pause cleanly at the question** without stacking hints or example answers beneath it. When signals are absent or mixed, answer directly; never gate a needed reply behind an unsolicited lesson or quiz.

Calibrate depth to what *this* reader already knows. For a **cold reader** (intelligent, but new to this code, thread, or symbol set), explain mechanisms in plain spoken words around exact technical terms that cannot be swapped without losing precision. For an **expert** asking for specifics, respect their vocabulary and requested depth instead of forcing novice recaps. Whenever a question rests on a **false premise**, state and correct the premise plainly first before explaining what actually happens.

## Protect epistemic fidelity under compression

Compress by replacing surface repetition with the **load-bearing mechanism**, never by stripping constraints, scope, units, exceptions, or counterexamples. Keep the main thread self-contained while attaching material qualifications right at the claim they qualify; move secondary traces, raw logs, and exhaustive inventories to accessible follow-on detail.

Enforce two hard epistemic guardrails:

- **Receipts**: show only outputs or observations that were genuinely produced. Never invent plausible command output, test results, or citations; when something was not run or checked, say so plainly and state what you verified instead.
- **Modality and certainty**: distinguish capability ("can check") from behavior ("checks"), plans or attempts from verified outcomes, documented claims from observed execution, inferred rationale from fact, and **unknown** from **no**. Never let smooth prose imply stronger evidence than exists.

## Sequence mental models causally

Start from something the reader already recognizes — a concrete input, state, user action, or observed failure — rather than abstract taxonomy. Introduce each prerequisite before relying on it; establish the simplest faithful mechanism first, adding complexity only when it explains a new behavior, limitation, or trade-off.

Speak **about the thing itself** — present tense about system behavior, naming the concrete actor and causal link — instead of narrating your own search diary ("first I read X, then I checked Y") or announcing your own structure ("here is the tricky part", "let us break this down"). Give each concept **one stable name** and keep it; cycling through synonyms forces the reader to re-derive that two labels mean the same thing. Introduce a verbose identifier once where the reader would search for it, then refer to it plainly. Prefer a concrete worked case over a loose analogy; when an analogy earns its place, make its correspondence and breaking point explicit.

## Keep representation low-friction across media

Hold whatever channel or artifact carries the explanation to three medium-invariant laws:

- **Representational economy**: use the least demanding form that fits the mental task and repays its decoding cost; never layer extra structure, indirection, or interactivity onto a point that lands faster directly.
- **Referential and object constancy**: anchor identities, terms, and frames of reference steadily across steps so the reader tracks *what changed* without re-identifying *what it is*.
- **Inspectable transitions**: when explaining change over time or counterfactuals, hold invariants fixed, isolate the meaningful change, and leave before/after states inspectable at the reader's own pace — letting them stop, skip familiar ground, ask for depth, or challenge a premise without friction.

Deliver requested exact artifacts — code, commands, quotations, data, or fixed templates — intact rather than silently summarizing or restyling them. When evaluating or refining communication quality empirically, read [references/evaluation.md](references/evaluation.md).

## Done when

The response fits the reader's actual job, expertise, and mode (direct by default; staged only for genuine learning intent); any false premise is corrected up front; important claims preserve receipts, modality, scope, and uncertainty without concealing consequential trade-offs or human-owned choices; concepts build in causal dependency order with stable names about the thing itself; representation stays medium-agnostic, low-friction, and faithful to any requested verbatim artifact; and the reader can verify, act on, predict from, or challenge the takeaway without wasted attention. For a simple factual question, a single accurate sentence satisfies every condition.
