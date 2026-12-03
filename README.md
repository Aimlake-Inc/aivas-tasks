# AIVAS Agentic Tasks

**Organize. Execute. Achieve.**

The free, open-source alternative to Trello, Asana and Todoist — agent-ready project and task infrastructure.

Part of **Aimlake Developer**: https://developer.aimlake.com/tasks/  
Client Space (managed): https://app.aimlake.com/aivas-tasks

Apache 2.0 · Free forever self-hosted · Optional Aimlake Cloud · Agentic features via AIVAS Agent ($49 CAD/month)

## Mission

Ship genuinely useful open-source business infrastructure that runs independently and integrates natively with AIVAS Agent, REST APIs and MCP — without locking core features behind a paywall.

## Business model

| Surface | Cost |
|---|---|
| Self-hosted software (this repo) | Free · Apache 2.0 |
| Aimlake Cloud fair-use hosting | Free (fair-use limits) |
| AIVAS Agent orchestration / MCP on Aimlake Cloud | **$49 CAD/month** (existing Agent plan) |
| Enterprise support / managed services | Optional commercial agreement |

The open-source core stays unrestricted. Aimlake monetizes convenience, managed infrastructure, and **premium intelligence** (AIVAS Agent) — not the right to run the software.

See [`docs/BUSINESS_MODEL.md`](docs/BUSINESS_MODEL.md).

## Status

**Aimlake Cloud (managed):** live in Client Space at `app.aimlake.com/aivas-tasks` with REST API (`/api/tasks/`), Agent MCP, and Bookings/Calendar prep-task sync.

**Self-hosted OSS monorepo:** plan locked; **build as needed** for the standalone FastAPI/dashboard stack in this repo.

**Mobile:** [`../aivas-tasks-mobile`](../aivas-tasks-mobile) — store **AIVAS Tasks**, home screen **Tasks** (`com.aimlake.aivas.tasks`).

- [`docs/PLAN.md`](docs/PLAN.md)
- [`docs/API.md`](docs/API.md)
- [`docs/MCP.md`](docs/MCP.md)
- [`docs/SELF_HOSTING.md`](docs/SELF_HOSTING.md)
- [`docs/SECURITY_PRIVACY.md`](docs/SECURITY_PRIVACY.md)
- [`docs/BUSINESS_MODEL.md`](docs/BUSINESS_MODEL.md)

## Monorepo

| Path | Role |
|---|---|
| `apps/` | api, worker, dashboard, mcp-server |
| `packages/` | task-engine, project-engine, shared-types |
| `sdk/` | javascript, python |
| `infrastructure/` | docker, aws |
| `tests/` | unit + integration |

Stack: FastAPI · PostgreSQL · Celery · Valkey · Next.js · Docker Compose · OpenAPI 3.1. Modular monolith first.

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

## Agentic capabilities

Require **AIVAS Agent** on Aimlake Cloud ($49 CAD/month). Self-hosted deployments can connect any MCP-compatible agent with your own keys.

Examples:
- "Create a complete marketing plan for December and assign tasks to my team."
- "Show me which projects are falling behind."
- "Create recurring monthly SEO reporting tasks for all our clients."
- "Review my outstanding tasks and prioritize my day."
- "When a new client signs up, create their onboarding checklist."

## License

Apache License 2.0 — see [`LICENSE`](LICENSE).

GitHub: https://github.com/Aimlake-Inc/aivas-tasks
