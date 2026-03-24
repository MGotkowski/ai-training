# EPIC-1: Project Foundation

## S-001: Create JSON Configuration Schema

| Field  | Value   |
|--------|---------|
| Status | To Do   |
| Date   | 2026-03-24 |

### Description

**As a** developer,
**I want** a JSON configuration file that defines all document types, fields, validation rules, and metadata,
**So that** both the backend and frontend have a single source of truth for document operations and form generation.

### Acceptance Criteria

- [ ] Given the project root, when I look at `config/kb-config.json`, then the file exists and is valid JSON
- [ ] Given the config file, when I inspect the `storage` section, then it defines `rootDir` (default `./data`) and `fileExtension` (`.md`)
- [ ] Given the config file, when I inspect the `metadata` section, then it defines common fields: `author` (string, required), `createdAt` (date, required), `updatedAt` (date, required), `tags` (array of strings, optional)
- [ ] Given the config file, when I inspect the `documentTypes` array, then at least 3 document types are defined (e.g., article, guide, tutorial) each with a unique `id` and `displayName`
- [ ] Given a document type, when I inspect its `fields` array, then each field has `name`, `type` (from: string, number, date, boolean, enum, array, markdown), and `required` flag
- [ ] Given a field of type `enum`, when I inspect its definition, then it includes an `options` array with at least 2 values
- [ ] Given a string field, when constraints are present, then `minLength` and/or `maxLength` are valid positive integers
- [ ] Given the config file is malformed JSON, when the backend attempts to parse it, then a clear error message is produced (verified manually)

### Technical Notes
- File location: `config/kb-config.json`
- Schema follows the structure proposed in PRD-001 Section 7
- Include at least 3 document types with varied field types to exercise all validation paths
- Every document type should have a `title` (string, required) and `content` (markdown, required) field at minimum

### Tasks
- [ ] Create `config/` directory
- [ ] Create `kb-config.json` with `storage`, `metadata`, and `documentTypes` sections
- [ ] Define `article` document type with fields: title, summary, status (enum), content
- [ ] Define `guide` document type with fields: title, difficulty (enum), content
- [ ] Define `tutorial` document type with fields: title, duration (number), content
- [ ] Validate the JSON file is parseable and structurally correct
- [ ] Create corresponding data directories: `data/articles/`, `data/guides/`, `data/tutorials/`
