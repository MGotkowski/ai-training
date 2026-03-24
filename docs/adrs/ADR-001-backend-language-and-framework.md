# ADR-001: Backend Language and Framework

| Field   | Value    |
|---------|----------|
| Status  | Proposed |
| Date    | 2026-03-24 |

## Context

The Markdown Knowledge Base application requires a backend REST API service (PRD-002) that reads a JSON configuration file, validates document operations against it, and performs CRUD on Markdown files stored on the filesystem. The project has a strict 3-day implementation timeline with backend delivery targeted for Day 2.

Key constraints:
- No database — all storage is file-based (Markdown files with YAML frontmatter)
- JSON configuration parsing and in-memory caching
- REST API with standard CRUD, filtering, pagination, and validation
- Must be easy to onboard new developers quickly
- Team familiarity and ecosystem tooling matter given the tight timeline
- The frontend will use React (see ADR-002), so a JavaScript/TypeScript backend enables code sharing and a single language across the stack

## Related PRDs
- PRD-002 (Backend REST API)
- PRD-005 (DevOps & CI/CD)

## Decision

Use **Node.js with Express** and **TypeScript** for the backend service.

Express is the most widely adopted Node.js web framework with extensive middleware ecosystem, well-understood patterns, and minimal boilerplate. TypeScript adds type safety that improves code quality and developer experience, especially for configuration schema validation.

## Alternatives Considered

### Alternative 1: Python with FastAPI
- **Pros:** Excellent developer experience, automatic OpenAPI docs generation, built-in request validation via Pydantic, async support out of the box, clean and readable code
- **Cons:** Introduces a second language to the stack (frontend is React/TypeScript), requires Python environment management (venv/poetry), team must context-switch between languages, slightly slower cold start for file I/O heavy workloads compared to Node.js

### Alternative 2: Node.js with Fastify
- **Pros:** Faster than Express in benchmarks, built-in schema validation via JSON Schema, TypeScript-first design, plugin architecture
- **Cons:** Smaller community and fewer middleware packages than Express, less familiar to most developers, steeper learning curve for plugins, overkill for a simple CRUD API with no high-performance requirements

### Alternative 3: Go with Gin
- **Pros:** Excellent performance, strong typing, single binary deployment, great for file I/O operations
- **Cons:** Significantly different language from the frontend stack, slower development velocity for CRUD applications, verbose error handling, smaller ecosystem for Markdown/YAML processing, steep learning curve if team is not Go-experienced

## Consequences

### Pros
- Single language (TypeScript) across frontend and backend reduces context switching
- Express has the largest middleware ecosystem in the Node.js world — solutions exist for validation, error handling, CORS, and logging
- Node.js has excellent JSON handling (native) and mature libraries for YAML parsing (`js-yaml`) and Markdown processing
- Fast development velocity — Express apps can be scaffolded in minutes
- Extensive hiring pool and community support

### Cons
- Express is minimalist and requires manual setup for validation, error handling, and project structure (no batteries-included framework)
- Node.js single-threaded model could be a concern for CPU-intensive operations, though file I/O is well-handled via async operations
- TypeScript adds a compilation step to the development workflow

### Neutral
- Express is mature and stable but has not seen major new features recently — this is acceptable for a straightforward CRUD API
- Node.js file system APIs are well-suited for the file-based storage requirement

## References
- [Express.js documentation](https://expressjs.com/)
- [TypeScript documentation](https://www.typescriptlang.org/)
- PRD-002: Backend REST API requirements
- PRD-005 FR-011: ADR requirement for backend framework choice
