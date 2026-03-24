# EPIC-3: Frontend Application

## S-020: Document Deletion with Confirmation Dialog

| Field  | Value   |
|--------|---------|
| Status | To Do   |
| Date   | 2026-03-24 |

### Description

**As a** knowledge base user,
**I want** to delete a document with a confirmation step,
**So that** I don't accidentally remove important content.

### Acceptance Criteria

- [ ] Given the document detail view, when I click the "Delete" button, then a confirmation dialog appears asking "Are you sure you want to delete this document?"
- [ ] Given the confirmation dialog, when I click "Cancel", then the dialog closes and the document is not deleted
- [ ] Given the confirmation dialog, when I click "Confirm Delete", then a `DELETE /api/documents/{type}/{id}` request is sent
- [ ] Given a successful deletion, when the API returns 204, then I am redirected to the document list with a success toast notification
- [ ] Given deletion is in progress, when the API request is pending, then the confirm button shows a loading state and is disabled
- [ ] Given the document list view, when a delete action is available per row, then clicking it also opens the confirmation dialog

### Technical Notes
- Use Shadcn UI AlertDialog component for the confirmation modal
- Depends on S-010 (backend delete endpoint)
- Delete can be triggered from document detail view (S-018) or document list view (S-016)
- PRD-003 FR-013 requires confirmation before deletion

### Tasks
- [ ] Create `src/components/documents/DeleteConfirmDialog.tsx` using Shadcn AlertDialog
- [ ] Implement delete API call in the dialog's confirm handler
- [ ] Add loading state to the confirm button during API request
- [ ] Integrate delete dialog into the document detail view
- [ ] Optionally integrate delete action into document list rows
- [ ] Implement redirect to list and toast notification on success
- [ ] Write component tests for dialog open, cancel, and confirm flows
