# Backend REST API Service — Product Requirements Document

| Field   | Value        |
|---------|--------------|
| Status  | Draft |
| Date    | 2026-03-24 |


## 1. Executive Summary

The Markdown Knowledge Base requires a backend service that provides a REST API for managing Markdown documents and configuration. The backend reads a JSON configuration file to understand document types and validation rules, then exposes CRUD endpoints for creating, reading, updating, and deleting documents stored as Markdown files on the filesystem. Currently, no backend exists and all document management would require manual file editing — this service automates that process and enforces consistency through validation.

## 2. Goals

- Provide a fully functional REST API for document CRUD operations within Day 2 of the sprint
- Validate all document operations against the JSON configuration schema (PRD-001)
- Expose configuration data to the frontend via a dedicated API endpoint
- Achieve at least 80% unit test coverage on core business logic
- Deliver complete API documentation

## 3. Non Goals

- User authentication or authorization (all endpoints are open)
- Database storage (all data is file-based)
- Real-time collaboration or WebSocket support
- Full-text search engine integration (basic file-based filtering only)
- Configuration file editing via API

## 4. Functional Requirements

### Configuration Management

- **FR-001** — The backend MUST read and parse the JSON configuration file on startup.
  - Priority: P0
  - Acceptance: Server starts successfully with valid config; logs clear error and exits on invalid config.

- **FR-002** — The backend MUST expose a `GET /api/config` endpoint returning the current configuration.
  - Priority: P0
  - Acceptance: Returns the full configuration JSON with 200 status. Frontend uses this to generate forms.

- **FR-003** — The backend SHOULD support a `POST /api/config/reload` endpoint to re-read the configuration without server restart.
  - Priority: P2
  - Acceptance: Reloads the config from disk and returns 200 on success, 500 on parse error.

### Document CRUD

- **FR-004** — The backend MUST expose a `POST /api/documents/{type}` endpoint to create a new document.
  - Priority: P0
  - Acceptance: Validates request body against the config schema for the given type, creates a Markdown file with YAML frontmatter, and returns 201 with the created document.

- **FR-005** — The backend MUST expose a `GET /api/documents/{type}` endpoint to list documents of a given type.
  - Priority: P0
  - Acceptance: Returns an array of document metadata (frontmatter) with 200 status. Supports pagination via `page` and `limit` query parameters.

- **FR-006** — The backend MUST expose a `GET /api/documents/{type}/{id}` endpoint to retrieve a single document.
  - Priority: P0
  - Acceptance: Returns the full document (frontmatter + body content) with 200 status, or 404 if not found.

- **FR-007** — The backend MUST expose a `PUT /api/documents/{type}/{id}` endpoint to update an existing document.
  - Priority: P0
  - Acceptance: Validates the updated fields against config, updates the file, sets `updatedAt`, and returns 200.

- **FR-008** — The backend MUST expose a `DELETE /api/documents/{type}/{id}` endpoint to delete a document.
  - Priority: P0
  - Acceptance: Deletes the Markdown file and returns 204, or 404 if not found.

### Filtering & Search

- **FR-009** — The `GET /api/documents/{type}` endpoint MUST support filtering by metadata fields via query parameters (e.g., `?author=John&tags=tutorial`).
  - Priority: P0
  - Acceptance: Filters are applied to frontmatter fields; only matching documents are returned.

- **FR-010** — The `GET /api/documents/{type}` endpoint SHOULD support a `search` query parameter for basic text search across document titles and content.
  - Priority: P1
  - Acceptance: Returns documents where the search term appears in the title or body.

- **FR-011** — The `GET /api/documents/{type}` endpoint SHOULD support sorting via `sort` and `order` query parameters.
  - Priority: P1
  - Acceptance: Sorts by any frontmatter field in ascending or descending order.

### Validation

- **FR-012** — The backend MUST validate all incoming document data against the configuration schema before creating or updating.
  - Priority: P0
  - Acceptance: Returns 400 with descriptive error messages listing all validation failures.

- **FR-013** — The backend MUST reject requests for undefined document types with a 400 response.
  - Priority: P0
  - Acceptance: Error message clearly states the document type is not configured.

- **FR-014** — The backend MUST auto-populate `createdAt` on creation and `updatedAt` on every update.
  - Priority: P0
  - Acceptance: Timestamps are ISO 8601 format and present in the document frontmatter.

### Document Storage

- **FR-015** — Documents MUST be stored as Markdown files with YAML frontmatter containing metadata and type-specific fields.
  - Priority: P0
  - Acceptance: Each file has `---` delimited frontmatter followed by Markdown body content.

- **FR-016** — Documents MUST be organized in directories by document type (e.g., `data/articles/`, `data/guides/`).
  - Priority: P0
  - Acceptance: Directory structure matches configured document types.

- **FR-017** — Each document MUST have a unique identifier used as the filename (e.g., UUID or slug).
  - Priority: P0
  - Acceptance: No filename collisions; ID is returned in API responses.

### Error Handling

- **FR-018** — The backend MUST return consistent error response format: `{ "error": string, "details": array }`.
  - Priority: P0
  - Acceptance: All 4xx and 5xx responses follow this format.

- **FR-019** — The backend MUST return appropriate HTTP status codes: 200, 201, 204, 400, 404, 500.
  - Priority: P0
  - Acceptance: Status codes match REST conventions for each operation.

### Nice-to-Have Features

- **FR-020** — The backend SHOULD implement in-memory caching for document listings to improve read performance.
  - Priority: P2
  - Acceptance: Cache is invalidated on create, update, or delete operations.

- **FR-021** — The backend SHOULD support file versioning through git integration.
  - Priority: P2
  - Acceptance: Each document change creates a git commit with a descriptive message.

## 5. Non-Functional Requirements

- **Performance**: API response time under 200ms for single-document operations and under 500ms for listing up to 100 documents.
- **Security**: Input sanitization to prevent path traversal attacks on file operations. Validate all user-provided paths and filenames.
- **Scalability**: Support up to 1,000 documents per type without degradation.
- **Accessibility**: N/A — backend only.

## 6. User Stories

No stories created yet. Stories will be added to `docs/stories/` during sprint planning.

## 7. Proposed Solution

Build a lightweight REST API server that:

1. Reads `config/kb-config.json` on startup and stores it in memory.
2. Exposes configuration and document CRUD endpoints under `/api/`.
3. Stores documents as Markdown files with YAML frontmatter in a `data/` directory, organized by document type.
4. Validates all write operations against the configuration schema.
5. Returns structured JSON responses with appropriate HTTP status codes.

The document file format:

```markdown
---
title: "My Article"
author: "Jane Doe"
createdAt: "2026-03-24T10:00:00Z"
updatedAt: "2026-03-24T10:00:00Z"
tags:
  - tutorial
  - beginner
status: draft
---

# My Article

Article content goes here...
```

Technology choice should favor simplicity and fast development (to be decided in an ADR). Unit tests should cover validation logic, CRUD operations, and error handling.

## 8. Open Questions

- [ ] Which backend framework/language should be used? (Requires ADR)
- [ ] Should document IDs be UUIDs or human-readable slugs derived from the title?
- [ ] Should the API support bulk operations (create/update/delete multiple documents)?
- [ ] What pagination strategy to use — offset-based or cursor-based?

## 9. Dependencies & Relations

- **Depends on PRD-001 (Configuration Schema)** — backend reads and validates against this configuration.
- **PRD-003 (Frontend Application)** depends on this backend API.
- **PRD-005 (DevOps & CI/CD)** will define deployment and testing pipeline for this service.
