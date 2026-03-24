# EPIC-2: Backend API

## S-012: Document Filtering, Search, and Sorting

| Field  | Value   |
|--------|---------|
| Status | To Do   |
| Date   | 2026-03-24 |

### Description

**As a** knowledge base user,
**I want** to filter, search, and sort documents in the list endpoint,
**So that** I can find relevant documents quickly without browsing through all entries.

### Acceptance Criteria

- [ ] Given documents with various metadata, when I send `GET /api/documents/{type}?author=Jane`, then only documents where `author` equals "Jane" are returned
- [ ] Given documents with tags, when I send `GET /api/documents/{type}?tags=tutorial`, then only documents that include "tutorial" in their tags array are returned
- [ ] Given multiple filter parameters, when I send `GET /api/documents/{type}?author=Jane&status=draft`, then only documents matching all filters are returned
- [ ] Given a search term, when I send `GET /api/documents/{type}?search=react`, then documents where "react" appears in the title or body content are returned (case-insensitive)
- [ ] Given `?sort=createdAt&order=desc`, when I send the request, then documents are returned sorted by `createdAt` in descending order
- [ ] Given `?sort=title&order=asc`, when I send the request, then documents are returned sorted alphabetically by title
- [ ] Given no sort parameter, when I send the request, then documents are returned in default order (by `createdAt` descending)
- [ ] Given filters combined with pagination, when I send `GET /api/documents/{type}?status=draft&page=1&limit=5`, then filtering is applied before pagination and `total` reflects the filtered count
- [ ] Given a filter for a non-existent field, when I send the request, then the filter is ignored (no error)

### Technical Notes
- Filtering is applied to frontmatter fields (PRD-002 FR-009)
- Search is basic text matching, not full-text search (PRD-002 FR-010)
- Sorting defaults to `createdAt` descending
- Filters → Search → Sort → Paginate (processing order)
- Depends on S-007 (list endpoint with pagination)

### Tasks
- [ ] Implement metadata field filtering in the document service list function
- [ ] Implement array field filtering (e.g., tags matching)
- [ ] Implement basic text search across title and body content
- [ ] Implement sorting by any frontmatter field with ascending/descending order
- [ ] Integrate filters, search, and sort into the pagination flow
- [ ] Write unit tests for filtering (single field, multiple fields, array fields)
- [ ] Write unit tests for text search (case-insensitive, title match, body match)
- [ ] Write unit tests for sorting (ascending, descending, default)
- [ ] Write integration test combining filters, search, sort, and pagination
