# EPIC-3: Frontend Application

## S-018: Document Detail View with Markdown Rendering

| Field  | Value   |
|--------|---------|
| Status | To Do   |
| Date   | 2026-03-24 |

### Description

**As a** knowledge base user,
**I want** to view a single document with its metadata and rendered Markdown content,
**So that** I can read the full document in a formatted, easy-to-read layout.

### Acceptance Criteria

- [ ] Given a document ID and type, when I navigate to the detail view, then the document metadata is displayed in a structured header section (title, author, status, dates, tags)
- [ ] Given the document has Markdown content, when the page renders, then the Markdown is rendered as formatted HTML (headings, lists, links, code blocks, bold, italic)
- [ ] Given the rendered Markdown, when I inspect the HTML, then no XSS vulnerabilities exist (content is sanitized)
- [ ] Given the detail view, when I look for action buttons, then "Edit" and "Delete" buttons are visible
- [ ] Given the "Edit" button, when I click it, then I am navigated to the edit form for this document
- [ ] Given a non-existent document ID, when the API returns 404, then a "Document not found" error page is shown
- [ ] Given the document is loading, when the API request is in progress, then a loading skeleton is shown

### Technical Notes
- Calls `GET /api/documents/{type}/{id}` (depends on S-008)
- Use a Markdown rendering library like `react-markdown` or `marked` with HTML sanitization (DOMPurify)
- Markdown rendering must prevent XSS (PRD-003 NFR Security)
- Metadata header should display all frontmatter fields in a readable format
- Tags should render as pill/badge components

### Tasks
- [ ] Create `src/pages/DocumentDetailPage.tsx`
- [ ] Create `src/components/documents/DocumentHeader.tsx` for metadata display
- [ ] Create `src/components/documents/MarkdownRenderer.tsx` for Markdown → HTML rendering
- [ ] Install and configure `react-markdown` (or `marked` + `DOMPurify`)
- [ ] Implement API call to fetch single document
- [ ] Implement loading skeleton state
- [ ] Implement 404 error state
- [ ] Add "Edit" and "Delete" action buttons
- [ ] Style tags as badge/pill components
- [ ] Write component tests for metadata display and Markdown rendering
- [ ] Write tests to verify XSS prevention in rendered Markdown
