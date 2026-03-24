# ADR-005: API Pagination Strategy

| Field   | Value    |
|---------|----------|
| Status  | Proposed |
| Date    | 2026-03-24 |

## Context

The backend API's document listing endpoint (`GET /api/documents/{type}`) must support pagination (PRD-002 FR-005) to handle up to 1,000 documents per type efficiently. The frontend displays paginated lists with page navigation controls (PRD-003 FR-003).

PRD-002 raises this as an open question: "What pagination strategy to use — offset-based or cursor-based?"

The choice affects API design, frontend implementation complexity, and how well the system handles data that changes between page requests.

Key constraints:
- File-based storage with no database or indexing engine
- Documents are read from the filesystem and parsed on each request (or served from cache)
- Frontend needs page navigation (not infinite scroll)
- Maximum 1,000 documents per type
- Filtering and sorting must work alongside pagination

## Related PRDs
- PRD-002 (Backend REST API)
- PRD-003 (Frontend Application)

## Decision

Use **offset-based pagination** with `page` and `limit` query parameters.

API format:
```
GET /api/documents/articles?page=1&limit=20
GET /api/documents/articles?page=3&limit=20&status=draft&sort=createdAt&order=desc
```

Response includes pagination metadata:
```json
{
  "data": [...],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 87,
    "totalPages": 5
  }
}
```

Default values: `page=1`, `limit=20`. Maximum `limit` is capped at 100.

## Alternatives Considered

### Alternative 1: Cursor-Based Pagination
- **Pros:** Stable pagination when data changes between requests (no skipped/duplicated items), efficient for large datasets with database indexes, natural fit for infinite scroll UIs
- **Cons:** Significantly more complex to implement with file-based storage (no natural cursor key), requires sorting by a unique, sequential field, harder to implement "jump to page N" navigation, frontend page controls become more complex, overkill for datasets under 1,000 items

### Alternative 2: No Pagination (return all documents)
- **Pros:** Simplest implementation — no pagination logic needed, frontend gets all data in one request and can paginate client-side
- **Cons:** Unacceptable for 1,000 documents — response payload and parsing time would be too large, violates the performance requirements (under 500ms for listings), wastes bandwidth for filtered views

### Alternative 3: Keyset Pagination (seek method)
- **Pros:** Better performance than offset for large datasets, no skipping/duplication issues, works well with sorted data
- **Cons:** Requires a unique, sortable key in every document, complex to implement with multi-field sorting, no "jump to page" support, unfamiliar API pattern for most frontend developers

## Consequences

### Pros
- Simple and intuitive API contract — `page` and `limit` are universally understood
- Frontend page navigation controls map directly to the pagination parameters
- Easy to implement with array slicing in Node.js (`documents.slice(offset, offset + limit)`)
- Total count enables the frontend to render page numbers and "showing X of Y" information
- Works naturally with filtering and sorting — apply filters first, then paginate the result

### Cons
- Offset pagination can produce inconsistent results if documents are created or deleted between page requests (items may be skipped or duplicated)
- Performance degrades with large offsets on traditional databases, though this is irrelevant for in-memory array slicing
- Requires reading and parsing all matching documents to get the total count, even when returning a single page

### Neutral
- The 1,000-document-per-type limit makes the offset pagination weaknesses largely theoretical
- In-memory caching (PRD-002 FR-020) mitigates the performance cost of reading all documents for total count

## References
- PRD-002 FR-005: Pagination requirement for document listings
- PRD-002 Open Questions: Offset vs cursor-based pagination
- PRD-003 FR-003: Frontend paginated list display
