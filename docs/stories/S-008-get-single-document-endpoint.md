# EPIC-2: Backend API

## S-008: Get Single Document Endpoint

| Field  | Value   |
|--------|---------|
| Status | To Do   |
| Date   | 2026-03-24 |

### Description

**As a** knowledge base user,
**I want** to retrieve a single document by its type and ID,
**So that** I can view the full content and metadata of a specific document.

### Acceptance Criteria

- [ ] Given an existing document, when I send `GET /api/documents/{type}/{id}`, then I receive a 200 response with the full document including metadata and Markdown body content
- [ ] Given the response, when I inspect the body, then it contains all frontmatter fields plus a `content` field with the raw Markdown body
- [ ] Given a non-existent document ID, when I send `GET /api/documents/{type}/{id}`, then I receive a 404 response with an error message
- [ ] Given an undefined document type, when I send `GET /api/documents/nonexistent/{id}`, then I receive a 400 response
- [ ] Given the response, when I inspect the `id` field, then it matches the ID used in the URL path

### Technical Notes
- Depends on S-005 (storage layer `readDocument`)
- Returns the complete document: all frontmatter metadata + full Markdown body content
- This endpoint is used by the frontend document detail view (PRD-003 FR-010)

### Tasks
- [ ] Add `GET /api/documents/:type/:id` route to document routes
- [ ] Implement `getDocument(type, id)` in document service
- [ ] Return full document with metadata and content
- [ ] Handle not-found case with 404 response
- [ ] Handle invalid document type with 400 response
- [ ] Write unit tests for get document (found, not found, invalid type)
- [ ] Write integration test for the GET single endpoint
