# motocortex

> TokenRollAI's in-house agent skills: clarify consequential choices, carry goals to verified completion, and explain the judgment behind architecture, performance, and prompt decisions.

**motocortex is the skills collection TokenRollAI builds for its own agent-driven development.** It is public and anyone is welcome to install it, but it encodes how we work rather than trying to serve every workflow: opinionated defaults, evidence-gated progress, and files — not conversation memory — carrying all state. Expect it to evolve with our practice, including breaking changes.

Read in another language: [简体中文](./README.zh-CN.md)

## Quick start

Install from GitHub with the open [`skills` CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add TokenRollAI/motocortex
```

The installer discovers the `SKILL.md` files directly, then lets you choose the skills, target agents, and installation scope. No package or runtime-specific adapter is required.

Useful variants:

```bash
# Preview the available skills
npx skills add TokenRollAI/motocortex --list

# Install for your user account instead of the current project
npx skills add TokenRollAI/motocortex --global
```

## Skills

| skill | invocation | responsibility | artifacts |
|---|---|---|---|
| `start-a-goal` | user | carry a goal to verified completion with resumable execution documents and evidence | `VISION.md`, `DOR.md`, `DOD.md`, `LOOP.md`, `PROGRESS.md` |
| `grill` | model | resolve consequential open decisions and record assumptions and deferred questions | `DECISIONS.md` |
| `agent-orchestration` | model | coordinate or execute authorized multi-agent work with intent-locked briefs, proactive worker escalation, and functional verification without defensive bloat | worker brief, escalation/completion report, verified slice |
| `demo-sketch-first` | model | align on new features, moderately complex UI/UX interactions, and data-pipeline architectures before coding with visual Joplo demos, Diagram traces, and live `feedback watch` | playable Joplo UI/Diagram demo with live feedback, plus sketch plan or applied decisions when applicable |
| `architecture-design` | model | design or review architecture, technology choices, boundaries, and evolution without speculative complexity | task-adapted decision, design, or review |
| `performance-optimization` | model | design, diagnose, optimize, or review performance from workload goals and evidence | task-adapted strategy, diagnosis, or verified change |
| `better-prompt` | model | draft, diagnose, or optimize prompts with focused domain guidance | optimized prompt, runtime notes, minimal evals |
| `interaction-design` | model | design, review, or implement interaction from user goals, mental models, and the full lifecycle of each action | task-adapted flow design, evidence-labeled review, verified UI change, or interaction spec |
| `product-dogfood` | model | use a running product end-to-end like a real user and deliver candid feedback on functional design, interaction, UI craft, information density, and AI slop | prioritized product critique backed by live runtime evidence |
| `study-codebase` | model | explain a project's purpose, architecture, dependencies, core implementation, and transferable lessons from source evidence | study note, proposed implementation exercise, GitHub Gist when requested |
| `human-understanding` | model | adapt agent output to human knowledge, attention, and decision needs with progressive explanation and evidence fidelity | task-adapted answer, report, decision, explanation, or demonstration |

`start-a-goal` is the single user-invoked entry point. The other ten are model-invoked disciplines: `grill` is used by `start-a-goal` when consequential decisions need clarification and also stands alone when uncertainty prevents useful progress; `agent-orchestration`, `demo-sketch-first`, `architecture-design`, `performance-optimization`, `better-prompt`, `interaction-design`, `product-dogfood`, `study-codebase`, and `human-understanding` are independent — the model selects them from their descriptions when a task genuinely needs them, and they do not call or depend on one another.

## How start-a-goal works

```text
current goal
└── start-a-goal
    ├── reconcile intent and existing execution state
    ├── clarify consequential choices as needed → grill → DECISIONS.md
    ├── maintain the package → VISION + DOR + DOD + LOOP + PROGRESS
    └── advance authorized work → verify outcomes or expose blockers
```

Existing documents are checked against the current goal and project state before reuse. Matching packages resume; missing or stale documents are repaired from supported decisions, and unrelated goals stay in separate directories. The five execution documents preserve `VISION.md` (outcomes and scope), `DOR.md` (readiness gaps and dependencies), `DOD.md` (acceptance and evidence), `LOOP.md` (execution judgment and completion conditions), and `PROGRESS.md` (current state and evidence history).

These are responsibilities, not mandatory stages. Rather than running heavyweight reviews on every turn, execution advances from a working demo slice to implementation, functional verification, consolidating major stage work, and deep architectural review once real behavior and boundaries are proven in running code. Required regression must pass for the final state before completion; a blocked handoff remains unfinished work.

## How to use it

After installation, hand your agent a rough goal:

```text
Use start-a-goal to take this to done: <your goal>
```

Some hosts expose user-invoked skills as slash commands, so the same action may appear as `/start-a-goal`. Answer consequential clarification questions when needed and let the agent carry the goal forward. Existing decisions and authorization are reused. If the host ends execution before completion, resume through its supported continuation mechanism; the package preserves the current state.

The model-invoked disciplines trigger on their own when a task matches their descriptions, or on request:

```text
Use grill to settle the decisions that matter before we commit to this idea.

Split this cross-module change across focused workers with shared context, resolve mid-flight contract questions yourself, and verify functionality end-to-end without premature review churn.

Build a visual Joplo demo for global voice input with plain user-situation cases, trace the data pipeline with a Diagram, verify rendered storyboards, and watch my board feedback live.

Review this service boundary and recommend the simplest architecture that meets these quality requirements.

Diagnose this latency regression, establish a representative baseline, and keep only improvements the evidence supports.

Rewrite this prompt around intent, reasons, and judgment; give me concrete checks for whether behavior improves.

Review this checkout flow's interaction: missing states, error recovery, undo, keyboard access, and expert shortcuts.

Dogfood http://localhost:3000 end-to-end and give blunt feedback on missing workflow steps, interaction friction, UI craft, information density, and AI slop.

Use study-codebase to study <repository URL or local path>, explain its core design, and publish the learning note as a GitHub Gist.

Explain this mechanism from a concrete example, introduce prerequisites in order, and distinguish verified facts from assumptions.
```

## How study-codebase works

The study follows a representative user action through the source at an identified revision, explaining the project's purpose, architecture and important dependencies, core implementation, and worthwhile design lessons. The main text teaches through natural language and concrete examples and can be understood without opening source links. Most evidence is grouped in a source-reading appendix, with occasional inline references where immediate verification helps; inferred rationale and unverified behavior remain explicit. A short reading route and a proposed small implementation exercise help the reader turn understanding into practice. Building the exercise is a separate task.

The output is a standalone Markdown note in the user's language. When Gist delivery is requested, the skill publishes the completed note and verifies the uploaded content and visibility. It honors requested visibility and otherwise uses a secret Gist, which is unlisted but readable by anyone with the URL. Publishing requires an authenticated GitHub tool or CLI; if unavailable, the completed local note is preserved and publication is reported as blocked. A study request alone keeps delivery local.

## How human-understanding works

Match the response to the reader's actual task: answer, report, decision, or explanation. Preserve evidence and uncertainty while reducing cognitive load. For complex material, establish prerequisites, introduce meaningful changes in order, and choose the lightest useful representation. Joplo or another dynamic medium is optional; routine answers remain direct. Use the evaluation reference to test fidelity, comprehension, time to a correct decision, and transfer when learning matters.

## Design principles

- **Explain why; leave room for judgment.** State intent, causal trade-offs, and observable completion. Fix a procedure only when its order is required for correctness, authorization, reproducibility, or the user's chosen process.
- **Look up facts; surface consequential choices.** Inspect relevant context and ask where the answer changes the work. Handle ordinary reversible choices within existing intent and authorization.
- **Do not re-litigate settled choices.** Existing stacks and conventions are recorded and reused.
- **Checking off means evidence.** Acceptance requires observed results from a command, repeatable user procedure, or explicit human review. Failed required regression prevents completion; weakening the goal cannot make an implementation correct.
- **Orchestration aligns intent, not ceremony.** Gather shared context once before splitting work, have one owner align on a demo first when building from scratch or introducing a moderately complex UI/UX interaction, drive implementation slices straight to end-to-end functional verification without defensive or unit-test bloat, escalate genuine ambiguity back to the coordinator, and save heavyweight review for stage integration.
- **Sketches show expected behavior and data flow before code.** Before building from scratch or coding moderately complex UI/UX interactions, demonstrate expected behavior visually in Joplo using plain user-situation titles, trace technical architecture and end-to-end data pipelines with Diagrams when applicable, verify rendered frames and live playback, and keep `joplo feedback watch` receiving when handing over the board.
- **Architecture starts with forces, not patterns.** Business outcomes, quality scenarios, constraints, and credible change determine structure and technology; every layer and extension point must pay for itself.
- **Performance is behavior under load.** Define the workload and target, find the real constraint, then choose the transformation whose trade-offs fit the evidence.
- **Prompts are contracts, not incantations.** Keep the portable core lean, add guidance only when it changes behavior, and validate it on representative cases.
- **Interaction lowers cognitive cost.** Scale capability through restraint, opinionated defaults, and contextual or command-indexed depth rather than stacking features onto the screen; design each action as a full state lifecycle with cheap recovery; dogfood live flows across density and AI slop rather than judging screenshots.
- **Products prove themselves in live use.** Experience a running product blind before reading its code; weigh feature closure, click tax, visual hierarchy, density for the surface's mode, and unchosen AI-slop defaults from real end-to-end journeys.
- **Learning follows mechanisms.** Trace concrete behavior through source, explain design costs as well as benefits, and extract a small exercise that tests understanding.
- **Understanding is the goal, not output volume.** Preserve decision-relevant meaning and evidence, sequence complexity, and use the least demanding medium that supports understanding.
- **Files carry state.** Decisions, readiness risks, completion criteria, execution rules, and progress survive across agents and context windows.

## Repository structure

```text
skills/
├── start-a-goal/
│   ├── SKILL.md      # goal ownership and execution judgment
│   └── templates/    # VISION, DOR, DOD, LOOP, PROGRESS skeletons
├── grill/
│   └── templates/    # durable decision record
├── agent-orchestration/
│   ├── references/   # hc, subagent, and worktree dispatch mechanics
│   └── templates/    # worker brief and escalation/completion report skeletons
├── demo-sketch-first/
│   ├── references/   # naming contrasts, visual stage craft, and live feedback watch
│   └── templates/    # pre-code feature sketch plan skeleton
├── architecture-design/
├── performance-optimization/
├── better-prompt/
│   ├── references/   # domain guides, model adaptation, evaluation
│   └── templates/    # prompt delivery skeleton
├── interaction-design/
│   ├── references/   # modern restraint cases, patterns, evaluation, CLI, i18n, AI
│   └── templates/    # interaction spec and review skeletons
├── product-dogfood/
│   ├── references/   # five critique lenses and ego-lite-preferred web exploration
│   └── templates/    # prioritized dogfood critique skeleton
├── study-codebase/
│   ├── references/   # Gist publication and verification
│   └── templates/    # source-backed study note and learning exercise
└── human-understanding/
    └── references/   # explanation patterns and evaluation
```

`skills/` is the only distribution source of truth. Each skill keeps its decision-making discipline in `SKILL.md`, puts copyable artifact skeletons under `templates/`, and puts load-on-demand deep guidance under `references/`. All skill content is written in English.

When adding or removing a skill, update the skills tables in both READMEs and verify discovery locally:

```bash
npx -y skills add . --list
```
