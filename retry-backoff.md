# Retry with Backoff
- Exponential backoff: 100ms, 200ms, 400ms...
- Add jitter to avoid thundering herd
- Cap max attempts + timeout
- Only retry idempotent operations
