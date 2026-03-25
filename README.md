# CustomChatBot

A starter project structure for building a chatbot with:
- `backend`: API, orchestration, and integrations
- `frontend`: chat UI
- `shared`: contracts and shared utilities

## Project Layout

```text
CustomChatBot/
  backend/
  frontend/
  shared/
  tests/
  scripts/
  docs/
```

## Quick Start

1. Copy `.env.example` to `.env` and fill values.
2. Implement backend endpoints in `backend/src/api`.
3. Implement chat UI in `frontend/src/components`.
4. Add tests in `tests/unit` and `tests/integration`.

## Suggested Next Steps

- Pick your runtime stack (Node/Python/etc.) and add package files.
- Add one health endpoint and one chat endpoint.
- Wire frontend `ChatWindow` to backend `/chat`.
