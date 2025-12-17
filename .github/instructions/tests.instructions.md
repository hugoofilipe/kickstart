# Tests-specific Copilot instructions

Scope: Files under `tests/**`, `__tests__/**`, `spec/**`, or files ending in `.test.*` / `.spec.*`.

- Keep tests deterministic and independent.
- One main scenario per test when possible.
- Name tests to clearly state behaviour, not implementation detail.
- Use existing testing framework and patterns already in the repo.
- Avoid mocking everything:
  - Mock only external systems or expensive/slow dependencies.
