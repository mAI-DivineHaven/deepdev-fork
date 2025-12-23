# RESEARCH.md — Context Compression / Current-State Truth

## 0. Purpose & Authority

This document captures the **current-state reality** of the system.

It is descriptive, not aspirational.
It records facts, constraints, and observed behavior.

AI agents are forbidden from assuming anything
not explicitly documented here.

---

## 1. System Scope Under Study

Describe precisely:
- which subsystem(s) this research applies to
- what is explicitly out of scope

Out-of-scope items MUST be listed to prevent inference.

---

## 2. Current Architecture (As-Is)

### 2.1 High-Level Flow

Describe the real execution flow as it exists today.

Example:
Gateway → Redpanda → Deephaven → Service Writer → Projection Tables

No future-state language allowed.

---

### 2.2 Component Inventory

| Component | Role | Owns State? | Notes |
|---------|------|-------------|-------|
|         |      |             |       |

---

## 3. Data & Event Model (Observed)

### 3.1 Event Types

List actual event types seen in the log.

- event_type_a
- event_type_b

Include:
- required fields
- ordering guarantees
- determinism seals (if any)

---

### 3.2 State Derivation

Describe how state is *actually* derived from events.

- which tables
- which transformations
- which joins / windows

If unclear → document uncertainty explicitly.

---

## 4. Invariants (Discovered, Not Desired)

These invariants are **already enforced** by the system,
whether intentionally or accidentally.

- invariant_1
- invariant_2

If breaking one would cause replay divergence,
it MUST be listed here.

---

## 5. Accidental Complexity (Explicitly Identified)

List complexity that exists due to:
- legacy decisions
- transitional phases
- tooling constraints
- historical refactors

This complexity is:
- NOT to be spread
- NOT to be treated as architectural truth

---

## 6. Known Failure Modes & Edge Cases

Document observed or reported failures.

- failure_case_1
- failure_case_2

Include:
- trigger conditions
- impact
- current mitigation (if any)

---

## 7. Open Questions / Unknowns

These are facts not yet established.

AI agents MUST NOT speculate here.

- unknown_1
- unknown_2

Any plan depending on these MUST STOP.

---

## 8. Summary (Compression Output)

One short section that answers:

- What is the system actually doing?
- Where is truth enforced?
- Where is complexity accidental?
