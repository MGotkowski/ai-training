# ADR-007: Local LLM Integration Approach

| Field   | Value    |
|---------|----------|
| Status  | Proposed |
| Date    | 2026-03-24 |

## Context

The Markdown Knowledge Base can optionally be extended with a conversational chat interface powered by a locally-hosted LLM (PRD-004). Users interact with documents through natural language, and the LLM maps user intent to CRUD operations. The project README specifies that the LLM must run locally via Docker using the `docker model` command.

Key constraints:
- LLM must run entirely locally — no external API calls, no data leaves the machine
- Docker is the required runtime environment (specifically `docker model` CLI)
- The backend constructs prompts with configuration schema context and sends them to the local model
- Chat responses should complete within 10 seconds on typical hardware
- Single-user usage is sufficient — no concurrent session support needed
- This is an optional Day 4 feature, so the integration should be as simple as possible

## Related PRDs
- PRD-004 (LLM Chat Integration)
- PRD-002 (Backend REST API)
- PRD-003 (Frontend Application)

## Decision

Use **Docker Model** (the `docker model` CLI) to run a local LLM, communicating with the backend via the OpenAI-compatible API that Docker Model exposes.

The backend's `/api/chat` endpoint will:
1. Construct a system prompt containing the knowledge base configuration schema and available operations
2. Send the user message along with conversation context to the local model's API
3. Parse the structured response to extract action intent (create, read, update, delete, search)
4. Return the response to the frontend, with a confirmation step for write operations

The recommended model is a Llama-based model (e.g., `ai/meta-llama3.1-8b-instruct`) that balances capability with resource requirements.

## Alternatives Considered

### Alternative 1: Ollama
- **Pros:** Purpose-built for running local LLMs, simple CLI (`ollama run`), broad model library, active development community, OpenAI-compatible API, lightweight and easy to install, supports model management (pull, list, remove)
- **Cons:** Requires a separate installation beyond Docker, not aligned with the project requirement to use `docker model`, adds another tool to the developer setup, running alongside Docker adds complexity to the development environment

### Alternative 2: vLLM
- **Pros:** High-performance inference engine, excellent throughput for concurrent requests, PagedAttention for efficient memory usage, OpenAI-compatible API server built-in
- **Cons:** Primarily designed for GPU-heavy production deployments, complex setup and configuration, requires NVIDIA GPU with CUDA support, overkill for single-user local development, heavier resource requirements

### Alternative 3: Cloud-Hosted LLM API (OpenAI, Anthropic, etc.)
- **Pros:** No local hardware requirements, consistently high-quality responses, managed infrastructure, simple API integration
- **Cons:** Explicitly excluded by requirements — data must stay local, ongoing API costs, requires internet connectivity, introduces external dependency, privacy concerns for document content

## Consequences

### Pros
- Docker Model is already specified in the project requirements — this is the path of least resistance
- Docker is a prerequisite for the project anyway (DevOps PRD-005), so no additional tooling is needed
- OpenAI-compatible API means the backend integration code is standard and portable — could swap to Ollama or a cloud API later with minimal changes
- Data privacy is guaranteed — all inference happens locally
- Llama 3.1 8B provides a good balance of capability and speed for structured output generation

### Cons
- Docker Model is a relatively new feature with less community documentation compared to Ollama
- Local LLM quality depends heavily on the user's hardware — machines without sufficient RAM (16GB+) or GPU may experience slow or poor responses
- Structured output parsing from smaller models is less reliable than cloud-hosted models — requires robust error handling and fallback responses
- Model download is large (several GB) and increases initial setup time
- Response quality for intent parsing may require iterative prompt engineering

### Neutral
- The system prompt approach (injecting configuration schema as context) is model-agnostic and works across all alternatives
- The confirmation step for write operations provides a safety net regardless of model accuracy
- Chat history persistence (raised as an open question in PRD-004) can be decided independently of the LLM runtime choice

## References
- [Docker Model documentation](https://docs.docker.com/model/)
- [Meta Llama models](https://llama.meta.com/)
- PRD-004: LLM Chat Integration requirements
- PRD-002: Backend REST API (CRUD operations the LLM will invoke)
- ADR-001: Backend Language and Framework (integration implementation)
