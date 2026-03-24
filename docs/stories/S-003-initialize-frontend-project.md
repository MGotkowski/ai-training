# EPIC-1: Project Foundation

## S-003: Initialize Frontend Project

| Field  | Value   |
|--------|---------|
| Status | To Do   |
| Date   | 2026-03-24 |

### Description

**As a** developer,
**I want** a scaffolded React + Vite + TypeScript frontend project with Shadcn UI configured,
**So that** I can immediately start building UI components with a consistent design system.

### Acceptance Criteria

- [ ] Given the `frontend/` directory, when I run `npm install`, then all dependencies are installed without errors
- [ ] Given the frontend project, when I run `npm run dev`, then Vite starts the development server with hot module replacement
- [ ] Given the frontend project, when I run `npm run build`, then the production build completes without errors
- [ ] Given the frontend project, when I run `npm run lint`, then ESLint runs against the source code
- [ ] Given the frontend project, when I open the dev server URL, then a placeholder page renders with Shadcn UI styling applied
- [ ] Given the project, when I inspect the setup, then Shadcn UI is initialized with at least Button and Input components available
- [ ] Given the project, when I inspect routing, then React Router is configured with a basic route structure

### Technical Notes
- Technology stack per ADR-002: React + Vite + TypeScript + Shadcn UI
- Initialize Shadcn UI with `npx shadcn-ui@latest init`
- Configure Tailwind CSS (required by Shadcn UI)
- Set up React Router for client-side routing
- Configure an API client utility pointing to the backend URL (default `http://localhost:3001`)
- Add path aliases (`@/components`, `@/lib`, etc.) in tsconfig and vite config

### Tasks
- [ ] Create frontend project with `npm create vite@latest frontend -- --template react-ts`
- [ ] Install and configure Tailwind CSS
- [ ] Initialize Shadcn UI and add base components (Button, Input, Card)
- [ ] Install and configure React Router with placeholder routes
- [ ] Create API client utility (`src/lib/api.ts`) with base URL configuration
- [ ] Create directory structure: `src/components/`, `src/pages/`, `src/hooks/`, `src/lib/`
- [ ] Add npm scripts: `dev`, `build`, `preview`, `lint`
- [ ] Verify dev server starts and renders the placeholder page
