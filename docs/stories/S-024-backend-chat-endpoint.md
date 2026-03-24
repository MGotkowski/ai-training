# EPIC-4: LLM Chat Integration

## S-024: Backend Chat Endpoint with LLM Integration

| Field  | Value   |
|--------|---------|
| Status | To Do   |
| Date   | 2026-03-24 |

### Description

**As a** backend service,
**I want** a `/api/chat` endpoint that sends user messages to the local LLM with knowledge base context,
**So that** the LLM can understand the document schema and generate meaningful responses and action intents.

### Acceptance Criteria

- [ ] Given a user message, when I send `POST /api/chat` with `{ "message": "Hello", "context": {} }`, then I receive a response with `{ "response": string, "action": object | null }`
- [ ] Given the LLM, when it receives a prompt, then the system prompt includes the full configuration schema (document types, fields, available operations)
- [ ] Given the system prompt, when the LLM processes it, then it understands how to create, search, update, and delete documents
- [ ] Given conversation context, when `context.history` is provided, then previous messages are included in the prompt for multi-turn conversation
- [ ] Given the LLM is not running, when the endpoint is called, then a 503 response is returned with `{ "error": "LLM service is unavailable", "details": ["Please ensure Docker Model is running"] }`
- [ ] Given a successful LLM response, when it contains a structured action intent, then the response `action` field contains `{ "type": "create|read|update|delete|search", "params": {...} }`
- [ ] Given a response timeout (>30 seconds), when the LLM hangs, then the request is aborted and a timeout error is returned

### Technical Notes
- LLM runtime per ADR-007: Docker Model CLI with OpenAI-compatible API
- System prompt must include: document type definitions, field schemas, available CRUD operations, output format instructions
- Prompt engineering to request structured JSON responses for action intents
- Backend connects to the Docker Model local API endpoint
- Timeout handling for slow LLM responses (PRD-004 NFR: <10 seconds typical)
- Depends on S-004 (config data for system prompt)

### Tasks
- [ ] Create `src/routes/chatRoutes.ts` with `POST /api/chat` endpoint
- [ ] Create `src/services/chatService.ts` for LLM interaction logic
- [ ] Create `src/services/llmClient.ts` for Docker Model API communication (OpenAI-compatible client)
- [ ] Build system prompt template incorporating config schema and operation definitions
- [ ] Implement conversation history management (include previous messages in prompt)
- [ ] Implement response parsing to extract action intents from LLM output
- [ ] Add timeout handling (30-second max)
- [ ] Add LLM availability check with graceful 503 error
- [ ] Write unit tests for system prompt construction
- [ ] Write unit tests for response parsing (valid action, no action, malformed response)
- [ ] Write integration test for the chat endpoint (mock LLM)
