# ITI Precision Prompting — v0.1.0

**Organization:** Interstellar Technologies Initiative, LLC  
**Published:** 2026-12-13  
**Status:** Public working methodology; comparative effectiveness not yet validated  
**Disclosure:** Founder-directed, AI/SI-assisted drafting.

> Intensity through execution, not volume.

## Purpose and inspiration

ITI Precision Prompting is an iterative human-directed, AI-assisted development methodology. It aims to preserve ambitious creative exploration while replacing shouting, repeated demands and vague claims of completion with precise instructions, bounded experimentation and observable evidence.

The founder identifies xQc's Rage Prompting demonstrations as a creative inspiration: the willingness to challenge perceived limits and keep experimenting. ITI's adaptation is intentionally calm. Related inspiration includes Lauren Tan (@poteto) and her discussion of engineering constraints, input quality and verification, credited in our [existing educational lesson](lessons/github-life-library-and-prompting.md). These are acknowledgments of inspiration, not affiliations, endorsements, quotations or claims of ownership over established engineering practices.

This is a proposed workflow, not proof that calm prompts outperform other prompting styles or that AI replaces software engineers.

## Principles

1. **Creative freedom, explicit constraints.** Define the outcome, non-negotiable requirements, scope, resources and acceptance criteria. Allow competing solutions within those boundaries.
2. **Build, not merely describe.** When authorized tools and workspace access permit, implement an executable increment. Otherwise report the exact blocker.
3. **Parallel exploration.** When supported, assign independent agents or branches to alternatives; isolate write scopes and compare results against shared criteria.
4. **Adversarial and emergent-behavior testing.** Challenge assumptions, test edge cases and interactions between subsystems, and preserve counterexamples.
5. **Invariant and regression testing.** Specify properties that must hold; turn reproducible defects into durable tests where practical.
6. **Measured optimization.** Establish a baseline and compare correctness, performance, resource use and maintainability under comparable conditions.
7. **Empirical verification and human authority.** Require evidence; distinguish observations, AI/SI suggestions, hypotheses, decisions and verified outcomes. Humans retain consequential approval and can reject or roll back changes.

## The development loop

Observe → Propose → Design → Build → Test → Challenge → Benchmark → Review → Integrate → Observe.

Each iteration starts from a known version, defines a bounded objective and produces evidence. If a gate fails, return to the relevant step instead of advancing on a fluent summary. Preserve dissent, failed experiments and significant corrections. Stop when acceptance criteria are met, the resource budget is reached, or a blocker requires human input. Continuity does not mean unlimited autonomous execution.

## Swarm development

A small task may only need a builder and reviewer. Larger tasks may benefit from architecture, implementation, creative exploration, integration, security, adversarial testing, performance and a supervisor role. Assign roles according to the problem, not a fixed agent count.

The supervisor coordinates interfaces, resolves conflicts with human guidance and checks evidence against acceptance criteria. A review by the same model is not automatically independent. If actual separate agents or environments are unavailable, use clearly labeled sequential review passes; do not invent agents, execution logs or independent results.

## Activation prompt (copyable)

```text
Activate ITI Precision Prompting.

Objective: [specific outcome]
Baseline: [repository, version, current behavior]
Requirements: [must-have behavior and invariants]
Constraints: [permissions, dependencies, time, compute, cost, privacy]
Acceptance criteria: [observable checks and thresholds]
Out of scope: [what must remain unchanged]

Inspect the baseline before changing it. Identify assumptions, dependencies
and risks. Explore competing approaches where useful. Use separate agents
only when supported; give each a bounded task and avoid conflicting writes.

Implement the smallest useful executable increment. Run relevant tests,
including adverse inputs, failure recovery and regression checks. Measure
against the baseline. Preserve counterexamples and record evidence.

Do not fabricate tests, agent activity, benchmarks or completion. Label
unverified results, and do not bypass permissions or safeguards. Do not
publish, spend money, deploy, change access or take other consequential
external actions unless separately authorized.

Return the version, changed files, actual commands and results, remaining
limitations, decision rationale, rollback path and next bounded iteration.
Stop at the acceptance gate or report the blocker.
```

## Example: a fictional inventory module

Goal: transfer 3 units from an inventory holding 7 into an empty destination. Expected result: source 4, destination 3, total 7. Test insufficient stock, negative quantities, interrupted transfers and repeated transaction identifiers. A duplicate request must not move stock twice. A failed transfer must leave the recorded state consistent. Compare baseline and revised test results; record what was and was not executed.

This is a synthetic teaching example, not a disclosure of a private product or a verified benchmark.

## Handoff and acceptance record

For every consequential iteration, record:

- Version, objective, scope and changed files.
- Observations and source references; AI/SI suggestions and assumptions.
- Alternatives, dissent, human decisions and rationale.
- Actual commands, test results, environment and baseline measurements.
- Remaining defects, limitations, blocked or deferred work.
- Integration decision, rollback procedure and next bounded task.

Use precise states: proposed, implemented, tested, verified, blocked, deferred, rejected or released. State what was verified and by whom or by what method. A passing test is evidence for the tested property, not universal correctness. Publication is distinct from verification.

## Evaluation and limitations

Future evaluations can compare this workflow with ordinary prompting on equivalent tasks using the same model, tools, resource budget and acceptance tests. Track pass rate, regressions, time, cost and maintainability; report failures and confounders. No comparative performance, cost savings or production-readiness claims are made in this release.

The methodology is provider-agnostic. It grants no new permissions and does not guarantee security, accuracy, privacy, financial returns or product readiness. Keep private source material and sensitive operating details out of public derivatives.

## Related reading

- [ITI Research Methodology](METHODOLOGY.md)
- [Core Loop Tuning: From Player Friction to Traceable Changes](research/2026-11-11-core-loop-tuning.md)
- [The Subfolders of Life: Better Input. Better Output.](lessons/github-life-library-and-prompting.md)
- [Lauren Tan — AI Engineer CODE talk](https://ai.engineer/code/2026/talks/lauren-tan)

See the repository [license notice](LICENSE-NOTICE.md). No third-party materials, trademarks or software are licensed by this document; this publication does not change existing licensing terms.

**ITI • Keep building.**
