# EPIC-2: Backend API

## S-013: Standardized Error Handling

| Field  | Value   |
|--------|---------|
| Status | To Do   |
| Date   | 2026-03-24 |

### Description

**As a** frontend application consuming the API,
**I want** all error responses to follow a consistent format with appropriate HTTP status codes,
**So that** I can reliably parse and display error messages to users.

### Acceptance Criteria

- [ ] Given any 4xx or 5xx response, when I inspect the body, then it follows the format `{ "error": string, "details": array }`
- [ ] Given a validation error (400), when the response is returned, then `details` contains an array of specific field-level error messages
- [ ] Given a not-found error (404), when the response is returned, then `error` describes what was not found
- [ ] Given an internal server error (500), when the response is returned, then a generic error message is returned without leaking stack traces or internal details
- [ ] Given an undefined route, when I send a request, then I receive a 404 response in the standard error format
- [ ] Given a malformed JSON request body, when I send a POST/PUT request, then I receive a 400 response with a clear parsing error message
- [ ] Given all CRUD endpoints, when successful, then correct status codes are used: 200 (get/update), 201 (create), 204 (delete)

### Technical Notes
- Error format per PRD-002 FR-018: `{ "error": string, "details": array }`
- HTTP status codes per PRD-002 FR-019: 200, 201, 204, 400, 404, 500
- Implement as Express error-handling middleware
- Catch unhandled errors and return 500 without exposing internals
- Input sanitization to prevent path traversal attacks (PRD-002 NFR Security)

### Tasks
- [ ] Create `src/middleware/errorHandler.ts` with Express error middleware
- [ ] Create a custom `AppError` class with `statusCode`, `error`, and `details` properties
- [ ] Implement 404 catch-all for undefined routes
- [ ] Implement JSON parse error handling for malformed request bodies
- [ ] Add path traversal protection (sanitize document type and ID parameters)
- [ ] Integrate error middleware into the Express app (must be registered last)
- [ ] Update all existing endpoints to throw `AppError` instances instead of sending raw responses
- [ ] Write unit tests for error middleware (validation error, not found, server error, malformed JSON)
- [ ] Write unit tests for path traversal prevention
