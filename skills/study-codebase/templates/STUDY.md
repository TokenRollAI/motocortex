# Codebase study template

Write connected prose in the user's language. Let the reader follow one example without opening the source links. Keep observations, documented intent, and your interpretation distinct.

<codebase-study-template>
# [Project] and how it works

[Repository URL, revision, local changes, date, and scope.]

## The problem

[Who uses it, what goes in, and what comes out. Introduce the guarantee that makes the result useful and the main trade-off behind it.]

## How the parts work together

[Introduce the components by what they own. Explain which decisions belong to the project and which rely on libraries or services. Separate runtime dependencies from build and test tools.]

## Follow one operation

[Trace a concrete example from the entry point through the important data and state changes to its effect. Explain how the system maintains its guarantee.]

[Change one condition to expose a failure or edge case. Explain what the code establishes and what you observed in a run.]

## What transfers to another project

[What made this approach worthwhile, what it costs, and when you would choose differently. Identify any inferred rationale.]

## A proposed exercise

[Describe a small version of the central mechanism, the components it needs, and what to leave out. Give an input, expected output, and a boundary test that would catch a plausible mistake.]

## Limits of the study

[Uninspected dependencies, conflicting documentation, or behavior still to verify. Explain what would settle the uncertainty.]

## Source reading route

[Give descriptive links pinned to the studied revision in the order they explain the mechanism. Include dependency versions and call sites. For local changes, name the path and symbol.]
</codebase-study-template>
