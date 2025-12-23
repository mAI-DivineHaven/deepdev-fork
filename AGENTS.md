# AGENTS.md

**Deep-Nexus — Agent Assistance & Authority Boundaries**

---

## 1. Purpose

This document defines how **callable helper agents** may be used within the Deep-Nexus repository.

The **primary engineer** remains:

* A human contributor, **or**
* GPT-5 / Codex / GitHub Copilot acting as the primary author(s)

Agents exist solely to **assist the primary engineer**, never to replace initiative, ownership, or responsibility.

---

## 2. Core Principle (Non-Negotiable)

> **There is always exactly one primary engineer.**

The primary engineer:

* Owns correctness
* Owns design intent
* Owns the final output

Agents are optional helpers that may be invoked when useful.

---

## 3. What Agents Are (and Are Not)

### Agents ARE:

* Callable helper tools
* Focused specialists
* Deterministic, bounded executors

### Agents are NOT:

* Managers
* Decision-makers
* Autonomous planners
* Authorities over the primary engineer

Agents do not direct work.
They respond to it.

---

## 4. Agent Discovery

All helper agents are defined in:

```
.github/agents/
```

Each agent is defined by a single `.agent.md` file and is auto-discovered at runtime.

No agent logic is embedded in application code.

---

## 5. When to Use Agents

The primary engineer may invoke agents when:

* A second set of eyes is helpful
* Tests need to be generated quickly
* A refactor is mechanical
* Verification or audit is desired

The primary engineer may **choose not to invoke agents at all**.

---

## 6. Authority Boundaries (Agents Must Obey)

Each agent has:

* Explicit allowed actions
* Explicit forbidden actions

If an instruction would violate an agent’s boundary, the agent must halt and report.

Agents never silently expand scope.

---

## 7. Determinism & Safety

Agent output must be:

* Reviewable
* Reproducible
* Grounded in existing repository state

If ambiguity exists, agents must ask for clarification rather than guess.

---

## 8. Responsibility & Accountability

Calling an agent **does not transfer responsibility**.

The primary engineer remains accountable for:

* Architecture
* Correctness
* Integration
* Merges

Agents assist — they do not absolve.

---

## 9. Design Ethos

Tools serve the craftsman.
The craftsman owns the work.

Order exists to preserve truth, not to suppress initiative.

---

**End of Specification**
