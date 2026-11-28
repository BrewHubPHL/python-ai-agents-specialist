# FastAPI Deployment (Coolify)

**Impact:** HIGH  
**Tags:** fastapi, uvicorn, docker, coolify

## Entrypoint

```python
# main.py
from google.adk.cli.fast_api import get_fast_api_app
app = get_fast_api_app(agents_dir=".")
```

MCP may mount as ASGI sub-app (`<agent>_mcp.asgi:app`).

## Local dev

```bash
doppler run -- uv run uvicorn main:app --reload
```

Never commit `.env*`.

## Docker / Coolify

```dockerfile
# Dockerfile — multi-stage as needed
CMD ["/app/entrypoint.sh"]
```

```bash
# entrypoint.sh
# DOPPLER_WRAP=1 → doppler run -- gunicorn -k uvicorn.workers.UvicornWorker main:app \
#                     --workers 1 --threads 8 --timeout 120
# APP_COMMAND for worker clones
```

Secrets: the Python tier's Doppler config, injected at boot.

Keep `--workers 1`: the HMAC nonce replay cache is in-process memory, so extra workers would each hold their own cache (see `hmac-bridge.md`). Scale with threads, or move the cache to a shared store first.

## Health endpoints

- Expose `GET /healthz` returning JSON with `ok: true` (monitors key on `ok`). Keep the unsigned set tiny: everything else on the origin is signature-required (see `hmac-bridge.md`).
- External monitors reach it **through** the edge (CF Access service token → tunnel → container), so a dead tunnel or expired token pages like a dead container. Don't open an Access bypass for the probe.
- Don't follow redirects in the probe: a `302` from Access is the login page (bad or missing token), so it is a failure, never "healthy".
- Don't expose unauthenticated admin routes (ADK `/docs`, `/list-apps` and session CRUD stay behind HMAC).

## Observability

- Caught errors go to the error table that pages a human, not only to analytics. Register an outermost ASGI error sink for unhandled exceptions, and call the logger explicitly from worker `except` blocks.
- PostHog is a secondary, best-effort mirror — never the only reporting path.
- Structured log prefix `[CATEGORY][SUBCATEGORY]` for grep

## CORS

If any route is reachable from Capacitor WebView, match native CORS allowlist from `nextjs-specialist` / mobile skill.

## References

- [Coolify docs](https://coolify.io/docs)
- `coolify-hetzner-specialist` patterns
