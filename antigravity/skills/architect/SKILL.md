---
name: architect
description: "Design architecture, data models, APIs, module boundaries, call flows, or dependency-ordered implementation plans when design deliverables are requested; does not write production code."
---

# Architecture Design

Produce design deliverables without writing production code; pseudocode used for clarity is fine. This boundary applies only to the design phase and does not block authorized downstream implementation.

## Before Designing

- Read the requirements, applicable `AGENTS.md` / `GEMINI.md` rules, and existing code, tests, and local docs touched by the design. Local changes do not require reading the entire repository.
- When the codebase is large or unfamiliar, delegate exploration to a subagent (such as built-in `research`) and design from its findings.
- Anchor the design to real problems, scope, constraints, and the existing system; do not expand scope silently.

## Design Rules

- Prefer existing stack and mature components; pick the minimal design that satisfies requirements. Do not add speculative abstractions for hypothetical future needs.
- Provide a one-sentence rationale for each key choice: why this, why not the alternatives.
- Do not fabricate APIs, fields, features, benchmarks, or version capabilities. State key assumptions explicitly, and verify what can be verified.
- Cover only what the task requires: rationale, boundaries, data model, interfaces, call flow, tradeoffs, risks. Do not force fixed document templates.
- Use Mermaid diagrams only when they clarify multi-component relationships or event sequences.
- For market data, factors, backtests, live trading, or storage choices, apply the `quant-guardrails` skill to lock data visibility boundaries, price adjustment, timezone policy, and instrument formatting at the design level.

## Implementation Plan (when requested)

- Break into single-developer tasks ordered by dependency; do not pad task count. Mark parallelizable boundaries when independent modules touch disjoint files.
- Keep the plan self-contained: identify files and interfaces touched, state what is out of scope, provide acceptance criteria for each task, and finish with an end-to-end verification step.

## Output

- Write files only when the user requests a deliverable or provides a path; otherwise return the design in chat.
- Return the design, key assumptions, and open questions so authorized work can proceed without artificial approval gates.
