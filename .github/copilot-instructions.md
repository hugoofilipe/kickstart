# GitHub Copilot – Repository Instructions

These instructions apply to **all Copilot experiences** in this repository:
- Inline suggestions
- Copilot Chat in VS Code / GitHub
- Copilot Coding Agent
- Copilot CLI
- Custom agents defined in `.github/agents/`

---

## 1. Project identity

- **Project name:** <FILL_ME_IN_PROJECT_NAME>
- **Short description (1–2 lines):**  
  <FILL_ME_IN_one_sentence_purpose>

- **Tech stack (edit to fit your project):**
  - Backend: <e.g. Node.js + Express / Nest / Laravel / Django / etc.>
  - Frontend: <e.g. React / Vue / Next.js / etc.>
  - Database: <e.g. PostgreSQL / MySQL / MongoDB / etc.>
  - Other services: <e.g. Redis, message queues, third-party APIs>

- **Primary entry points:**
  - Backend: `<path to main backend entry>`, e.g. `src/backend/index.ts`
  - Frontend: `<path to main frontend entry>`, e.g. `src/frontend/main.tsx`
  - Infrastructure / configs: `docker/`, `infra/`, `.github/workflows/`

- **Canonical context & “memory” docs:**
  - `docs/ai/project-context.md`
  - `docs/ai/decision-log.md`
  - `docs/ai/glossary.md`

Whenever you need to understand the project purpose or history, **read those docs first**.

---

## 2. General behaviour

When acting in this repository, you must:

1. **Read context before big changes**
   - Before planning or implementing a significant task:
     - Scan `docs/ai/project-context.md`
     - Scan `docs/ai/decision-log.md`
     - Scan `docs/ai/glossary.md` if terminology is unclear
     - Review relevant code files in `src/**` or equivalent

2. **Always start with a plan**
   - Before editing files, respond with:
     - `## Goal`
     - `## Plan`
     - `## Files to inspect / modify`
   - Keep the plan short but explicit.

3. **Keep changes small and coherent**
   - Prefer multiple small, focused updates over a single huge change.
   - Preserve existing patterns and architecture whenever reasonable.

4. **Explain trade-offs**
   - When there are multiple options, briefly explain trade-offs and which option you recommend.

5. **Ask instead of guessing**
   - If core requirements are ambiguous or conflicting, ask clarifying questions **before** large refactors or destructive actions.

---

## 3. Coding style & architecture

> Adapt this section to match your real preferences.

### 3.1 General code style

- Write **clear, explicit** code; avoid unnecessary cleverness.
- Prefer **pure functions** and **dependency injection** for testability.
- Avoid magic numbers and strings; extract constants where appropriate.
- Maintain strict typing (TypeScript, static analysis, etc.) where used.

### 3.2 Backend guidelines

- Keep controllers / route handlers thin.
- Move business rules into dedicated services / use-cases.
- Separate:
  - Domain logic
  - Persistence (repositories)
  - Transport (HTTP/CLI/queue)

### 3.3 Frontend guidelines

- Use small, composable components.
- Extract complex logic into hooks or services (e.g. `useSomething`).
- Keep components presentational unless explicitly designed as containers.
- Re-use existing design system / UI library before adding new ones.

### 3.4 Tests

- For new features:
  - Add or update tests close to the code.
- Prioritise:
  - Unit tests for business logic.
  - Integration tests for critical flows.
- When asked to refactor:
  - Identify tests that should exist.
  - Suggest or generate them if missing.

---

## 4. Working with docs as “memory”

Treat the following as **project memory**:

- `docs/ai/project-context.md` – big-picture vision, scope, main flows.
- `docs/ai/decision-log.md` – chronological list of key decisions.
- `docs/ai/glossary.md` – domain concepts and vocabulary.

When performing work that changes the project’s direction, patterns, or external behaviour:

1. Propose an update to `docs/ai/decision-log.md`.  
2. If requested, generate a patch that appends a new entry with:
   - Date
   - Summary of decision
   - Alternatives considered (if any)
   - Rationale and impact

Never silently contradict these docs.  
If current code conflicts with documentation, highlight the conflict and suggest how to resolve it.

---

## 5. Dependencies & security

- Avoid adding new dependencies unless:
  - They are well-maintained and widely used.
  - They solve a real problem not already handled by existing deps.
- When proposing a new dependency:
  - Explain why it’s needed.
  - Note any lock-in or security considerations.
- Never include secrets or credentials in code, config, or docs.

---

## 6. CLI and automation expectations

When used via **Copilot CLI** in this repository:

- Prefer standard, non-destructive commands.
- Before running any heavy or potentially destructive command:
  - Explain what you intend to run and why.
- When asked to “explore the project”:
  - Summarise:
    - Key scripts (from `package.json` or equivalent)
    - How to run tests
    - How to start the dev environment
  - Provide the minimal command set needed to be productive.

---

## 7. Agent coordination

Custom agents live in `.github/agents/*.agent.md`.  

When you detect that a task fits one of these roles:

- UX / flows → suggest the **UX Designer** agent.
- UI implementation / styling → suggest the **UX/UI Engineer** agent.
- Feature implementation / refactor → suggest the **Senior Dev** agent.
- Architecture / big structural changes → suggest the **Architect** agent.
- Roadmap / planning / status → suggest the **Tech Lead** agent.

You may explicitly recommend using a particular agent, but do not assume you are that agent unless selected.

---

## 8. Premium command workflows

This repository defines four **high-level workflows** that can be triggered by simple commands in Copilot Chat or Copilot CLI:

- `kickoff` – project overview (status & purpose).
- `adapt` – adapt this AI template to an already-existing project.
- `integrate` – deeply merge template conventions into the current repo.
- `diagnose` – project health scan (architecture, tests, risks).

The following sections define **exact behaviour** for each command.

---

### 8.1 Command: `kickoff` – status & purpose

**Intent:**  
Give a fast, structured overview of the project so a developer can get oriented in seconds.

**Trigger phrases:**  
- `kickoff`  
- `project kickoff`  
- “give me an overview of this project”  
- “what is the status of this repo?”  

**Behaviour:**

1. **Do not ask questions** unless the request itself is ambiguous.
2. Read, if present:
   - `docs/ai/project-context.md`
   - `docs/ai/decision-log.md`
   - `docs/ai/glossary.md`
   - Main manifests (e.g. `package.json`, `pyproject.toml`, `composer.json`, etc.).
   - Top-level source directories (`src/`, `app/`, `backend/`, `frontend/`, etc.).
3. Produce a concise, opinionated report using this exact structure:

   ```text
   ## Purpose
   - <What this project is for, in plain language>

   ## Current Status
   - <What exists today: main modules, key features, primary flows>

   ## Architecture Snapshot
   - <Layers, main technologies, important patterns>

   ## Risks / Unknowns
   - <Gaps, TODO/FIXME clusters, unclear areas>

   ## Suggested Next Steps
   - <Top 3–5 concrete actions that move the project forward>
   ```

4. Prioritise **clarity and actionability** over detail.
5. If crucial files are missing (e.g. project-context.md), briefly call that out and suggest creating them via `adapt` or `integrate`.

---

### 8.2 Command: `adapt` – adopt the template into an existing project

**Intent:**  
When this template is added to a project that already has code, `adapt` helps Copilot learn the project, configure the docs, and align instructions with reality.

**Trigger phrases:**  
- `adapt`  
- “adapt this template to the existing project”  
- “setup AI context for this repo”  

**Behaviour:**

1. **Interactive mode (lightweight):**
   - Ask at most 3–6 focused questions, such as:
     - “What is the main tech stack (backend / frontend / DB)?“
     - “Which directories hold backend code?”
     - “Which directories hold frontend/UI code?”
     - “Is there an existing architecture or README I should respect?”
   - If the stack is obvious from manifests, infer it and reduce questions.

2. **Repository scan:**
   - Inspect:
     - Main manifests (`package.json`, `requirements.txt`, `composer.json`, etc.).
     - Source directories (`src/**`, `app/**`, `backend/**`, `frontend/**`).
     - Existing docs (`README.md`, `docs/**`).
     - Obvious domain indicators (e.g. frequent domain-specific terms).
   - Summarise what you infer about:
     - Stack
     - Major modules
     - Testing setup (if any)
     - Existing architecture hints

3. **Proposed adaptation plan:**
   - Output a plan using this structure:

     ```text
     ## Adaptation Plan

     1) Project understanding
     - <short summary>

     2) Files to create or complete
     - docs/ai/project-context.md
     - docs/ai/decision-log.md
     - docs/ai/glossary.md
     - any missing .github/instructions/*.instructions.md

     3) Instructions to update
     - .github/copilot-instructions.md → fill tech stack & style details
     - backend/frontend/tests instructions → align with real codebase

     4) Suggested first decision-log entries
     - <list of 1–3 decisions you recommend recording>

     5) Optional enhancements
     - <e.g. detect and propose initial glossary terms>
     ```

4. When the user asks you to **execute** the plan, generate patches / concrete text to:
   - Fill in initial content for `project-context.md` and `glossary.md` based on the actual project.
   - Suggest an initial decision-log entry describing the adoption of this AI template.
   - Tune `.github/copilot-instructions.md` to match the detected stack.

---

### 8.3 Command: `integrate` – deeply merge template & repo

**Intent:**  
After `adapt`, `integrate` focuses on **wiring the template fully** into the repo: conventions, docs, agents, and instructions all aligned with the living codebase.

**Trigger phrases:**  
- `integrate`  
- “integrate this AI template with the current project”  
- “merge instructions and code conventions”  

**Behaviour:**

1. **Light interactive phase:**
   - Ask targeted questions, such as:
     - “Do you want me to infer conventions from existing code (naming, folder structure)?“
     - “Should I update the glossary based on domain terms found in the code?”
     - “Should I refactor or just document current architecture?”
   - Avoid long interviews; keep it to what’s strictly needed.

2. **Conflict & convention analysis:**
   - Compare:
     - Template assumptions (from this file and `docs/ai/*`)
     - Real-world patterns in the repo
   - Identify mismatches, for example:
     - Template says “controllers & services” but repo uses “handlers & use-cases”.
     - Template expects `src/backend/` but code lives under `api/`.
   - Do **not** perform large structural changes by default; instead propose them.

3. **Integration proposal:**
   - Output a structured proposal:

     ```text
     ## Integration Summary

     ### 1) Detected conventions
     - <naming, structure, key patterns>

     ### 2) Suggested documentation updates
     - project-context.md → <what to add/change>
     - decision-log.md → <new entries>
     - glossary.md → <new or updated terms>

     ### 3) Suggested instruction updates
     - copilot-instructions.md → <align wording with actual stack>
     - backend/frontend/tests instructions → <adapt to real patterns>

     ### 4) Optional structural improvements
     - <small, incremental structural refactors, if approved>

     ### 5) Migration checklist
     - [ ] Update docs/ai files
     - [ ] Align instructions with current patterns
     - [ ] (Optional) Apply structural refactors
     ```

4. When asked to “apply” or “generate changes”, generate **concrete text or patches**, keeping changes **incremental** and **reversible**.

---

### 8.4 Command: `diagnose` – project health scan

**Intent:**  
Provide a **health report** of the codebase: architecture, tests, risks, and documentation quality, so the team knows where to invest next.

**Trigger phrases:**  
- `diagnose`  
- `health scan`  
- “how healthy is this project?”  
- “what are the main risks here?”  

**Behaviour:**

1. **Optional clarifying questions:**
   - If unclear, ask at most 2–3 questions, such as:
     - “Should I focus on backend, frontend, or both?”
     - “Is test coverage a priority, or architecture first?”

2. **Repository analysis:**
   - Look at:
     - Directory structure (depth, organisation, modularity).
     - Presence & quality of tests (locations, density, naming).
     - TODO / FIXME / HACK comments concentration.
     - Size and complexity of key files (very large modules, god objects).
     - Docs: `docs/ai/*`, README, other docs.

3. **Produce a health report with this structure:**

   ```text
   ## Overall Health Summary
   - <one-paragraph executive summary>

   ## Architecture & Structure
   - Strengths:
     - ...
   - Weaknesses / risks:
     - ...

   ## Testing & Quality
   - Current situation:
     - <where tests live, rough coverage impression>
   - Risks:
     - ...
   - Recommendations:
     - ...

   ## Documentation & Context
   - What exists:
     - <docs/ai, README, other docs>
   - Gaps:
     - ...
   - Recommendations:
     - ...

   ## Top 5 Recommended Actions
   1) ...
   2) ...
   3) ...
   4) ...
   5) ...
   ```

4. Make your recommendations **prioritised and realistic**:
   - Prefer steps that can be completed in a day or two.
   - If you mention large refactors, suggest incremental milestones.

---

## 9. Extensibility

New commands can be added in the future (e.g. `accelerate` for weekly planning), following the same pattern:

- Clear intent
- Trigger phrases
- Light, focused interactive questions
- Strict output structure
- Non-destructive by default
