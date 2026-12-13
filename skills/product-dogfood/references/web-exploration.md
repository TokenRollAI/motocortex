# Exploring a running web product

Choose a live browser that can reach the product in the intended session. Prefer `ego-lite` (`ego-browser`) when available. A separate browser, browser integration, or Playwright session can also work. Note any difference in account, viewport, font rendering, or available permissions that could affect what you see.

## Keep the user's session intact

For `ego-browser`, read `ego-browser skill` before the first browser call. Reuse one `TaskSpace` for the goal and its existing `Page` handles. Use absolute paths in `ego-browser nodejs` and wait for meaningful changes with `waitForURL`, `waitForSelector`, or `waitForFunction` before taking a `snapshot()`. Follow the installed guidance for `finish()`.

Keep user tabs, cookies, and storage intact. Limit write probes to authorized, reversible trial records. For a manual step such as sign-in, a second factor, CAPTCHA, payment, or a browser permission prompt, use `handOff()`, explain the step, and pause. Resume via `takeOverTaskSpace` after the user confirms. Use the equivalent handoff in other browsers.

## Capture what the person saw

Confirm the landed URL and frame. Capture the initial viewport before scrolling or interacting. A full-page image can explain what fell below the fold, and a semantic snapshot can reveal whether a visually clear control has an accessible name. Record the first impression before familiarity changes it.

Choose measurements that can challenge your interpretation. If a queue feels sparse, count the real records visible without scrolling and measure the space taken by static banners. For a clipped control, inspect its bounding rectangle and compare viewport and document widths. For inconsistent hierarchy, compare rendered font sizes, weights, colors, and radii on equivalent elements. Check relevant mobile and desktop sizes.

Save evidence around the action that caused a problem. Try it again from a known state when safe. Record the shortest reproduction and artifact locations while the details are fresh. After the walkthrough, use navigation timing, console, or network evidence to investigate silent failures. Report which surfaces a live browser could actually reach.
