---
name: product-dogfood
description: >-
  Try a running product as a first-time and returning user and give candid,
  prioritized feedback from live evidence. Use when asked to dogfood, explore,
  walk through, or audit a web app, desktop product, CLI, or workflow for
  missing capabilities, interaction friction, visual craft, information
  density, or generic design and copy.
---

Find out whether someone can get the promised result and would want to repeat the experience. Start with a real task and follow it until the person can use the result or explain exactly where they got stuck.

## Preserve the first encounter

Try the running product before reading its implementation. Knowing the route or database name can make an obscure control seem obvious. On entry and in the main workspace, capture what first draws your eye, what the product appears to offer, and where you would go next. If you already know the product, acknowledge that limit.

Use [the web exploration guide](references/web-exploration.md) for browser work. Prefer `ego-lite` when available and use another live browser if needed. Record any difference in profile, session, or rendering that affects the findings. For a CLI or API, use the real command or endpoint, including relevant interactive, piped, and error paths.

Keep the walkthrough within the authorized account and environment. Use reversible, clearly identified trial records where writes are permitted. Preserve product code, shared records, browser storage, and user-owned tabs. Pause at sensitive actions outside the granted scope and record where the journey ended.

## Follow the work beyond the first success

Carry realistic material through the steps that matter for this product. A report generator might produce a convincing chart yet leave the user unable to correct a label or export the result. Try the downstream task. Use long names, awkward text, empty lists, or realistic record volumes where they expose a limitation.

Repeat the core task enough to distinguish the cost of learning from friction that returns every time. Count steps or interruptions where that explains the cost. Check what happens after invalid input, a slow or lost response, a reload, or Back. Exercise keyboard and relevant viewport changes. Reproduce surprising failures from a known state when safe and save the evidence while the context is fresh.

After the live walkthrough, inspect source, configuration, or network details if they could distinguish an absent capability from a broken one. Keep that diagnosis separate from what a user actually experienced. When a surface is inaccessible, identify the blocker and limit claims to what you saw.

## Explain what earns space and what gets in the way

Use [the critique lenses](references/critique-lenses.md) to connect functional gaps, interaction costs, visual hierarchy, information density, and generic design choices to the job at hand. A large welcome banner that pushes urgent records below the fold deserves a report about lost visibility. Show the viewport and say what belongs in that space.

Give a candid verdict in the user's language. Rank findings from P0 to P3 by impact. Pair each with a route or command, evidence, the consequence for the user, and a specific change. Identify what to preserve as well as what to cut, merge, or rewrite. Use [the report template](templates/DOGFOOD-REPORT.md) for a full critique. A focused review can lead directly with the finding.

## Done when

The reader can reproduce the most important issues, see which journeys reached a usable result, and choose what to fix first. Each finding rests on live evidence, with any additional diagnosis and gaps in coverage clearly identified.
