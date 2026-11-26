# AIVAS Agentic Tasks — MCP

MCP server: `apps/mcp-server`  
Same authenticated service layer as the REST API.

## Defaults

- Read-only by default
- Explicit auth for writes, deletes, exports, and sensitive actions
- Structured JSON tool results

## Tools (initial)

| Tool | Risk | Description |
|---|---|---|
| `aivas.tasks.list_projects` | read | List projects in the workspace |
| `aivas.tasks.list_tasks` | read | List or filter tasks |
| `aivas.tasks.create_task` | write | Create a task or checklist |
| `aivas.tasks.update_task` | write | Update priority, assignee, or due date |
| `aivas.tasks.complete_task` | write | Mark a task complete |
| `aivas.tasks.plan_from_brief` | write | Generate a project plan from a brief |
| `aivas.tasks.risk_summary` | read | Summarise projects falling behind |

## Aimlake Cloud + AIVAS Agent

On Aimlake Cloud, these tools are registered for **AIVAS Agent**.

- Using the Agent chat / MCP gateway requires an active **AIVAS Agent** subscription ($49 CAD/month).
- The Forms / Tasks / Bookings applications themselves remain free (fair-use) on Aimlake Cloud.
- Self-hosted deployments may attach any MCP client with bring-your-own AI keys — no Aimlake Agent required.
