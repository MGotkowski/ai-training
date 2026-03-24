# ADR-002: Frontend Framework

| Field   | Value    |
|---------|----------|
| Status  | Proposed |
| Date    | 2026-03-24 |

## Context

The Markdown Knowledge Base needs a web-based frontend (PRD-003) that dynamically generates forms from a JSON configuration, supports CRUD operations on documents, and includes search/filter functionality. The project README specifically mentions React and Shadcn UI as suggested technologies.

Key constraints:
- Dynamic form generation from configuration — the framework must handle complex, data-driven UIs well
- 3-day sprint timeline with frontend delivery on Day 3
- Must support widely adopted component libraries (Shadcn UI is explicitly mentioned)
- No existing designs — UI will be AI-generated, so strong component library support is essential
- WCAG 2.1 AA accessibility compliance required
- Component-level testing is required

## Related PRDs
- PRD-003 (Frontend Application)
- PRD-005 (DevOps & CI/CD)

## Decision

Use **React** with **Vite** as the build tool, **TypeScript** for type safety, and **Shadcn UI** as the component library.

React is the most widely adopted frontend framework with the largest ecosystem of component libraries, form handling solutions, and testing tools. Vite provides fast HMR and build times. Shadcn UI offers accessible, customizable components built on Radix UI primitives.

## Alternatives Considered

### Alternative 1: Vue.js with Vite
- **Pros:** Gentler learning curve, excellent documentation, built-in reactivity system, good TypeScript support, Composition API is powerful for complex forms
- **Cons:** Smaller component library ecosystem compared to React, no direct equivalent of Shadcn UI (Radix Vue exists but is less mature), fewer AI-generated UI resources available, smaller community for troubleshooting edge cases

### Alternative 2: Svelte with SvelteKit
- **Pros:** Minimal boilerplate, excellent performance (compile-time framework), intuitive reactivity, built-in transitions and animations
- **Cons:** Significantly smaller ecosystem, limited component library options for professional UIs, fewer developers familiar with it, less mature testing tooling, riskier choice for a tight timeline

### Alternative 3: Angular
- **Pros:** Full-featured framework with built-in routing, forms, HTTP client, and DI, strong TypeScript integration, excellent for enterprise-scale applications
- **Cons:** Heavy framework with steep learning curve, verbose boilerplate, slower development velocity for a small CRUD application, fewer modern component libraries compared to React, overkill for this project scope

## Consequences

### Pros
- React + Shadcn UI is explicitly aligned with the project README's technology suggestion
- Shadcn UI provides accessible, professionally styled components out of the box (built on Radix UI)
- React has the richest ecosystem for dynamic form handling (React Hook Form, Zod for validation)
- Extensive testing support via React Testing Library, Playwright, and Cypress
- Vite provides near-instant HMR during development, improving developer velocity
- TypeScript shared with the backend (ADR-001) enables consistent typing across the stack

### Cons
- React requires additional library choices for routing (React Router), state management, and form handling — more decisions to make upfront
- Shadcn UI components are copied into the project (not installed as a dependency), which increases codebase size
- JSX can be less readable than template-based frameworks for developers unfamiliar with it

### Neutral
- React's component model maps naturally to the dynamic form generation requirement
- Vite's ecosystem plugin support covers all anticipated needs (TypeScript, CSS, testing)

## References
- [React documentation](https://react.dev/)
- [Vite documentation](https://vitejs.dev/)
- [Shadcn UI](https://ui.shadcn.com/)
- PRD-003: Frontend Application requirements
- PRD-005 FR-011: ADR requirement for frontend framework choice
- ADR-001: Backend Language and Framework (TypeScript alignment)
