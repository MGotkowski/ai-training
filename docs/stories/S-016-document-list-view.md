# EPIC-3: Frontend Application

## S-016: Document List View with Pagination

| Field  | Value   |
|--------|---------|
| Status | To Do   |
| Date   | 2026-03-24 |

### Description

**As a** knowledge base user,
**I want** to see a paginated table of documents for each type,
**So that** I can browse through documents and find the one I need.

### Acceptance Criteria

- [ ] Given documents exist for a type, when I navigate to that type's list, then a table displays document metadata: title, author, status, created date, tags
- [ ] Given more documents than one page, when I view the list, then pagination controls are displayed at the bottom
- [ ] Given pagination controls, when I click "Next" or a page number, then the next page of documents loads
- [ ] Given the document list, when I click on a document row/title, then I am navigated to the document detail view
- [ ] Given no documents exist for a type, when I view the list, then an empty state message is shown with a "Create first document" call to action
- [ ] Given the list view, when I look for a create button, then a "Create Document" button is visible that navigates to the creation form
- [ ] Given the pagination metadata, when I look at the page info, then I see "Showing X–Y of Z documents"

### Technical Notes
- Calls `GET /api/documents/{type}?page=X&limit=20` (depends on S-007)
- Display metadata fields only (not full content)
- Use Shadcn UI Table component for consistent styling
- Pagination per ADR-005 (offset-based)
- Link to document detail uses document ID in URL

### Tasks
- [ ] Create `src/pages/DocumentListPage.tsx`
- [ ] Create `src/components/documents/DocumentTable.tsx` for the data table
- [ ] Create `src/components/documents/Pagination.tsx` for page navigation controls
- [ ] Create `src/components/documents/EmptyState.tsx` for no-documents state
- [ ] Implement API call to list endpoint with pagination parameters
- [ ] Implement page navigation (update page param and re-fetch)
- [ ] Add "Create Document" button linking to `/:type/new`
- [ ] Add row click handler to navigate to `/:type/:id`
- [ ] Write component tests for table rendering, pagination, and empty state
