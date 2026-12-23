---
trigger: always_on
---

# Vobiz development rules

Use `skills/vobiz-api/SKILL.md` as the router for Vobiz work. Load only the
specialized skill needed for the requested domain.

Use these canonical sources:

- Docs: `https://www.vobiz.ai/docs/introduction`
- OpenAPI: `https://www.vobiz.ai/openapi.json`
- MCP: `https://www.vobiz.ai/docs/mcp`
- Agent guidance: `https://www.vobiz.ai/agents.md`

Preserve Vobiz endpoint path casing. In the application code you write, load
`X-Auth-ID` and `X-Auth-Token` from the app's secret manager or config, never
expose them, and never read the person's credentials from their machine. Encode `+`
as `%2B` in E.164 URL path parameters. Ask for explicit confirmation before a
call, message, purchase, number release, balance transfer, deletion, or other
billable or externally visible operation. Do not invent API behavior.

