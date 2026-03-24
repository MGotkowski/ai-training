# EPIC-2: Backend API

## S-004: Configuration Loading and API Endpoint

| Field  | Value   |
|--------|---------|
| Status | To Do   |
| Date   | 2026-03-24 |

### Description

**As a** frontend application,
**I want** to fetch the knowledge base configuration from a backend API endpoint,
**So that** I can dynamically generate navigation, forms, and validation rules without hardcoded document types.

### Acceptance Criteria

- [ ] Given a valid `config/kb-config.json`, when the backend starts, then the configuration is read, parsed, and cached in memory
- [ ] Given an invalid or missing config file, when the backend starts, then it logs a clear error message and exits with a non-zero exit code
- [ ] Given the server is running, when I send `GET /api/config`, then I receive a 200 response with the full configuration JSON
- [ ] Given the config response, when I inspect the body, then it contains `storage`, `metadata`, and `documentTypes` sections
- [ ] Given the config is cached in memory, when `GET /api/config` is called multiple times, then the file is not re-read from disk on each request

### Technical Notes
- Config file path: `config/kb-config.json` (relative to project root)
- Use a config service/module that reads the file once and exports the cached object
- Validate the config structure on load (check required top-level keys exist)
- The config endpoint is consumed by the frontend on initial page load (PRD-003 FR-018)

### Tasks
- [ ] Create `src/services/configService.ts` with `loadConfig()` and `getConfig()` functions
- [ ] Implement config file reading and JSON parsing with error handling
- [ ] Add basic structural validation (required keys: `storage`, `metadata`, `documentTypes`)
- [ ] Create `src/routes/configRoutes.ts` with `GET /api/config` endpoint
- [ ] Register config routes in the Express app
- [ ] Call `loadConfig()` during server startup, exit on failure
- [ ] Write unit tests for config loading (valid config, missing file, invalid JSON, missing required keys)
- [ ] Write integration test for `GET /api/config` endpoint
