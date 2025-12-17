# Project Kickstart Template (Copilot-Optimized)

This project is configured to work **hand-in-hand with GitHub Copilot** (Chat, Coding Agent, CLI, and Custom Agents).

The goal is to:
- Give Copilot **clear, persistent context** about the project.
- Provide **multi-role agents** (UX, UI, Senior Dev, Architect, Tech Lead).
- Offer a **“memory” layer** via documentation that Copilot can read and update.
- Expose **four premium workflows** as simple commands:
  - `kickoff` – understand status & purpose.
  - `adapt` – adopt this AI template into an existing project.
  - `integrate` – merge this template deeply into the existing repo.
  - `diagnose` – project health scan (architecture, tests, risks).

---

## How to use this template

1. **Rename project info**
   - Edit `docs/ai/project-context.md` and fill in:
     - Project name
     - Purpose
     - Stack
     - Main features

2. **Adjust coding rules & style**
   - Edit `.github/copilot-instructions.md` to match:
     - Your stack (Node, Laravel, Python, etc.)
     - Your coding conventions
     - Your testing strategy

3. **Tune per-area instructions (optional)**
   - `backend.instructions.md` → backend rules
   - `frontend.instructions.md` → frontend/UI rules
   - `tests.instructions.md` → testing rules

4. **Use the agents**
   - Agents live in `.github/agents/*.agent.md`
   - In Copilot Agent / Agent HQ / CLI, select:
     - `UX Designer`
     - `UX/UI Engineer`
     - `Senior Dev`
     - `Architect`
     - `Tech Lead`

5. **Use the commands**
   - `kickoff` → overview (purpose, status, next steps).
   - `adapt` → when the project already exists and you’re adding this template.
   - `integrate` → to properly merge instructions, agents, and docs into the existing workflow.
   - `diagnose` → to scan for health, risks, architecture and test coverage at any time.

---

## Copilot CLI quickstart

1. Install Copilot CLI globally:

   ```bash
   npm install -g @github/copilot
   ```

2. From the project folder:

   ```bash
   copilot
   ```

3. Example commands inside CLI:
   - `kickoff`
   - `adapt`
   - `integrate`
   - `diagnose`
   - `/agent "Tech Lead"` → `kickoff`
   - `/agent "Senior Dev"` → “Implement feature X step by step”

This template is intentionally **framework-agnostic**.  
You only need to fill in the blanks for **your stack** and start coding.
