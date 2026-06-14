# Project Goal

## North Star

Refined Plan Mode exists to make AI coding-agent plans reviewable before implementation by turning them into versioned, local artifacts with anchored browser feedback and an explicit approval gate. Think GitHub pull requests, but for plan mode.

## Who This Is For

Refined Plan Mode is for developers, maintainers, and workflow authors who want to review an agent's plan with the same care and intuitive convenience they expect from code review.

## Core Goals

1. Provide a reusable open-source plan-review workflow for multiple coding-agent harnesses.
2. Keep the review loop local-first: plans, feedback, current state, and approvals live in a `.plan-review` directory in the target workspace.
3. Make feedback precise by allowing reviewers to comment on individual lines, line ranges, and selected Markdown text.
4. Preserve agent accountability by requiring agents to read feedback, revise plans into new versions, and wait for approval before implementation unless the user explicitly overrides that gate.
5. Package the workflow in forms that agents can actually use: a browser reviewer app, portable instructions, and harness-specific integrations where they improve the experience.
6. Keep plans self-contained enough for another agent or future session to understand the goal, assumptions, risks, validation, and recovery path.

## Success Looks Like

- A user can ask an agent to use Refined Plan Mode, review the generated plan in a browser, submit anchored feedback, and receive a revised plan without losing context.
- Approval creates a clear artifact that the agent can execute deliberately.
- The `.plan-review` file convention remains simple, inspectable, and portable across agent harnesses.
- Integrations stay behaviorally consistent so the harness matters less over time.
- The reviewer app remains fast and understandable for local use, with useful draft persistence and clear status when plan files are missing or stale.
- New contributors can read the README, plugin skill, and this goal document and understand what belongs in the project.

## Non-Goals

- Refined Plan Mode is not a project management system, task tracker, or replacement for issues and pull requests.
- It is not trying to host plans, synchronize feedback through a cloud service, or become a multi-user collaboration platform in its current form.
- It should not hide or replace the agent's responsibility to reason about feedback, update the plan, and explain unsafe or conflicting requests.
- It is not a general Markdown editor; editing plan text remains the agent's job, while the browser app focuses on review and feedback.
- It should not become tightly coupled to one agent harness when the protocol can remain portable.
- It should avoid heavyweight workflow machinery when a small file-based convention is enough.

## Principles and Constraints

- Local-first is a product principle, not only an implementation detail. Users should be able to inspect and recover the workflow by reading files.
- The approval gate matters. Implementation should start only from an approved plan or an explicit user instruction to proceed.
- Feedback should be structured enough for agents to consume reliably while remaining easy for humans to write.
- The UI should feel like a focused review tool: quiet, dense, and practical rather than a planning dashboard.
- The protocol should stay additive to each agent's normal planning guidance, avoid filling context with noise, and not replace the agent's existing judgment or safety practices.
- Vite+ is the project toolchain. Use `vp install`, `vp check`, `vp test`, `vp dev`, and `vp build` rather than direct package-manager or tool invocations.

## Current Focus

- Solidify the review loop around versioned Markdown plans, anchored comments, JSON feedback, approval, and portable agent instructions.
- Build a richer reviewer UI that makes plan review feel natural, efficient, and worth using repeatedly.
- Keep installation and launch instructions clear for both local development and use from a separate target workspace.

## Open Questions

- How should Refined Plan Mode support OpenCode and Pi while keeping the protocol harness-agnostic?
- How far can the reviewer be integrated into existing workflows before a packaged app, such as Electron, becomes the more practical path?
