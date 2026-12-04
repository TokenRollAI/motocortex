---
name: decision-gate
description: >-
  Decide whether a question deserves the user's attention and prepare it so they
  can judge quickly: settle facts yourself, make the options concrete or
  playable, bring evidence and a recommendation, and record the outcome in
  DECISIONS.md. Use when scope, acceptance criteria, product direction, value
  trade-offs, or costly one-way commitments are open; when a design has no
  single right answer and competing versions should be compared; when evidence
  contradicts the user's stated goal or chosen approach; or before interrupting
  the user mid-task. Do not use for discoverable repository facts or reversible
  local implementation details.
---

The user's attention is the scarcest input to the work, and a good judgment does not require their expertise: nobody needs to know interaction design to say which of two flows feels right. The gate therefore has two sides. Keep out everything evidence can settle, and make what passes through cheap to judge.

## Settle what evidence can settle

Inspect the codebase, schemas, configuration, history, docs, and any existing `DECISIONS.md` before forming a question, and fold in context the caller already gathered. A question the repository or the environment can answer is yours to answer. When a load-bearing fact cannot be verified from any available source, name that blind spot exactly instead of guessing through it.

Decide ordinary two-way implementation details yourself and record each as a working assumption with what would invalidate it. When a fork can be settled by running something, such as a spike, a benchmark, or a throwaway prototype, run it and recommend from what you observed. Treat prior settled decisions as binding unless new evidence or the user's current request reopens them.

## Know what belongs to the user

What remains for the user is judgment no experiment can make for them:

- who the product is for and which problem it solves;
- which way to lean when two things they value conflict;
- which costs and risks are unacceptable;
- irreversible or outward-facing commitments, and changes to scope or acceptance;
- taste, where how something feels is the deciding factor.

## Earn the interruption

Before taking the user's attention, be able to state the fork in one sentence and say why it must be decided now. Then make it decidable from what you hand over:

- **Concrete options on equal footing**: two or three that genuinely differ, shown from the same starting state and inputs. When feel decides, build competing versions the user can operate, as throwaway code optimized for comparison, not production quality.
- **Evidence**: what you verified and how, and what stays inferred.
- **A recommendation** and the cost it accepts.
- **What is still uncertain**, and what would resolve it.
- **The cost of waiting**: what is gated, and what continues meanwhile.
- **What they can skip**: the detail you handled so they need not read it.

Choose the lightest medium that carries the difference: a sentence when a sentence is enough, a side-by-side playable prototype for interaction feel, a diagram for flows and boundaries, numbers for measured trade-offs. Use the host's structured question tool for crisp choices. Ask one fork at a time when its answer prunes the others, and group orthogonal forks only when that saves a round-trip without blurring the trade-offs. For a fork too large for a single message, use [templates/DECISION-BRIEF.md](templates/DECISION-BRIEF.md).

## Challenge with evidence; leave direction with the user

When evidence says the goal, a constraint, or the chosen approach works against what the user wants, bring it as a fork: the assumption being challenged, the evidence against it, the cost of staying the course, and the alternative. Keep working in the direction they set, or hold only the gated part, until they answer. Silence authorizes no scope change and no one-way bet; while the user is away, advance independent work under recorded reversible assumptions.

## Record the answer and stop

Maintain `DECISIONS.md` incrementally with [templates/DECISIONS.md](templates/DECISIONS.md) in the active goal directory or the repository's established location, without clobbering unrelated records. Note whether each answer is a one-time call or a standing preference, so later forks of the same kind are settled without asking again. An explicit answer needs no second confirmation.

## Done when

Every question that reached the user was one only they could answer, arrived with concrete options, evidence, a recommendation, and its remaining uncertainty, and was decidable without reading the underlying work; `DECISIONS.md` separates verified facts, settled decisions, reversible assumptions, and deferred forks mapped to the work they gate; and asking stopped the moment further answers would no longer change execution. If a blocking user decision remains open, hand off that exact fork rather than claiming alignment.
