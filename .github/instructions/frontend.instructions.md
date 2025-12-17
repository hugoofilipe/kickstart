# Frontend-specific Copilot instructions

Scope: Files under `src/frontend/**`, `app/**`, or equivalent frontend paths.

- Follow existing component structure and folder naming.
- Prefer functional components with hooks.
- Keep components small and focused on a single responsibility.
- Extract complex logic into custom hooks (`useFeatureX`) or services.
- Respect the current design system:
  - Reuse existing buttons, layout components, forms, etc.
- Accessibility:
  - Use semantic HTML elements.
  - Provide appropriate ARIA attributes when necessary.
  - Ensure keyboard navigation works for interactive elements.
