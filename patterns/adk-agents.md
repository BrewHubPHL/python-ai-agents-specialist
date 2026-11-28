# ADK Agents (LlmAgent)

**Impact:** CRITICAL  
**Tags:** adk, llm-agent, workers, fastapi

## Auto-discovery mount

```python
# main.py
from google.adk.cli.fast_api import get_fast_api_app

app = get_fast_api_app(agents_dir=".")
```

`get_fast_api_app` scans the **top level** of `agents_dir`: each immediate subfolder whose `agent.py` exports `root_agent` becomes an app named after that folder. Nested folders (`workers/ops/agent.py`) are **not** mounted as separate apps — reach them as `sub_agents` of a top-level `root_agent`, or point `agents_dir` at their parent.

`/run` and `/run_sse` take the app and session in the **JSON body**, not the query string:

```
POST /run_sse        # HMAC-protected in production
Content-Type: application/json

{
  "app_name": "workers",
  "user_id": "user-1",
  "session_id": "session-1",
  "new_message": {"role": "user", "parts": [{"text": "ping"}]},
  "streaming": true
}
```

Optional body fields include `state_delta`. ADK's request models also accept camelCase aliases (`appName`, `userId`, …); snake_case is the safer choice. Create the session first (`POST /apps/{app_name}/users/{user_id}/sessions`) unless the server runs with `auto_create_session`.

## Canonical agent file

```python
# workers/ops/agent.py
from google.adk.agents import LlmAgent
from lib.model_config import DEFAULT_HAIKU, make_claude_model
from lib.tools.get_shift_report import get_shift_report

root_agent = LlmAgent(
    model=make_claude_model("OPS_AGENT_MODEL", DEFAULT_HAIKU),
    name="ops",
    instruction="""
You are the operations agent. Tools are read-only unless explicitly listed.
Allergen/medical questions are intercepted by middleware — do not volunteer ingredient claims.
""".strip(),
    tools=[get_shift_report],
)
```

## Rules

| Rule | Why |
|------|-----|
| Export `root_agent` | Required for discovery |
| `make_claude_model(env_key, default)` | No hardcoded model strings |
| `instruction` = intent only | Don't paste megabyte system prompts |
| `tools=[...]` enforces capability | No refund tool = no refunds (enforcement by absence) |
| Turn budget ~26s | Caller timeout discipline |

## Model config

```python
make_claude_model("OPS_AGENT_MODEL", DEFAULT_HAIKU)  # reads env override
```

All-Anthropic via LiteLLM + `CLAUDE_API_KEY`. Block direct Gemini SDK imports in CI if policy requires single provider.

## Middleware stack (enforcement)

- HMAC auth (`lib/hmac_auth.py`) — default-deny, asymmetric freshness window, nonce replay cache; see [`hmac-bridge.md`](hmac-bridge.md)
- Allergen request path (`lib/safety/request_path.py`)
- Rate limit RPC before turn; `increment_api_usage` after

## ADK + MCP integration

ADK agents can consume **external MCP servers** via `McpToolset` (`from google.adk.tools.mcp_tool import McpToolset`). In ADK 2.x the old `MCPToolset` spelling survives only as a deprecated subclass that warns on use. A common pattern: reach Supabase/Square directly in `lib/tools/` — reserve the MCP layer for **cross-runtime** bridges (Next.js → Python).

ADK 2 gotchas: use a plain `sqlite://` `SESSION_DB_URL` (an async driver URL needs `sqlalchemy[asyncio]`), and under Starlette's `TestClient` a signed `/run` answers `499` (client-disconnect semantics), not a real result.

## References

- [google/adk-python](https://github.com/google/adk-python)
- [ADK platform docs](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/adk)
- [MCP tools in ADK](https://adk.dev/tools-custom/mcp-tools/)
