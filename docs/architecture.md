# Architecture Notes

## Suggested Flow

1. User sends message from frontend.
2. Backend receives request and loads session context.
3. Core service builds prompt and calls model provider.
4. Response is validated/sanitized.
5. Message and response are persisted.
6. Frontend renders updated conversation.

## Optional Enhancements

- retrieval-augmented generation (RAG)
- tools/function calling
- moderation and policy checks
- streaming responses
