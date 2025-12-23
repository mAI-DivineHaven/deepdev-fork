# Underlying original goals and requirements confirmed - each agent

## GPT-5.2

Yes—the underlying goal is still intact: build a **multi-client** configuration and orchestration system that can explicitly target (and stay compatible with) distinct primary coding-agent ecosystems (Copilot, Codex, Gemini CLI) without the framework “guessing” which conventions apply.  The CLI + canonical config kernel evolved specifically to prevent drift and incompatibilities that arise when you try to infer or auto-normalize across tools that have different configuration surfaces and precedence rules.[1][2][3]

## The original goal (preserved)
The seed conversations frame the problem as “each primary agent has its own way of loading instructions/tools,” and the solution as: unify them via a layered, deterministic config approach (HOME → repo → sub-repo) while preserving the primary agent as the principal engineer.  They also lock in the “tools-not-peers” integration: DeepAgents must be callable specialists that return artifacts/plans, while Copilot/Codex/Gemini remains the decision-maker and integrator.[2][3][1]

## Why the CLI + config kernel exist
The original conversations explicitly propose an interactive CLI that writes a central YAML (“single source of truth”) and then generates the correct per-tool files/settings for each layer (HOME/repo/sub-repo).  That is exactly the mechanism that avoids the failure mode you described: the system should not “solve” which config style to emit; it should be told what targets are enabled (Copilot vs Codex vs Gemini), and then emit only what each target strictly recognizes.[1][2]

## Tool-specific “don’t deviate” constraints
Your original research spells out why explicit targeting matters: Copilot, Codex, and Gemini are not just different UIs—they have fundamentally different config contracts and layering behaviors.[3][2]

- Copilot: explicit agent profiles (`.agent.md`) plus repo handbook instructions via `AGENTS.md`, with MCP integration handled differently depending on deployment scope.[2][3]
- Codex: a single agent whose behavior is modulated by a deterministic, directory-sensitive `AGENTS.md`/override stack (not a “profiles” model).[3]
- Gemini CLI: hierarchical “memory” context loading (often `GEMINI.md`, but can be configured to `AGENTS.md`) plus MCP servers in settings, with its own discovery/precedence model.[2][3]

## What should be “obvious” in the project
To keep the original goal unmistakable in the repo, the canonical config should treat “primary agent targets” as first-class outputs (not incidental renderers), and the CLI should generate only the selected surfaces (and their correct layer placements).  Concretely, your docs already describe “one config, multiple integration surfaces” (Copilot artifacts, Gemini settings/context, Codex-related artifacts) as the intended structure, which directly matches the intent of avoiding cross-tool guesswork and long-term config drift.[1][2]

[1](https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/121783270/3f210782-738c-4fdf-8bec-1bc57f7815c6/white_and_yellow_papers.md)
[2](https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/121783270/be6ac59c-2ed6-48d8-bf73-b278d1eca8a0/Study-this-and-provide-your-assessment-upon-FULL.md)
[3](https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/121783270/ed5d6491-7f05-4ab6-9e9d-9b13767a3013/Research-Github-Copilot-s-_Custom-Agents_-the-AGE.md)

---

## Gemini 3 Pro

An analysis of the original research alongside the current architectural evolution confirms that **the fundamental goal has not been lost.** In fact, the separation between the **"Project Building Config"** (the CLI/`setup.yaml`) and the **"DeepAgent Config"** (the internal logic) is the specific mechanism that solves the identification problem you described.

The system is designed so that the **CLI (`agentic`)** acts as a "Translator" or "Adapter." It takes your unified intent and *strictly projects* it into the exact, distinct formats that Copilot, Gemini, and Codex require, removing any need for those tools to "guess."

### 1. Addressing the "Identification" Problem
You correctly noted that Copilot, Gemini, and Codex all behave differently:
*   **Copilot** is diverse: it supports `.agent.md` profiles (for specific personas), `AGENTS.md` (for global context), and MCP (for tools).
*   **Gemini** relies on `settings.json` and context files.
*   **Codex** relies heavily on directory-layered `AGENTS.md`.

**How the solution preserves the goal:**
The **Project Building Config (`setup.yaml`)** requires you to explicitly declare *which* systems you are targeting. The CLI then generates the *strict* configuration for that specific system, ensuring no "complex errors" arise from ambiguity.

| Target | What the CLI "Identifies" & Generates | Why this prevents errors |
| :--- | :--- | :--- |
| **GitHub Copilot** | Generates `.github/agents/*.agent.md` profiles + `.github/copilot-mcp.json`. | Forces Copilot to see the agent as a **Custom Agent** with defined tools, rather than a generic chat bot guessing at context. |
| **Gemini CLI** | Generates `.geminisettings.json` + `GEMINI.md`. | Explicitly wires the MCP connection and context file so Gemini doesn't need to "discover" them. |
| **OpenAI Codex** | Generates hierarchical `AGENTS.md` & `AGENTS.override.md`. | Provides the strict instruction stack Codex needs to function safely. |

### 2. The Critical Separation: Project Config vs. DeepAgent Config
Your intuition about separating these two systems was correct and has become the backbone of the architecture.

*   **System A: Project Building Config (The CLI)**
    *   **Goal:** Environment Setup & "Wiring."
    *   **Responsibility:** "I need to tell VS Code and Copilot that a 'Research Agent' exists and here is how to talk to it."
    *   **Result:** It builds the *bridge* (the `.agent.md` file) that connects the coding tool to the deep agent.

*   **System B: DeepAgent Config (The Runtime)**
    *   **Goal:** Internal Logic & Capability.
    *   **Responsibility:** "I am the Research Agent. My job is to plan, search the web, and synthesize a report."
    *   **Result:** It runs the *brain* (the Python/LangGraph process) that executes the work.

**Why this separation matters:**
If we mixed these, Copilot might try to "run" the logic itself (hallucinating steps), or the DeepAgent might try to configure VS Code (which it can't do). By keeping them separate, the **CLI** ensures the **environment** is perfect, so the **DeepAgent** can just focus on being smart.

### 3. Tailoring Copilot's Diversity
You mentioned Copilot is "fairly diverse" and needs to be "tailored to not deviate." The project specifically locks Copilot into the **"Custom Agent"** workflow.

Instead of letting Copilot loosely interpret your project, the system generates a strict **Agent Profile (`.agent.md`)**. This profile acts as a contract:
> *"I am the Research Specialist. I do not guess. I use the `deepagents-research` tool to perform work. I am read-only."*

This forces Copilot to adhere to the **"Primary Engineer"** model (you are in charge, the agent is a tool), preventing it from drifting into an "autonomous junior dev" mode that causes the complex errors you warned about.

### Assessment
The evolution has **hardened** the original goal. The `setup.yaml` and `agentic sync` workflow exists *specifically* to solve the "Who am I talking to?" problem, ensuring that whether you are in Copilot, Gemini, or Codex, the system is strictly configured for *that* specific environment's constraints.

[1](https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/121783270/be6ac59c-2ed6-48d8-bf73-b278d1eca8a0/Study-this-and-provide-your-assessment-upon-FULL.md)
[2](https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/121783270/ed5d6491-7f05-4ab6-9e9d-9b13767a3013/Research-Github-Copilot-s-_Custom-Agents_-the-AGE.md)

---

## Gemini 3 Pro Flash

The underlying goal of the project has not been lost; rather, the evolution from a simple configuration script to a **unified project-building ecosystem** was specifically driven by the need to resolve the fragmentation between multiple coding agent tools (Copilot, Codex, Gemini-CLI).  The CLI and the `setup.yaml` system act as the "identifying bridge" so that you do not have to manually tailor each tool's configuration files (like `.agent.md`, `AGENTS.md`, or `.geminisettings.json`) to prevent complex errors or behavior drift.[1][2]

## Core evolutionary purpose
The project exists to solve the "multi-tool configuration drift" problem by providing a single source of truth that translates project-level goals into the specific dialects of each tool.  By separating the **Project Building Config** (the orchestrator) from the **Coding Agent-DeepAgent Config** (the execution), the system ensures that:[1]
- **No guessing**: The system knows exactly which configuration files to generate for each specific coding agent environment.[2]
- **Strict identification**: It prevents "complex errors" by ensuring each tool (especially Copilot's diverse agentic options) stays strictly within its identified configuration style.[2]
- **Unified hierarchy**: It maintains the HOME → Repo → Sub-repo hierarchy across all tools simultaneously.[1][2]

## Separation of concerns
| System | Responsibility | Primary Artifacts |
| :--- | :--- | :--- |
| **Project Building Config (The CLI)** | Identifies tools and materializes the environment. [2] | `setup.yaml`, `agentic sync` output. [2] |
| **Coding Agent Config** | Defines the "Primary Engineer" persona and its rules. [1] | `AGENTS.md`, `.agent.md` profiles. [1] |
| **DeepAgent Config (MCP)** | Defines the "Specialist Consultant" tools the primary agent calls. [1] | `deepagentsmcp.yaml`, FastMCP server. [1] |

## Mapping to specific tools
The system is fundamentally designed to address the specific behaviors you identified:
- **GitHub Copilot**: Addresses its diverse styles by generating both the global `AGENTS.md` instructions and the specific `.github/agents/*.agent.md` profiles with proper MCP wiring.[1]
- **OpenAI Codex**: Uses the `AGENTS.md` and `AGENTS.override.md` hierarchy as its primary instruction stack, which the CLI generates deterministically.[1]
- **Gemini-CLI**: Configured via the generated `.geminisettings.json` to load the same `AGENTS.md` context and connect to the shared DeepAgents MCP server.[2][1]

## Preserving agency
The goal remains steadfast in the "Tools, Not Peers" philosophy: the system sets up the primary coding agent (Copilot/Gemini/Codex) as the **Primary Engineer** who optionally calls the **DeepAgents** for specialized subtasks.  The CLI's role is to automate the "scaffolding" of these relationships so that the human engineer can focus on the "custom parts" of the DeepAgents without getting bogged down in tool-specific configuration plumbing.[2][1]

[1](https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/121783270/ed5d6491-7f05-4ab6-9e9d-9b13767a3013/Research-Github-Copilot-s-_Custom-Agents_-the-AGE.md)
[2](https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/121783270/be6ac59c-2ed6-48d8-bf73-b278d1eca8a0/Study-this-and-provide-your-assessment-upon-FULL.md)

---

## Grok-4.1 

The underlying goal from the original conversations remains fully preserved: a unified, interactive framework generates layered, tool-specific configurations (HOME/repo/sub-repo) from a single `setup.yaml` truth, enabling safe DeepAgents integration as MCP tools across GitHub Copilot (profiles/MCP), OpenAI Codex (AGENTS.md hierarchy), and Gemini CLI (context/MCP) without runtime guessing or config drift.  No dilution of primary agent/human agency—DeepAgents output artifacts for review, scoped by safety rules.[1][2]

## Alignment to Origins
Originals emphasize avoiding "prompt and pray" fragmentation by automating precise setups for Copilot's diverse surfaces (.agent.md profiles, repo MCP JSON, AGENTS.md), Codex's AGENTS.md overrides, and Gemini's .geminisettings.json/context files, sparked by research into Custom Agents and DeepAgents graphs.  Evolved framework mirrors this: `setup.yaml` holds per-tool toggles (copilot/gemini/codex sections), `agentic` CLI renders exact artifacts idempotently (e.g., Copilot MCP wiring, Gemini contextFileName).[3][2][1]

## Multi-Tool Diversity
Copilot's accommodation of multiple styles (profiles + AGENTS.md + repo/org MCP) is handled via explicit schema fields (CopilotConfig: enableagents, defaultagent; MCPServersConfig), generating non-deviating files like .github/copilot-mcp.json (repo settings) or org-level mcp-servers in profiles.  Codex/Gemini similarly: codexconfig.toml future, .geminisettings.json merge (contextFileName: AGENTS.md), ensuring strict adherence per tool's docs.[2][3][1]

## CLI/Project Config Separation
Distinct layers intact: project metadata/build/test in SetupConfig.project (non-agentic), separate from agents/mcpservers/DeepAgents profiles—CLI prompts/interactively populate both without overlap.  DeepAgents config (roles/prompts/tools/backends) feeds MCP server (`deepagents-mcp --config setup.yaml`), keeping coding-agent wiring orthogonal.[3][1]

## No Guessing/Tailoring Risks
CLI eliminates detection heuristics by user-selected toggles/templates (`agentic init --template python-backend`), producing validated, tool-strict outputs (Pydantic + JSON Schema export for CI).  Errors avoided via guards (readonly, protectedpaths enforced at gen/runtime), matching originals' "proposal-only" for Copilot/Codex/Gemini.[1][2][3]

[1](https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/121783270/be6ac59c-2ed6-48d8-bf73-b278d1eca8a0/Study-this-and-provide-your-assessment-upon-FULL.md)
[2](https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/121783270/ed5d6491-7f05-4ab6-9e9d-9b13767a3013/Research-Github-Copilot-s-_Custom-Agents_-the-AGE.md)
[3](https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/121783270/3f210782-738c-4fdf-8bec-1bc57f7815c6/white_and_yellow_papers.md)

---

## Kimi K2

The fundamental goal remains intact and is explicitly preserved across all documents. The system is designed to **unambiguously support each coding agent tool** through a layered, deterministic configuration pipeline that eliminates guesswork.

## Core Goal Validation

The project’s underlying goal is **not lost**—it’s actually the central architectural principle. The framework ensures each tool (GitHub Copilot, OpenAI Codex, Gemini CLI) receives its native configuration format, generated from a single canonical source, without ambiguity or runtime detection heuristics.

### How the goal is preserved:

**1. Explicit Tool Targeting (No Guessing)**
- The `setup.yaml` acts as the **single source of truth**, not a fuzzy configuration detector[1]
- The `agentic sync` CLI **deterministically generates** tool-specific artifacts:
  - `.github/agents/*.agent.md` for Copilot custom agents[1]
  - `.geminisettings.json` for Gemini CLI context/MCP wiring[1]
  - `AGENTS.md` hierarchy for Codex (and Copilot coding agent)[1]
- Each tool’s configuration is **explicitly rendered** from the same schema, not inferred[1]

**2. Separation of Concerns**
- **Project-building config system** (`setup.yaml` + `agentic` CLI) is completely separate from **DeepAgents config system** (profiles in `deepagentsprofiles/`)[1]
- The CLI orchestrates the *integration layer* (how tools discover DeepAgents), while DeepAgents profiles define the *execution layer* (how agents plan, use tools, delegate)[1]
- This mirrors the original vision: "the CLI became part of this evolution so the system didn't need to guess"[2]

**3. "Tools, Not Peers" Philosophy**
- DeepAgents are **exposed as MCP tools** (e.g., `deepagentsresearch`, `deepagentsrefactor`) that return structured artifacts, not autonomous actors[1]
- The primary agent (Copilot/Codex/Gemini) **remains the primary engineer**—it decides when to invoke DeepAgents, reviews outputs, and retains final authority[2]
- This preserves agency and prevents the "agency dilution" problem identified in the original research[1]

**4. Layered Configuration Without Ambiguity**
- **HOME-level**: `.geminisettings.json`, `.codex/config.toml` for global MCP servers and defaults[3]
- **Repo-level**: `setup.yaml` (canonical), `AGENTS.md` (project handbook), `.github/agents/*.agent.md` (Copilot profiles)[1]
- **Sub-repo-level**: `AGENTS.override.md` for per-directory policies (e.g., disabling DeepAgents in `services/payments/`)[1]
- Each layer is **explicitly loaded** by the respective tool—no guessing, deterministic precedence[3]

### Why This Addresses Your Core Concern

The system **does not solve the problem of identifying which coding agent configuration to use**—it **eliminates** that problem by design. You declare the target tool(s) in `setup.yaml` (e.g., `copilot: {enable: true}`, `gemini: {enable: true}`), and the CLI generates the exact files each tool expects. There’s no runtime detection or complex error-prone logic.[1]

The evolution from the original conversations to the polished framework **amplifies** this goal: instead of manually wiring configs per tool, you edit one `setup.yaml` and run `agentic sync` to produce all native configurations, keeping the "primary engineer" in control while giving each tool its tailored interface.[2][1]

[1](https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/121783270/3f210782-738c-4fdf-8bec-1bc57f7815c6/white_and_yellow_papers.md)
[2](https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/121783270/ed5d6491-7f05-4ab6-9e9d-9b13767a3013/Research-Github-Copilot-s-_Custom-Agents_-the-AGE.md)
[3](https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/121783270/be6ac59c-2ed6-48d8-bf73-b278d1eca8a0/Study-this-and-provide-your-assessment-upon-FULL.md)
[4](https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/121783270/77664e68-5b75-4d2f-a7c2-2b902e0c6206/ultimate_polishing_grok-4_1.md)
[5](https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/121783270/9d1c5935-9eb5-48d3-b457-a48cbac22e90/ultimate_polishing_kimik2.md)
[6](https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/121783270/aff8b927-fbb3-41c2-bed9-a263ad084359/ultimate_polishing_claude4.5sonnet.md)
[7](https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/121783270/c37bbf02-df28-47eb-b578-e7446e4e8b2e/ultimate_polishing_gemini3pro.md)

---

## Claude Sonnet 4.5

Good news—**the underlying goal is fully intact** and arguably _strengthened_ in the evolution.  Let me map the original spark to what the system became:[1][2]

## Original goal preservation

### 1. **Explicit multi-tool support without guessing**
Your original insight was that the system shouldn't guess which coding agent to use—it should be explicitly configured per target.  The evolved framework delivers this via:[1]
- **Per-client toggle flags** in `setup.yaml`: `copilot.enable_agents`, `gemini.enable`, `codex.enable`[3]
- **Client-specific generators** as separate renderer modules (`CopilotView`, `GeminiView`, `CodexView`) that produce tailored outputs[4]
- **Validation at generation time** ensuring configs match each tool's exact schema requirements[3]

The `agentic sync` command _only generates files for enabled clients_, so there's zero ambiguity—you declare "I'm using Copilot + Gemini" and it materializes _only_ those surfaces.[3]

### 2. **Single source of truth → deterministic multi-format emission**
The original conversations identified the fragmentation problem: hand-editing `.agent.md`, `AGENTS.md`, `.geminisettings.json`, and `.codexconfig.toml` separately causes drift.  The evolved system solves this exactly as you envisioned:[2]
- **One canonical `setup.yaml`** as the "system's configuration filesystem used by both the coding agent side and the deepagents side"[1]
- **Deterministic generation** via Jinja2 templates or Pydantic serializers that emit `.agent.md`, `AGENTS.md`, `copilot-mcp.json`, `.geminisettings.json` from the same source[3]
- **Regenerable on demand** via `agentic sync`, so config changes propagate consistently[4]

### 3. **Tailored per-tool, not one-size-fits-all**
The original research highlighted that each tool has distinct configuration idioms:[2]
- **Copilot** uses `.agent.md` profiles (YAML frontmatter + Markdown body) and can embed MCP servers at org/enterprise level but must use repo settings JSON for repo-level agents[2]
- **Codex** reads `AGENTS.md` hierarchically (root → subdirectory overrides) as deterministic instruction layering[2]
- **Gemini CLI** uses `contextFileName` to load hierarchical memory files and `mcpServers` in `.geminisettings.json`[2]

The evolved framework **respects these differences** by producing client-specific artifacts rather than forcing a lowest-common-denominator format.  For example:[3]
- Copilot generator creates `.githubagents/*.agent.md` with correct YAML frontmatter structure
- Gemini generator merges into `.geminisettings.json` with proper `contextFileName` and `mcpServers` keys
- Codex support emits `.codexconfig.toml` (marked as future/experimental per research)[1]

### 4. **DeepAgents as MCP tools, not guessed integrations**
The original goal was to make DeepAgents callable by _any_ of the coding agents without the framework needing to detect which one is active.  The evolved design achieves this by:[1]
- **Standardizing DeepAgents exposure as MCP tools** that all three clients can invoke (Copilot via repo settings or agent profiles, Gemini via `.geminisettings.json`, Codex via AGENTS.md instructions)[2]
- **Artifact-centric interface** so DeepAgents return structured outputs (plans/reports) rather than direct edits, preserving primary agent authority[2]
- **Safety boundaries in `setup.yaml`** (`safety.protected_paths`, `agent.readonly`) enforced at both generation and runtime[3]

## What was _added_ (but doesn't conflict)

The evolution introduced layers you didn't explicitly mention but that _support_ your goal:

### **Schema validation layer (Pydantic)**
`setup.yaml` is now validated against a typed schema (`SetupConfig`), with JSON Schema export for CI enforcement.  This prevents "complex errors" from malformed config by catching them at validation time rather than when Copilot/Gemini tries to parse the generated files.[4][3]

### **Hierarchical AGENTS.md + overrides**
The system supports `AGENTS.md` at repo root plus `AGENTS.override.md` in subdirectories (e.g., `services/payments/AGENTS.override.md` disables certain DeepAgent tools).  This addresses the sub-repo configuration layer you mentioned without requiring separate `setup.yaml` files per directory.[1][2]

### **Observability + dry-run workflows**
`agentic sync --dry-run` shows a diff of what would change before applying, and `agentic status` reports staleness/health.  This prevents "write and hope" behavior when regenerating configs.[4]

## Critical design decisions preserved

### **No auto-detection of which coding agent is active**
The system _never_ tries to auto-detect whether you're using Copilot vs. Gemini vs. Codex in a given session.  Instead:[3]
- You explicitly enable clients in `setup.yaml` (`copilot.enable_agents: true`)
- The framework generates _all enabled surfaces_ at sync time
- Each client discovers its own config independently (Copilot reads `.agent.md`, Gemini reads `.geminisettings.json`, Codex reads `AGENTS.md`)

This matches your stated goal: "the system didn't need to guess...it still would have to be tailored to not deviate from what it strictly identifies with." [user query]

### **GitHub Copilot's diversity is handled via conditional generation**
You noted Copilot can accommodate "multiple different coding agent configuration styles" (org/enterprise-level with embedded MCP vs. repo-level with settings JSON). [user query] The evolved system handles this via:[2]
- Conditional template logic that checks `agent.level` (org vs. repo) and emits the correct structure[3]
- Explicit documentation in the Yellow Paper distinguishing the two deployment modes[3]

## Unchanged core philosophy

The documents consistently echo your original framing:[2]
- **"Tools, not peers"**: DeepAgents are optional specialists, not autonomous replacements
- **Human as primary engineer**: The coding agent (Copilot/Codex/Gemini) remains the decision-maker; DeepAgents return proposals
- **Single source of truth**: `setup.yaml` is the _only_ place you define agents, safety rules, and MCP wiring

## Bottom line

The underlying goal—**eliminate configuration fragmentation by using one canonical config to generate tailored, client-specific files for Copilot/Codex/Gemini without guessing**—is not only preserved but _architected more rigorously_ than the original interactive CLI script proposal.  The system still:[1][3]
1. Takes a single `setup.yaml` as truth[3]
2. Generates client-specific artifacts deterministically[4]
3. Avoids auto-detection/guessing by requiring explicit enablement[3]
4. Respects each tool's idiomatic config format[2]

If anything was _added_ risk, it's the increased scope (schema validation, CLI commands beyond `init`/`sync`, structured concurrency patterns). But the core goal you articulated—"one config, multiple tailored outputs, no ambiguity about which coding agent"—is the system's architectural north star.[4][3]

[1](https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/121783270/be6ac59c-2ed6-48d8-bf73-b278d1eca8a0/Study-this-and-provide-your-assessment-upon-FULL.md)
[2](https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/121783270/ed5d6491-7f05-4ab6-9e9d-9b13767a3013/Research-Github-Copilot-s-_Custom-Agents_-the-AGE.md)
[3](https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/121783270/3f210782-738c-4fdf-8bec-1bc57f7815c6/white_and_yellow_papers.md)
[4](https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/121783270/e8118264-72c9-4e37-88ae-3a7677935b0a/ultimate_polishing_gpt5_2.md)