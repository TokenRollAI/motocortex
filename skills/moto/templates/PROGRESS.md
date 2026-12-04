# PROGRESS template

Keep the live summary scannable in seconds; append concise, evidence-linked deltas below as meaningful state changes occur.

<progress-template>
# Progress

## Current state

- Goal: <active goal>
- Package: <path relative to repository root>
- Status: <in_progress | blocked | complete>
- Active focus: <current slice>
- Verified: <`D-` and `G-` IDs satisfied, each with a short evidence pointer; invalidated or pending IDs>
- Waiting on the user: <open fork -> gated IDs -> exact input needed, or `None`>
- Next move: <highest-leverage unblocked action>

## Log

### <Timestamp or increment>

- Changed: <what moved and why>
- Verified: <IDs, command or procedure run on the current revision, observed outcome, artifact path>
- Decided: <new choices or assumption updates; link `DECISIONS.md`>
- Open: <remaining items, reopened checks, or blockers>
</progress-template>
