# EPIC-3: Frontend Application

## S-021: Search and Filter Controls

| Field  | Value   |
|--------|---------|
| Status | To Do   |
| Date   | 2026-03-24 |

### Description

**As a** knowledge base user,
**I want** search and filter controls on the document list view,
**So that** I can quickly find specific documents by text or metadata fields.

### Acceptance Criteria

- [ ] Given the document list view, when I look above the table, then a text search input is visible
- [ ] Given the search input, when I type a search term, then the list is filtered after a 300ms debounce (no filtering on every keystroke)
- [ ] Given the search input, when I clear the text, then the full document list is restored
- [ ] Given the document type config, when filter controls render, then filters are dynamically generated for filterable fields (status, author, tags)
- [ ] Given an enum field (e.g., status), when the filter renders, then it shows a dropdown with the enum options from config
- [ ] Given active filters, when I apply them, then the document list updates without a full page reload
- [ ] Given active filters, when I look at the filter area, then I can see which filters are active and clear them individually or all at once
- [ ] Given filters combined with search, when both are active, then both are sent as query parameters to the backend
- [ ] Given column headers, when I click a column header, then the list sorts by that field (ascending first, descending on second click)

### Technical Notes
- Search sends `?search=term` query parameter (PRD-003 FR-005)
- Filters send metadata field query parameters: `?status=draft&author=Jane` (PRD-003 FR-004)
- Sorting sends `?sort=field&order=asc|desc` (PRD-003 FR-006)
- All parameters are passed to `GET /api/documents/{type}` (depends on S-012)
- Use 300ms debounce on search input (PRD-003 FR-005)
- Filter controls are dynamically generated from config (enum fields → dropdowns)

### Tasks
- [ ] Create `src/components/documents/SearchInput.tsx` with debounced input
- [ ] Create `src/components/documents/FilterControls.tsx` with dynamic filter generation
- [ ] Implement filter state management (active filters, clear individual, clear all)
- [ ] Implement sort state management on column header clicks
- [ ] Integrate search, filter, and sort parameters into the list API call
- [ ] Add visual indicators for active sort column and direction
- [ ] Add active filter badges with clear buttons
- [ ] Write component tests for search debounce behavior
- [ ] Write component tests for filter controls rendering from config
- [ ] Write component tests for sort toggle behavior
