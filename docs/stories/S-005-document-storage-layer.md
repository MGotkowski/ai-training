# EPIC-2: Backend API

## S-005: Document Storage Layer

| Field  | Value   |
|--------|---------|
| Status | To Do   |
| Date   | 2026-03-24 |

### Description

**As a** backend service,
**I want** a storage layer that reads and writes Markdown files with YAML frontmatter,
**So that** all document CRUD operations have a reliable abstraction over the filesystem.

### Acceptance Criteria

- [ ] Given a document object with metadata and content, when the storage layer writes it, then a `.md` file is created with YAML frontmatter and Markdown body
- [ ] Given an existing `.md` file with YAML frontmatter, when the storage layer reads it, then it returns a parsed object with separated metadata and content
- [ ] Given a document type, when the storage layer lists files, then it reads all `.md` files from the corresponding `data/{type}/` directory
- [ ] Given a document type directory that doesn't exist, when a write operation occurs, then the directory is created automatically
- [ ] Given a document title, when a slug is generated, then it follows the format `{slugified-title}-{4-char-random}` (per ADR-004)
- [ ] Given a slug with special characters in the title, when slugified, then only lowercase alphanumeric characters and hyphens remain
- [ ] Given a request to read a non-existent file, when the storage layer attempts to read it, then it returns null or throws a clear not-found error

### Technical Notes
- Uses `gray-matter` for YAML frontmatter parsing (per ADR-003)
- Uses `js-yaml` or gray-matter's built-in YAML support
- Document ID format per ADR-004: `{slug}-{4-char-random}`
- Storage root directory read from config `storage.rootDir` (default `./data`)
- Directory per document type: `data/articles/`, `data/guides/`, etc.

### Tasks
- [ ] Install `gray-matter` package
- [ ] Create `src/services/storageService.ts`
- [ ] Implement `writeDocument(type, id, metadata, content)` — writes a Markdown file with YAML frontmatter
- [ ] Implement `readDocument(type, id)` — reads and parses a single Markdown file
- [ ] Implement `listDocuments(type)` — reads all Markdown files in a type directory
- [ ] Implement `deleteDocument(type, id)` — removes a Markdown file
- [ ] Implement `generateSlug(title)` — creates a URL-safe slug with random suffix
- [ ] Implement `documentExists(type, id)` — checks if a file exists
- [ ] Add directory auto-creation for new document types
- [ ] Write unit tests for each storage operation
- [ ] Write unit tests for slug generation edge cases (empty title, special characters, very long titles)
