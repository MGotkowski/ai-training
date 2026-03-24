# EPIC-2: Backend API

## S-009: Update Document Endpoint

| Field  | Value   |
|--------|---------|
| Status | To Do   |
| Date   | 2026-03-24 |

### Description

**As a** knowledge base user,
**I want** to update an existing document via the API,
**So that** I can modify document content and metadata while maintaining data integrity.

### Acceptance Criteria

- [ ] Given an existing document, when I send `PUT /api/documents/{type}/{id}` with updated fields, then the file is updated and a 200 response is returned with the updated document
- [ ] Given an update request, when the document is saved, then `updatedAt` is automatically set to the current time in ISO 8601 format
- [ ] Given an update request, when the document is saved, then `createdAt` is preserved from the original document
- [ ] Given a non-existent document ID, when I send `PUT /api/documents/{type}/{id}`, then I receive a 404 response
- [ ] Given invalid field values, when I send `PUT /api/documents/{type}/{id}`, then I receive a 400 response with validation errors
- [ ] Given an undefined document type, when I send `PUT /api/documents/nonexistent/{id}`, then I receive a 400 response
- [ ] Given a partial update with only some fields, when the document is saved, then unchanged fields retain their original values

### Technical Notes
- Depends on S-005 (storage layer), S-008 (read existing document), S-011 (validation)
- Must read the existing document first to preserve `createdAt` and merge unchanged fields
- Auto-update `updatedAt` timestamp on every successful update (PRD-002 FR-014)

### Tasks
- [ ] Add `PUT /api/documents/:type/:id` route to document routes
- [ ] Implement `updateDocument(type, id, data)` in document service
- [ ] Read existing document to preserve `createdAt` and merge fields
- [ ] Auto-update `updatedAt` timestamp
- [ ] Validate updated fields against config schema
- [ ] Write updated document back to disk via storage layer
- [ ] Handle not-found with 404 and invalid type with 400
- [ ] Write unit tests for update (happy path, not found, partial update, timestamp preservation)
- [ ] Write integration test for the PUT endpoint
