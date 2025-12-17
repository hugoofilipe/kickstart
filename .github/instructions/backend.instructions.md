# Backend-specific Copilot instructions

Scope: Files under `src/backend/**`, `api/**`, or equivalent backend paths.

- Keep controllers / handlers thin.
- Use services / use-case classes for business rules.
- Reuse existing abstractions for:
  - Database access
  - External API clients
  - Logging and monitoring
- Always consider:
  - Error handling strategy
  - Timeouts and retries for external calls
  - Input validation and sanitisation
- When adding a new endpoint:
  - Document it (or at least outline it) in `docs/ai/project-context.md` or API docs.
  - Suggest tests that cover both happy path and key failure modes.
