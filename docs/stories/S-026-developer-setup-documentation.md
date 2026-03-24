# EPIC-5: DevOps & CI/CD

## S-026: Developer Setup Documentation

| Field  | Value   |
|--------|---------|
| Status | To Do   |
| Date   | 2026-03-24 |

### Description

**As a** new developer joining the project,
**I want** comprehensive setup instructions in the README,
**So that** I can have the full application running locally within 15 minutes.

### Acceptance Criteria

- [ ] Given the root README, when I read the prerequisites section, then it lists required tools and versions (Node.js, npm, Docker, Git)
- [ ] Given the README, when I follow the step-by-step setup instructions, then I can clone the repo, install dependencies, and start both backend and frontend
- [ ] Given the README, when I look for available scripts, then all common commands are documented: `start`, `dev`, `test`, `lint`, `build` for both backend and frontend
- [ ] Given the README, when I follow it on a fresh Linux or macOS machine, then the full application is running without additional troubleshooting
- [ ] Given the README, when I look for project structure, then an overview of the directory layout is provided
- [ ] Given the README, when I look for API documentation, then the available API endpoints are listed with example requests and responses
- [ ] Given the README, when I look for architecture information, then it links to the ADRs in `docs/adrs/`

### Technical Notes
- Must be achievable in under 15 minutes (PRD-005 goal)
- Linux and macOS support required (PRD-005 FR-003)
- Must reference actual npm scripts defined in S-002 and S-003
- Links to ADRs, PRDs, and stories for deeper context

### Tasks
- [ ] Update root `README.md` with prerequisites section (Node.js version, npm, Git)
- [ ] Add step-by-step quick start guide (clone, install, configure, run)
- [ ] Document all npm scripts for both backend and frontend
- [ ] Add project structure overview (directory layout explanation)
- [ ] Add API endpoint reference with example curl commands
- [ ] Add links to documentation: ADRs, PRDs, stories
- [ ] Add troubleshooting section for common issues
- [ ] Test the setup flow on a clean environment to verify completeness
