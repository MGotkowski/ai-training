# EPIC-5: DevOps & CI/CD

## S-027: Docker Configuration

| Field  | Value   |
|--------|---------|
| Status | To Do   |
| Date   | 2026-03-24 |

### Description

**As a** developer,
**I want** Dockerfiles for backend and frontend plus a docker-compose configuration,
**So that** I can run the full application stack in containers for consistent environments.

### Acceptance Criteria

- [ ] Given the backend Dockerfile, when I run `docker build -t kb-backend ./backend`, then a production-ready container image is built successfully
- [ ] Given the backend image, when I run `docker run kb-backend`, then the backend service starts and is accessible
- [ ] Given the frontend Dockerfile, when I run `docker build -t kb-frontend ./frontend`, then a production-ready container image is built successfully
- [ ] Given the frontend image, when I run `docker run kb-frontend`, then the frontend is served and accessible
- [ ] Given `docker-compose.yml`, when I run `docker compose up`, then both backend and frontend start and can communicate with each other
- [ ] Given the docker-compose setup, when documents are created, then they persist across container restarts (volume mount for `data/` directory)
- [ ] Given the Dockerfiles, when I inspect the running containers, then they run as non-root users

### Technical Notes
- Multi-stage Dockerfiles: build stage (Node.js + compile) → runtime stage (minimal image)
- Backend Dockerfile: compile TypeScript, copy compiled JS + node_modules, expose port
- Frontend Dockerfile: build with Vite, serve static files with nginx or similar
- docker-compose.yml with services: `backend`, `frontend`
- Shared volume for `data/` and `config/` directories
- Non-root user for security (PRD-005 NFR Security)
- Docker builds should complete in under 3 minutes (PRD-005 NFR Performance)

### Tasks
- [ ] Create `backend/Dockerfile` with multi-stage build
- [ ] Create `frontend/Dockerfile` with multi-stage build (Vite build + nginx serve)
- [ ] Create root `docker-compose.yml` with backend and frontend services
- [ ] Configure volume mounts for `data/` and `config/` directories
- [ ] Configure container networking so frontend can reach backend
- [ ] Add non-root user configuration in both Dockerfiles
- [ ] Add `.dockerignore` files to exclude node_modules and unnecessary files
- [ ] Test `docker compose up` and verify both services work together
- [ ] Document Docker usage in the README
