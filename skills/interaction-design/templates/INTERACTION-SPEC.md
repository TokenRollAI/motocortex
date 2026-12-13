# Interaction specification template

Describe the touched flows in the user's language. Select the sections that explain meaningful behavior. For a CLI, cover streams, exit codes, structured output, and interactive and piped use in place of visual layout.

<interaction-spec-template>
# [Feature] interaction specification

[Who uses it, on which surfaces, what they need to accomplish, and the cost of a mistake.]

## The main task

[Follow a realistic action from entry to its visible result. Name the objects, familiar terms, default choices, and existing components that make it easy to start.]

[Explain what becomes faster with repeated use, such as bulk selection, commands, or shortcuts.]

## What happens during the action

| Action | While waiting | On success | If rejected | If the outcome is unknown |
|---|---|---|---|---|
| [Verb and object] | [Feedback and duplicate prevention] | [Visible result and supported undo] | [Correction with input preserved] | [Reconciliation or safe retry] |

[Explain what people can still do on first use, with empty or partial results, or when slow, offline, or missing access. Describe what survives errors, reloads, and Back.]

## Consequences and control

[Which actions are reversible, what the service guarantees, and where a preview, confirmation, or handoff protects the user. For AI results, show how people inspect sources and correct part of the output.]

## Presentation and access

[What stays in view, what appears on selection, and how the layout handles narrow screens and long translations. Include concrete labels and error text.]

[Keyboard and pointer paths, focus, status announcements, target sizes, alternatives to dragging or color, and reduced motion.]

## Open choices

[What the proposed design optimizes for, any unresolved trade-off, and the work it affects.]

## How to verify

[Live task and expected result. Include the relevant failure and recovery paths, saved state, repeat use, and input modes.]
</interaction-spec-template>
