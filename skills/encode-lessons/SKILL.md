---
name: encode-lessons
description: >-
  Turn a user correction or a repeated mistake into something durable: classify
  it as a one-off, a standing preference, or a structural rule, then encode it
  at the strongest level that works so the user never has to say it twice. Use
  when the user corrects you, repeats an instruction, rejects or reworks a
  result, or states a lasting preference; when the same mistake shows up a
  second time; or at the end of long work to capture what should change for
  next time. Do not use for one-time task details that matter only to the
  current change.
---

Every correction costs the user attention, and paying twice for the same one is waste. A mistake that repeats is a defect in the working environment as much as in the agent that made it, so the fix belongs in the environment: the next agent, with no memory of this conversation, should be unable to repeat it or be told the moment it does.

## Fix the instance, then ask how far it reaches

Apply the correction to the work in front of you first. Then look for the intent behind the words rather than storing the literal sentence: "this button is too loud" may mean that saturated color is reserved for semantic state, which applies far beyond one button.

Classify the lesson by its reach:

- **One-off**: it concerns only this task. Apply it and store nothing.
- **Standing preference**: a value or taste that should shape later work, in this project or everywhere the user works.
- **Structural rule**: a class of mistake that can be made impossible or mechanically detectable.

Judge reach from evidence: a second occurrence, words such as "always" or "never", or how many places the same reasoning would apply. When reach is unclear and guessing wrong would be costly, ask once and carry on with the work meanwhile.

## Encode at the strongest level that works

Start from the top and move down only when a level cannot hold the lesson:

1. **Structure**: remove the possibility. Give state one owner and each task one supported way, replace hand-synced copies with a single source of truth, and delete the stale example or dead path the next agent would copy.
2. **Types, lints, hooks, and CI**: make the wrong thing fail with an error that names the right thing.
3. **Tests**: assert the behavior, so a regression is caught where it lands.
4. **Written rules**: only for judgment calls that nothing mechanical can check. Put each rule where the next agent will actually load it, such as the project instruction file, the user's taste or preference file, harness memory, or the relevant skill, and state the reason so it generalizes to cases the wording did not foresee.

A written rule that gets violated again is a repeat, not bad luck: move it up a level in the same change.

## Prove the encoding and keep the ledger honest

Show that a new check fails on the real past mistake before trusting it; a guard that has never caught anything is a guess. Keep the pairing of rules and their enforcement visible with [templates/RULE-TABLE.md](templates/RULE-TABLE.md) in the project instruction file, and drop a rule once its mistake can no longer happen so the list stays short enough to be read.

Project-local, reversible encodings proceed without asking. Propose the diff and wait for approval before changing what other people or other projects rely on: shared instruction files, user-level configuration, CI gates, or published skills. Keep secrets and personal details out of anything you record.

## Done when

The instance is fixed; the lesson is classified by reach with the evidence for that reading; a durable lesson is encoded at the highest level that holds it, with a mechanical check shown failing on the original mistake where one exists; written rules live where the next agent loads them and carry their reason; and anything touching shared or user-level configuration was approved before it changed.
