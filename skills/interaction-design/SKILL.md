---
name: interaction-design
description: >-
  Design, review, or implement how people find, use, and recover from actions
  in web, mobile, desktop, CLI, and AI products. Use when shaping navigation,
  forms, tables, search, visual hierarchy, density, defaults, shortcuts,
  accessibility, microcopy, localization, loading and error states, undo,
  or when removing clutter and generic UI patterns.
---

Help someone recognize where they are, predict what an action will do, and keep their work if something goes wrong. A first visit should offer an obvious way in. A frequent task should become faster with familiarity.

## Design around the work people recognize

Start with the person, the object they care about, and what they came to do. Follow the same object through navigation, search, editing, and return visits. Reuse the product's vocabulary, components, tokens, and URL conventions so existing knowledge carries over.

Follow established platform conventions unless a clear gain for this task justifies the learning cost. Give the common case a good default. Let selection or intent reveal more tools, keeping frequent actions easy to reach by keyboard and touch. When adding a capability, consider whether it belongs beside an existing object, in a command menu, or in an inspector that preserves the surrounding work. See [modern product craft](references/modern-product-craft.md) for examples.

A person comparing invoices needs aligned amounts and statuses in view at once. Someone creating their first invoice needs a clear starting point and the confidence to proceed. In the first case, simplify by removing decoration while keeping useful data visible. In the second, defer choices until the person has a reason to make them.

## Match feedback to what actually happened

Trace each action from discovery through completion or recovery. Show how it responds to focus, hover, press, and keyboard activation. Explain how to enable a blocked action when the user can resolve it. During a wait, keep the control stable, prevent duplicate submission, and let unaffected work continue.

An invoice send that times out may already have succeeded. Preserve the draft and say what is known. Reconcile with the server before offering another send unless the API guarantees that retrying is safe. A definite rejection calls for a different response, such as showing the offending address with a way to correct it.

Use optimistic updates when rollback is reliable and consequences are small. Wait for confirmation of money movement, permission changes, uniqueness checks, or external effects. Offer Undo where the backend can honor it. For severe irreversible changes, name the exact consequence before commitment. Align defaults with the user's legitimate intent and make costs and consent clear.

## Make recovery and access part of the design

Consider what a person can still do with no records, a slow or partial response, lost access, an offline device, or a failed save. Preserve drafts, filters, selection, and position through errors, reloads, and Back where safe. Keep secrets and one-time codes out of restored state.

Use semantic controls, visible focus, useful announcements, comfortable targets, and a logical keyboard path. Provide alternatives to dragging, hover, gestures, and color. Consult [interaction patterns](references/interaction-patterns.md), [content and localization](references/content-and-localization.md), [CLI behavior](references/cli.md), or [AI interactions](references/ai-interaction.md) for the relevant surface.

## Match the evidence to the request

For a design, use [the specification](templates/INTERACTION-SPEC.md) to show how the flow behaves in reachable states. Explain consequential trade-offs using frequency, expertise, risk, and actual reversibility. Bring unresolved product choices to the user.

For a review, use [the review template](templates/INTERACTION-REVIEW.md) and [evaluation guidance](references/evaluation.md) to distinguish observed, measured, and predicted issues. Rank them by how often they arise, how much they cost, and whether they persist. Suggest concrete changes or cuts.

For implementation, exercise the changed flow in the running product. Prefer `ego-lite` when available on the web. For a CLI, try interactive and piped use. Check first use and repeat use with realistic input, keyboard navigation, recovery, and reload. Inspect the rendered hierarchy at relevant widths. Report any state you couldn't exercise.

## Done when

A designer or reviewer can point to a specific action, its consequences, and a usable recovery path. For implemented changes, live evidence shows what a person can complete and what survives a failure.
