# EPIC-3: Frontend Application

## S-019: Document Edit Form

| Field  | Value   |
|--------|---------|
| Status | To Do   |
| Date   | 2026-03-24 |

### Description

**As a** knowledge base user,
**I want** an edit form pre-populated with the existing document values,
**So that** I can modify document content and metadata without re-entering unchanged fields.

### Acceptance Criteria

- [ ] Given an existing document, when I navigate to the edit form, then all form fields are pre-populated with the current document values
- [ ] Given the edit form, when I inspect it, then it uses the same dynamic form component as the create form (shared component)
- [ ] Given the edit form, when I modify fields and submit, then a `PUT /api/documents/{type}/{id}` request is sent with the updated data
- [ ] Given a successful update, when the API returns 200, then I am redirected to the document detail view with a success toast notification
- [ ] Given validation errors, when the form is submitted with invalid data, then inline errors are shown (same as create form)
- [ ] Given a server-side error (400), when the API responds, then errors are displayed in the form
- [ ] Given the `createdAt` field, when displayed, then it is shown as read-only (not editable)

### Technical Notes
- Reuses the `DynamicForm` component from S-017 with a `mode` prop ("create" vs "edit")
- Fetches existing document data to pre-populate the form (depends on S-008)
- Submits via PUT instead of POST (depends on S-009)
- Same validation rules as create form (PRD-003 FR-012)

### Tasks
- [ ] Create `src/pages/DocumentEditPage.tsx`
- [ ] Extend `DynamicForm` component to accept initial values and a `mode` prop
- [ ] Fetch existing document data on mount and pass to form
- [ ] Implement form submission via `PUT /api/documents/{type}/{id}`
- [ ] Implement success redirect to detail view with toast notification
- [ ] Handle loading state while fetching existing document
- [ ] Handle 404 if document is not found
- [ ] Write component tests for pre-populated form fields
- [ ] Write component tests for edit submission flow
