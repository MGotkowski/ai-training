# EPIC-5: DevOps & CI/CD

## S-028: GitHub Actions CI Pipeline

| Field  | Value   |
|--------|---------|
| Status | To Do   |
| Date   | 2026-03-24 |

### Description

**As a** development team,
**I want** an automated CI pipeline that runs linting, tests, and Docker builds on every push and pull request,
**So that** code quality is verified automatically and broken changes are caught before merging.

### Acceptance Criteria

- [ ] Given a push to the `main` branch, when the event is triggered, then the CI pipeline runs automatically
- [ ] Given a pull request is opened, when the event is triggered, then the CI pipeline runs automatically
- [ ] Given the pipeline, when the lint job runs, then ESLint is executed for both backend and frontend
- [ ] Given the pipeline, when the backend test job runs, then backend unit tests are executed and results are reported
- [ ] Given the pipeline, when the frontend test job runs, then frontend component tests are executed and results are reported
- [ ] Given the pipeline, when the Docker build job runs, then both backend and frontend Docker images are built successfully (build verification only, not pushed)
- [ ] Given any job fails, when the pipeline completes, then the overall status is reported as failed
- [ ] Given the full pipeline, when all jobs run, then the total time is under 5 minutes
- [ ] Given dependency installation, when the pipeline runs, then npm dependencies are cached between runs for faster execution

### Technical Notes
- CI platform per ADR-006: GitHub Actions
- Workflow file: `.github/workflows/ci.yml`
- Jobs: `lint`, `test-backend`, `test-frontend`, `docker-build`
- Use Node.js setup action with version matching the project
- Cache `node_modules` using `actions/cache` or `actions/setup-node` built-in caching
- Docker build uses `docker/build-push-action` with `push: false`
- Pipeline under 5 minutes (PRD-005 NFR Performance)

### Tasks
- [ ] Create `.github/workflows/ci.yml`
- [ ] Configure triggers: push to `main`, pull requests
- [ ] Add `lint` job: checkout, setup Node.js, install deps, run lint for backend and frontend
- [ ] Add `test-backend` job: checkout, setup Node.js, install backend deps, run backend tests
- [ ] Add `test-frontend` job: checkout, setup Node.js, install frontend deps, run frontend tests
- [ ] Add `docker-build` job: checkout, build backend image, build frontend image (no push)
- [ ] Configure npm dependency caching for faster subsequent runs
- [ ] Test the pipeline with a sample push or PR
- [ ] Document CI pipeline in the README
