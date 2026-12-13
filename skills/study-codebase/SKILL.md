---
name: study-codebase
description: >-
  Explain how a repository works from source and runtime evidence. Use when
  studying an unfamiliar or open-source project, tracing architecture and
  dependencies, preparing a technical study or learning Gist, or proposing a
  small exercise that teaches the central mechanism and its trade-offs.
---

Help the reader predict how the system will behave when something goes wrong. Follow one recognizable operation closely enough that they could rebuild the essential idea and explain where it would stop working.

## Locate the version and the question

Identify the repository, revision, local changes, and subsystem in scope. In a large project, briefly orient the reader and concentrate on the primary capability or the one they asked about. Resolve competing targets from context where possible.

Keep the studied checkout intact. Use an isolated checkout for remote code. A study request grants no permission to run untrusted setup scripts or modify source. Run a focused example or test when safe, authorized, and useful to distinguish possible behaviors.

## Follow one operation to its effect

Use docs to find the intended behavior and compare it with entry points, configuration, schemas, and integration tests. Follow a concrete input through the representations, state changes, and control flow that produce the output. Explain each component's job before introducing its symbol. At a handoff, identify who now owns the state and which guarantee the caller relies on.

Trace a revealing edge case through that same path. For a queue, the interesting moment may be a worker crash after writing a result but before acknowledging the job. What survives the crash? What prevents a duplicate? Use the answer to explain why the design works and what it costs.

Check runtime dependencies against manifests or lockfiles and real call sites. Separate work the project owns from behavior delegated to libraries or services and from build or test tooling. Say which third-party internals remain uninspected.

## Make the lesson transferable

Describe the pressure that led to a mechanism, the benefit it brings, and a situation where its cost would outweigh that benefit. Distinguish inspected code, executed behavior, documented intent, and inferred rationale in the prose. Keep the explanation readable on its own. Collect descriptive, revision-pinned links in reading order, using local paths and symbols for changes a remote link cannot show.

Propose a small exercise that preserves the key guarantee while stripping away peripheral features. Include concrete inputs, expected outputs, minimal components, and an edge case that breaks a naive implementation. Build the exercise only if requested separately.

## Deliver the study

Write a standalone Markdown note in the user's language with [STUDY.md](templates/STUDY.md). Use the requested destination or an artifact directory outside the studied checkout, preserving unrelated files.

Keep delivery local unless the user requested a Gist. That request authorizes the scoped upload. Follow [the publication guide](references/gist-publishing.md) and honor the requested visibility. The default secret Gist is readable by anyone with the URL. If publication is blocked, preserve the local study and name the blocker.

## Done when

The reader can trace the main operation and its edge case to evidence at the studied revision, explain the role and cost of the key dependencies, and try the proposed exercise. For a requested Gist, confirm visibility and byte-for-byte content before reporting publication.
