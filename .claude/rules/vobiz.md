# Vobiz development rules

Use the maintained instructions under `skills/` for every Vobiz task. Start
with `skills/vobiz-api/SKILL.md`, then load only the matching domain skill.

- Verify changing behavior against `https://www.vobiz.ai/docs/introduction` or the
  MCP server at `https://www.vobiz.ai/docs/mcp`.
- Use `https://api.vobiz.ai/api/v1` as the REST base URL.
- Preserve endpoint path casing exactly.
- In the application code you write, load `X-Auth-ID` and `X-Auth-Token` from
  the app's secret manager or config. Never hard-code, reveal or commit them,
  and never read the person's credentials from their machine yourself.
- Encode `+` as `%2B` when an E.164 number appears in a URL path.
- Ask for explicit confirmation before calls, messages, purchases, releases,
  balance transfers, deletion, or another billable or externally visible
  action.
- Do not invent endpoints, request fields, response fields, prices, or limits.

Canonical resources:

- `https://www.vobiz.ai/openapi.json`
- `https://www.vobiz.ai/agents.md`
- `https://github.com/vobiz-ai/Agent-Skills`

