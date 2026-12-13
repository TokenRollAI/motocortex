---
name: architecture-design
description: >-
  Design or review software architecture and technology choices. Use when
  deciding module, service, integration, or data boundaries, state ownership,
  consistency, failure behavior, migration paths, or when investigating tight
  coupling, leaky abstractions, speculative extensions, or unnecessary layers.
---

Help the team make a commitment it can explain and live with. Find the simplest design that protects what matters today and leaves room for the changes that would be expensive to handle later. Match the deliverable to the request. A focused review can end with a finding and its consequence.

## Start with a case the design has to handle

Trace a real user or caller action through the existing code, schemas, dependencies, and deployment. Locate who owns the facts, who can write them, and which business guarantees have to survive a failure. Give broad goals such as "resilient" a concrete meaning by describing the load or fault and the response the caller needs. Label estimates where targets are still unknown.

Consider a booking that succeeds just before the connection drops. What identifies a repeat request? Which component can tell the caller a seat is theirs? What happens if confirmation email fails? The answers may justify a transaction around seat allocation while allowing notifications to catch up independently.

## Explain what each boundary buys

Draw a boundary where it protects a guarantee, contains a failure, isolates frequent change, or lets teams deploy independently. Name the cost in coordination, consistency, operation, or debugging. A wrapper around a single provider can be worthwhile when it isolates a volatile protocol. A pass-through that repeats the provider's entire API leaves the same change spread across more files.

Use existing platform capabilities and team knowledge as the baseline. Consider a new service, queue, framework, or extension point when you can identify the pressure that pays for it. For future flexibility, weigh both the likelihood of a specific change and the cost of making it later. Show what stays simple if the team waits.

## Test the recommendation

Compare viable choices on the same workload, failure, and plausible change. Check current official sources for material limits, pricing, quotas, and semantics. If an uncertain technical claim drives the decision and execution is in scope, try a small benchmark or experiment against that claim.

Recommend a direction, the downside it accepts, and what would make you reconsider. Resolve local details yourself. Before committing dependent work, bring unresolved choices about ownership, external contracts, consistency, or costly migrations to the user with their consequences. Follow the project's decision record conventions when the design needs to outlive the discussion.

## Done when

A maintainer can follow the critical path through a partial failure, identify who protects each guarantee, and explain why the proposed structure earns its cost. Evidence and open risks are distinguishable.
