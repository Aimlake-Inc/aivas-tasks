# AIVAS Agentic Tasks — REST API

Base path: `/v1`  
Public managed base: `https://api.aimlake.com/tasks/v1`

## Platform

- `GET /health`
- `GET /ready`
- `GET /openapi.json`
- `GET /v1/version`
- `GET /v1/capabilities`

## Resources

- `GET /v1/workspaces`
- `GET /v1/projects`
- `POST /v1/projects`
- `GET /v1/tasks`
- `POST /v1/tasks`
- `GET /v1/tasks/{id}`
- `PATCH /v1/tasks/{id}`
- `POST /v1/tasks/{id}/complete`
- `GET /v1/views/kanban`
- `POST /v1/webhooks`

## Conventions

- OpenAPI 3.1
- Cursor/offset pagination
- Scoped API keys (managed) or local auth (self-host)
- Idempotency-Key on create/cancel where relevant
- Structured error envelope
- Rate limits on managed cloud

## Webhooks

`POST /v1/webhooks` — register HTTPS endpoints. Deliveries are HMAC-signed with timestamp + replay protection.
