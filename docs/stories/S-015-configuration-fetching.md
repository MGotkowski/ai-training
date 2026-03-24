# EPIC-3: Frontend Application

## S-015: Configuration Fetching and Caching

| Field  | Value   |
|--------|---------|
| Status | To Do   |
| Date   | 2026-03-24 |

### Description

**As a** frontend application,
**I want** to fetch the backend configuration on startup and cache it in state,
**So that** all components can dynamically generate forms, navigation, and validation without repeated API calls.

### Acceptance Criteria

- [ ] Given the application loads, when the initial render occurs, then `GET /api/config` is called exactly once
- [ ] Given the config fetch succeeds, when the data is received, then it is stored in application state and accessible to all components
- [ ] Given the config fetch fails, when the error is caught, then a full-page error screen is displayed with a retry button
- [ ] Given the user clicks the retry button, when the config fetch is retried, then the application attempts to load again
- [ ] Given the config is cached, when the user navigates between views, then no additional config API calls are made
- [ ] Given the config is loading, when the application renders, then a loading spinner/skeleton is shown instead of content

### Technical Notes
- Use React Context or a state management solution to provide config globally
- Config is fetched once per session (PRD-003 FR-019)
- Must be fetched before any dynamic UI renders (PRD-003 FR-018)
- Error state should suggest checking if the backend is running
- Depends on S-004 (backend config endpoint)

### Tasks
- [ ] Create `src/hooks/useConfig.ts` (or `src/context/ConfigContext.tsx`) for global config state
- [ ] Implement config fetching on application mount
- [ ] Implement loading state while config is being fetched
- [ ] Implement error state with retry functionality when config fetch fails
- [ ] Ensure config is fetched exactly once and cached for the session
- [ ] Export typed config data for use by form generation, navigation, and validation
- [ ] Write component tests for loading, error, and success states
