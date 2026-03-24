# ADR-004: Document Identification Strategy

| Field   | Value    |
|---------|----------|
| Status  | Proposed |
| Date    | 2026-03-24 |

## Context

Each document in the knowledge base needs a unique identifier that serves as both the filename on disk and the resource identifier in API URLs (PRD-002 FR-017). The choice of ID strategy affects URL readability, collision risk, filename management, and the overall developer and user experience.

PRD-002 explicitly raises this as an open question: "Should document IDs be UUIDs or human-readable slugs derived from the title?"

Key constraints:
- IDs are used as filenames (e.g., `data/articles/{id}.md`)
- IDs appear in API URLs (e.g., `GET /api/documents/articles/{id}`)
- Must be unique within a document type
- Must be safe for filesystem use (no special characters that break file paths)
- Should support renaming or updating titles without breaking references

## Related PRDs
- PRD-002 (Backend REST API)

## Decision

Use **human-readable slugs** derived from the document title as the primary identifier, with a short random suffix to prevent collisions.

Format: `{slugified-title}-{4-char-random}` (e.g., `getting-started-with-react-a3f2`)

Slugification rules:
- Convert to lowercase
- Replace spaces and special characters with hyphens
- Remove consecutive hyphens
- Truncate to a maximum of 80 characters (before the suffix)
- Append a 4-character alphanumeric random suffix separated by a hyphen

## Alternatives Considered

### Alternative 1: UUID v4
- **Pros:** Guaranteed uniqueness without any collision checking, no dependency on title content, immutable — never needs to change, well-understood standard
- **Cons:** Not human-readable (`550e8400-e29b-41d4-a716-446655440000`), makes URLs ugly and hard to share or remember, makes filenames opaque when browsing the filesystem, 36 characters is unnecessarily long for this use case

### Alternative 2: Pure Title Slugs (no random suffix)
- **Pros:** Maximally readable (`getting-started-with-react`), predictable — users can guess URLs, cleanest filenames
- **Cons:** Collision risk when titles are similar or identical, requires collision detection and suffix logic anyway (e.g., appending `-2`, `-3`), title changes would ideally change the slug but that breaks existing references

### Alternative 3: Auto-Incrementing Numeric IDs
- **Pros:** Simple and predictable, compact URLs (`/articles/42`), easy to sort chronologically
- **Cons:** Requires a counter/state file to track the next ID, not safe for concurrent creation without locking, reveals document count and creation order (minor information leak), meaningless outside the system

## Consequences

### Pros
- URLs are meaningful and shareable: `/api/documents/articles/getting-started-with-react-a3f2`
- Filenames are browsable on the filesystem: `getting-started-with-react-a3f2.md`
- The random suffix eliminates collision concerns without a database or counter file
- Slugs are immutable after creation — title updates do not change the ID, preventing broken references

### Cons
- Slug generation logic must handle edge cases (non-ASCII characters, empty titles, very long titles)
- The random suffix makes URLs slightly less clean than pure slugs
- Slugs are not updated when titles change, so the filename may diverge from the current title over time
- Requires a slugification library or custom implementation

### Neutral
- The `slugify` npm package or a simple custom function can handle slug generation
- 4-character random suffix provides 1.6 million combinations — more than sufficient for the 1,000 documents-per-type scale

## References
- PRD-002 FR-017: Unique identifier requirement
- PRD-002 Open Questions: UUID vs slug discussion
- ADR-003: File-Based Document Storage (filename conventions)
