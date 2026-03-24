# Product Requirements Documents

## Status Legend

| Icon | Status |
|------|--------|
| :white_circle: | Not Started |
| :large_blue_circle: | In Progress |
| :green_circle: | Approved |
| :red_circle: | Obsolete |

## PRD Index

### Core (Must Have)

| ID | Title | Status | Day | Description |
|----|-------|--------|-----|-------------|
| [PRD-001](PRD-001-configuration-schema.md) | Configuration Schema & Document Model | :white_circle: | Day 1 | JSON configuration file defining document types, fields, validation rules, and metadata |
| [PRD-002](PRD-002-backend-api.md) | Backend REST API Service | :white_circle: | Day 2 | REST API for configuration management and Markdown document CRUD operations |
| [PRD-003](PRD-003-frontend-application.md) | Frontend Application | :white_circle: | Day 3 | Web UI for document CRUD, dynamic forms, search, and filter |

### Optional Enhancements (Nice to Have)

| ID | Title | Status | Day | Description |
|----|-------|--------|-----|-------------|
| [PRD-004](PRD-004-llm-chat-integration.md) | LLM Chat Integration | :white_circle: | Day 4 | Conversational chat interface for document operations using a local LLM |
| [PRD-005](PRD-005-devops-cicd.md) | DevOps & CI/CD Pipeline | :white_circle: | Day 1-4 | Developer setup, Docker containerization, and CI/CD automation |

## Related Documents

- [Project Overview](../../Readme.md)
- [PRD Template](./_template.md)
- [Architecture Decision Records](../adrs/)
- [User Stories](../stories/)
