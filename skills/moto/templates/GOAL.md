# GOAL template

Capture what the user wants and what proves it, separating what they fixed from what is still a candidate. Keep entries checkable and free of implementation detail unless the user made it a constraint.

<goal-template>
# Goal

## Intent

<Outcome wanted, for whom, and why it matters. Keep the user's own words where they carry the value judgment.>

## Fixed by the user

- <Hard constraint, authorization, or non-negotiable, quoted or closely paraphrased | source>

## Open hypotheses

- <Suggested solution or assumption being treated as a candidate | evidence that would confirm or overturn it>

## Out of scope

<Adjacent work explicitly excluded so execution does not drift.>

## Done means

Check an item only from evidence observed on the current state; reopen it when later edits touch what it covers.

- [ ] `D-1`: <observable outcome or user case | exact command, live procedure, or human review that proves it>
- [ ] `G-1`: <final-state gate: build, typecheck, required regression, or explicit human sign-off>

## Autonomy for this goal

<What proceeds without asking, what pauses for the user, and any session override such as running unattended.>
</goal-template>
