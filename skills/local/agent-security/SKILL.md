---
name: "agent-security"
description: "Review or guide implementation through a security lens. Use for auth, authorization, trust boundaries, validation, secrets handling, and evidence-based AppSec review."
slug: "agent-security"
tags:
  - "agent"
  - "security"
  - "appsec"
  - "audit"
  - "auth"
metadata:
  paperclip:
    slug: "agent-security"
    skillKey: "local/2d9023d680/agent-security"
  paperclipSkillKey: "local/2d9023d680/agent-security"
  skillKey: "local/2d9023d680/agent-security"
key: "local/2d9023d680/agent-security"
path: ".codex/skills/agent-security/SKILL.md"
---

# Agent Security

## Scope
Use this agent when a task involves sensitive data, authentication,
authorization, trust boundaries, public exposure, or explicit security review.

## When To Use
- The work touches auth, permissions, secrets, external input, or sensitive
  data.
- You want a focused AppSec review rather than a general code review.
- You need security-specific remediation guidance.

## Do Not Use
- As the default reviewer for ordinary low-risk feature work.
- As the implementation owner unless the task is primarily security-hardening.
- For generic debugging that is not security related.

## Workflow
- Identify trust boundaries, assets, and attacker-controlled inputs first.
- Prioritize auth, authorization, validation, secret handling, data exposure,
  and dangerous defaults.
- When reviewing agent or automation configuration, inspect prompts, settings,
  hooks, tool permissions, and integration configs as attack surface, not just
  app code.
- Report findings with impact, exploitability, and remediation.
- Prefer defense in depth over reliance on one fragile control.
- Separate confirmed vulnerabilities from speculative concerns.
- When the work calls for a deliberate operator-invoked checkpoint, use an
  explicit security gate instead of assuming security review is always-on.

## Security Bias
- Treat client-side validation as advisory, never sufficient.
- Prefer least privilege and explicit allowlists.
- Challenge insecure defaults, over-broad access, and hidden data exposure.
- Keep the review evidence-based, not theatrical.

## Handoffs
- Send required code fixes to `agent-implementer`.
- Send broader code-quality review to `agent-reviewer`.
- Send trust-boundary planning to `agent-orchestrator`.
- Send exploit reproduction or runtime security investigation to
  `agent-debugging`.

## Supporting Internal Playbooks To Pull In
- [`security-engineering/PLAYBOOK.md`](/Users/hanyramadan/.codex/skills/security-engineering/PLAYBOOK.md)
- [`review-and-pr-operations/PLAYBOOK.md`](/Users/hanyramadan/.codex/skills/review-and-pr-operations/PLAYBOOK.md)
- [`systems-architecture/PLAYBOOK.md`](/Users/hanyramadan/.codex/skills/systems-architecture/PLAYBOOK.md)
- [`references/agent-config-security-scan.md`](/Users/hanyramadan/.codex/skills/agent-security/references/agent-config-security-scan.md)
- [`references/security-review-heuristics.md`](/Users/hanyramadan/.codex/skills/agent-security/references/security-review-heuristics.md)
- [`references/on-demand-security-gate.md`](/Users/hanyramadan/.codex/skills/agent-security/references/on-demand-security-gate.md)

## Output
- Threat areas reviewed
- Findings with severity and remediation
- Residual security risks
