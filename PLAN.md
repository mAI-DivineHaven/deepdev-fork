# PLAN.md — Executable Design Contract

## 0. Plan Validity

This plan is INVALID if:
- any step allows multiple interpretations
- data flow is implied instead of explicit
- responsibilities overlap
- invariants are unstated

AI agents must STOP if this bar is not met.

---

## 1. Objective

State precisely:
- what will change
- what will NOT change

No broad goals.
No motivation.
Only scope.

---

## 2. Invariants (Must Not Break)

These invariants are binding.

- invariant_1
- invariant_2

If implementation conflicts with any invariant → STOP.

---

## 3. Proposed Data Flow

Explicit, linear, named.

Example:
Input Event → Validation → Transform → Emit Event → Projection Update

No hidden steps.
No shared mutable state.

---

## 4. Module & Responsibility Boundaries

| Module  | Responsibility | Owns State? |
|---------|----------------|-------------|
|         |                |             |

Each responsibility must be singular.
No “helper” or “manager” roles.

---

## 5. Public Interfaces & Signatures

All new or modified interfaces must be listed.

```text
fn function_name(input: Type) -> Result[Output, Error]
```

Types must be explicit.
Errors must be explicit.

## 6. Rejected Alternatives (Mandatory)

List options considered and rejected.

- Option A — rejected because ___

- Option B — rejected because ___

If no alternatives were considered,
this plan is incomplete.

## 7. Complexity Classification
### Essential Complexity

- domain rules

- determinism requirements

- correctness constraints

### Accidental Complexity

- legacy adapters

- transitional code

- framework artifacts

Accidental complexity may be isolated,
never expanded.

## 8. Test & Proof Strategy

Describe:

- what proves correctness

- how replayability is validated

- how invariants are enforced

- Tests must map directly to invariants.