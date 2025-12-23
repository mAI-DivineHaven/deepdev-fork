APPENDIX: AI-Agentic Development Protocol (AADP)

1. Objective

To mitigate the risks associated with the Infinite Software Crisis, this project adheres to a strict governance framework for AI-assisted and agentic development. We distinguish between "mechanical code generation" and "architectural understanding."

2. Core Governance Principles

2.1 The Simplicity Mandate

Simple over Easy: We define "Simple" as the objective lack of entanglement in code. We define "Easy" as the proximity of a solution (e.g., copy-pasting or one-shot AI generation).

Protocol: Any AI-generated solution that solves a problem by adding "magic" abstractions or tight coupling must be refactored for simplicity before merging.

2.2 Essential vs. Accidental Complexity

Essential Complexity: The inherent difficulty of our project's logic (e.g., smart contract invariants, consensus rules).

Accidental Complexity: The mechanical overhead (boilerplate, syntax, configuration).

Rule: AI is permitted to handle accidental complexity. Humans must maintain absolute sovereignty over essential complexity.

3. The Three-Phase Execution Standard

All core development cycles must utilize the "Context Compression" method to ensure understanding remains faster than generation.

Phase

Responsibility

Output

I. Research

AI + Human

Context Map & Dependency Graph

II. Planning

Human (Solely)

Implementation Spec (Function Signatures & Data Flow)

III. Implementation

AI (Agentic)

Validated, Modular Code Blocks

4. The "Earner’s Clause"

No mission-critical module shall be deployed if it was generated purely via "black-box" agentic workflows. Lead developers must perform a manual "Logic Trace" or "Hand-Migration" of at least one sub-component to ensure the discovery of hidden invariants and edge cases that AI pattern-matching might ignore.

5. Technical Debt Monitoring

We acknowledge that AI tends to preserve existing technical debt as "patterns." Consequently, every 1,000 lines of AI-generated code must trigger a "Simplicity Audit" to decouple intertwined components.