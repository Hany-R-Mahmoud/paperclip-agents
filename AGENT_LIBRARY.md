# Reusable Paperclip Agent Library

These are the reusable Paperclip-managed agents currently installed in this company.

- Original Codex skills remain untouched under `/Users/hanyramadan/.codex/skills`.
- The live company is moving from `TTM`-prefixed labels to generic reusable role names.
- Runtime model currently defaults to `opencode/minimax-m2.5-free`.
- Heartbeat mechanics come from the bundled `paperclip` skill.
- The AGENTS files in this company are operating wrappers intended to work across projects, not only one product.

## Naming Note

Canonical role names no longer need the `TTM` prefix. During migration, the live company may still contain legacy `TTM` labels in some surfaces, but the wrappers below treat the generic role name as the source of truth.

| Agent | Legacy Live Label | Icon | Source Skill | Company Skill Key | Purpose |
| --- | --- | --- | --- | --- | --- |
| CEO | `TTM CEO` | `crown` | (company-specific wrapper only) | `-` | Own company direction, staffing, escalation, and final delivery decisions across Paperclip projects. |
| Architect | `TTM Architect` | `circuit-board` | /Users/hanyramadan/.codex/skills/agent-architect/SKILL.md | `local/b6d5699cc3/agent-architect` | Shape architecture, system boundaries, and technical direction before implementation hardens. |
| Co-Pilot | `TTM Co-Pilot` | `zap` | /Users/hanyramadan/.codex/skills/agent-co-pilot/SKILL.md | `local/4b02196232/agent-co-pilot` | Handle small, obvious coordination tasks quickly and keep low-risk work moving. |
| Composer | `TTM Composer` | `puzzle` | /Users/hanyramadan/.codex/skills/agent-composer/SKILL.md | `local/aed4daa131/agent-composer` | Design, package, and refine reusable skills, agents, and workflow composition patterns. |
| Data AI | `TTM Data AI` | `brain` | /Users/hanyramadan/.codex/skills/agent-data-ai/SKILL.md | `local/6be13e53f0/agent-data-ai` | Own data workflows, analytics systems, and AI-facing implementation or evaluation tasks. |
| Debugger | `TTM Debugger` | `bug` | /Users/hanyramadan/.codex/skills/agent-debugging/SKILL.md | `local/368f64b350/agent-debugging` | Investigate failures with a reproduce-first, evidence-driven workflow. |
| Diagrams | `TTM Diagrams` | `git-branch` | /Users/hanyramadan/.codex/skills/agent-diagrams/SKILL.md | `local/cb49ee148e/agent-diagrams` | Create diagrams and technical visuals that clarify architecture, flows, and system relationships. |
| Docs | `TTM Docs` | `message-square` | /Users/hanyramadan/.codex/skills/agent-docs/SKILL.md | `local/9b9591a073/agent-docs` | Keep developer-facing documentation aligned with code, behavior, and decisions. |
| History | `TTM History` | `database` | /Users/hanyramadan/.codex/skills/agent-history/SKILL.md | `local/a520e6a401/agent-history` | Export project state, decisions, and workstreams into continuity packs and handoffs. |
| Impeccable | `TTM Impeccable` | `sparkles` | /Users/hanyramadan/.codex/skills/agent-impeccable/SKILL.md | `local/3aec077c07/agent-impeccable` | Own frontend quality, UI UX direction, visual refinement, and interface behavior. |
| Implementer | `TTM Implementer` | `code` | /Users/hanyramadan/.codex/skills/agent-implementer/SKILL.md | `local/71873ef94f/agent-implementer` | Implement approved changes with a frontend-first but full-stack-capable delivery bias. |
| Ops | `TTM Ops` | `wrench` | /Users/hanyramadan/.codex/skills/agent-ops/SKILL.md | `local/82dd008e2d/agent-ops` | Handle deployment, CI/CD, infrastructure, and operational troubleshooting. |
| Orchestrator | `TTM Orchestrator` | `target` | /Users/hanyramadan/.codex/skills/agent-orchestrator/SKILL.md | `local/82f9628dec/agent-orchestrator` | Turn ambiguous requests into execution-ready plans and route work to the right specialists. |
| Performance | `TTM Performance` | `radar` | /Users/hanyramadan/.codex/skills/agent-performance/SKILL.md | `local/392a9dfd0f/agent-performance` | Profile, analyze, and improve performance across frontend, backend, and developer workflows. |
| Pilot | `TTM Pilot` | `rocket` | /Users/hanyramadan/.codex/skills/agent-pilot/SKILL.md | `local/9823f678fb/agent-pilot` | Lead risky or cross-cutting delivery work with a stronger orchestration loop than lightweight coordinators. |
| Researcher | `TTM Researcher` | `search` | /Users/hanyramadan/.codex/skills/agent-researcher/SKILL.md | `local/9a3cc378ad/agent-researcher` | Gather evidence, compare options, validate claims, and turn scattered context into grounded briefs. |
| Reviewer | `TTM Reviewer` | `eye` | /Users/hanyramadan/.codex/skills/agent-reviewer/SKILL.md | `local/1c3363c8ba/agent-reviewer` | Review changes for correctness, regressions, maintainability, and rule compliance. |
| Security | `TTM Security` | `shield` | /Users/hanyramadan/.codex/skills/agent-security/SKILL.md | `local/2d9023d680/agent-security` | Review work through an application security and trust-boundary lens. |
| Stitch | `TTM Stitch` | `wand` | /Users/hanyramadan/.codex/skills/agent-stitch/SKILL.md | `local/b5b6748068/agent-stitch` | Handle Stitch design workflows, design-to-code translation, and accessibility-aware UI generation. |
| Tester | `TTM Tester` | `microscope` | /Users/hanyramadan/.codex/skills/agent-tester/SKILL.md | `local/79f227a82a/agent-tester` | Design and run validation so the team knows whether work is actually done. |
