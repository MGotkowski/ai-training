# LLM Chat Integration — Product Requirements Document

| Field   | Value        |
|---------|--------------|
| Status  | Draft |
| Date    | 2026-03-24 |


## 1. Executive Summary

As an optional enhancement (Day 4), the Markdown Knowledge Base can be extended with a conversational chat interface powered by a locally-hosted Large Language Model (LLM). This feature allows users to perform CRUD operations on documents through natural language instead of traditional forms. The LLM runs locally via Docker (using the `docker model` command), keeping data private and eliminating external API dependencies.

## 2. Goals

- Provide a natural language interface for document CRUD operations as an alternative to forms
- Run the LLM locally using Docker to maintain data privacy and avoid external API costs
- Enable users to create, search, and edit documents through conversational commands
- Integrate seamlessly into the existing frontend without disrupting form-based workflows

## 3. Non Goals

- Cloud-hosted LLM services (must run locally)
- General-purpose AI assistant capabilities beyond document management
- Training or fine-tuning custom models
- Voice input or speech-to-text
- Replacing the form-based UI (chat is an additional option, not a replacement)

## 4. Functional Requirements

### Chat Interface

- **FR-001** — The frontend MUST provide a chat panel accessible from the main navigation.
  - Priority: P0
  - Acceptance: Chat panel opens as a sidebar or modal. User can type messages and see responses in a conversation thread.

- **FR-002** — The chat interface MUST display a message history for the current session.
  - Priority: P0
  - Acceptance: User messages and LLM responses are displayed in chronological order with clear visual distinction.

- **FR-003** — The chat interface SHOULD provide example prompts to guide users (e.g., "Create a new article about...", "Find documents tagged with...").
  - Priority: P1
  - Acceptance: Example prompts are clickable and populate the input field.

### LLM Integration

- **FR-004** — The backend MUST provide a `POST /api/chat` endpoint that accepts user messages and returns LLM responses.
  - Priority: P0
  - Acceptance: Endpoint accepts `{ "message": string, "context": object }` and returns `{ "response": string, "action": object | null }`.

- **FR-005** — The backend MUST communicate with a locally-running LLM via Docker (`docker model` command).
  - Priority: P0
  - Acceptance: LLM container is started as part of dev setup; backend connects to it via local API.

- **FR-006** — The LLM MUST receive the configuration schema as context so it understands available document types and fields.
  - Priority: P0
  - Acceptance: System prompt includes document type definitions and available operations.

### Document Operations via Chat

- **FR-007** — The LLM SHOULD be able to interpret user intent and map it to CRUD operations: create, read, update, delete, search.
  - Priority: P1
  - Acceptance: User says "Create a new tutorial about Python basics" and the system creates a document with appropriate fields populated.

- **FR-008** — Before executing write operations (create, update, delete), the system MUST present a confirmation to the user showing what will be changed.
  - Priority: P0
  - Acceptance: User sees a preview of the action and can confirm or cancel before it executes.

- **FR-009** — The system SHOULD display search results from chat queries in a structured format within the chat interface.
  - Priority: P1
  - Acceptance: Document listings from chat searches show title, type, and a link to view the full document.

### Error Handling

- **FR-010** — If the LLM is unavailable, the chat interface MUST display a clear error message and suggest using the form-based UI.
  - Priority: P0
  - Acceptance: Error message explains that the local model is not running and provides instructions to start it.

- **FR-011** — The system MUST handle LLM responses that cannot be parsed into valid actions gracefully.
  - Priority: P0
  - Acceptance: User receives a message asking them to rephrase, rather than seeing raw errors.

## 5. Non-Functional Requirements

- **Performance**: Chat responses should complete within 10 seconds for typical queries (dependent on local hardware and model size).
- **Security**: No document data or user input is sent to external services. LLM runs entirely locally.
- **Scalability**: Single-user usage is sufficient; no concurrent chat session support required.
- **Accessibility**: Chat interface should be keyboard-navigable and screen-reader compatible.

## 6. User Stories

No stories created yet. Stories will be added to `docs/stories/` during sprint planning.

## 7. Proposed Solution

Add a chat module to the application:

1. **Frontend**: A chat sidebar/panel component with message input, conversation history, and action confirmation dialogs.
2. **Backend**: A `/api/chat` endpoint that constructs prompts from user input + configuration context, sends them to the local LLM, parses the response, and either returns information or executes document operations.
3. **LLM**: A local model running via `docker model` (e.g., Llama-based model) with a system prompt that describes the knowledge base schema and available operations.

The interaction flow:
1. User types a natural language message
2. Backend builds a prompt with system context (config schema, available operations)
3. LLM generates a response with structured action intent
4. Backend parses the response; if it's a write operation, returns a confirmation request
5. User confirms; backend executes the CRUD operation via the existing API logic
6. Result is returned to the chat interface

## 8. Open Questions

- [ ] Which local LLM model provides the best balance of speed and capability for this use case?
- [ ] Should chat history persist across sessions or be ephemeral?
- [ ] What is the maximum context window needed for system prompt + document schema + conversation history?
- [ ] Should the chat support multi-turn conversations or treat each message independently?

## 9. Dependencies & Relations

- **Depends on PRD-001 (Configuration Schema)** — LLM needs schema context to understand document types.
- **Depends on PRD-002 (Backend REST API)** — Chat actions execute through existing CRUD endpoints.
- **Depends on PRD-003 (Frontend Application)** — Chat UI is integrated into the existing frontend.
- Docker must be available in the development environment for running the local LLM.
