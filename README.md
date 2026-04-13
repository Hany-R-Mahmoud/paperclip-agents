# paperclip-agents

Reusable Paperclip agent definitions, local specialty skills, and portability artifacts for a generic multi-agent Paperclip company.

## What This Repo Contains

- `agents/`
  - The Paperclip-facing agent wrappers.
  - These are the `AGENTS.md` files the runtime reads for each role.
  - The folder slugs still use `ttm-*` for compatibility right now, but the wrapper content now treats the generic role names as canonical.
- `skills/local/`
  - The local specialty skills each Paperclip agent depends on.
  - These remain separate from the live Paperclip wrapper logic.
- `AGENT_LIBRARY.md`
  - Human-readable map of the current 20-agent roster, source skills, and purpose of each role.
- `portable-package/`
  - Export/import artifacts for recreating the roster in another Paperclip company later.

## Design Rules For This Repo

- Do not edit the original Codex skills here as part of Paperclip wrapper work.
- Treat these roles as reusable company agents, not as one-project-only prompts.
- Prefer generic role naming over project-branded names.
- Keep the Paperclip wrapper as the place where heartbeat behavior, escalation, success contracts, and lane boundaries are hardened.

## Canonical Naming

The canonical role names are now:

- CEO
- Orchestrator
- Co-Pilot
- Pilot
- Implementer
- Architect
- Debugger
- Reviewer
- Tester
- Researcher
- Docs
- Composer
- Diagrams
- Impeccable
- Stitch
- Data AI
- Performance
- Ops
- Security
- History

Legacy `TTM` labels and `ttm-*` paths remain only as migration and compatibility surfaces.

## How This Repo Relates To Paperclip

This repo is the version-controlled source of truth for:

- the reusable Paperclip wrappers in `agents/`
- the local specialty skills in `skills/local/`
- the portability artifacts used to recreate the roster elsewhere

The live Paperclip company can evolve independently, but wrapper and roster changes should be reflected here so another company can be seeded from the same generic agent model.

## Typical Workflow

1. Update the Paperclip wrapper in `agents/<agent-slug>/AGENTS.md`
2. Update the matching specialty skill in `skills/local/<skill-slug>/SKILL.md` only when the source skill itself needs changes
3. Commit the repo changes here
4. Sync the updated wrapper set into the live Paperclip company or regenerate the portable package when needed
