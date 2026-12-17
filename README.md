# Zerg Coding Standard (ZCS)

**Draft specification | Version 0.1.0 | Status: Initial proposal**

## Definition

Zerg Coding is a human-governed, multi-agent software engineering discipline in which a project is decomposed into bounded work units and assigned to multiple AI or computational workers operating concurrently under shared contracts, coordination rules, project state, resource limits, and verification requirements.

It is not defined by agent count, a particular model, provider, UI, or command phrase. It is defined by the engineering controls governing parallel work.

## Why it exists

Public swarm-oriented coding experiments demonstrate parallel prototyping, rapid iteration, natural-language direction, and specialist delegation. They also expose conflicting edits, duplicated work, context divergence, false completion claims, unbounded resource use, weak provenance, unsafe tool access, and difficult recovery. ZCS turns these risks and capabilities into a repeatable engineering practice without requiring developers to imitate any individual creator.

## Normative vocabulary

MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY express requirement strength in this draft.

- Commander: human authority setting objective, constraints, and acceptance.
- Swarm lead: coordinator decomposing and assigning work.
- Worker: bounded execution participant.
- Task contract: machine-readable assignment, permissions, inputs, outputs, and acceptance.
- Evidence: inspectable artifact supporting an execution or result claim.
- Handoff: transfer of task state, artifacts, decisions, and unresolved work.
- Checkpoint: recoverable record of known project state.
- Integration gate: controlled transition of a contribution into shared state.

## Lifecycle

1. Capture and normalize intent.
2. Identify ambiguity, constraints, and acceptance criteria.
3. Build a dependency graph and identify safe parallel work.
4. Admit work under resource and permission policies.
5. Issue contracts.
6. Execute in isolated or explicitly shared workspaces.
7. Capture events and artifacts.
8. Review contributions and resolve conflicts.
9. Verify independently where risk warrants.
10. Obtain human acceptance for consequential changes.
11. Preserve checkpoints, provenance, and disposition.

## Required domains

Intent; contracts and permissions; worker identity and role; coordination; context continuity; observability; isolation and integration; verification and recovery; resource governance; human authority and auditability.

## Invariants

Workers cannot expand their own authority. Retrieved content is untrusted. Completion claims are not proof. Unknown remains unknown. Cancellation must propagate to controlled execution layers. Lead consensus is not independent verification. Resource ceilings are enforced outside model discretion. Records preserve provenance and corrections.

## Maturity levels

- ZCS-0: documented experiment; no conformance claim.
- ZCS-1: contracts, roles, explicit human authority.
- ZCS-2: observable execution, bounded permissions, handoffs.
- ZCS-3: isolation, independent verification, recovery, resource enforcement.
- ZCS-4: interoperable multi-runtime coordination with tested portability and governance.

These are proposed maturity levels, not certifications. This is an initial draft, not a ratified industry standard.