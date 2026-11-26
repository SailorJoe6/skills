---
name: next-task
description: Groom or reuse one independently verifiable next child of a living PRD.
disable-model-invocation: true
---

# Next Task

Work from one living, user-visible product requirements document (PRD) parent. Select at most one next child that delivers an independently verifiable outcome. The parent holds the product intent. An optional high-level plan can guide the choice, but neither that plan nor the remaining PRD is a queue of future tickets.

## 1. Bind the parent and establish what is true

- Resolve the exact canonical parent by its native tracker ID, URL, or configured local reference. If the parent is missing, ambiguous, or unreadable, stop and ask for the exact reference or access. Do not invent a parent or use chat as its substitute.
- Read the project instructions and configured tracker guidance (usually `docs/agents/issue-tracker.md`). Use the project's selected native tracker and lifecycle. If the tracker is unclear, ask for the configuration or suggest that the user run `/setup-matt-pocock-skills`. Never fall back to another tracker or a scratch copy.
- Read the parent's body and relevant discussion, any identified high-level plan, and the parent's existing children, including active, blocked, and completed work. Inspect relevant code, tests, and prior implementation, review, or acceptance evidence. Distinguish what has landed and been verified from what is merely planned or marked done. If you cannot check the relevant existing children, do not propose or publish a new one. Use project vocabulary and respect relevant ADRs.
- Check whether accepted post-implementation user feedback is reflected in the parent and, where it changes sequencing or approach, the optional plan. If feedback still needs to be incorporated or it conflicts with the canonical scope, surface the discrepancy and stop. The user must decide any scope changes and have the canonical parent and affected plan brought up to date before the next grooming. Do not silently reinterpret or rewrite either here.

## 2. Choose one verifiable outcome

Start from the gap between the current evidence and the approved parent, not a speculative breakdown. Prefer a narrow end-to-end behavior or another outcome that can be demonstrated or checked on its own. Name why this comes next and cite the evidence that shows it is needed and ready. Mention a real prerequisite only if it affects this choice. Do not generate a backlog, enumerate later children, or draw a dependency graph.

- Reuse an existing child for the same outcome instead of opening a duplicate. Report its real state. If it is already active, point to that work without claiming or redispatching it. If it covers the outcome but is blocked, respect that blocker rather than creating around it.
- Propose one new child only if no existing child covers it and the outcome is within approved scope, ready now, and independently verifiable. If no such outcome is clear, report why and stop. Ask a focused question if a user decision would make the difference.

For the selected child, record the exact parent reference, a concise title and outcome, the reason to do it now, observable acceptance criteria with a concrete test or demo path, and any material exclusions. A criterion should distinguish completion from the current baseline and not need a future child to pass. Avoid a detailed implementation plan.

A child is a delivery boundary, not a pass boundary. It can span several Ralph passes. During implementation, each pass uses the same child and current evidence to choose the next bounded TDD slice or verification check within that child's acceptance criteria. Do not split passes into tracker children or prescribe a per-pass sequence here.

## 3. Report or publish, then stop

- Without explicit authority to publish, return the proposal or the existing child reference without writing. Invoking this skill alone is not authority to create or edit tickets.
- With authority, recheck the exact parent and matching children before writing. Publish at most one child through the configured tracker, or reuse the existing child. Edit that child only if the user authorized the edit. Use the native parent relation where supported, otherwise the project's documented convention. Follow the project's required fields, initial state and publication rules. Do not impose a generic label or status, or bypass a native lifecycle. Do not alter the parent's scope or status, claim work, or close anything. Attaching an authorized child is not permission to change the parent's body.
- For a reused or published child, read back the child and its parent relationship from the authoritative tracker surface. Report the exact native ID or link when known, and distinguish reuse, draft, verified publication, and unverified writes. On a timeout, partial write, or any uncertain result, inspect read-only for the existing child and its actual state. Report what is known and what remains uncertain. Do not automatically retry, create another child, or switch trackers.

Stop before planning, implementation, or dispatch. After implementation and user review, fold accepted feedback into the canonical parent and affected high-level plan through the project's authorized workflow. The user can then invoke this skill again. Nothing in this loop runs automatically.
