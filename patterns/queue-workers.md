# Queue Workers & Cron

**Impact:** HIGH  
**Tags:** queue, drainer, cron, skip-locked

## No `after()` in Python request handlers

Post-response extraction / marketing jobs → **`ai_job_queue` table** + drainer worker.

## Drainer pattern

```python
# workers/ai_job_queue_drainer.py
# Loop: claim a batch through an RPC that does FOR UPDATE SKIP LOCKED
rows = rpc("claim_jobs", p_worker_id=WORKER_ID, p_batch_size=N)  # also bumps attempts
for row in rows:
    try:
        result = process_job(row)
        update(row.id, status="completed", completed_at=now(), result=result)
    except Exception as exc:
        update(row.id, status="failed", completed_at=now(), error_message=str(exc))
```

Claim through a single RPC, not ad-hoc SQL from the worker: the RPC owns the lock, the lease and the attempt counter. A separate scheduled requeue function returns lease-expired `processing` rows to `pending`, or poisons them to `failed` after max attempts, so a crashed worker can't strand rows.

Use Postgres `SKIP LOCKED` — multiple drainers don't block each other. See `supabase-specialist`.

## Coolify deployment shapes

| Workload | Coolify type |
|----------|--------------|
| Continuous drainer | Long-lived app (`APP_COMMAND=python -m workers.ai_job_queue_drainer`) |
| Marketing crons | Coolify Scheduled Tasks. Wrap each command as `sh /app/entrypoint.sh timeout 120 …`: task exec bypasses the entrypoint, so without the wrap the Doppler secrets are absent |
| Web brain + MCP | Main app with gunicorn/uvicorn |

## Shadow mode migration

Run new drainer parallel to legacy Edge Function; compare output quality on sample set before cutover.

Make the mode an explicit switch with a safe default, such as `shadow` (never claims or writes, only reports what it would do); `live` claims and writes, and is a deliberate flip. SKIP LOCKED lets a live drainer and the legacy consumer split the queue without duplicating.

## Poll failures

Escalate on consecutive failed polls instead of paging on the first blip: for example 1–2 → `info`, 3–4 → `warning`, 5 → `critical` (pages a human), with exponential backoff between polls.

## Idempotency

Jobs must tolerate retry — use unique job keys + status transitions (`pending` → `processing` → `completed` | `failed`). Constrain the status column to exactly the states you use.

## References

- `coolify-hetzner-specialist` → `doppler-secrets.md`, `APP_COMMAND`
- `supabase-specialist` → `rpc-atomic-operations.md`
