# EPIC-2: Backend API

## S-010: Delete Document Endpoint

| Field  | Value   |
|--------|---------|
| Status | To Do   |
| Date   | 2026-03-24 |

### Description

**As a** knowledge base user,
**I want** to delete a document via the API,
**So that** I can remove outdated or unwanted content from the knowledge base.

### Acceptance Criteria

- [ ] Given an existing document, when I send `DELETE /api/documents/{type}/{id}`, then the Markdown file is removed from disk and a 204 response is returned
- [ ] Given a deleted document, when I subsequently send `GET /api/documents/{type}/{id}`, then I receive a 404 response
- [ ] Given a non-existent document ID, when I send `DELETE /api/documents/{type}/{id}`, then I receive a 404 response
- [ ] Given an undefined document type, when I send `DELETE /api/documents/nonexistent/{id}`, then I receive a 400 response

### Technical Notes
- Depends on S-005 (storage layer `deleteDocument`)
- Returns 204 No Content on success (no response body per REST convention)
- Simple operation — verify file exists, then delete

### Tasks
- [ ] Add `DELETE /api/documents/:type/:id` route to document routes
- [ ] Implement `deleteDocument(type, id)` in document service
- [ ] Verify document exists before deletion, return 404 if not found
- [ ] Call storage layer to remove the file
- [ ] Return 204 on success
- [ ] Write unit tests for delete (happy path, not found, invalid type)
- [ ] Write integration test for the DELETE endpoint
