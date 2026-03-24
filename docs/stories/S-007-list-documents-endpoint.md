# EPIC-2: Backend API

## S-007: List Documents Endpoint with Pagination

| Field  | Value   |
|--------|---------|
| Status | To Do   |
| Date   | 2026-03-24 |

### Description

**As a** knowledge base user,
**I want** to retrieve a paginated list of documents by type,
**So that** I can browse and navigate through the knowledge base efficiently.

### Acceptance Criteria

- [ ] Given documents exist for a type, when I send `GET /api/documents/{type}`, then I receive a 200 response with an array of document metadata
- [ ] Given default pagination, when no `page` or `limit` is specified, then page 1 with 20 items is returned
- [ ] Given `?page=2&limit=10`, when I send the request, then the response contains the correct slice of documents with pagination metadata
- [ ] Given the response, when I inspect `pagination`, then it includes `page`, `limit`, `total`, and `totalPages` fields
- [ ] Given a `limit` value greater than 100, when I send the request, then the limit is capped at 100
- [ ] Given an undefined document type, when I send `GET /api/documents/nonexistent`, then I receive a 400 response
- [ ] Given a type with no documents, when I send `GET /api/documents/{type}`, then I receive a 200 response with an empty `data` array and `total: 0`
- [ ] Given `?page=999` (beyond available pages), when I send the request, then I receive a 200 response with an empty `data` array

### Technical Notes
- Pagination strategy per ADR-005: offset-based with `page` and `limit` query parameters
- Response format: `{ "data": [...], "pagination": { "page", "limit", "total", "totalPages" } }`
- List items return metadata only (frontmatter), not full Markdown body content
- Depends on S-005 (storage layer reads all files, then slices for pagination)

### Tasks
- [ ] Add `GET /api/documents/:type` route to document routes
- [ ] Implement `listDocuments(type, page, limit)` in document service
- [ ] Parse and validate `page` and `limit` query parameters with defaults
- [ ] Cap `limit` at 100
- [ ] Implement array slicing for offset-based pagination
- [ ] Calculate and include pagination metadata in response
- [ ] Return metadata-only entries (exclude full body content)
- [ ] Write unit tests for pagination logic (default, custom, edge cases)
- [ ] Write integration test for the GET list endpoint
