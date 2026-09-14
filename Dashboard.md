A read-only, server-rendered web UI for glancing at what qbt-rules is doing — worker/queue status, job history, and the currently-loaded rules — without needing `--list-jobs`/`--stats` or hitting the JSON API directly.

### Overview

The dashboard reuses the exact same data the [JSON API](HTTP-API-Reference) already exposes — no separate database, no new query logic. It's server-rendered HTML (Flask + Jinja2), not a JavaScript single-page app: every page is a full HTTP request, there's no client-side framework or build step involved.

| Page | Path | Shows |
|------|------|-------|
| Overview | `/dashboard` | Worker status, queue backend, job counts by status, version |
| Jobs | `/dashboard/jobs` | Paginated job list, optionally filtered by `?status=` |
| Job detail | `/dashboard/jobs/<job_id>` | Full job record — status, timing, result, error |
| Rules | `/dashboard/rules` | Read-only view of the currently-loaded `rules.yml`, in execution order |

### Authentication

Same mechanism as the JSON API — the `?key=` query parameter (see [Security](Security#api-authentication)). There's no separate login form or session; every dashboard page requires `?key=YOUR_KEY` in the URL, and every link within the dashboard carries it forward automatically as you navigate.

```
http://localhost:5000/dashboard?key=YOUR_API_KEY
```

**Trade-off, accepted for this MVP:** because the key lives in the URL rather than a header, it's more likely to end up in browser history or autocomplete than a scripted client's `X-API-Key` header would be. There's no built-in mitigation beyond what's already true of the JSON API's `?key=` support — if that's a concern, put the server behind a reverse proxy with its own auth (see [Security](Security#network-exposure)) and treat the dashboard link like any other bookmarked credential. As a smaller mitigation, dashboard requests are excluded from Gunicorn's access log by default (same as `/api/health`), so the key isn't repeated in cleartext log lines every time you browse.

### Rules View Availability

The rules page needs a `Config` reference that isn't always available depending on how `create_app()` was called — in the normal `--serve` startup path it always is, so this only matters if you're embedding `create_app()` yourself outside the standard CLI entry point. If it's unavailable, the page says so rather than erroring.

### What It Doesn't Do

This is intentionally minimal for its first version:

- **Read-only.** No canceling jobs, editing rules, or triggering runs from the UI — use the [HTTP API](HTTP-API-Reference) or CLI client (`--cancel-job`, `--serve` + `qbt-rules --context ...`) for anything that changes state.
- **No auto-refresh.** Reload the page to see new data; there's no polling/websocket layer.
- **No historical charts/graphs.** Job counts are current totals, not a time series.

### See Also

- [HTTP API Reference](HTTP-API-Reference) — the JSON endpoints the dashboard's data comes from
- [Architecture Internals](Architecture-Internals) — how `server.py` fits into the overall process model
- [Security](Security) — API key management and network exposure guidance
