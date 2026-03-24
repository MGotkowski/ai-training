# ADR-003: File-Based Document Storage Strategy

| Field   | Value    |
|---------|----------|
| Status  | Proposed |
| Date    | 2026-03-24 |

## Context

The Markdown Knowledge Base stores all documents as files on the filesystem — this is a hard requirement from the project specification ("No database; all data is file-based"). The question is how to structure the file format, directory layout, and metadata storage to support CRUD operations, filtering, search, and validation defined in PRD-001 and PRD-002.

Key constraints:
- Must support multiple document types with different field schemas
- Documents need metadata (author, dates, tags, status) alongside Markdown content
- Backend must filter and search documents by metadata fields
- Up to 1,000 documents per type without performance degradation
- Optional git integration for versioning (PRD-002 FR-021)

## Related PRDs
- PRD-001 (Configuration Schema & Document Model)
- PRD-002 (Backend REST API)
- PRD-005 (DevOps & CI/CD)

## Decision

Store documents as **Markdown files with YAML frontmatter**, organized in **directories by document type** under a configurable root directory (default `./data`).

Each document file follows this format:

```markdown
---
title: "Document Title"
author: "Jane Doe"
createdAt: "2026-03-24T10:00:00Z"
updatedAt: "2026-03-24T10:00:00Z"
tags:
  - tutorial
  - beginner
status: draft
---

# Document Title

Content goes here...
```

Directory structure:
```
data/
├── articles/
│   ├── my-first-article.md
│   └── advanced-patterns.md
├── guides/
│   └── getting-started.md
└── tutorials/
    └── hello-world.md
```

## Alternatives Considered

### Alternative 1: SQLite Database
- **Pros:** SQL querying for filtering and search, ACID transactions, excellent performance for reads, single-file database, no directory management needed
- **Cons:** Violates the explicit "no database" requirement, loses human-readable document storage, harder to version with git, requires ORM or query builder, documents are not directly editable in a text editor

### Alternative 2: Plain JSON Files (one per document)
- **Pros:** Native parsing in Node.js (no YAML library needed), straightforward read/write, supports nested structures natively
- **Cons:** JSON is not human-friendly for long-form content, no separation between metadata and body content, loses Markdown rendering capability, harder to edit manually, not aligned with the "Markdown Knowledge Base" concept

### Alternative 3: Markdown Files Without Frontmatter (separate metadata files)
- **Pros:** Clean separation of concerns, Markdown files contain only content, metadata could be stored in a sidecar JSON file
- **Cons:** Two files per document increases complexity, harder to keep metadata and content in sync, more file I/O operations, not a standard pattern — developers would need to learn the convention

### Alternative 4: Single JSON Index with Markdown Content Files
- **Pros:** Fast filtering and search via the index file, metadata is centralized, content stays in Markdown
- **Cons:** Index file becomes a bottleneck and single point of failure, concurrent writes risk corruption, index must be kept in sync with files, more complex implementation

## Consequences

### Pros
- YAML frontmatter is a widely adopted standard (used by Jekyll, Hugo, Gatsby, and most static site generators) — developers already know this pattern
- Documents are human-readable and editable with any text editor or IDE
- Git-friendly — diffs show meaningful content changes, merge conflicts are manageable
- Clean separation between structured metadata (frontmatter) and free-form content (Markdown body)
- Mature Node.js libraries exist for parsing (`gray-matter` for frontmatter, `js-yaml` for YAML)
- Directory-per-type organization provides natural namespace isolation

### Cons
- Filtering and search require reading and parsing every file in a directory — O(n) complexity per query
- No indexing or query optimization without building a custom in-memory index
- File I/O is slower than database queries for large datasets (mitigated by the 1,000-document limit)
- Concurrent write operations need careful handling to avoid race conditions (file locking or write serialization)
- YAML parsing adds a dependency and potential for subtle formatting issues

### Neutral
- The `gray-matter` library handles frontmatter parsing reliably and is widely used in the JavaScript ecosystem
- In-memory caching (PRD-002 FR-020) can mitigate read performance concerns for document listings

## References
- [YAML Frontmatter specification](https://jekyllrb.com/docs/front-matter/)
- [gray-matter npm package](https://www.npmjs.com/package/gray-matter)
- PRD-001: Configuration Schema & Document Model
- PRD-002 FR-015 through FR-017: Document storage requirements
- PRD-005 FR-011: ADR requirement for storage approach
