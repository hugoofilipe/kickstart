# Copilot CLI Playbook

This file describes how to use **Copilot CLI** effectively with this project.

## 1. Setup

Install:

```bash
npm install -g @github/copilot
```

From the project root:

```bash
copilot
```

## 2. Common commands

Inside the Copilot CLI session:

- `kickoff`  
  → Ask Copilot (ideally via the **Tech Lead** agent) for a project overview.

- `adapt`  
  → Help Copilot learn an existing project and initialise docs.

- `integrate`  
  → Align template conventions and docs with the actual codebase.

- `diagnose`  
  → Run a project health scan (architecture, tests, docs, risks).

- `/agent "Senior Dev"`  
  → Work on implementation / refactors.

- `/agent "UX Designer"`  
  → Analyse flows before coding UI.

- `/agent "UX/UI Engineer"`  
  → Implement UI based on UX decisions.

- `/agent "Architect"`  
  → Discuss architecture, redesigns, migrations.

## 3. Typical workflows

### 3.1 Starting the day

1. Run `copilot`
2. Type `kickoff`
3. Ask follow-ups like:
   - “List 3 quick wins I can implement today.”
   - “Help me finish the feature we started yesterday.”

### 3.2 Adapting an existing repo

1. Add this template structure to the project.
2. Run `copilot`
3. Type `adapt`
4. Answer the short interactive questions.
5. Ask for generated content for `project-context.md`, `glossary.md`, and `decision-log.md`.

### 3.3 Integrating deeply

1. After `adapt` is done, type `integrate`.
2. Review the integration proposal.
3. Ask for concrete patches or updated docs.

### 3.4 Health check

1. Any time you feel the project is getting messy, type `diagnose`.
2. Use the report to prioritise refactors, tests, and documentation.
