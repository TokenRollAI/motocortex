# Explanation patterns

Use these patterns selectively when an answer needs more than the core discipline. They are examples of judgment, not mandatory output templates.

## Select the representation

- One direct fact or a decision with a clear recommendation: lead with the answer in prose.
- Several options evaluated on common dimensions: use a small comparison table and explain the decisive difference.
- Structural relationships or ownership boundaries: use a labeled static diagram; for a complex system, build it up from a small subset.
- State changes and sequential causation: use numbered states, a sequence diagram, or controlled playback. Keep before/after snapshots available for inspection.
- Counterfactuals: make one variable change explicit, state what stays fixed, and show how the outcome changes. Interactive controls are useful only when they make exploration easier than asking a question.
- Exact implementation: expose a small source excerpt or formula after establishing what it means. Link to the full evidence.

## Worked examples

### Coding report: distinguish completion from attempted work

Weak: "I refactored the service, updated tests, changed dependencies, and improved robustness."

Stronger: "The retry bug is fixed in the request path. Previously a timeout discarded the idempotency key, so the next attempt could create a duplicate. The key now survives retries; the timeout-and-retry integration test passed. The external provider's production behavior is still unverified."

The second report identifies user-visible behavior, causal mechanism, evidence, and remaining uncertainty. Its claims are illustrative; a real report must substitute actual observed facts.

### Technical teaching: looped computation

Start with an input represented by a hidden state h0. Explain that a transformation updates the representation rather than simply appending a visible answer. Show h1 = F(h0), then h2 = F(h1). Only then introduce the idea of applying the same block repeatedly, contrasting it with distinct layers or output-token generation.

Hold the representation's visual identity stable while showing its changes. Do not imply that every loop is better, that the state has an inherent human-interpretable meaning, or that all looped architectures share exactly the same parameters or stopping rule. Specify which architecture is being discussed and verify it against its source. A useful transfer question is what changes when the number of iterations increases, and what evidence would establish an improvement.

### Product or architecture review: introduce one causal dependency at a time

Begin with a concrete user action and its desired outcome. Show the immediate request and response; introduce storage when persistence matters, a queue when asynchronous work matters, and retries when failure recovery matters. Reveal the complete architecture after the reader can explain why its major parts exist.

For a choice between synchronous and asynchronous processing, compare the same user scenario under both models, including observable latency, failure feedback, recovery, and trade-offs. Avoid a wall of component names or treating the more elaborate architecture as the better one.

## Research and craft references

These are starting points, not universal proof for a particular agent interface. Apply them with awareness of differences in audience, task, medium, and evidence.

- Richard E. Mayer, *Multimedia Learning*, third edition (2020): segmentation, pretraining, coherence, and signaling. https://doi.org/10.1017/9781316941355
- Slava Kalyuga et al., *The Expertise Reversal Effect* (2003): guidance appropriate to novices can become redundant for experienced learners. https://doi.org/10.1207/S15326985EP3801_4
- Henry L. Roediger III and Jeffrey D. Karpicke, *Test-Enhanced Learning: Taking Memory Tests Improves Long-Term Retention* (2006): retrieval can support retention; use optional, task-appropriate retrieval rather than mandatory quizzes. https://doi.org/10.1111/j.1467-9280.2006.01693.x
- 3Blue1Brown, *Linear transformations and matrices*: example of introducing an abstract mathematical mechanism through visible transformations. https://www.3blue1brown.com/lessons/linear-transformations/
- Bret Victor, *Learnable Programming*: examples of making program state and execution visible. https://worrydream.com/LearnableProgramming/
- Mike Bostock, *Visualizing Algorithms*: examples of choosing representations for algorithm behavior. https://bost.ocks.org/mike/algorithms/

Do not confuse these craft examples with controlled evidence of improved learning for the current user. The communication modes and cognitive-bandwidth metaphors in this skill are proposed design heuristics.
