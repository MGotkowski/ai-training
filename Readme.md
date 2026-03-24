# Markdown Knowledge Base Application

## Overview

We require a simple, extensible application for managing a shared knowledge base using Markdown files. The project must be implemented within three days. The solution should be easy to maintain and extend, with clear separation between backend and frontend. No database is required; all data will be stored and managed as Markdown files and configuration JSON.

## Core Requirements (Must Have)

- **Backend Service**
  - Read configuration files (JSON) manually created by users.
  - CRUD operations for Markdown documents:
    - Create, Read (single & multiple with filters), Update, Delete.
    - Validation based on configuration.
  - REST API for configuration management and document operations.
  - Unit tests for backend logic.
  - Documentation for API and backend services.

- **Frontend Application**
  - Basic UI for CRUD operations on documents.
  - Dynamic forms generated and validated based on configuration.
  - Search and filter functionality for documents.
  - Use common, widely adopted component libraries for styling (e.g., Shadcn UI, V0.dev for React).
  - Component testing (e.g., using Playwright or Cypress).
  - Documentation for frontend usage.

- **General**
  - No database; all data is file-based.
  - No existing designs provided—use AI to generate initial UI/UX concepts, leveraging popular component libraries for easy future extension.
  - Developer setup instructions and ADRs (Architecture Decision Records).

## Nice to Have (Optional/Bonus)

- **Backend**
  - Performance optimizations (e.g., caching, optimized search).
  - CI/CD setup for testing and Docker image builds.
  - File versioning (e.g., git integration).
  - Option to switch to database storage after initial implementation (requires ADR).

- **Frontend**
  - CI/CD for testing and Docker builds.
  - Caching configuration from backend.
  - Chat mode for CRUD operations (LLM integration).

- **General**
  - Advanced developer setup (Docker, CI/CD).
  - Architecture diagram (can be generated using AI tools).

## Constraints

- Limited to three days for main implementation.
- No prior designs; UI/UX must be generated with AI and use standard libraries for styling.
- Technologies should be chosen for ease of onboarding and future extensibility.

## Configuration File (JSON)

A central configuration file (JSON) must be manually created by participants on Day 1. This file is essential for both backend and frontend operations. It should define:

- **Document Types:** List of document types with their properties,
  e.g., `article`, `guide`, `tutorial`, `report`, `ADR`.
- **Document Structure:** Fields, types, validation rules for each document type.
- **Metadata:** Required metadata for documents (e.g., author, creation date, tags).

This config file acts as the single source of truth for document operations and UI generation.

## Day-by-Day Plan (Sprint Approach)

- **Day 1: Product Analysis & Planning**
  - Sprint focus: Analyze requirements, create agents for PRD, ADRs and stories. 
  - Prepare PRD, ADRs, stories, Architecture.md, and project scaffolding.
  - Create the JSON config file.
  - Use AI to assist with design concepts and documentation.
  - Set up the development environment.

- **Day 2: Backend Implementation**
  - Sprint focus: Build backend services for config and Markdown document management.
  - Implement REST API and validation logic.
  - Write unit tests and backend documentation.

- **Day 3: Frontend Implementation**
  - Sprint focus: Develop frontend UI for CRUD operations, dynamic forms, and search/filter.
  - Integrate with backend API.
  - Use component libraries for styling.
  - Write frontend documentation.

- **Day 4: Catch-up or LLM Integration (Optional)**
  - If needed, use this day to catch up on unfinished work.
  - If on track, implement chat functionality using LLMs and explore integration with external tooling.
  - Use local model runned with Docker model command