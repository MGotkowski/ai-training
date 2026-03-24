# User Stories

## Status Legend

| Icon | Status |
|------|--------|
| :white_circle: | To Do |
| :large_blue_circle: | In Progress |
| :green_circle: | Done |

## Story Index

### EPIC-1: Project Foundation

| ID | Title | Status | Date | Description |
|----|-------|--------|------|-------------|
| S-001 | [Create JSON Configuration Schema](./S-001-create-configuration-schema.md) | :white_circle: To Do | 2026-03-24 | Define document types, fields, validation rules in `config/kb-config.json` |
| S-002 | [Initialize Backend Project](./S-002-initialize-backend-project.md) | :white_circle: To Do | 2026-03-24 | Scaffold Node.js + Express + TypeScript backend with dev tooling |
| S-003 | [Initialize Frontend Project](./S-003-initialize-frontend-project.md) | :white_circle: To Do | 2026-03-24 | Scaffold React + Vite + Shadcn UI frontend with dev tooling |

### EPIC-2: Backend API

| ID | Title | Status | Date | Description |
|----|-------|--------|------|-------------|
| S-004 | [Configuration Loading and API Endpoint](./S-004-configuration-loading-and-api.md) | :white_circle: To Do | 2026-03-24 | Load config on startup and expose `GET /api/config` |
| S-005 | [Document Storage Layer](./S-005-document-storage-layer.md) | :white_circle: To Do | 2026-03-24 | Read/write Markdown files with YAML frontmatter and slug-based IDs |
| S-006 | [Create Document Endpoint](./S-006-create-document-endpoint.md) | :white_circle: To Do | 2026-03-24 | `POST /api/documents/{type}` to create new documents |
| S-007 | [List Documents Endpoint with Pagination](./S-007-list-documents-endpoint.md) | :white_circle: To Do | 2026-03-24 | `GET /api/documents/{type}` with offset-based pagination |
| S-008 | [Get Single Document Endpoint](./S-008-get-single-document-endpoint.md) | :white_circle: To Do | 2026-03-24 | `GET /api/documents/{type}/{id}` to retrieve full document |
| S-009 | [Update Document Endpoint](./S-009-update-document-endpoint.md) | :white_circle: To Do | 2026-03-24 | `PUT /api/documents/{type}/{id}` to update existing documents |
| S-010 | [Delete Document Endpoint](./S-010-delete-document-endpoint.md) | :white_circle: To Do | 2026-03-24 | `DELETE /api/documents/{type}/{id}` to remove documents |
| S-011 | [Document Validation](./S-011-document-validation.md) | :white_circle: To Do | 2026-03-24 | Validate document data against config schema on create/update |
| S-012 | [Filtering, Search, and Sorting](./S-012-filtering-search-sorting.md) | :white_circle: To Do | 2026-03-24 | Metadata filtering, text search, and sort query parameters |
| S-013 | [Standardized Error Handling](./S-013-standardized-error-handling.md) | :white_circle: To Do | 2026-03-24 | Consistent error format, status codes, and path traversal protection |

### EPIC-3: Frontend Application

| ID | Title | Status | Date | Description |
|----|-------|--------|------|-------------|
| S-014 | [App Shell, Layout, and Navigation](./S-014-app-shell-layout-navigation.md) | :white_circle: To Do | 2026-03-24 | Responsive layout with dynamic sidebar navigation |
| S-015 | [Configuration Fetching and Caching](./S-015-configuration-fetching.md) | :white_circle: To Do | 2026-03-24 | Fetch config on startup and cache in global state |
| S-016 | [Document List View with Pagination](./S-016-document-list-view.md) | :white_circle: To Do | 2026-03-24 | Paginated table of documents with metadata columns |
| S-017 | [Dynamic Document Creation Form](./S-017-document-create-form.md) | :white_circle: To Do | 2026-03-24 | Config-driven form with client-side validation |
| S-018 | [Document Detail View](./S-018-document-detail-view.md) | :white_circle: To Do | 2026-03-24 | Full document view with rendered Markdown and metadata header |
| S-019 | [Document Edit Form](./S-019-document-edit-form.md) | :white_circle: To Do | 2026-03-24 | Pre-populated edit form sharing the create form component |
| S-020 | [Document Deletion](./S-020-document-deletion.md) | :white_circle: To Do | 2026-03-24 | Delete action with confirmation dialog |
| S-021 | [Search and Filter Controls](./S-021-search-filter-controls.md) | :white_circle: To Do | 2026-03-24 | Debounced search, dynamic filters, and column sorting |
| S-022 | [Loading States, Error Handling, Notifications](./S-022-loading-error-states.md) | :white_circle: To Do | 2026-03-24 | Skeletons, toast notifications, and user-friendly error messages |

### EPIC-4: LLM Chat Integration (Optional — Day 4)

| ID | Title | Status | Date | Description |
|----|-------|--------|------|-------------|
| S-023 | [Chat UI Panel](./S-023-chat-ui-panel.md) | :white_circle: To Do | 2026-03-24 | Chat sidebar with message thread and example prompts |
| S-024 | [Backend Chat Endpoint with LLM](./S-024-backend-chat-endpoint.md) | :white_circle: To Do | 2026-03-24 | `POST /api/chat` with Docker Model LLM integration |
| S-025 | [Chat-Driven CRUD Operations](./S-025-chat-driven-crud.md) | :white_circle: To Do | 2026-03-24 | Intent parsing, confirmation cards, and action execution via chat |

### EPIC-5: DevOps & CI/CD

| ID | Title | Status | Date | Description |
|----|-------|--------|------|-------------|
| S-026 | [Developer Setup Documentation](./S-026-developer-setup-documentation.md) | :white_circle: To Do | 2026-03-24 | Comprehensive README with setup, scripts, and API reference |
| S-027 | [Docker Configuration](./S-027-docker-configuration.md) | :white_circle: To Do | 2026-03-24 | Dockerfiles and docker-compose for full stack |
| S-028 | [GitHub Actions CI Pipeline](./S-028-github-actions-ci-pipeline.md) | :white_circle: To Do | 2026-03-24 | Automated lint, test, and Docker build pipeline |

## Related Documents

- [Project Overview](../../Readme.md)
- [Story Template](./_template.md)
- [Product Requirements Documents](../prds/)
- [Architecture Decision Records](../adrs/)
