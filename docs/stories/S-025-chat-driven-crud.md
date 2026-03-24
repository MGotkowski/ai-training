# EPIC-4: LLM Chat Integration

## S-025: Chat-Driven CRUD Operations with Confirmation

| Field  | Value   |
|--------|---------|
| Status | To Do   |
| Date   | 2026-03-24 |

### Description

**As a** knowledge base user,
**I want** the chat to execute document operations based on my natural language requests, with a confirmation step before write operations,
**So that** I can manage documents conversationally without accidentally modifying data.

### Acceptance Criteria

- [ ] Given a chat response with a "create" action, when the user sees the response, then a confirmation card is displayed showing the document fields that will be created
- [ ] Given a confirmation card, when the user clicks "Confirm", then the system executes `POST /api/documents/{type}` and displays the result in the chat
- [ ] Given a confirmation card, when the user clicks "Cancel", then the operation is not executed and a cancellation message is displayed
- [ ] Given a chat response with a "search" action, when the user asks "find documents about React", then search results are displayed as a structured list within the chat (title, type, link to view)
- [ ] Given a chat response with an "update" action, when the user sees the response, then a confirmation card shows the current values and proposed changes
- [ ] Given a chat response with a "delete" action, when the user sees the response, then a confirmation card clearly identifies which document will be deleted
- [ ] Given the LLM response cannot be parsed into a valid action, when this occurs, then the chat displays a friendly message asking the user to rephrase
- [ ] Given the LLM is unavailable, when the user opens the chat, then a message suggests using the form-based UI with instructions to start Docker Model

### Technical Notes
- Write operations (create, update, delete) require confirmation before execution (PRD-004 FR-008)
- Search results show structured data within the chat thread (PRD-004 FR-009)
- Graceful handling of unparseable LLM responses (PRD-004 FR-011)
- Operations reuse existing backend CRUD endpoints (S-006 through S-010, S-012)
- LLM unavailability guidance (PRD-004 FR-010)

### Tasks
- [ ] Create `src/components/chat/ActionConfirmCard.tsx` for displaying proposed actions
- [ ] Create `src/components/chat/SearchResults.tsx` for displaying search results in chat
- [ ] Implement action execution flow: parse action → display confirmation → execute on confirm
- [ ] Implement create action: show field preview → confirm → POST → show result
- [ ] Implement search action: parse search params → GET with filters → display results
- [ ] Implement update action: show diff preview → confirm → PUT → show result
- [ ] Implement delete action: show document info → confirm → DELETE → show result
- [ ] Implement fallback message for unparseable LLM responses
- [ ] Implement LLM unavailable state with instructions
- [ ] Write component tests for confirmation card (confirm and cancel flows)
- [ ] Write component tests for search results display
- [ ] Write component tests for error/fallback states
