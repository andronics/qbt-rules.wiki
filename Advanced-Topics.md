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

### Security Best Practices

#### Credential Management

**Never** hardcode credentials in config files. There is no bash-style `${VAR}` expansion inside `config.yml` — instead, every config key has a matching `QBT_RULES_*` environment variable that overrides it, and any of those variables has a `_FILE`-suffixed counterpart that reads the value from a file (ideal for Docker secrets):

```yaml
# BAD
qbittorrent:
  username: admin
  password: MyPassword123

# GOOD: omit these keys entirely and set the env vars instead
# qbittorrent.username / qbittorrent.password left unset in config.yml
```

Set environment variables directly:
```bash
export QBT_RULES_QBITTORRENT_USERNAME="admin"
export QBT_RULES_QBITTORRENT_PASSWORD="secure_password"
```

Or, for secrets mounted as files (e.g. Docker/Compose secrets):
```bash
export QBT_RULES_QBITTORRENT_PASSWORD_FILE="/run/secrets/qbt_password"
```
Resolution order is CLI args → `_FILE` env var → direct env var → config file value → default, so an env var always wins over whatever is in `config.yml`.

#### File Permissions

Protect config files containing credentials:

```bash
# Restrict access to the host directory mounted into the container at /config
chmod 600 ./config/config.yml
chown $USER:$USER ./config/config.yml
```

This matters less if you're using `_FILE`-suffixed secrets (see [In-Depth Configuration](In‐Depth-Configuration)) — Docker/Compose secrets are already permission-restricted by the container runtime, so there's no plaintext credential sitting in `config.yml` to protect in the first place.

#### Network Security

For qBittorrent webhook integration:

1. **Restrict command execution**: Ensure qBittorrent process can only execute `qbt-rules`
2. **Validate config access**: Ensure qBittorrent can only access its own config directory
3. **Use environment variables**: Pass credentials via environment, not config files
4. **Monitor logs**: Check qBittorrent logs for unauthorized webhook executions

### Integration Patterns

#### Integration with Sonarr/Radarr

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

Implement custom action type (requires code modification):

```python
# lib/actions.py
def send_notification(torrent, params):
    import requests
    message = params.get("message", "Rule matched")
    requests.post("https://ntfy.sh/qbittorrent",
                  data=message.encode('utf-8'))
```

Then use in rules:
```yaml
actions:
  - type: send_notification
    params:
      message: "Torrent {info.name} completed!"
```

### Extending the System

#### Adding Custom Operators

Edit `src/qbt_rules/engine.py` to add new comparison operators:

```python
def evaluate_condition(torrent, condition):
    # ... existing code ...

    elif operator == "starts_with":
        return str(field_value).startswith(str(value))
    elif operator == "ends_with":
        return str(field_value).endswith(str(value))
```

Then use in rules:
```yaml
- field: info.name
  operator: starts_with
  value: "Ubuntu"
```

**Note:** qbt-rules is Docker-only distribution — there's no `pip install qbt-rules` path for end users anymore. To run modified code, build your own image from a local checkout (`docker build -t qbt-rules:custom .`) and point your compose file at it. `pip install -e .` is still the right way to iterate locally while developing (see [Contributing](Contributing)), just not how the modified code gets deployed.

#### Adding Custom Actions

Action types are dispatched from `ActionExecutor` inside `src/qbt_rules/engine.py` — there's no separate `actions.py` file. Add a method and register it in the dispatch table:

```python
# src/qbt_rules/engine.py, inside ActionExecutor
def _action_set_priority(self, torrent, params):
    priority = params.get("priority", "normal")
    self.api.post("/api/v2/torrents/setPriority",
                   data={"hashes": torrent["hash"], "priority": priority})
```

Register it alongside the existing entries in the executor's action-type dispatch map, then use it in rules exactly like a built-in action:
```yaml
actions:
  - type: set_priority
    params:
      priority: "high"
```

The four built-in priority actions (`increase_priority`, `decrease_priority`, `set_top_priority`, `set_bottom_priority` — see [Actions](Actions)) are implemented the same way and are a good reference for the pattern.

#### Using Custom Contexts

Contexts are fully free-form (see [Contexts](Contexts)) — there's no fixed list to extend, just submit jobs with whatever context string you want via the CLI client or HTTP API:

```bash
# Any of these context names work with zero configuration
qbt-rules --context hourly --client-server-url http://localhost:5000 --client-api-key YOUR_KEY
qbt-rules --context weekend --client-server-url http://localhost:5000 --client-api-key YOUR_KEY
qbt-rules --context low-bandwidth --client-server-url http://localhost:5000 --client-api-key YOUR_KEY
qbt-rules --context maintenance --client-server-url http://localhost:5000 --client-api-key YOUR_KEY
```

Then filter rules by your custom context:

```yaml
- name: "Weekend high-bandwidth downloads"
  context: weekend
  conditions:
    all:
      - field: info.size
        operator: larger_than
        value: "50GB"
  actions:
    - type: force_start

- name: "Hourly cleanup"
  context: [hourly, manual]  # Runs for either context
  conditions:
    all:
      - field: info.ratio
        operator: ">="
        value: 2.0
  actions:
    - type: delete_torrent
      params:
        keep_files: true
```

**Cron examples** (submitted to a running server via the CLI client, or a lightweight sidecar container hitting the HTTP API directly):

```bash
# Run hourly cleanup every hour
0 * * * * curl -s -X POST -H "X-API-KEY: $QBT_RULES_API_KEY" "http://qbt-rules:5000/api/execute?context=hourly"

# Run weekend rules on Saturday/Sunday
0 0 * * 6,0 curl -s -X POST -H "X-API-KEY: $QBT_RULES_API_KEY" "http://qbt-rules:5000/api/execute?context=weekend"

# Run maintenance at 3 AM
0 3 * * * curl -s -X POST -H "X-API-KEY: $QBT_RULES_API_KEY" "http://qbt-rules:5000/api/execute?context=maintenance"
```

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