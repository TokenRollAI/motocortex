---
name: research-first
description: >-
  Ground consequential work in outside evidence before committing to it: find
  what a top practitioner in the field would do unasked, go to primary sources,
  hunt for disconfirming evidence, and turn findings into experiments. Use when
  a task is open-ended, when a decision rests on facts nobody verified this
  session (user behavior, market, library or platform semantics, prior art),
  when asked to research, survey, or compare, or when a plan leans only on
  model memory. Do not use for a fact one lookup settles, or when a quick
  experiment answers the question faster than reading would.
---

Model knowledge is good for generating hypotheses; the outside world is what tests them. Knowing a great deal about a field is not the same as having its best practitioners' judgment, because they do not work from memory either: they go to raw material, use specific tools, and check their results against something independent of their own opinion.

## Frame the research as a decision

Name the decision the research serves and what finding would change it. The user's request and your own first idea are both hypotheses to test, not conclusions to support. Scale depth to how uncertain the answer is, how costly a wrong call would be, and how hard it is to reverse: one lookup for a library's API, a handful of primary sources for a technology choice, a separate investigation per field when reshaping a whole product experience.

## Ask what the field's best people would do

For each field the question touches, answer four questions:

1. What would a top practitioner do here that nobody asked for?
2. What is the rawest material they would start from, instead of what has already been digested?
3. Which specific methods and tools would they use?
4. What, independent of you and the user, would show the result is right?

Keep only the answers that would change what gets built. The aim is a deeper task, not a bigger one.

## Go to primary material

What counts as primary depends on the question:

- **Product and experience**: users in their own words and actions, such as forum threads, issue trackers, reviews, support logs, tutorials they wrote for each other, and competing products operated firsthand.
- **Libraries and platforms**: source at the pinned version, official documentation, changelogs, and maintainer discussion.
- **Performance**: traces, profiles, and benchmarks on representative load.
- **Market and business**: pricing pages, filings, and what people actually pay for.
- **Prior art**: the real systems and papers, opened and read.

Roundup articles, summaries, and model memory are leads toward primary material, not evidence. Open every source you cite and confirm it says what you claim; drop what you cannot confirm. Record the date and version of anything that changes over time.

## Look for what would prove you wrong

State what evidence would overturn the leading hypothesis, then go looking for it: failures, criticism, teams that tried the approach and abandoned it, users for whom it made things worse. Research assembled around an opinion only amplifies that opinion, however thorough it looks. Give conflicting evidence its own place in the findings instead of averaging it away.

## Stop reading and start testing

Stop when further reading would no longer change the decision, or when an experiment would settle the remaining doubt faster. Findings exist to shape a prototype, a benchmark, or a test, not to end as a report. When the investigation spans independent fields, give each field its own context where delegation is authorized, and keep one synthesizer who resolves the conflicts between them.

Deliver findings in the user's language, using [templates/FINDINGS.md](templates/FINDINGS.md) when they stand as their own artifact. Label each claim by how you know it: verified in source, observed by running or using, reported by a cited source, or inferred.

## Done when

The decision at stake is named; load-bearing claims rest on primary sources you opened, each labeled by how it is known; disconfirming evidence was sought and reported; depth matched the stakes; and the findings end in a recommendation with its remaining uncertainty and the experiment or next move that follows from it.
