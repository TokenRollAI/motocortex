---
name: agent-orchestration
description: >-
  Coordinate or carry out authorized multi-agent work. Use when deciding
  whether a task can be split, briefing workers through Herdr (hc), subagents,
  or teams, comparing independent implementations, resolving a shared contract
  or blocker, executing a delegated brief, or verifying the integrated result.
---

Divide work where people can make progress independently and the user will get a better result sooner. Keep one coordinator responsible for the design, the decisions that cross assignments, and the behavior the user ultimately receives. A worker owns a specific contribution and the evidence that it works.

## Decide what can safely proceed in parallel

As coordinator, check that the user and host allow delegation. Handle tightly coupled or small tasks directly when sharing context would cost more than the work. Use the fewest workers that cover independent responsibilities. Preserve read-only limits and the agreed authority to write, commit, merge, or act externally.

Gather the common facts once from project instructions, docs, the actual entry points, and the working checkout. Confirm base branches, paths, and shared resources such as databases or ports. Describe what a person or caller will do and what they should observe, including what a later read should return.

For example, an API and its UI can progress together once both owners agree on what a saved draft looks like and how a conflict is reported. Settle or stub that contract first and verify it before consumers rely on it. If the main uncertainty is a new or complex interaction, give one owner the playable demo and share the reviewed behavior with implementers.

Use [the worker brief](templates/WORKER-BRIEF.md) to pass on the user's exact constraints, non-goals, shared context, open assumptions, ownership, and proof expected. Use [the dispatch guide](references/dispatch-channels.md) to keep workers reachable and let authorized work run unattended. Default to interactive high-autonomy mode where the permissions and workspace allow it.

## Compare alternatives when the choice is expensive

For a contested design, agree on what would distinguish a strong result before commissioning independent attempts. Give the same brief and starting conditions to a small number of isolated workers, using different models if permitted and useful. Compare working results on the same task. Build on the strongest and adopt a detail from another only where it demonstrably helps. If the attempts solve different problems, clarify the intended outcome first.

## Deliver a worker assignment

As worker, confirm the workspace, baseline, allowed paths, and inputs. Keep further delegation within explicit authorization. For an investigation, return findings grounded in source. For implementation, reuse project conventions and put each guarantee where the responsible code can uphold it. Make a demo when the brief assigns it to you.

Check the real entry point and affected behavior. A write followed by a fresh read may reveal a failure that a successful response hides. Separate pre-existing failures from effects of your change using evidence from the baseline.

Resolve discoverable facts and routine wiring yourself. Report conflicting instructions, missing inputs, skewed checks, or work that would cross an ownership or scope boundary promptly through [the worker report](templates/WORKER-REPORT.md). Tell the coordinator what is affected and continue independent work while they decide. Keep user questions with the coordinator.

## Integrate against the user's goal

Use worker reports and lifecycle events to pick up progress. As coordinator, resolve reversible choices and shared contracts at their source and notify affected workers. Bring the user only missing authority, information only they have, or a decision about requirements, risk, or commitments.

Verify each handoff before building on it. Inspect evidence for investigations and exercise actual behavior for implementations. Save broader architectural review for the integrated work, where consequences across components are visible. Return concrete defects against the agreed criteria. Integrate within merge permissions, run the required checks and relevant regressions, and preserve any final acceptance the user reserved.

## Done when

A worker has delivered the agreed evidence within scope or reported a precise blocker. The coordinator can demonstrate the integrated outcome, account for unresolved checks, and release the temporary resources created for the work. A blocked assignment remains open.
