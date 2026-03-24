# EPIC-3: Frontend Application

## S-014: App Shell, Layout, and Dynamic Navigation

| Field  | Value   |
|--------|---------|
| Status | To Do   |
| Date   | 2026-03-24 |

### Description

**As a** knowledge base user,
**I want** a responsive application shell with a sidebar listing all document types,
**So that** I can navigate between different document types easily.

### Acceptance Criteria

- [ ] Given the application loads, when the config is fetched, then the sidebar displays a navigation item for each document type from the config
- [ ] Given the sidebar, when I click on a document type, then I am navigated to the document list view for that type
- [ ] Given the active document type, when I look at the sidebar, then the active item is visually highlighted
- [ ] Given a desktop viewport (1024px+), when I view the layout, then the sidebar is always visible alongside the content area
- [ ] Given a tablet viewport (768px–1023px), when I view the layout, then the sidebar is collapsible with a toggle button
- [ ] Given the application, when I look at the header, then it displays the application name "Markdown Knowledge Base"
- [ ] Given no hardcoded document types, when a new type is added to the config, then it automatically appears in the navigation without code changes

### Technical Notes
- Navigation items are dynamically generated from `GET /api/config` response (PRD-003 FR-001)
- Use React Router for client-side navigation
- Use Shadcn UI components for sidebar/navigation layout
- Responsive breakpoints: desktop 1024px+, tablet 768px+ (PRD-003 FR-002)
- Depends on S-003 (frontend project init) and S-015 (config fetching)

### Tasks
- [ ] Create `src/components/layout/AppLayout.tsx` with header, sidebar, and content area
- [ ] Create `src/components/layout/Sidebar.tsx` with dynamic navigation items
- [ ] Configure React Router routes: `/:type` for document lists, `/:type/:id` for document details, `/:type/new` for creation
- [ ] Implement responsive sidebar (visible on desktop, collapsible on tablet)
- [ ] Style navigation items with active state highlighting
- [ ] Add application title to header
- [ ] Write component tests for navigation rendering from config data
