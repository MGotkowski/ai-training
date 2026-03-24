# EPIC-3: Frontend Application

## S-017: Dynamic Document Creation Form

| Field  | Value   |
|--------|---------|
| Status | To Do   |
| Date   | 2026-03-24 |

### Description

**As a** knowledge base user,
**I want** a dynamically generated form for creating new documents,
**So that** I can add documents with the correct fields and validation for each document type.

### Acceptance Criteria

- [ ] Given a document type config, when I navigate to the create form, then form fields are dynamically generated matching the config (no hardcoded fields)
- [ ] Given field types in the config, when the form renders, then each type maps to an appropriate input: `string` → text input, `number` → number input, `date` → date picker, `enum` → select dropdown, `boolean` → checkbox, `array` → multi-value input, `markdown` → textarea
- [ ] Given required fields, when I submit the form with empty required fields, then inline validation errors are shown next to each invalid field
- [ ] Given string constraints (minLength, maxLength), when I enter invalid values, then validation errors are shown before submission
- [ ] Given enum fields, when the form renders, then a dropdown shows all options from the config
- [ ] Given valid form data, when I click submit, then a `POST /api/documents/{type}` request is sent
- [ ] Given a successful creation, when the API returns 201, then I am redirected to the document list with a success toast notification
- [ ] Given a server-side validation error (400), when the API responds, then the errors are displayed in the form

### Technical Notes
- Use React Hook Form for form state management and validation
- Use Zod for schema validation (can be generated from config)
- Form fields are generated from `config.documentTypes[type].fields` + `config.metadata.fields`
- Exclude `createdAt` and `updatedAt` from the form (auto-populated by backend)
- Depends on S-015 (config data), S-006 (create endpoint)
- Shadcn UI form components: Input, Select, Checkbox, Textarea, DatePicker

### Tasks
- [ ] Create `src/pages/DocumentCreatePage.tsx`
- [ ] Create `src/components/forms/DynamicForm.tsx` that generates fields from config
- [ ] Create field type mapping: config type → React component
- [ ] Implement client-side validation using React Hook Form + Zod, generated from config rules
- [ ] Implement form submission to `POST /api/documents/{type}`
- [ ] Implement success redirect and toast notification
- [ ] Implement server-side error display
- [ ] Write component tests for dynamic form generation with different field types
- [ ] Write component tests for validation errors display
