# EPIC-3: Frontend Application

## S-022: Loading States, Error Handling, and Notifications

| Field  | Value   |
|--------|---------|
| Status | To Do   |
| Date   | 2026-03-24 |

### Description

**As a** knowledge base user,
**I want** clear loading indicators, user-friendly error messages, and success notifications,
**So that** I always know what the application is doing and whether my actions succeeded or failed.

### Acceptance Criteria

- [ ] Given any page that fetches data, when the API request is in progress, then a loading skeleton or spinner is shown instead of content
- [ ] Given a form submission, when the API request is in progress, then the submit button shows a loading state and is disabled to prevent double submission
- [ ] Given a network error (backend unreachable), when any API call fails, then a user-friendly message is shown ("Unable to connect to the server. Please check if the backend is running.")
- [ ] Given a validation error (400) on form submission, when the API responds, then field-level errors are shown inline and a summary toast is displayed
- [ ] Given a not-found error (404), when viewing a document, then a "Document not found" page is shown with a link back to the list
- [ ] Given a server error (500), when any API call fails, then a generic error message is shown ("Something went wrong. Please try again.")
- [ ] Given a successful create, update, or delete operation, when the API responds, then a success toast notification is shown that auto-dismisses after 5 seconds
- [ ] Given no raw JSON or stack traces, when any error occurs, then only human-readable messages are displayed to the user

### Technical Notes
- Use Shadcn UI Toast component (via Sonner or similar) for notifications
- Use Shadcn UI Skeleton component for loading states
- Centralize error handling in the API client utility (PRD-003 FR-016, FR-017)
- Map API error format `{ error, details }` to user-friendly messages
- Depends on all frontend stories for integration

### Tasks
- [ ] Create `src/components/ui/LoadingSkeleton.tsx` for page-level loading
- [ ] Set up toast notification system (Sonner or Shadcn Toast)
- [ ] Create `src/lib/errorHandler.ts` to map API errors to user-friendly messages
- [ ] Extend API client to intercept errors and transform responses
- [ ] Create `src/pages/NotFoundPage.tsx` for 404 states
- [ ] Create `src/components/ui/ErrorState.tsx` for inline error displays
- [ ] Add loading states to all data-fetching pages (list, detail, forms)
- [ ] Add disabled/loading state to all submit buttons during API calls
- [ ] Implement success toast notifications for create, update, delete operations
- [ ] Write component tests for loading skeleton rendering
- [ ] Write component tests for error message display (network error, 400, 404, 500)
- [ ] Write component tests for toast notification appearance and auto-dismiss
