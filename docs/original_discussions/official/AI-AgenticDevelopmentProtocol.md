# AI‑Agentic Development Protocol (AADP) ✅

> An operational governance framework to reduce risk from agentic AI in software development. Focus: preserve human understanding, minimize accidental complexity, and enforce reproducible, auditable workflows.

---

## Table of contents
1. [Objective](#objective) ✳️  
2. [Definitions](#definitions) 📚  
3. [Core Governance Principles](#core-governance-principles) 🔧  
   - [Simplicity Mandate](#simplicity-mandate) ⚖️  
   - [Essential vs. Accidental Complexity](#essential-vs-accidental-complexity) 🔍  
4. [Three‑Phase Execution Standard](#three-phase-execution-standard) 🔁  
5. [The Earner’s Clause](#the-earners-clause) 🧭  
6. [Technical‑Debt Monitoring](#technical-debt-monitoring) 📈

---

## Objective
To mitigate risks associated with the “Infinite Software Crisis”, the AADP enforces a strict governance framework for AI‑assisted and agentic development. The protocol distinguishes mechanical code generation from human architectural understanding, and ensures humans retain authority over core logic.

---

## Definitions
- **Context Compression** — The practice of creating compact, human‑readable maps of system context so understanding remains faster than generation.  
- **Logic Trace / Hand‑Migration** — A manual re‑implementation or walk‑through by a human to verify hidden invariants and edge cases.  
- **Simplicity Audit** — A review focused on decoupling and reducing entanglement introduced by AI‑generated code.

---

## Core Governance Principles

### Simplicity Mandate ⚖️
- Principle: Prefer **Simple** (low entanglement, clear boundaries) over **Easy** (quick copy/paste or one‑shot AI output).  
- Rule: Any AI‑generated solution that resolves a problem by introducing “magic” abstractions or tight coupling **must be refactored for simplicity** before merging.  
- Practice: Include a small, targeted test and a short rationale in the PR describing how the simplification reduces entanglement.

> **Note:** "Simple" is judged by objective code entanglement and maintainability metrics, not by immediate developer convenience.

---

### Essential vs. Accidental Complexity 🔍
- **Essential complexity:** The domain‑specific, unavoidable difficulty (e.g., smart contract invariants, consensus rules).  
- **Accidental complexity:** Mechanical overhead (boilerplate, configuration, incidental patterns).  
- Rule: AI may address accidental complexity, but **humans retain exclusive sovereignty** over essential complexity and design decisions.

---

## Three‑Phase Execution Standard 🔁
All core development cycles must follow the Three‑Phase Execution Standard and use **Context Compression** to keep human understanding ahead of generation speed.

| Phase | Responsibility | Output |
|---|---:|---|
| I — Research | AI + Human | **Context Map** & **Dependency Graph** |
| II — Planning | **Human (solely)** | Implementation spec (function signatures, data flows) |
| III — Implementation | AI (agentic) | Validated, modular code blocks (with tests and review notes) |

- Humans must author Phase II (Planning) entirely — this ensures the intended architecture is explicit and auditable.  
- Phase III outputs must include short, human‑readable validation notes describing verification steps performed.

---

## The Earner’s Clause 🧭
No mission‑critical module may be deployed if it was produced solely via black‑box, agentic workflows.

**Requirements:**
- Lead developer must perform a manual **Logic Trace** of at least one sub‑component (re‑implement or deeply inspect behavior).  
- Document the Logic Trace in the PR: what was re‑implemented, key findings, and whether any hidden invariants or edge cases were discovered.

**Purpose:** detect and address pattern‑matching blind spots of AI models.

---

## Technical‑Debt Monitoring 📈
AI tends to replicate existing patterns — including technical debt.

**Policy:**
- For every **1,000 lines of AI‑generated code**, trigger a **Simplicity Audit**.  
- A Simplicity Audit checklist should include:
  - Identify coupling hotspots
  - Verify separation of concerns
  - Review test coverage for edge cases
  - Measure and reduce cyclomatic complexity where feasible

**Outcome:** attach audit results to the corresponding PR or tech‑debt tracking issue.

---

## Summary: Short Checklist ✅
- Use **Context Compression** at the start of every core cycle.  
- Humans write the **Plan (Phase II)**.  
- Enforce **Simplicity Mandate** on all AI outputs.  
- Perform a **Logic Trace** on mission‑critical, agent‑produced code.  
- Run a **Simplicity Audit** every 1,000 AI‑generated lines.

---

*Document created/updated by the AADP editorial process.*