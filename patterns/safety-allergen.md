# Safety — Allergen Kill Switch (3 Layers)

**Impact:** CRITICAL  
**Tags:** allergen, safety, parity, audit

**No agent ships without all three layers** — even staff agents (prompt injection lateral movement).

## Layer 1 — Pre-LLM regex gate

```python
def is_allergen_or_medical_query(text: str) -> bool:
    ...

def allergen_safe_response() -> str:
    return CANONICAL_REFUSAL  # deterministic, not model-generated
```

If match → return canonical response **without** calling the model.

## Layer 2 — Mid-stream scrubber

Wrap ADK/SSE text stream; replace dangerous patterns before tokens reach client:

```python
async def scrubbing_text_stream(stream):
    async for chunk in stream:
        yield scrub_chunk(chunk)
```

## Layer 3 — Post-response audit

Every layer records its own event into **one** audit table, tagged with the layer that fired — a Layer-1 refusal, a Layer-2 scrub, and a Layer-3 post-response match each write a row:

- `agent_name`, `layer` (`pre_llm` | `stream_scrub` | `post_response`), `matched_pattern`
- optional: `user_id`, `model`, `tool_calls`, `input_text`, `raw_reply`

The writer **never raises**: on a storage failure it logs at ERROR and returns `False`. The refusal or scrub has already happened, so an audit outage must not block it or surface to the user.

SOC 2 evidence + forensics.

## Parity with TypeScript

Mirror `allergen-safety.ts` exactly. CI runs `tests/safety/test_allergen_parity.py` against JS test vectors — **block deploy on regression**.

## Tool-layer rule

Tools return **raw catalog data** — never construct `"free of {allergen}"` strings. Model + middleware own refusal UX.

## References

- OWASP LLM01 prompt injection awareness
- Parent monorepo: `src/lib/chat/allergen-safety.ts` ↔ `lib/safety/allergen.py`
