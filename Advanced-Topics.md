### Performance Optimization

#### Field Access Optimization

The system caches API responses per-torrent to minimize calls:

```python
# First access to trackers.url: API call made and cached
if torrent["trackers.url"] contains "example.com":
    ...

# Second access to trackers.url: Uses cached data (no API call)
if torrent["trackers.url"] contains "private":
    ...
```

**Best practices:**

1. **Access fields in order of expense:**
   ```yaml
   # Check cheap fields first
   all:
     - field: info.category    # Free
       operator: "=="
       value: "Movies"
     - field: files.name        # Expensive, but only if category matches
       operator: matches
       value: '.*\.mkv$'
   ```

2. **Reuse field references:**
   ```yaml
   # BAD: Multiple string operations
   any:
     - field: info.name
       operator: contains
       value: "1080p"
     - field: info.name
       operator: contains
       value: "2160p"

   # GOOD: Single regex
   any:
     - field: info.name
       operator: matches
       value: '(?i).*(1080p|2160p).*'
   ```

#### `stats.*` Snapshot Semantics

`stats.*` ([Available-Fields](Available-Fields#aggregate-statistics)) isn't
cached the way `trackers.*`/`transfer.*`/etc are — there's no API call to
cache in the first place. It's built once, in-process (`Counter`s for
`state`/`category`/`tag`, plain sums for `dlspeed`/`upspeed`/`seeds`/`peers`),
from the same torrent list the engine already fetched to know what to
iterate over.

That "once" matters: the snapshot is taken **before the first rule runs**,
not recomputed as later rules execute. If an earlier rule in the same run
force-starts a queued torrent, `stats.state.queuedDL` for a *later*
rule's condition in that same run still reflects the count from *before*
that force-start happened — the torrent hasn't been re-counted mid-run.
The same applies to `stats.category.*` and `stats.tag.*` if an earlier
rule's `set_category`/`add_tags` action changes a torrent's category or tags,
and to `stats.dlspeed`/`stats.upspeed`/`stats.seeds`/`stats.leechs` if an
earlier action changes a torrent's transfer state (e.g. `pause`/`force_start`)
within the same run.

This is intentional, not a bug: live recomputation would mean re-deriving
(or re-fetching) counts before every rule instead of once per run, which
defeats the "zero extra API calls" point of the feature. If you need a rule
to react to another rule's state change within the same run, condition on
the torrent's own `info.*` fields (which *are* refreshed after an action —
see the per-torrent cache note above) rather than on `stats.*`. Across
separate runs, `stats.*` is always current as of that run's torrent fetch.

#### Rule Ordering

Rules execute top-to-bottom. Order matters for performance:

```yaml
# GOOD: Specific rules first, then general
- name: "High-priority: Private trackers"
  stop_on_match: true
  conditions:
    all:
      - field: trackers.url
        operator: contains
        value: "privatehd.to"

- name: "General cleanup"
  conditions:
    # This only runs if private tracker rule didn't match
```

Credential management, network exposure, and content-safety rules have moved to their own page — see [Security](Security).

### Integration Patterns

#### Integration with Sonarr/Radarr

This section covers auto-*categorizing* torrents Sonarr/Radarr already added — a different capability from replacing a bad download. If a rule detects a torrent is bad (fake, wrong content, stalled) and you want Sonarr/Radarr to blocklist it and search for a replacement, use the [`arr_blocklist`](Actions#arr_blocklist) action instead — it correlates via the arr's own download queue, not category.

**Scenario:** Auto-categorize torrents added by Sonarr/Radarr

1. **Configure qBittorrent webhook:**
   - Open qBittorrent → Tools → Options → Downloads
   - Set "Run external program on torrent added" to hit the server's HTTP API directly (fastest, no CLI process spawn):
   ```bash
   curl -X POST "http://qbt-rules:5000/api/execute?context=on_added&hash=%I&key=YOUR_API_KEY"
   ```
   Or, if you'd rather use the CLI client from inside the server's container:
   ```bash
   docker exec qbt-rules qbt-rules --context on_added --hash "%I" --wait
   ```

2. **Create categorization rules:**
   ```yaml
   - name: "Categorize Sonarr downloads"
     context: on_added
     conditions:
       all:
         - field: info.category
           operator: "=="
           value: "tv-sonarr"
     actions:
       - type: add_tag
         params:
           tags: ["sonarr"]
   ```

#### Integration with External Scripts

**Scenario:** Run custom script after specific condition

While the system doesn't directly support script execution, you can:

1. **Tag torrents** with automation rules
2. **Monitor tags** with external script:
   ```bash
   #!/bin/bash
   # Watch for "process-me" tag
   TAGGED=$(curl -s http://localhost:8080/api/v2/torrents/info | \
     jq -r '.[] | select(.tags | contains("process-me")) | .hash')

   for hash in $TAGGED; do
     # Run your custom logic
     ./process-torrent.sh "$hash"
   done
   ```

#### Integration with Notification Services

**Scenario:** Send notifications when rules match

Use the built-in [`notify`](Actions#notify) action — Discord, Slack, ntfy, and a generic JSON webhook escape hatch are all supported without any code changes:

```yaml
actions:
  - type: notify
    params:
      service: ntfy
      url: "https://ntfy.sh/qbittorrent"
      message: "Torrent {name} completed!"
```

If you need a service `notify` doesn't cover natively, `service: generic` with a manually-built `body:` handles most webhook-shaped APIs without writing any Python — see [Actions](Actions#notify) for the full parameter reference and the duplicate-notification caveat (it fires every time a rule matches, with no built-in "already notified" tracking). Adding custom operators or actions the engine has no equivalent for at all has moved to [Extending the Engine](Extending-the-Engine). For scheduling jobs against arbitrary context names — no code changes needed, since contexts are already free-form — see [Contexts](Contexts).

### Scaling Strategies

There's one server per qBittorrent instance — you don't run multiple standalone "instances" the way older, pre-v0.4.0 versions worked. Everything below scales *within* that single client-server deployment.

#### Concurrent Job Processing

Jobs are queued (SQLite or Redis, see [In-Depth Configuration](In‐Depth-Configuration)) and picked up by background workers. If jobs are backing up under load, increase worker concurrency rather than running separate processes:

```bash
# config.yml
server:
  workers: 4   # default is 1
```

Multiple submitters (webhooks firing rapidly, a cron sweep, a manual run) are safe to fire concurrently — they all land in the same queue and get worked off in order by whichever workers are free. For genuinely high torrent counts, switching `queue.backend` from `sqlite` to `redis` reduces lock contention under heavy concurrent submission.

**Separating workloads by context** still makes sense — just point every submitter at the same server:

```bash
# Frequent, single-torrent categorization (webhook, not cron)
curl -X POST "http://qbt-rules:5000/api/execute?context=on_added&hash=%I&key=YOUR_KEY"

# Daily cleanup sweep across the whole library
0 3 * * * curl -s -X POST -H "X-API-KEY: $QBT_RULES_API_KEY" "http://qbt-rules:5000/api/execute?context=cleanup"
```

#### Large Libraries

For very large torrent libraries (10,000+), there's no manual batching to configure — the engine already evaluates torrents one at a time against the rule set and issues qBittorrent API calls per-torrent, so memory use stays flat regardless of library size. The practical levers if a sweep is taking too long are:

- Order conditions cheap-first within `all:` blocks so expensive fields (`files.*`, `peers.*`) are only checked once cheap fields (`info.category`, `info.state`) have already narrowed the match (see [Performance Optimization](#performance-optimization) above).
- Scope webhook-triggered jobs to a single torrent with `&hash=%I` instead of re-evaluating the whole library on every event.
- Increase `server.workers` if multiple jobs are queued concurrently and workers, not per-torrent evaluation, are the bottleneck.