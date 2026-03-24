# EPIC-1: Project Foundation

## S-002: Initialize Backend Project

| Field  | Value   |
|--------|---------|
| Status | To Do   |
| Date   | 2026-03-24 |

### Description

**As a** developer,
**I want** a scaffolded Node.js + Express + TypeScript backend project with development tooling configured,
**So that** I can immediately start implementing API endpoints without setup overhead.

### Acceptance Criteria

- [ ] Given the `backend/` directory, when I run `npm install`, then all dependencies are installed without errors
- [ ] Given the backend project, when I run `npm run dev`, then the Express server starts on a configurable port (default 3001) and logs a startup message
- [ ] Given the backend project, when I run `npm run build`, then TypeScript compiles to JavaScript without errors
- [ ] Given the backend project, when I run `npm run lint`, then ESLint runs against the source code
- [ ] Given the backend project, when I run `npm test`, then the test runner (Jest or Vitest) executes and reports results
- [ ] Given the server is running, when I send `GET /api/health`, then I receive a 200 response with `{ "status": "ok" }`
- [ ] Given the project structure, when I inspect `backend/src/`, then it has a clear directory layout (routes, services, middleware, types)

### Technical Notes
- Technology stack per ADR-001: Node.js + Express + TypeScript
- Use `ts-node-dev` or `tsx` for development hot-reload
- Configure ESLint with TypeScript rules
- Use Vitest or Jest for unit testing
- Add CORS middleware configured to allow frontend origin
- Add `express.json()` middleware for request body parsing

### Tasks
- [ ] Create `backend/` directory with `package.json`
- [ ] Install dependencies: express, cors, typescript, ts-node-dev/tsx
- [ ] Install dev dependencies: eslint, vitest/jest, supertest, @types/*
- [ ] Create `tsconfig.json` with strict mode enabled
- [ ] Create ESLint configuration
- [ ] Create `src/index.ts` with Express app setup and health endpoint
- [ ] Create directory structure: `src/routes/`, `src/services/`, `src/middleware/`, `src/types/`
- [ ] Add npm scripts: `dev`, `build`, `start`, `test`, `lint`
- [ ] Verify the server starts and health endpoint responds
- [ ] Write a basic test for the health endpoint
