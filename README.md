# motocortex

> TokenRollAI's in-house agent skills: one entry that turns a wish into verified results, with the human deciding values and the agent bringing expertise, evidence, and execution.

**motocortex is the skills collection TokenRollAI builds for its own agent-driven development.** It is public and anyone is welcome to install it, but it encodes how we work rather than trying to serve every workflow: the human owns values and direction, agents bring the expertise and the proof, and recurring problems inform how we work next time. Expect it to evolve with our practice, including breaking changes.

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
| `moto` | user | the single entry for any task: read the wish, size the problem, pull in the right discipline, and deliver verified results | playback, evidence-backed report; `GOAL.md` and `PROGRESS.md` when work outlives the context |
| `expert-panel` | model | convene one expert per field as subagents in isolated contexts, with fields discovered without anchoring on the user's wording, work their disagreements through rounds of discussion, and merge the outcome under one owner | field roster, scout and expert briefs, open-points ledger, a synthesis showing what each field changed |
| `research-first` | model | ground consequential work in primary sources, what a top practitioner would do unasked, and disconfirming evidence, then turn findings into experiments | findings with labeled evidence and a next experiment |
| `decision-gate` | model | keep out what evidence can settle and make what reaches the user cheap to judge: concrete or playable options, evidence, and a recommendation | structured question or decision brief, `DECISIONS.md` |
| `architecture-design` | model | design or review architecture, technology choices, boundaries, and evolution without speculative complexity | task-adapted decision, design, or review |
| `interaction-design` | model | design, review, or implement interaction from user goals, mental models, and the full lifecycle of each action | task-adapted flow design, evidence-labeled review, verified UI change, or interaction spec |
| `agent-orchestration` | model | coordinate or execute authorized multi-agent work with intent-locked briefs, raced attempts on contested designs, proactive worker escalation, and functional verification without defensive bloat | worker brief, escalation/completion report, verified slice |
| `better-prompt` | model | write or revise prompts around the intended outcome, the reasons behind constraints, and examples that reveal a difficult judgment | optimized prompt, runtime notes, minimal evals |
| `product-dogfood` | model | use a running product end-to-end like a real user and deliver candid feedback on functional design, interaction, UI craft, information density, and AI slop | prioritized product critique backed by live runtime evidence |
| `study-codebase` | model | explain a project's purpose, architecture, dependencies, core implementation, and transferable lessons from source evidence | study note, proposed implementation exercise, GitHub Gist when requested |
| `human-understanding` | model | explain complex mechanisms, distill honest handoffs, frame decision trade-offs, or guide learning so a person truly understands and can act, regardless of medium | task-adapted answer, report, decision framing, explanation, or guided learning turn |
| `encode-lessons` | model | fix the immediate issue and prevent repeats when a correction applies more broadly | structural fix, check, or written rule, plus a rule table |

`moto` is the single user-invoked entry point. The other eleven are model-invoked disciplines, listed in the order a task meets them: widening what is considered, deciding, building, examining, telling the human, and learning from correction. `moto` pulls them in as the task requires, and each also triggers on its own when a task matches its description. They are independent of one another — none calls or depends on another, so installing a subset still works.

## How moto works

```text
/moto <wish>
├── understand   read the wish → goal · hard constraints · suggested solutions · assumptions
│                play it back in a few lines, then keep going
├── size         expertise breadth · research depth · alternatives · verification strength
├── widen        expert-panel    which fields matter, one expert per field
│                research-first  primary sources and evidence against the leading idea
├── decide       decision-gate   only what is yours, with options, evidence, a recommendation
├── build        architecture-design · interaction-design · agent-orchestration · better-prompt
├── examine      product-dogfood · study-codebase · proof on the real artifact
├── tell         human-understanding   playback, forks, and reports you can act on
└── learn        encode-lessons  fix the issue and keep lessons that apply again
```

Four ideas shape the entry:

- **A wish is a hypothesis.** What you asked for is sorted into the goal, the constraints you fixed, and the solutions you merely suggested. The agent may challenge any of it with evidence, and may swap a suggested mechanism when the swap is reversible, but the goal and constraints change only by your word.
- **Depth follows the problem.** A typo fix gets done, proven, and reported in two lines. Reworking a whole experience gets cross-field research, competing versions you can try, and stronger verification. You never have to say which fields to consult or how deep to go.
- **Your knowledge is not the ceiling.** When a problem benefits from independent perspectives and delegation is authorized, experts consider the outcome before seeing suggested solutions. The report shows what each field changed. If independent contexts are unavailable, the agent explains that limitation.
- **Your attention is the budget.** Reversible work proceeds without asking. You are interrupted only for irreversible actions and value judgments, and each interruption arrives with concrete options, evidence, and a recommendation.

A short task needs no extra tracking documents. Work that spans sessions, agents, or unattended hours keeps `GOAL.md` (intent, fixed constraints, open hypotheses, and what done means with its proof) and `PROGRESS.md` (current state, evidence, next move), with settled forks in `DECISIONS.md`. Existing packages are reconciled against the current request and repository before reuse.

## How to use it

After installation, put `/moto` in front of whatever you want:

```text
/moto retries are sending users two notifications

/moto I want a first-time creator to end up with a character they want to keep refining, without taking control away from experienced creators

/moto I'm going to bed. Work through the remaining items in this goal and don't stop
```

On hosts without slash commands, say `Use moto: <your wish>`. Correct the playback if it misread you, answer the decisions it brings, and let it carry the rest. If the host ends execution before completion, resume through its continuation mechanism; the goal package preserves the state.

The model-invoked disciplines trigger on their own when a task matches their descriptions, or on request:

```text
Before we commit to this, bring me only the decisions that are mine to make, with options I can try.

Convene the experts this redesign needs, including fields I haven't thought of, and show me what each one changes.

Research how creators actually build characters today from their own forum threads and tutorials, look for evidence against my assumption, and tell me what to prototype.

That's the second time I've had to say this. Make it impossible to get wrong again.

Split this cross-module change across focused workers with shared context, resolve mid-flight contract questions yourself, and verify functionality end-to-end without premature review churn.

Review this service boundary and recommend the simplest architecture that meets these quality requirements.

Review this checkout flow's interaction: missing states, error recovery, undo, keyboard access, and expert shortcuts.

Dogfood http://localhost:3000 end-to-end and give blunt feedback on missing workflow steps, interaction friction, UI craft, information density, and AI slop.

Rewrite this prompt around intent, reasons, and judgment; give me concrete checks for whether behavior improves.

Use study-codebase to study <repository URL or local path>, explain its core design, and publish the learning note as a GitHub Gist.

Explain this mechanism from a concrete example, introduce prerequisites in order, and distinguish verified facts from assumptions.
```

## How study-codebase works

The study follows a representative user action through the source at an identified revision, explaining the project's purpose, architecture and important dependencies, core implementation, and worthwhile design lessons. The main text teaches through natural language and concrete examples and can be understood without opening source links. Most evidence is grouped in a source-reading appendix, with occasional inline references where immediate verification helps; inferred rationale and unverified behavior remain explicit. A short reading route and a proposed small implementation exercise help the reader turn understanding into practice. Building the exercise is a separate task.

The output is a standalone Markdown note in the user's language. When Gist delivery is requested, the skill publishes the completed note and verifies the uploaded content and visibility. It honors requested visibility and otherwise uses a secret Gist, which is unlisted but readable by anyone with the URL. Publishing requires an authenticated GitHub tool or CLI; if unavailable, the completed local note is preserved and publication is reported as blocked. A study request alone keeps delivery local.

## Design principles

- **Humans judge values; agents bring expertise; structure provides reliability.** The user decides who the product is for, which way to lean when goals conflict, and what is unacceptable. Everything evidence or an experiment can settle is the agent's to settle.
- **A wish is a hypothesis, not a specification.** Separate the goal from the solutions suggested in passing. Challenge with evidence; leave direction with the user.
- **Depth follows the problem.** Expertise breadth, research depth, alternatives, and verification strength scale with uncertainty, blast radius, and reversibility, and stop when more work would not change the result.
- **The problem picks the experts.** Fields are discovered from the goal, not from what the user happened to mention; each expert forms its first answer in its own context without seeing the suggested solution, disagreements between fields are worked through rounds until no position moves, and one owner merges the outcome.
- **The world tests what the model believes.** Model knowledge generates hypotheses; primary sources, disconfirming evidence, and experiments decide them.
- **Earn every interruption.** Reversible work proceeds and is presented afterward. A question reaches the user only when it is theirs alone, with concrete or playable options, evidence, and a recommendation.
- **Understanding is the goal, not output volume.** Spend agent effort to protect human attention: preserve receipts, modality, and uncertainty, build causal mental models in dependency order, and keep communication principles independent of any specific medium.
- **Say it once.** Apply a one-time correction locally. For recurring problems, prefer structural fixes or checks and reserve written guidance for decisions that need judgment.
- **Checking off means evidence.** Acceptance requires observed results from a command, repeatable user procedure, or explicit human review. Failed required regression prevents completion; weakening the goal cannot make an implementation correct.
- **Explain why; leave room for judgment.** State intent, causal trade-offs, and observable completion. Fix a procedure only when its order is required for correctness, authorization, reproducibility, or the user's chosen process.
- **Orchestration aligns intent, not ceremony.** Gather shared context once before splitting work, keep design and acceptance with one owner, race independent attempts only where being wrong is expensive, drive slices straight to end-to-end functional verification, and save heavyweight review for stage integration.
- **Architecture starts with forces, not patterns.** Business outcomes, quality scenarios, constraints, and credible change determine structure and technology; every layer and extension point must pay for itself.
- **Interaction lowers cognitive cost.** Scale capability through restraint, opinionated defaults, and contextual or command-indexed depth rather than stacking features onto the screen; design each action as a full state lifecycle with cheap recovery.
- **Products prove themselves in live use.** Experience a running product blind before reading its code; weigh feature closure, click tax, visual hierarchy, density for the surface's mode, and unchosen AI-slop defaults from real end-to-end journeys.
- **Explain the job behind the prompt.** Give the model the context to judge unfamiliar cases. For example, ask it to distinguish first-use confusion from friction that recurs on every visit. That distinction tells it why to repeat a task and when it has seen enough.
- **Learning follows mechanisms.** Trace concrete behavior through source, explain design costs as well as benefits, and extract a small exercise that tests understanding.
- **Files carry state only when work outlives the context.** Intent, completion criteria, decisions, and progress survive across agents and context windows; short tasks write nothing.

## Repository structure

```text
skills/
├── moto/
│   ├── SKILL.md      # the entry: wish reading, sizing, routing, autonomy, proof
│   └── templates/    # GOAL and PROGRESS skeletons for long-running work
├── decision-gate/
│   └── templates/    # decision brief and durable decision record
├── expert-panel/
│   └── templates/    # scout brief, expert brief, follow-up round, open-points ledger
├── research-first/
│   └── templates/    # findings skeleton with labeled evidence
├── encode-lessons/
│   └── templates/    # rule table pairing each rule with its enforcement
├── agent-orchestration/
│   ├── references/   # hc, subagent, and worktree dispatch mechanics
│   └── templates/    # worker brief and escalation/completion report skeletons
├── architecture-design/
├── interaction-design/
│   ├── references/   # modern restraint cases, patterns, evaluation, CLI, i18n, AI
│   └── templates/    # interaction spec and review skeletons
├── product-dogfood/
│   ├── references/   # five critique lenses and ego-lite-preferred web exploration
│   └── templates/    # prioritized dogfood critique skeleton
├── better-prompt/
│   ├── references/   # domain guides, model adaptation, evaluation
│   └── templates/    # prompt delivery skeleton
├── study-codebase/
│   ├── references/   # Gist publication and verification
│   └── templates/    # source-backed study note and learning exercise
└── human-understanding/
    └── references/   # comprehension, fidelity, and non-regression evaluation
```

`skills/` is the only distribution source of truth. Each skill keeps its decision-making discipline in `SKILL.md`, puts copyable artifact skeletons under `templates/`, and puts load-on-demand deep guidance under `references/`. All skill content is written in English.

When adding or removing a skill, update the skills tables in both READMEs and verify discovery locally:

```bash
npx -y skills add . --list
```
