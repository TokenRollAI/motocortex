# Interaction patterns

Choose a pattern that lets someone see what changed and recover without reconstructing their work. Adapt the mechanics to the existing design system.

## Waiting and saving

A control may be idle, pending, successful, rejected, or waiting for confirmation of an uncertain outcome. While pending, keep its dimensions stable, prevent duplicates, and show progress near the action. Preserve input on rejection. After a timeout, check server state before retrying unless the service guarantees safe repetition.

Place save status near the edited object and announce routine updates politely without moving focus. Claim local safety only when a draft really is stored. A known layout can support a skeleton, measurable work can show progress, and a long job can continue in the background with visible status and cancellation.

Validate when the person has had a chance to finish entering a value. Associate errors with the fields, summarize multiple problems on submission, and focus the first invalid control. Keep non-secret values through correction.

## Recovery, confirmation, and empty states

Use Undo, trash, or history for reversible edits. Name the affected objects and consequence when a severe irreversible change needs confirmation. Apply the same reasoning to bulk actions and show exactly how many records they affect.

Keep actionable errors visible until they can be resolved. A temporary notice suits a routine confirmation. Give people enough time to use any Undo it contains. Make supplemental tooltips reachable by keyboard focus as well as hover. For an empty view, explain what belongs there and offer a direct way to create or import it.

## Tables and search

Lead rows with recognizable identifiers. Keep headers and identifying columns in view when scrolling a wide table. Show active filters, a reset action, and the exact scope of selection, such as "25 on this page" or "all 412 matches". An inspector can let someone edit one record while comparing its neighbors.

Use native table semantics for reading and comparison. A spreadsheet-style grid makes sense when navigating cells with arrow keys is part of the task. Choose pagination or explicit loading for deliberate comparison and footer access. Continuous scrolling suits casual browsing.

Preserve shareable filters, sort order, page, and detail state in the URL where safe. Let people narrow broad results. Keep the literal query available when late suggestions arrive so pressing Enter still does what the person expects. For no results, keep the query editable and offer a way to widen the search or undo a correction.

## Shortcuts, touch, and motion

Show shortcuts beside menu actions and in searchable commands. For dragging, show valid targets before release and provide both keyboard operation and a single-pointer alternative such as a Move menu. Offer a visible control for gestures and leave room between frequent taps and destructive actions.

Respect safe areas and platform navigation. Aim for comfortable touch targets around 44 points and check small web targets below 24 CSS pixels for adequate size and spacing. Use motion to clarify where something moved or what changed and honor `prefers-reduced-motion`.

## Collaboration and notifications

Show presence, sharing scope, and access beside the work. Resolve independent edits at the property level when a later write can safely win. Shared text may warrant collaborative merging. For work that cannot merge, explain locks, expiry, and takeover. Show conflicting versions and preserve history when automatic resolution would lose work.

Reserve interruptions for time-sensitive events. Group the rest by category, let users control delivery, and link each notification to enough context to act on it. Keep unread state consistent with what they have seen.
