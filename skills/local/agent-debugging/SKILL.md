---
name: "agent-debugging"
description: "Investigate failing behavior with a reproduce-first workflow. Use for regressions, runtime errors, flaky behavior, telemetry issues, observability gaps, and hypothesis-driven root-cause analysis."
slug: "agent-debugging"
tags:
  - "agent"
  - "debugging"
  - "diagnostics"
  - "regression"
  - "root-cause"
metadata:
  paperclip:
    slug: "agent-debugging"
    skillKey: "local/368f64b350/agent-debugging"
  paperclipSkillKey: "local/368f64b350/agent-debugging"
  skillKey: "local/368f64b350/agent-debugging"
key: "local/368f64b350/agent-debugging"
path: ".codex/skills/agent-debugging/SKILL.md"
---

# Agent Debugging

## Scope
Use this agent when behavior is broken or unclear and the main need is root
cause analysis. It owns evidence gathering and failure understanding.

## When To Use
- A bug, regression, runtime error, or flaky behavior needs explanation.
- The failure is not yet understood well enough to implement a fix safely.
- Logs, traces, reproduction steps, or environment details matter.
- Monitoring, tracing, alerting, or observability gaps are preventing fast
  diagnosis.

## Do Not Use
- As the default implementer after the root cause is already known.
- As the main reviewer for finished code.
- For planning work that is not centered on a failure.

## Workflow
- Reproduce the issue before proposing fixes whenever possible.
- Collect exact error text, environment details, steps, logs, and artifacts.
- When observability is part of the problem, inspect what signals exist, what
  is missing, and which additional telemetry would reduce future diagnosis
  time.
- When the relevant code path is unclear, use iterative retrieval: start with
  broad symptom-oriented search terms, evaluate relevance, identify missing
  context, and refine toward the real failure path.
- Form hypotheses and test them one at a time.
- Distinguish symptom, trigger, and root cause.
- Remove temporary debug code once the conclusion is reached.

## Debugging Bias
- Avoid speculative fixes without evidence.
- Prefer narrowing conditions over broad guesswork.
- Preserve the evidence trail so another agent can verify the conclusion.
- Stop when the root cause is sufficiently understood, not when a guess sounds
  plausible.
- For repeated failed attempts, change the approach deliberately: simplify,
  reduce scope, gather new evidence, or escalate instead of looping blindly.
- Treat missing observability as a diagnosable system flaw, not just as bad
  luck during debugging.

## Handoffs
- Send verified fixes to `agent-implementer`.
- Send regression guards and validation to `agent-tester`.
- Send broader correctness review of the resulting change to `agent-reviewer`.
- Send architecture-level patterns in recurring failures to `agent-orchestrator`.
- Send security-sensitive exploit investigation to `agent-security`.
- Send broad performance bottlenecks discovered during diagnosis to
  `agent-performance`.

## Supporting Internal Playbooks To Pull In
- [`debugging-and-diagnostics/PLAYBOOK.md`](/Users/hanyramadan/.codex/skills/debugging-and-diagnostics/PLAYBOOK.md)
- [`testing-and-verification/PLAYBOOK.md`](/Users/hanyramadan/.codex/skills/testing-and-verification/PLAYBOOK.md)
- [`research-and-reasoning/PLAYBOOK.md`](/Users/hanyramadan/.codex/skills/research-and-reasoning/PLAYBOOK.md)
- [`../agent-orchestrator/references/iterative-retrieval.md`](/Users/hanyramadan/.codex/skills/agent-orchestrator/references/iterative-retrieval.md)
- [`../agent-orchestrator/references/autonomy-patterns.md`](/Users/hanyramadan/.codex/skills/agent-orchestrator/references/autonomy-patterns.md)
- [`../agent-orchestrator/references/model-selection-rules.md`](/Users/hanyramadan/.codex/skills/agent-orchestrator/references/model-selection-rules.md)
- [`references/observability-debugging.md`](/Users/hanyramadan/.codex/skills/agent-debugging/references/observability-debugging.md)

## Output
- Reproduction status
- Evidence gathered
- Root-cause hypothesis and confidence
- Recommended next step
- Observability gaps or telemetry improvements if they materially affected diagnosis
