# EPIC-2: Backend API

## S-006: Create Document Endpoint

| Field  | Value   |
|--------|---------|
| Status | To Do   |
| Date   | 2026-03-24 |

### Description

**As a** knowledge base user,
**I want** to create new documents via the API,
**So that** I can add content to the knowledge base programmatically.

### Acceptance Criteria

- [ ] Given valid document data for a configured type, when I send `POST /api/documents/{type}`, then a new Markdown file is created and a 201 response is returned with the created document
- [ ] Given the created document, when I inspect the response, then it includes the generated `id` (slug), all submitted fields, and auto-populated `createdAt` and `updatedAt` timestamps
- [ ] Given the created document, when I inspect the file on disk, then it exists at `data/{type}/{id}.md` with correct YAML frontmatter and Markdown body
- [ ] Given an undefined document type, when I send `POST /api/documents/nonexistent`, then I receive a 400 response with a clear error message
- [ ] Given missing required fields, when I send `POST /api/documents/{type}`, then I receive a 400 response listing all validation errors
- [ ] Given the `createdAt` and `updatedAt` fields, when a document is created, then both are set to the current time in ISO 8601 format

### Technical Notes
- Depends on S-004 (configuration loading) and S-005 (storage layer)
- Validation is handled in S-011 but basic type existence check is needed here
- Auto-generate document ID using slug generation from S-005
- Auto-populate `createdAt` and `updatedAt` timestamps (PRD-002 FR-014)

### Tasks
- [ ] Create `src/routes/documentRoutes.ts` with `POST /api/documents/:type` route
- [ ] Create `src/services/documentService.ts` with `createDocument(type, data)` function
- [ ] Implement document type existence check against config
- [ ] Implement slug generation from the document title
- [ ] Auto-populate timestamp fields
- [ ] Call storage layer to write the document file
- [ ] Return 201 with the complete document object
- [ ] Write unit tests for document creation (happy path)
- [ ] Write unit tests for invalid type and missing required fields
- [ ] Write integration test for the POST endpoint
