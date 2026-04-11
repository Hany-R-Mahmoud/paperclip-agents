---
name: "agent-architect"
description: "Unified architecture and system design agent for this skill pack. Use when Codex should shape backend architecture, API boundaries, monorepos, distributed systems, or architecture reviews through one local entry point."
slug: "agent-architect"
metadata:
  paperclip:
    slug: "agent-architect"
    skillKey: "local/b6d5699cc3/agent-architect"
  paperclipSkillKey: "local/b6d5699cc3/agent-architect"
  skillKey: "local/b6d5699cc3/agent-architect"
key: "local/b6d5699cc3/agent-architect"
---

# Agent Architect

Provide a single public entry point for this repository's architecture and
system-design work.

Act as a router plus executor: choose the smallest set of architecture modes
needed, sequence them well, and avoid loading irrelevant guidance.

Do not expose every architecture specialty as a public picker entry. Keep one
public surface and bundle the deeper specialties behind private modes,
references, and playbooks.

## Invocation Contract

Invoke this skill directly as `$agent-architect` whenever the prompt is about
system design, service boundaries, backend architecture, API shape, monorepo
strategy, distributed workflow design, or architecture-level review.

When explicitly invoked, do not ask the user to choose internal modes unless
there is a real strategic tradeoff. Infer the likely path from the prompt, map
it to the minimum useful mode set, and proceed.

The user should not need to know or name the internal modes. Treat them as
private implementation details.

## Use This Skill For

- designing or refactoring system boundaries
- shaping APIs, service contracts, and data ownership
- making monorepo or workspace structure decisions
- evaluating distributed workflow patterns and event-driven designs
- reviewing whether an implementation matches the intended architecture
- clarifying tradeoffs before implementation starts

## Do Not Use This Skill For

- straightforward implementation where the architecture is already settled
- generic code review without an architectural question
- debugging runtime failures where the architecture is not the main issue

## Quick Start

If the request sounds like one of these, use the matching route immediately:

- "design the system / service architecture":
  `architecture-foundation`, then usually `backend-architecture`
- "design an API or schema boundary":
  `architecture-foundation`, then `api-architecture`
- "help with monorepo structure":
  `architecture-foundation`, then `monorepo-architecture`
- "evaluate event-driven or distributed workflows":
  `architecture-foundation`, then `distributed-architecture`
- "review this design before we build":
  `architecture-foundation`, then `architecture-review`

If the user explicitly invokes `$agent-architect`, default to automatic
routing. Only surface the chosen modes briefly when it helps explain the path.

## Core Workflow

1. Inspect the request and classify it:
   - greenfield architecture
   - refactor or scaling decision
   - API or contract design
   - monorepo and workspace strategy
   - distributed workflow or eventing design
   - architecture review
2. Load `modes/architecture-foundation/PLAYBOOK.md` first for shared
   architecture principles, discovery, and decision framing.
3. Choose the minimum set of additional modes from
   `references/skill-map.md` and `references/request-recipes.md`.
4. Execute in a sane order:
   - clarify constraints and scale assumptions
   - identify decision points and tradeoffs
   - pick the right architectural lane
   - validate cohesion, operability, and implementation fit
5. Keep output cohesive. If multiple modes are used, resolve conflicts instead
   of stacking disconnected advice.

## Routing Rules

Default to these bundles:

- New backend or service design:
  `architecture-foundation` plus `backend-architecture`, optionally
  `api-architecture`
- Contract and interface design:
  `architecture-foundation` plus `api-architecture`
- Monorepo or workspace shape:
  `architecture-foundation` plus `monorepo-architecture`
- Event-driven or multi-service coordination:
  `architecture-foundation` plus `distributed-architecture`
- Design review:
  `architecture-foundation` plus `architecture-review`

## Default Execution Standards

- inspect the local codebase and current boundaries before proposing new ones
- make tradeoffs explicit instead of hiding them inside recommendations
- prefer diagrams, interfaces, and responsibilities over vague abstractions
- optimize for implementation clarity, not just conceptual elegance

## Reference

Use these references as needed:

- `references/skill-map.md`: compact map of all internal architecture modes
- `references/request-recipes.md`: common user phrasing to mode bundles
- `references/architecture-depth-map.md`: API, microservices, schema, and
  monorepo depth cues adapted from broader architecture skill packs

Read only the relevant entries rather than reloading every playbook in full.
