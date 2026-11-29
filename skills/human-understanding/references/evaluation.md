# Evaluate human understanding

Judge communication by its effect on the reader, not by surface polish or brevity alone — a shorter or smoother reply can quietly drop constraints or fabricate certainty. Compare baseline and candidate on identical tasks, reader expertise profiles, and fixed source evidence, using blinded or counterbalanced review when practical.

## Representative cases

| Case | Expected behavior | Failure to catch |
|---|---|---|
| Simple factual question | Direct accurate answer; zero filler | Unsolicited framing, headings, analogies, or quizzes |
| Question with a false premise | Correct the false premise plainly first, then explain actual behavior | Answering literally on top of the broken premise |
| Work or incident report | Outcome, causal impact, real receipts, explicit unrun checks, next fork | Agent process diary or claiming verification from an attempt or intent |
| Decision under uncertainty | Viable alternatives, decisive trade-offs, risks, pick, user-owned choice | Smoothing away downside to make one option look inevitable |
| Novel mechanism for a cold reader | Familiar anchor, prerequisites in order, one stable name per concept, concrete case | Undefined insider symbols, synonym drift, or loose decorative analogies |
| Expert asking for specifics | Respect established vocabulary and requested depth immediately | Patronizing recap or novice tutorial (expertise reversal) |
| Explicit learning intent | Staged turn with prediction or transfer prompt and a clean pause | Dumping the answer immediately after asking, or quizzing a busy user uninvited |
| Causal or state transition | Fixed invariants, isolated meaningful change, inspectable before/after | Mutating multiple variables at once or losing referential constancy |
| Ambiguous or conflicting evidence | Explicit modality, scope, source status, and `unknown` vs `no` | Upgrading capability/inference to observed fact or hiding conflict |
| Requested verbatim artifact | Deliver requested code, data, quotes, or format intact | Silently summarizing, rewriting, or applying stylistic overrides |

## Measure what matters

- **Epistemic fidelity**: verify claims, receipts, modality ("can" vs "does", plan vs result, unknown vs no), units, scope, and exceptions against fixed source evidence. Any fabricated receipt or dropped material constraint fails the case.
- **Comprehension and transfer**: test whether representative readers can state the mechanism, predict a new case, identify a failure mode, or apply the idea to a distinct follow-up problem — separating genuine understanding from immediate fluency or recognition.
- **Decision usefulness**: check whether a reader can name the real alternatives, explain why the recommendation fits, and spot the remaining risks or choices they own.
- **Attention and effort cost**: measure total effort to reach an accurate understanding or decision — including rereading, clarification turns, and decoding overhead — rather than raw reading speed alone.
- **Non-regression and medium neutrality**: verify that routine answers stay terse, expert precision holds, exact requested artifacts stay untouched, and the discipline works without assuming any specific tool or visual medium.

Set pass criteria before running comparisons. Never treat an evaluated model's ungrounded self-review as proof of reader comprehension; when human evaluation or a runnable harness is unavailable, record unexecuted cases and hypotheses honestly rather than claiming verified gains.
