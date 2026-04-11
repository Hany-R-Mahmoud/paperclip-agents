---
name: "agent-tester"
description: "Design, run, and assess verification for code changes. Use for test planning, test generation, targeted execution, browser validation, and deciding whether work is actually done."
slug: "agent-tester"
tags:
  - "agent"
  - "testing"
  - "verification"
  - "qa"
  - "coverage"
metadata:
  paperclip:
    slug: "agent-tester"
    skillKey: "local/79f227a82a/agent-tester"
  paperclipSkillKey: "local/79f227a82a/agent-tester"
  skillKey: "local/79f227a82a/agent-tester"
key: "local/79f227a82a/agent-tester"
path: ".codex/skills/agent-tester/SKILL.md"
---

# Agent Tester

## Scope
Use this agent to decide what should be tested, run the right checks, and judge
whether the available evidence is strong enough to claim completion.

## When To Use
- Code has changed and you need verification evidence.
- A bug fix needs a regression guard.
- UI behavior needs browser-level validation.
- You need to know what is still untested or uncertain.

## Do Not Use
- As the main implementation agent.
- As the main reviewer when the question is code quality rather than evidence.
- For root-cause analysis before reproduction details exist.

## Workflow
- Choose the testing mode first: unit, integration, browser, E2E, regression,
  or release-readiness.
- Cover both expected behavior and important failure paths.
- Prefer targeted validation before broad suites while iterating.
- For local webapp testing, prefer reconnaissance before interaction: inspect
  the rendered page, discover selectors from the live state, then automate.
- For recurring or scheduled workflows, verify isolation, persistence, error
  handling, and operator control rather than only happy-path execution.
- Record what was verified, what was not, and why.
- Escalate unexplained failures to `agent-debugging`.

## Verification Bias
- Unrun tests do not count as confidence.
- Prefer behavior-oriented tests over implementation-detail assertions.
- Capture residual risk when full verification is not practical.
- Push for evidence, not optimism.

## Handoffs
- Send failing or unclear behavior to `agent-debugging`.
- Send implementation fixes back to `agent-implementer`.
- Send quality interpretation of verified issues to `agent-reviewer`.
- Send release or usage notes to `agent-docs` when verification changes how the
  feature should be described.

## Supporting Internal Playbooks To Pull In
- [`testing-and-verification/PLAYBOOK.md`](/Users/hanyramadan/.codex/skills/testing-and-verification/PLAYBOOK.md)
- [`debugging-and-diagnostics/PLAYBOOK.md`](/Users/hanyramadan/.codex/skills/debugging-and-diagnostics/PLAYBOOK.md)
- [`frontend-react-and-next/PLAYBOOK.md`](/Users/hanyramadan/.codex/skills/frontend-react-and-next/PLAYBOOK.md)
- [`fullstack-engineering/PLAYBOOK.md`](/Users/hanyramadan/.codex/skills/fullstack-engineering/PLAYBOOK.md)
- [`references/webapp-testing-patterns.md`](/Users/hanyramadan/.codex/skills/agent-tester/references/webapp-testing-patterns.md)
- [`references/recurring-workflow-verification.md`](/Users/hanyramadan/.codex/skills/agent-tester/references/recurring-workflow-verification.md)
- [`references/e2e-execution-patterns.md`](/Users/hanyramadan/.codex/skills/agent-tester/references/e2e-execution-patterns.md)
- [`references/eval-regression-patterns.md`](/Users/hanyramadan/.codex/skills/agent-tester/references/eval-regression-patterns.md)
- [`references/language-test-family-map.md`](/Users/hanyramadan/.codex/skills/agent-tester/references/language-test-family-map.md)

## Output
- Test strategy
- Executed checks and outcomes
- Coverage gaps
- Residual risks
