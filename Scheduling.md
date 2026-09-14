qbt-rules can schedule its own recurring jobs internally — you don't need an external cron job, systemd timer, or sidecar container hitting the HTTP API on a schedule anymore (though that pattern still works fine if you prefer it; see [Contexts](Contexts#scheduledrecurring-contexts) for that approach).

### How It Works

A new `Scheduler` component runs inside the server process, structurally similar to the background [Worker](Architecture-Internals) — its own thread, checking a list of cron-style entries on a poll interval and enqueuing a job directly into the same queue every other job submission path uses (the HTTP API, the CLI client) when an entry's cron expression fires.

### Configuration

Add a `schedule:` list to `config.yml`, alongside `server:`/`queue:`:

```yaml
schedule:
  - cron: "*/30 * * * *"   # Every 30 minutes
    context: cron
  - cron: "0 3 * * *"      # Daily at 3 AM
    context: nightly
```

Each entry needs:

| Field | Description |
|-------|-------------|
| `cron` | A standard 5-field cron expression (minute, hour, day-of-month, month, day-of-week) |
| `context` | The context string to submit — matched against rules' `context:` field exactly like any other job, see [Contexts](Contexts) |

Invalid entries (missing fields, an unparseable cron expression) fail server startup with a clear error rather than silently being skipped.

**No environment variable override** — `schedule:` is a list, not a single value, so unlike most other config it can only be set in `config.yml` directly. It's also **not hot-reloaded**: unlike `rules.yml`, changes require a server restart to take effect (matching the rest of `config.yml`, which is only read once at startup).

### What Happens When It Fires

Firing a scheduled entry is identical to a job submitted any other way — same queue, same worker, same job lifecycle (`pending` → `processing` → `completed`/`failed`), visible via `--list-jobs`/`--job-status` or the [HTTP API Reference](HTTP-API-Reference)'s `/api/jobs` endpoints. There's no separate "scheduled job" concept to track.

There's no misfire catch-up: if the server was down when a fire time passed, that occurrence is simply skipped — the same behavior an external cron job would have had.

### Running with Multiple Server Workers

If you've set `server.workers` above `1` (see [In-Depth Configuration](In‐Depth-Configuration)), the scheduler still fires **exactly once per cron tick**, not once per worker. It's started before Gunicorn forks its worker processes and deliberately isn't restarted per-fork the way the background worker thread is — so it keeps running in the long-lived master process regardless of how many request-handling workers you've configured. You don't need to do anything to get this behavior; it's automatic.

### Migrating from an External Cron Job

If you're currently running something like:

```bash
*/30 * * * * curl -s -X POST -H "X-API-KEY: $QBT_RULES_API_KEY" "http://qbt-rules:5000/api/execute?context=cron"
```

The equivalent internal schedule entry is:

```yaml
schedule:
  - cron: "*/30 * * * *"
    context: cron
```

You can remove the external cron job (or sidecar container) once this is in place and confirmed working — check `--list-jobs` after the first expected fire time to confirm.
