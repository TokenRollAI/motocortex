---
name: better-prompt
description: >-
  Write, diagnose, or improve prompts and skills for capable models. Use when
  drafting system, developer, user, or agent instructions, when responses feel
  mechanical or miss the intent, when rules conflict, or when migrating models
  or evaluating prompt changes in writing, reasoning, research, coding, or tool use.
---

Give the model the context a capable colleague would need to make good decisions on a case you haven't anticipated. Explain who will use the result, what they need to do with it, and what a mistake would cost them. Leave the route open wherever several approaches would serve them equally well.

## Find the missing judgment

Look at the actual request alongside a good result or a troublesome one. Where could a reasonable reader follow the words and still disappoint the user? A prompt asking for a "thorough incident summary" could produce a meticulous timeline while leaving the on-call engineer unsure whether to intervene.

Read what the model actually receives. A template may reintroduce a checklist the main prompt dropped. A tool may hide whether a write succeeded. Inspect relevant message roles, inserted context, tool definitions, and output schemas. Fix the cause where it lives or identify the change needed there. Preserve behaviors people already rely on.

## Write the brief in the voice you want back

Put the purpose close to the request. Explain which facts are authoritative, which constraints are fixed, and what the model may decide. Where priorities compete, describe what to protect and what can give. An observable outcome often communicates the desired depth better than a word count.

Here is how that could sound for the incident handoff.

> Help the next on-call engineer decide whether to intervene. Lead with who is still affected and what we know about recovery. Keep timestamps and units where they change that judgment. If the logs end during the rollout, say what remains unknown and which signal would confirm recovery. Include earlier events only where they explain a decision or rule out a cause.

That brief leaves the structure open. If software consumes the summary, keep its required fields and let the schema enforce their shape. If a user asks for a timeline, preserve it.

## Keep the instructions that change behavior

For each prescribed step, identify the failure it prevents. Preserve order when a later action depends on an earlier result, authorization, compliance, reproducibility, or a process the user chose. For a judgment call, describe the signal that warrants action and how to tell when enough has been done. Replace requests to narrate internal reasoning with the evidence a reader can check.

State a boundary where the decision arises and explain the safe path when it blocks progress. Use examples where words leave room for conflicting interpretations of tone, labels, or scope. Vary the cases if copying a single example would produce the wrong answer elsewhere. Read the examples and templates as instructions too.

## Draw on the relevant guidance

| What the prompt asks for | Where to look |
|---|---|
| Answers, extraction, classification, summaries, translation | [Direct response](references/domains/direct-response.md) |
| Diagnosis, math, planning, recommendations | [Reasoning and decisions](references/domains/reasoning-and-decisions.md) |
| Retrieval, verification, synthesis | [Research](references/domains/research-and-synthesis.md) |
| Software, interfaces, documents, data | [Coding and artifacts](references/domains/coding-and-artifacts.md) |
| Tools, delegated work, changes to external state | [Tool use](references/domains/tool-using-agents.md) |
| Ideas, narrative, voice, visual direction | [Creative work](references/domains/creative-work.md) |

For a named model or migration, check current official documentation and [model adaptation](references/model-adaptation.md). Keep runtime settings outside the reusable prompt.

## Test the interpretation

For a diagnosis, show the cause and the smallest useful correction. For a new or revised prompt, deliver ready-to-use text in the requested format, editing the source directly when requested. Use [the delivery template](templates/PROMPT.md) when a separate handoff helps. Compare old and new behavior on the same realistic inputs using [the evaluation guide](references/evaluation.md) when a runner is available and authorized. Otherwise give concrete checks and identify what remains untested.

## Done when

The prompt makes success recognizable, leaves meaningful choices open, and preserves the user's constraints. A reviewer can tell which cases would expose a regression and which improvements have actually been observed.
