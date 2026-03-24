# Configuration Schema & Document Model — Product Requirements Document

| Field   | Value        |
|---------|--------------|
| Status  | Draft |
| Date    | 2026-03-24 |


## 1. Executive Summary

The Markdown Knowledge Base application requires a centralized JSON configuration file that acts as the single source of truth for all document operations. This configuration defines document types, their structure, field validation rules, and required metadata. Without this foundation, neither the backend API nor the frontend UI can function correctly. Currently, no configuration system exists, and this PRD establishes the schema that both backend and frontend will consume.

## 2. Goals

- Define a comprehensive JSON configuration schema that supports all required document types and validation rules
- Ensure the schema is extensible enough to accommodate new document types without code changes
- Provide a clear contract between backend validation and frontend dynamic form generation
- Deliver a validated, production-ready configuration file on Day 1 of the sprint

## 3. Non Goals

- Runtime editing of the configuration via the application UI (configuration is manually created/edited)
- Database-backed configuration storage
- Configuration versioning or migration tooling
- Multi-tenant or user-specific configurations

## 4. Functional Requirements

### Document Type Registry

- **FR-001** — The configuration file MUST define a list of supported document types (e.g., `article`, `guide`, `tutorial`, `report`, `ADR`).
  - Priority: P0
  - Acceptance: Each document type has a unique string identifier and a human-readable display name.

- **FR-002** — Each document type MUST define its own set of fields with types and validation rules.
  - Priority: P0
  - Acceptance: Fields include at minimum: name, type (string, number, date, enum, boolean, array), required flag, and optional constraints (minLength, maxLength, pattern, enum values).

- **FR-003** — The configuration MUST define required metadata fields common to all document types (e.g., `author`, `createdAt`, `updatedAt`, `tags`).
  - Priority: P0
  - Acceptance: Metadata fields are declared separately from type-specific fields and automatically applied to every document.

### Validation Rules

- **FR-004** — Each field definition MUST include a `type` property from a fixed set: `string`, `number`, `date`, `boolean`, `enum`, `array`, `markdown`.
  - Priority: P0
  - Acceptance: The backend and frontend both use this type information for validation and form generation.

- **FR-005** — String fields SHOULD support optional constraints: `minLength`, `maxLength`, `pattern` (regex).
  - Priority: P1
  - Acceptance: Constraints are optional; when present, both backend and frontend enforce them.

- **FR-006** — Enum fields MUST define an `options` array listing all allowed values.
  - Priority: P0
  - Acceptance: Backend rejects documents with enum values not in the options list; frontend renders a dropdown/select.

- **FR-007** — Array fields SHOULD define an `items` sub-schema describing the type of each array element.
  - Priority: P1
  - Acceptance: Arrays without item definitions default to string arrays.

### File Structure

- **FR-008** — The configuration MUST be stored as a single JSON file at a well-known path in the project root (e.g., `config/kb-config.json`).
  - Priority: P0
  - Acceptance: Backend reads config from this path on startup; path is documented.

- **FR-009** — The configuration file MUST be valid JSON and parseable without errors.
  - Priority: P0
  - Acceptance: Backend validates the config file on startup and reports clear errors for malformed config.

- **FR-010** — The configuration SHOULD define the base directory path for Markdown document storage.
  - Priority: P1
  - Acceptance: Documents are stored under the configured directory, organized by document type.

## 5. Non-Functional Requirements

- **Performance**: Configuration file should be read once at startup and cached in memory. Re-read only on explicit reload or server restart.
- **Security**: Configuration file should be read-only from the application's perspective. No API endpoint should allow modification.
- **Scalability**: Schema should support at least 20 document types with up to 30 fields each without performance degradation.
- **Accessibility**: N/A — configuration is a developer-facing artifact.

## 6. User Stories

No stories created yet. Stories will be added to `docs/stories/` during sprint planning.

## 7. Proposed Solution

Create a JSON configuration file following a well-defined schema. The file will contain:

1. A `documentTypes` array, where each entry defines a type with its `id`, `displayName`, `fields` array, and optional `directory` override.
2. A `metadata` object defining common fields applied to every document (author, dates, tags).
3. A `storage` object defining the root directory for document storage and naming conventions.

Example structure:

```json
{
  "storage": {
    "rootDir": "./data",
    "fileExtension": ".md"
  },
  "metadata": {
    "fields": [
      { "name": "author", "type": "string", "required": true },
      { "name": "createdAt", "type": "date", "required": true },
      { "name": "updatedAt", "type": "date", "required": true },
      { "name": "tags", "type": "array", "items": { "type": "string" }, "required": false }
    ]
  },
  "documentTypes": [
    {
      "id": "article",
      "displayName": "Article",
      "fields": [
        { "name": "title", "type": "string", "required": true, "minLength": 1, "maxLength": 200 },
        { "name": "summary", "type": "string", "required": false, "maxLength": 500 },
        { "name": "status", "type": "enum", "required": true, "options": ["draft", "published", "archived"] },
        { "name": "content", "type": "markdown", "required": true }
      ]
    }
  ]
}
```

Both backend and frontend will consume this configuration. The backend uses it for CRUD validation; the frontend uses it for dynamic form generation and client-side validation.

## 8. Open Questions

- [ ] Should the configuration support field-level permissions (e.g., read-only fields)?
- [ ] Should we support nested object types within fields, or keep it flat?
- [ ] What is the exact list of initial document types to include on Day 1?

## 9. Dependencies & Relations

- No external dependencies. This is the foundational PRD.
- **PRD-002 (Backend REST API)** depends on this configuration schema for validation logic.
- **PRD-003 (Frontend Application)** depends on this configuration schema for dynamic form generation.
