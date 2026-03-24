# ADR-006: CI/CD Platform Selection

| Field   | Value    |
|---------|----------|
| Status  | Proposed |
| Date    | 2026-03-24 |

## Context

The project needs automated pipelines for linting, testing, and Docker image builds (PRD-005 FR-007 through FR-010). The CI pipeline should run on every push to the main branch and on pull requests, providing quality gates before merging code.

PRD-005 raises this as an open question: "Which CI/CD platform should be used? (GitHub Actions is assumed but not confirmed)"

Key constraints:
- Pipeline must run linting, backend unit tests, frontend component tests, and Docker builds
- Should complete in under 5 minutes (PRD-005 NFR)
- Configuration must be version-controlled
- Team should be able to configure and maintain pipelines without dedicated DevOps expertise
- The project is hosted on GitHub (assumed from project context)

## Related PRDs
- PRD-005 (DevOps & CI/CD)

## Decision

Use **GitHub Actions** as the CI/CD platform.

Workflow configuration will be stored in `.github/workflows/` and include jobs for linting, backend tests, frontend tests, and Docker build verification.

## Alternatives Considered

### Alternative 1: GitLab CI/CD
- **Pros:** Powerful pipeline features, built-in container registry, excellent Docker support, Auto DevOps for zero-config pipelines, good security scanning integration
- **Cons:** Requires migrating the repository to GitLab or maintaining a mirror, different platform from where the code is hosted (if using GitHub), separate account and permissions management, heavier infrastructure for a small project

### Alternative 2: Jenkins
- **Pros:** Extremely flexible and extensible, self-hosted with full control, massive plugin ecosystem, supports any language and tool, battle-tested in enterprise environments
- **Cons:** Requires self-hosted infrastructure (server setup, maintenance, updates), significant setup and configuration overhead, Jenkinsfile syntax has a steep learning curve, overkill for a small project, no free managed hosting

### Alternative 3: CircleCI
- **Pros:** Fast execution with caching, good Docker support, parallelism features, clean YAML configuration, free tier available
- **Cons:** External service adds another vendor dependency, GitHub integration requires additional setup, free tier has limited build minutes, less community adoption than GitHub Actions for open-source projects

## Consequences

### Pros
- Zero infrastructure to manage — GitHub hosts and runs all pipelines
- Native integration with GitHub — triggers on push/PR, status checks on PRs, no webhook configuration needed
- YAML-based workflow files are version-controlled alongside the code
- Generous free tier for public repositories (unlimited minutes) and reasonable for private repos
- Large marketplace of pre-built actions for Node.js, Docker, caching, and testing
- Team already uses GitHub for code hosting — no additional accounts or platforms needed

### Cons
- Vendor lock-in to GitHub's ecosystem — migrating workflows to another CI platform requires rewriting configuration
- GitHub Actions runners have limited customization compared to self-hosted Jenkins
- Debugging failing workflows can be slow (requires pushing changes and waiting for the runner)
- Complex matrix builds or conditional logic in YAML can become hard to read

### Neutral
- GitHub Actions supports reusable workflows and composite actions for DRY configuration
- Self-hosted runners are available if the free tier becomes insufficient

## References
- [GitHub Actions documentation](https://docs.github.com/en/actions)
- PRD-005 FR-007 through FR-010: CI/CD pipeline requirements
- PRD-005 Open Questions: CI/CD platform selection
