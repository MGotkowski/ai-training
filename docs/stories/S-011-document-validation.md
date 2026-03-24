# EPIC-2: Backend API

## S-011: Document Validation Against Configuration Schema

| Field  | Value   |
|--------|---------|
| Status | To Do   |
| Date   | 2026-03-24 |

### Description

**As a** backend service,
**I want** to validate all document data against the configuration schema before creating or updating,
**So that** only well-formed, consistent documents are stored in the knowledge base.

### Acceptance Criteria

- [ ] Given a document with all required fields present and valid, when validation runs, then it passes without errors
- [ ] Given a document missing a required field, when validation runs, then it returns a list of errors identifying the missing fields
- [ ] Given a string field with `minLength: 1` and an empty string value, when validation runs, then it reports a validation error
- [ ] Given a string field with `maxLength: 200` and a 250-character value, when validation runs, then it reports a validation error
- [ ] Given an enum field with a value not in the `options` array, when validation runs, then it reports a validation error
- [ ] Given a number field with a string value, when validation runs, then it reports a type mismatch error
- [ ] Given a boolean field with a non-boolean value, when validation runs, then it reports a type mismatch error
- [ ] Given an array field, when the value is not an array, when validation runs, then it reports a type error
- [ ] Given multiple validation errors, when validation runs, then all errors are returned together (not just the first one)
- [ ] Given the `createdAt` and `updatedAt` fields, when included in the request body, then they are ignored (auto-populated by the system)

### Technical Notes
- Validation logic is shared between create (S-006) and update (S-009) operations
- Config schema defines field types: `string`, `number`, `date`, `boolean`, `enum`, `array`, `markdown`
- Metadata fields from the config `metadata` section apply to all document types
- Validation errors should return 400 with `{ "error": "Validation failed", "details": [...] }` format (PRD-002 FR-018)

### Tasks
- [ ] Create `src/services/validationService.ts`
- [ ] Implement `validateDocument(type, data)` function that checks data against config schema
- [ ] Implement type-checking for each field type (string, number, date, boolean, enum, array, markdown)
- [ ] Implement constraint checking (minLength, maxLength, pattern)
- [ ] Implement required field checking
- [ ] Implement enum options validation
- [ ] Collect all errors before returning (don't short-circuit on first error)
- [ ] Integrate validation into create and update endpoints
- [ ] Write unit tests for each field type validation
- [ ] Write unit tests for constraint validation (minLength, maxLength, pattern)
- [ ] Write unit tests for multiple simultaneous validation errors
