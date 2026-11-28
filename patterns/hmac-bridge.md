# HMAC Bridge (Next.js ↔ Python)

**Impact:** CRITICAL  
**Tags:** hmac, auth, wire-contract, replay

## Contract

Both sides must change in the **same PR**:

| Python | TypeScript |
|--------|------------|
| `lib/hmac_auth.py` (sign helper, verify helper, ASGI middleware) | `internal-hmac.ts` (sign helper, a fetch wrapper that signs every POST) |

### Headers

| Header | Value |
|--------|-------|
| Timestamp header | Unix seconds, as a decimal string |
| Nonce header | Optional per-request nonce (the TS client sends 16 random bytes as hex) |
| Signature header | Hex HMAC-SHA256 of the payload below — exactly 64 hex chars |

A member-identity JWT may travel alongside (member identity for MCP tools — see `mcp-servers.md`); it is **not** part of the signature.

### Signed payload

The HTTP method and the path **plus query string** are part of the signed bytes, so a signature cannot be moved to another route or verb:

```
with nonce:     {timestamp}.{nonce}.{METHOD}.{pathAndQuery}.{body}
without nonce:  {timestamp}.{METHOD}.{pathAndQuery}.{body}
```

- `METHOD` is upper-cased; `pathAndQuery` is `pathname + search` (e.g. `/mcp`, or `/run?x=1`).
- The prefix is UTF-8; the raw body bytes are appended unchanged (no re-serialising JSON).
- An empty nonce reproduces the pre-nonce payload byte-for-byte, so staggered TS/Python deploys keep verifying.

## Verification (Python)

```python
# Shape of lib/hmac_auth.py — use the shared verify helper, don't re-implement it
def verify_signature(*, secret, timestamp, method, path_and_query, body, signature, nonce=""):
    if not (secret and timestamp and signature):
        return False
    if not re.fullmatch(r"[0-9a-fA-F]{64}", signature):   # format check BEFORE compare_digest
        return False
    delta = now() - int(timestamp)                        # >0 = request is in the past
    if delta > 60 or delta < -5:                          # asymmetric window
        return False
    expected = sign_request(
        secret=secret, timestamp=timestamp, method=method,
        path_and_query=path_and_query, body=body, nonce=nonce,
    )
    return hmac.compare_digest(expected.encode("ascii"), signature.lower().encode("ascii"))
```

What the middleware adds around that check:

| Guard | Behaviour |
|-------|-----------|
| Freshness | Up to **60s in the past**, only **5s in the future**. A symmetric `abs(delta) > 60` check doubles the replay window. |
| Signature format | Non-hex or wrong-length signature → `401` before any comparison. |
| Body cap | Body is buffered whole to sign it; cap it (1 MiB is a reasonable default, configurable) → `413` (checked from `Content-Length` first, then while reading). |
| Client disconnect mid-body | No response, inner app never runs. |
| Missing secret | `503` — fail closed. |
| Bad / stale signature | `401`. |
| Nonce replay | A valid signature whose nonce was already seen inside the window → `401`. |
| Nonce required | An env switch rejects signed-but-nonce-less requests (`401`). Keep it off while callers roll out nonces, then turn it on. |

The nonce cache is **in-process memory**. Run a single worker process (scale with threads): more workers or instances would each have their own cache and a captured request could be replayed against a sibling. Scaling out needs a shared nonce store first.

Reject **before** ADK invoke.

## Signing (TypeScript)

```typescript
import { signRequest } from "@/lib/internal-hmac";

const url = new URL(target);
const pathAndQuery = url.pathname + url.search;
const timestamp = Math.floor(Date.now() / 1000).toString();
const nonce = randomBytes(16).toString("hex");
const signature = signRequest(
  INTERNAL_AGENT_SHARED_SECRET, timestamp, "POST", pathAndQuery, bodyBuf, nonce,
);
headers.set(TIMESTAMP_HEADER, timestamp);
headers.set(NONCE_HEADER, nonce);
headers.set(SIGNATURE_HEADER, signature);
```

In practice wrap `fetch` once so every POST is signed the same way (and attaches the member JWT and any Cloudflare Access service-token headers). Sign the exact bytes you send.

## Secret storage

`INTERNAL_AGENT_SHARED_SECRET` in Doppler, with the same value in each consumer's config:

- the Python tier's config (read at boot via the `DOPPLER_WRAP=1` entrypoint)
- the web/edge tier's config (pushed to the runtime that signs requests)

Never commit; never log.

## Protected routes: default-deny

Make the origin **default-deny**: every HTTP request must carry a valid signature except CORS preflights (`OPTIONS`) and a short, explicit list of unsigned paths (a landing route and the health probe). New endpoints are signed by default; adding to the unsigned set is a security decision.

Do not reuse a path list that scopes other middleware (for example the allergen request-path middleware, which covers only the LLM-turn routes `/run`, `/run_sse`, `/mcp`) as the HMAC allow-list. That recreates the bypass where only POSTs to listed paths were checked and ADK session CRUD, `/list-apps` and `/docs` were left open. Pin both sets in tests.
