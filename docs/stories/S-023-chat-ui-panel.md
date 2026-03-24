# EPIC-4: LLM Chat Integration

## S-023: Chat UI Panel

| Field  | Value   |
|--------|---------|
| Status | To Do   |
| Date   | 2026-03-24 |

### Description

**As a** knowledge base user,
**I want** a chat panel accessible from the main navigation,
**So that** I can interact with the knowledge base using natural language instead of forms.

### Acceptance Criteria

- [ ] Given the main navigation, when I click the "Chat" button/icon, then a chat panel opens as a sidebar or modal
- [ ] Given the chat panel, when I type a message and press Enter (or click Send), then the message appears in the conversation thread
- [ ] Given the conversation thread, when messages are displayed, then user messages and AI responses are visually distinct (different alignment, colors, or avatars)
- [ ] Given the chat panel, when it first opens, then example prompts are displayed (e.g., "Create a new article about...", "Find documents tagged with...")
- [ ] Given an example prompt, when I click on it, then it populates the input field
- [ ] Given the chat panel is open, when I continue using the app, then the main content is still accessible (panel doesn't block navigation)
- [ ] Given messages in the conversation, when I scroll up, then the full session history is visible
- [ ] Given the chat input, when a message is being sent, then a typing/loading indicator is shown while waiting for the response

### Technical Notes
- Chat panel is accessible from main navigation (PRD-004 FR-001)
- Session-based message history — no persistence across page reloads (PRD-004 FR-002)
- Example prompts guide users on available actions (PRD-004 FR-003)
- Uses Shadcn UI Sheet or Dialog component for the panel
- Depends on S-014 (navigation), S-024 (backend chat endpoint)

### Tasks
- [ ] Create `src/components/chat/ChatPanel.tsx` as a sidebar/sheet component
- [ ] Create `src/components/chat/MessageBubble.tsx` for user and AI messages
- [ ] Create `src/components/chat/ChatInput.tsx` with text input and send button
- [ ] Create `src/components/chat/ExamplePrompts.tsx` for clickable starter prompts
- [ ] Implement session-based message history state
- [ ] Add chat toggle button to the main navigation/header
- [ ] Implement loading/typing indicator during API calls
- [ ] Write component tests for message display, input handling, and example prompt clicks
