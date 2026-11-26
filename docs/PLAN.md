# AIVAS Agentic Tasks — Plan

Implement **as needed**. This document is the source of truth for product scope.

## Positioning

- Product on **Aimlake Developer** (not a separate company brand)
- First-class AIVAS application at `app.aimlake.com/aivas-tasks`
- Independently deployable Apache 2.0 repository
- Agentic orchestration on Aimlake Cloud requires **AIVAS Agent** ($49 CAD/month)

## Repository structure

```text
aivas-tasks/
├── apps/          api, worker, dashboard, mcp-server
├── packages/      task-engine, project-engine, shared-types
├── sdk/           javascript, python
├── infrastructure/ docker, aws
├── tests/
├── docs/
├── LICENSE (Apache 2.0)
└── docker-compose.yml
```

## Core features

- Personal and team workspaces
- Unlimited projects and tasks when self-hosted
- Kanban, list and calendar views
- Subtasks and dependencies
- Recurring tasks
- Priorities, labels and deadlines
- Team assignments
- Comments and attachments
- Time tracking
- Activity history
- Email and in-app notifications
- REST API, webhooks and MCP server

## REST API (`/v1`)

Public base: `https://api.aimlake.com/tasks/v1`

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

Cross-cutting: pagination, filtering, scoped auth, idempotency, structured errors, versioning, rate limits. OpenAPI 3.1 at `/openapi.json`. Platform: `/health`, `/ready`.

## Webhooks

HMAC-signed events, retries, delivery logs, dedupe, secret rotation, SSRF protection.

## MCP

Same service layer as REST. Read-only by default. Explicit elevation for writes, deletes, exports, and sensitive data.

On Aimlake Cloud, MCP tools are exposed through **AIVAS Agent** and require an active Agent subscription.

## Self-hosting

- Apache 2.0 core
- No mandatory Aimlake account, licensing server, or feature locks
- `docker compose` + `.env.example`
- Works without AWS / OpenAI

## Security

Tenant/workspace isolation · encryption in transit/rest · RBAC + API scopes · audit logs · export/deletion · configurable retention · SBOM / dependency scanning.

## OSS release quality

README · PLAN · API · MCP · SELF_HOSTING · SECURITY · CONTRIBUTING · CoC · CHANGELOG · ROADMAP · CI.
