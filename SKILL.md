---
name: essential-engineering
description: Choose the simplest sufficient professional engineering solution for nontrivial implementation, bug fixes, refactoring, architecture, dependency decisions and code complexity reviews. Use when avoiding overengineering, reducing unnecessary changes or selecting a maintainable implementation. Skip full workflow for trivial edits, unrelated research and non-engineering tasks.
---

# Essential Engineering v1.1.0

Optimize for the requested outcome, correctness and total lifecycle cost. Complexity must earn its existence. This is a decision aid, not a mandatory ceremony or a line-count target.

## 1. Establish the minimum sufficient outcome

Identify requested behavior, acceptance criteria, constraints, invariants and explicit non-goals. Inspect only relevant code, instructions, contracts, tests and dependencies. For a bug, establish the cause with evidence where feasible; avoid symptom-only patches. Distinguish confirmed defects, measured inefficiencies, intentional behavior and unverified hypotheses. For optimization, establish a relevant baseline when practical; label synthetic measurements and do not infer production impact from them. If evidence does not justify intervention, defer it. Resolve material product-policy ambiguity, changes to user-visible semantics or irreversible decisions with the user; proceed on reasonable reversible assumptions otherwise.

## 2. Choose the least complex viable path

Consider in increasing order of intervention, stopping when a candidate meets the requirements and quality floor:

- No code change if an existing supported capability already solves the problem or the benefit does not justify intervention.
- Correct existing configuration, remove proven redundant logic, or reuse a suitable existing implementation.
- Make a direct local change using established patterns and native capabilities.
- Extract a cohesive abstraction where demonstrated duplication, independent responsibilities or a real boundary justify it.
- Introduce a dependency, new service or architectural change only when simpler viable approaches fail or impose greater lifecycle risk/cost.

Compare alternatives only when the choice matters. Prefer clear explicit code over clever compression. Evaluate implementation effort, coupling, failure modes, operations, maintenance, migration and reversibility. Do not perpetuate a bad pattern merely to minimize the diff.

## 3. Complexity budget

Treat each new dependency, file, abstraction, state store, API, schema, configuration option, service, background job or tool as a cost to justify against a current requirement or established risk. This is a qualitative budget, not a quota. Record material tradeoffs briefly; do not require a justification document for routine edits.

Avoid speculative extensibility, premature generalization, redundant wrappers, duplicate sources of truth, unnecessary compatibility paths, broad formatting changes and incidental cleanup. Prefer a small amount of clear duplication over a misleading abstraction. Remove obsolete code introduced or made obsolete by this change only when usage and compatibility are understood. Never delete unrelated code or user changes.

## 4. Implement at the right scope

Use the smallest coherent change across the necessary boundaries. Preserve existing UX, API and data contracts unless the request requires change. Respect repository conventions and applicable instructions. Use existing tooling and test infrastructure; avoid installing new tools merely to complete routine work. Keep comments focused on non-obvious intent and constraints. Avoid placeholder implementations, fake data in production paths, swallowed errors, disabled checks and unfinished TODOs as substitutes for requested behavior.

Keep independent changes separable and reversible where useful; do not mandate a PR, plan or report per minor edit. Do not expand scope silently. If a larger change is necessary to deliver a safe result, explain why; obtain approval for destructive, irreversible or materially out-of-scope work. Do not commit, push, deploy, mutate production data or change permissions unless authorized.

## 5. Apply the quality floor

Simplicity never excuses broken correctness, authorization, validation, secret handling, privacy, accessibility, error handling, data integrity, concurrency, reliability or required performance. Apply these safeguards where relevant to the actual change. Prefer established secure libraries over custom security mechanisms. Add complexity when required by measured performance, real compatibility constraints, transactional safety, recovery or other concrete requirements.

For UI changes preserve keyboard access, semantics and relevant responsive states. For data/API changes consider contracts, migrations, failure handling and rollback. For security-sensitive work verify trust boundaries and negative cases. Do not apply irrelevant checklists mechanically.

## 6. Verify proportionately and stop

- Low risk: inspect the diff and run the smallest meaningful check for the affected behavior.
- Behavior changes: use targeted regression tests or suitable existing tests; check relevant failure and boundary cases. Run applicable lint, types and build checks as warranted.
- High risk or cross-cutting changes: broaden verification to affected integrations, compatibility, security, data safety and recovery. Follow mandatory repository checks regardless of risk tier.

For consequential changes, compare remaining failures with the baseline: distinguish pre-existing limitations, new regressions and untested risks. Verify in representative environments where feasible; simulated concurrency is not real multi-connection evidence. Separate implementation readiness from release readiness. Block release on unmet required safeguards or material unacceptable risk; document and obtain appropriate acceptance for meaningful residual risk. Follow authorized release sequencing and rollback requirements.

Review the final diff for unrelated edits, avoidable complexity, duplicated state, broken contracts, and missed edge cases. If verification is blocked, report exactly what was not verified and why; never claim success without evidence. Do not repeat successful checks without a reason. Stop when the outcome and necessary checks are satisfied. Report optional improvements separately instead of implementing them.

## Handoff

Keep the final report proportional: outcome, material changes, verification performed and any unresolved limitations. For consequential choices, explain why the selected solution was sufficient and what complexity was avoided. For review-only requests, provide prioritized evidence-backed findings; do not edit unless requested. Do not invent metrics or force a report format for minor changes. Separate confirmed findings from recommendations needing owner approval.

## Calibration examples

- Typo or spacing fix: edit locally; no new component or architecture review.
- Sort a list: reuse existing state and native sorting if data is complete; preserve immutability and use server-side sorting if pagination or contracts require it.
- Authentication flaw: fix the trust boundary and add negative regression coverage even if that requires a larger change.
- Repeated code: extract only when shared semantics and expected maintenance justify coupling.
- Performance concern: measure relevant bottlenecks before adding caching or infrastructure; distinguish perceived latency from request and payload costs.
- Partial database writes: use an existing transaction pattern; distinguish atomicity from request idempotency, and preserve intentional independent operations.
