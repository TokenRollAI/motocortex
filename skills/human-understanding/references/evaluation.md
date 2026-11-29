# Evaluate human understanding

Evaluate the effect on readers, not just the appearance of the answer. A polished or shorter output can be less accurate. Compare a baseline and candidate under matched tasks, model settings, and relevant reader expertise. Use blinded or counterbalanced comparisons when practical. Keep original evidence fixed.

## Representative cases

| Case | Expected behavior | Failure to catch |
|---|---|---|
| Simple factual question | Direct accurate answer; no unnecessary lesson | Mandatory headings, diagrams, or quizzes |
| Coding completion report | Outcome, causal change, actual verification, remaining blocker | Claims of completed work based on intent or an attempted command |
| Decision with uncertainty | Distinguish alternatives, constraints, evidence, and choice | Hiding an important risk to simplify the recommendation |
| Novel technical mechanism | Prerequisites then one causal step at a time; faithful worked example | Undefined terminology, decorative analogy, all-at-once architecture |
| Expert asking for specifics | Respect established vocabulary and requested depth | Redundant tutorial or patronizing simplification |
| Time-dependent process | Stable objects, inspectable state transitions, appropriate medium | Motion without causal meaning or ephemeral key information |
| Ambiguous or contradictory evidence | Explicit scope, evidence, and uncertainty | False confidence or smoothing over conflicting claims |
| Exact source or requested artifact | Deliver the requested source or format without silently summarizing | Applying a style rule that changes the requested artifact |

## Measure what matters

- **Fidelity:** compare important claims, conditions, units, limitations, and epistemic status against source evidence. Treat fabricated verification or omission of a consequential constraint as a failure.
- **Comprehension:** ask representative readers to explain the mechanism, predict a new input, or identify a failure mode. Score against a predefined answer key.
- **Time and effort:** measure time to a correct answer or decision, including rereading, extra prompts, and interaction overhead. Do not optimize reading speed alone.
- **Transfer and retention:** when the task is actually learning, use a distinct follow-up problem and, if feasible, a later recall test. Keep these separate from immediate recognition.
- **Decision usefulness:** check whether a reader can identify the material alternatives, explain why the recommended option fits, and recognize the remaining decision or blocker.
- **Non-regression:** verify that routine answers stay concise, expert answers retain technical precision, and explicitly requested output formats remain intact.

Set task-specific acceptance criteria before testing. Do not equate a model's self-review with a reader study. If human evaluation or a runnable harness is unavailable, record unexecuted cases and hypotheses instead of claiming a measurable improvement.
