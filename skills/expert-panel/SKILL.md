---
name: expert-panel
description: >-
  Convene domain experts as subagents in isolated contexts so each field
  supplements the work independently: discover the fields a problem touches
  without anchoring on the user's wording, brief one expert per field, run
  their disagreements through rounds of discussion, and merge the outcome under
  one owner. Use when a problem spans several
  fields or reaches beyond the ones the user named, when the user proposed a
  solution in a domain they may not know well, when a design or a built result
  should be critiqued through several professional lenses, or when one context
  cannot hold the depth each field needs. Do not use for single-field or
  mechanical tasks, or to split implementation work across files.
---

A single context reasons from what is already in it: the user's wording, the first plan, the files it happened to open. That is how the limits of what the user knows quietly become the limits of what the agent explores. Separate contexts break the chain. An expert that never saw the suggested solution cannot be steered by it, each expert can spend its whole budget on one field's raw material, and only conclusions come back to the lead. Independence comes first and exchange second: fields contradict and reshape one another, so expect several rounds of discussion before the picture settles. The roster is derived from the problem every time; there is no fixed cast of roles.

## List the fields, then decide whether the problem earns a panel

Write down the fields the problem touches before anything else, including those the wish never pointed to. Convene a panel when at least two of them would each change what gets built and a wrong direction would be costly to discover late; handle a one-field question yourself. Each expert costs tokens and waiting time, so two to five is typical.

Infer whether delegation is allowed from the host's tools and the user's standing instructions; this needs no question to the user. Where delegation is unavailable, work the fields one at a time yourself, writing down each field's findings before starting the next, and tell the user that isolation was unavailable.

## Check your list against a blind scout

Your own list was written after reading the wish, so it carries the wish's shape. With that list already fixed in writing, launch a **blind scout** from [templates/SCOUT-BRIEF.md](templates/SCOUT-BRIEF.md): a fresh context that reasons only from its brief, without reading the workspace.

- **Give**: what the product is and who uses it, the outcome wanted, and the limits the user set on purpose.
- **Withhold**: any mechanism the wish names (a wizard, a specific technology) unless the user said it is required, along with your list and your plan.

Fields the scout names that you missed, and directions that diverge from the user's suggestion, mark where the wish was narrowing the search. Fold them in:

- **Fields**: add what you missed, merge neighbors that share the same raw material into one expert, and cut any field whose answer would not change the build.
- **Directions**: keep the scout's alternative shapes as candidates for the design. They belong to the lead and the user, not to the experts' first pass.

Show the user the result in their language: each field in a line or two with why it bears on the goal and what it could change, marking the ones the wish did not point to; the fields considered and cut, with the reason in a few words; and the alternative directions the scout raised. This makes the widening visible instead of asserted. Continue without waiting for approval.

The scout is the cheap part and often the whole intervention: one short call that shows where the wish was narrowing the search. When its fields and directions are enough to redirect your own work, stop there and carry them in. Go on to a full panel only when a field needs depth your own context cannot supply (source read firsthand, the product operated, primary literature opened) and the decision is costly to get wrong; a panel with discussion costs several times a single agent's run in tokens and waiting.

Keep your list, the scout's output, and every brief somewhere no expert can list or read. An expert that explores its surroundings will find notes left beside its working directory.

## Brief one expert per field, in isolation

Give each expert one field and a self-contained brief from [templates/EXPERT-BRIEF.md](templates/EXPERT-BRIEF.md); the brief is the only context it will have.

- **Give**: the goal and why it matters, the user's limits, pointers to material that shows the problem firsthand (the running product, source, users in their own words), a question for this field, and the return format.
- **Withhold**: the suggested solution, your plan, the scout's directions, and other experts' findings. An expert shown the plan reviews the plan instead of the problem. Point away from documents that describe the plan, such as goal files or issue threads proposing the solution.
- **Ask about the outcome, not the mechanism**: "what makes a first character feel worth refining" leaves the field free; "what should a newcomer fill in first" has already assumed a form.
- **Ground**: require firsthand contact with the real thing, such as the product operated, the code run, or the source read, alongside the literature. Advice built from papers alone drifts toward proposing studies, so ask each finding to say what can be built or checked now.
- **Bound**: experts advise. They read, search, run, and probe in a scratch directory outside the workspace; they do not edit the workspace or take outward-facing actions.

Launch independent experts in parallel, on different model families when the host offers them, since models share blind spots the way people do. Use a channel that takes follow-up turns (resumable host subagents, persistent terminals, or team mail), because the discussion below continues each expert's context. Confirm that each brief was delivered and its expert is working before you wait: a trust or permission prompt at startup can swallow the first message.

## Discuss in rounds until positions stop moving

One pass rarely settles a problem that spans fields. One field's finding contradicts another's, changes the question another should have been asked, or rests on an assumption a different expert can refute. Keep each expert's context alive between rounds: the material it has already read is what makes its second answer better than a fresh agent's. Where a context cannot be resumed, start a new one with that expert's own earlier report plus the new point.

After the independent first pass, read every report and list the **open points**: contradictions between fields, a claim one field makes that another could confirm or refute, a recommendation that changes another field's question, and ground nobody covered. Then work them:

- **Take each point to the experts it concerns** with [templates/FOLLOW-UP.md](templates/FOLLOW-UP.md): the specific claim and its evidence, not the whole report, and without saying how many experts hold it, so the reply answers the evidence rather than the majority.
- **Let two experts argue a narrow point directly** when the channel lets them message each other. Bound the exchange to that point and have them return one joint statement: what they now agree on, or the exact disagreement and what would settle it.
- **Require a reason for every change of position.** An expert that moves names the evidence that moved it. Agreement that arrives without new evidence is deference, so treat the point as still open.
- **Bring in a new field when the discussion exposes one**, with its own independent first pass before it joins.
- **Ask for a verdict on a specific candidate** only after that expert's independent answer is in.

Give every round named points to resolve; a round without them is conversation, not progress. Two rounds settle most points. Close with a check of your own synthesis: state where each point now stands and ask every expert to object or answer "no change". The merged statement is your work and carries your blind spots, so an objection that several experts raise independently points at the merge, not at them. Stop when a round moves no position and surfaces no new evidence. A point that has gone two rounds without new evidence will not be argued to a close: settle it with an experiment when it is empirical, take it to the user when it is a choice between things they value, and record it as a known risk when neither is possible. Keep the points in [templates/OPEN-POINTS.md](templates/OPEN-POINTS.md) when the discussion runs past two rounds or may outlive your context.

## Reconvene where expertise changes the outcome

- **Framing**: what the wish is missing, and what each field would do that nobody asked for.
- **Design**: what each field requires of a chosen direction before code commits to it. Here the direction is the subject, so the expert sees it; other experts' views stay withheld.
- **Review**: a critique of the built result through each field's lens, formed by operating or reading the real artifact. Use fresh contexts and withhold the author's reasoning, so the result is judged as its users will meet it.

Most problems need only one of these moments, each with its own rounds of discussion. Add another when the first changed the direction materially.

## Merge under one owner

Experts supplement; the lead decides. Treat each report as a lead until you have opened the sources behind any claim the design will rest on, and say which claims you verified yourself and which rest on an expert's citation alone. Then sort what came back:

- **Adopt** additions that serve the goal and are reversible, each traceable to the goal rather than to the wish to look thorough.
- **Settle** conflicts between fields with evidence or a quick experiment when one exists.
- **Escalate** conflicts that are really a choice between things the user values, such as density against approachability or speed against depth, as a fork for the user with both sides shown concretely.
- **Drop** the rest, keeping a one-line note of what was considered and why it was left out.

Experts tend to end in proposals for further study, while the user needs decisions. Report in the user's language what to do now, which fields were consulted and what each one changed about the work, what was dropped, and the forks that are theirs, so the user can see where the result went beyond the original wish without reading the reports.

## Done when

The lead's field list was written before the scout ran and then corrected by it, with the lead's notes kept out of every expert's reach; a full panel was convened only where the scout alone was not enough; the user saw the roster, the cut fields, and the alternative directions; every expert formed its first answer in its own context from a self-contained brief that asked about the outcome and withheld the suggested solution, the plan, and other experts' findings; open points between fields were worked through rounds until no position moved, with each change of position tied to evidence, the lead's merged statement checked by the experts, and each remaining point sent to an experiment, the user, or the risk list; load-bearing claims were verified by the lead before adoption; each adopted addition traces to the goal; conflicts were settled by evidence or brought to the user as value forks; and the report shows which fields changed the result and how.
