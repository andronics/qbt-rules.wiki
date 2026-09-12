**[General](#general-questions)**
- [What is qbt-rules?](#q-what-is-qbt-rules)
- [Why not RSS automation?](#q-why-not-use-qbittorrents-built-in-rss-automation)
- [Works with qBittorrent v4.x?](#q-does-this-work-with-qbittorrent-v4x)
- [Safe on existing torrents?](#q-is-this-safe-to-run-on-my-existing-torrents)
- [Runs on Windows?](#q-can-i-run-this-on-windows)

**[Configuration](#configuration-questions)**
- [Where do config files go?](#q-where-should-i-put-my-config-files)
- [Env vars in config?](#q-how-do-i-use-environment-variables-in-config-files)
- [Multiple rule files?](#q-can-i-have-multiple-rule-files)
- [qBittorrent unreachable?](#q-what-happens-if-qbittorrent-is-unreachable)
- [Enable trace logging?](#q-how-do-i-enable-trace-logging)

**[Fields & Conditions](#field--condition-questions)**
- [How do I find available fields?](#q-how-do-i-know-what-fields-are-available)
- [`info.size` vs `info.total_size`?](#q-whats-the-difference-between-infosize-and-infototal_size)
- [Why isn't my `files.*` condition matching?](#q-why-is-my-files-condition-not-working)
- [Check for no tags?](#q-how-do-i-check-if-a-torrent-has-no-tags)
- [Regex in conditions?](#q-can-i-use-regex-in-conditions)
- [`older_than`/`newer_than`?](#q-how-do-older_than-and-newer_than-work)
- [What does `info.state` return?](#q-what-does-infostate-return)

**[Contexts](#context-questions)**
- [How often do context jobs run?](#q-how-often-do-scheduled-context-jobs-run)
- [Test without waiting?](#q-can-i-test-scheduled-rules-without-waiting)
- [How do webhooks work?](#q-how-do-webhooks-work)
- [Filter which torrents a rule sees?](#q-can-i-filter-which-torrents-a-rule-processes)
- [`manual` vs `scheduled`?](#q-whats-the-difference-between-manual-and-scheduled-contexts)

**[Actions](#action-questions)**
- [Idempotent `stop`?](#q-will-stop-action-pause-a-torrent-thats-already-paused)
- [`start` vs `force_start`?](#q-whats-the-difference-between-start-and-force_start)
- [Does delete remove files?](#q-does-delete_torrent-remove-files-from-disk)
- [Set multiple tags?](#q-can-i-set-multiple-tags-at-once)
- [Remove all tags?](#q-how-do-i-remove-all-tags)
- [What does `limit: -1` mean?](#q-what-does-limit--1-mean-for-uploaddownload-limits)
- [Multiple actions per torrent?](#q-can-i-run-multiple-actions-for-the-same-torrent)
- [Change queue position?](#q-can-i-change-a-torrents-queue-position)

**[Performance](#performance-questions)**
- [How many API calls?](#q-how-many-api-calls-does-the-system-make)
- [Reduce API calls?](#q-how-can-i-reduce-api-calls)
- [10,000+ torrents?](#q-can-i-run-this-on-a-system-with-10000-torrents)
- [How long does execution take?](#q-how-long-does-execution-take)

**[Errors & Troubleshooting](#error--troubleshooting-questions)**
- [401 Unauthorized?](#q-im-getting-401-unauthorized-errors)
- [Rules not matching?](#q-rules-arent-matching-torrents-i-expect)
- [Unexpected `False` results?](#q-getting-unexpected-false-results-when-accessing-fields)
- [Scheduled job not running?](#q-my-scheduled-context-job-isnt-running)
- [Webhooks not triggering?](#q-webhooks-arent-triggering)
- [Changes not applying?](#q-changes-arent-applying-to-torrents)

**[Docker & Deployment](#docker--deployment-questions)**
- [Runs in Docker?](#q-can-i-run-this-in-docker)
- [Deploy scheduled jobs with systemd?](#q-how-do-i-deploy-scheduled-jobs-with-systemd)
- [Run multiple instances?](#q-can-i-run-multiple-instances)
- [Integrate with Sonarr/Radarr?](#q-how-do-i-integrate-with-sonarrradarr)

### General Questions

#### Q: What is qbt-rules?

A: qbt-rules is a client-server automation engine for qBittorrent. A small HTTP server (backed by a persistent job queue and a background worker) evaluates YAML-based rules and automatically categorizes, tags, pauses, resumes, deletes, and manages torrents based on conditions you specify.

#### Q: Why not use qBittorrent's built-in RSS automation?

A: qBittorrent's RSS automation only works for adding new torrents based on RSS feeds. This system provides:
- Management of **existing** torrents based on conditions
- Free-form execution contexts (manual, cron sweeps, webhooks — you name them)
- Complex condition logic (AND/OR/NOT groups)
- Reusable references (`refs:`/`$ref`/`${vars.x}`) so you don't repeat the same condition or action block across rules
- Access to all torrent fields and metadata
- Idempotent actions that won't repeat unnecessarily
- Dry-run mode for safe testing

#### Q: Does this work with qBittorrent v4.x?

A: Yes — qbt-rules uses the `qbittorrent-api` library, which auto-detects the server's API version and supports qBittorrent v4.1 through v5.1+ without any configuration changes on your part.

#### Q: Is this safe to run on my existing torrents?

A: Yes! The system has several safety features:
- **Dry-run mode** (`--dry-run`) shows what would happen without making changes
- **Idempotent actions** skip if torrent already in desired state
- **File-order execution** allows predictable rule evaluation
- **Comprehensive logging** with trace mode for debugging
- **stop_on_match** prevents multiple rules from affecting the same torrent

#### Q: Can I run this on Windows?

A: Yes, via Docker — qbt-rules is distributed only as a Docker image (`ghcr.io/andronics/qbt-rules`), so anywhere Docker Desktop runs (Windows, Linux, macOS) works the same way. There's no native Windows install or PyPI package for end users; see [Quick Start](Quick-Start) for the `docker-compose.yml` setup.

### Configuration Questions

#### Q: Where should I put my config files?

A: In a Docker deployment, mount a host directory to `/config` in the container (see [Quick Start](Quick-Start)):
- `/config/config.yml` - Connection, server, queue, and global settings
- `/config/rules.yml` - Your automation rules

If those files don't exist yet, default versions are copied in automatically on first start. You can point the container at a different internal path with `--config-dir`, though most deployments never need to.

#### Q: How do I use environment variables in config files?

A: There's no `${VARIABLE_NAME}` expansion syntax inside `config.yml`. Instead, every config key has a corresponding `QBT_RULES_*` environment variable that overrides whatever is in the file:

```yaml
# config.yml — just omit these keys if you're setting them via environment
# qbittorrent:
#   username: ...
#   password: ...
```

```bash
QBT_RULES_QBITTORRENT_USERNAME=admin
QBT_RULES_QBITTORRENT_PASSWORD=your_password
```

Any of those variables also has a `_FILE`-suffixed counterpart (e.g. `QBT_RULES_QBITTORRENT_PASSWORD_FILE=/run/secrets/qbt_password`) that reads the value from a file instead — the standard pattern for Docker/Compose secrets. See [Advanced Topics](Advanced-Topics) for the full credential-management guidance.

#### Q: Can I have multiple rule files?

A: Currently, the system loads a single rules file. However, you can organize rules within the file using YAML comments and logical grouping, and use [Reusable References](Reusable-References) to avoid duplicating shared conditions/actions:

```yaml
# ===== Content Organization =====
- name: "Categorize movies"
  # ...

# ===== Cleanup =====
- name: "Remove old torrents"
  # ...
```

#### Q: What happens if qBittorrent is unreachable?

A: The job fails and the error is recorded in that job's status — check it with `--job-status <id>` or `--list-jobs`. For scheduled context jobs submitted via cron, make sure whatever submits them (curl, or the CLI client) logs or alerts on a non-2xx/failed response.

#### Q: How do I enable trace logging?

A: Use the `--trace` flag when submitting a job via the CLI client:

```bash
docker exec qbt-rules qbt-rules --dry-run --context manual --trace --wait
```

This logs all API calls, field accesses, and condition evaluations. You can also set `logging.trace_mode: true` (or `QBT_RULES_LOG_TRACE_MODE=true`) in `config.yml` to trace every job by default.

### Field & Condition Questions

#### Q: How do I know what fields are available?

A: See the [Available Fields](Available-Fields) page for complete tables. You can also:
1. Enable `--trace` mode to see all field accesses
2. Check qBittorrent Web API documentation
3. Use `/api/v2/torrents/info` to see raw torrent data

#### Q: What's the difference between `info.size` and `info.total_size`?

A:
- `info.size` - Total size of the torrent (all files)
- `info.total_size` - Same as `info.size` (alias in qBittorrent API)

Both return the same value in bytes.

#### Q: Why is my `files.*` condition not working?

A: `files.*` is a **collection field** - it returns a list. For positive operators (`==`, `contains`, `in`, `matches`, ...), the condition matches if **ANY** item in the list matches:

```yaml
# This checks if ANY file name contains "sample"
- field: files.name
  operator: contains
  value: "sample"
```

**Negation operators (`!=`, `not_in`, `not_contains`) are the exception** — they require **ALL** items to satisfy the check, not just one. This is intentional: for a torrent with files `["movie.mkv", "sample.mkv"]`, `not_contains: "sample"` should be `False` (a sample file *is* present), which only holds if every item independently avoids matching. If negation used ANY-match here, almost any multi-item collection would trivially satisfy it and the check would be useless.

If you need to check that ALL files satisfy a positive condition, use a `none` condition with the inverse:

```yaml
# This ensures NO file is larger than 1GB
conditions:
  none:
    - field: files.size
      operator: ">"
      value: 1073741824
```

#### Q: How do I check if a torrent has NO tags?

A: `info.tags` resolves to a list internally (even though it's documented as a comma-separated string), so comparing it to an empty string with `==` will never match. Use `not_contains` instead — it's specifically defined to return `true` for an empty list regardless of the value given:

```yaml
conditions:
  all:
    - field: info.tags
      operator: not_contains
      value: ""
```

#### Q: Can I use regex in conditions?

A: Yes! Use the `matches` operator:

```yaml
- field: info.name
  operator: matches
  value: '(?i).*[Ss]\d{2}[Ee]\d{2}.*'  # TV show pattern
```

Use `(?i)` for case-insensitive matching.

#### Q: How do `older_than` and `newer_than` work?

A: These operators compare Unix timestamps against a relative time in seconds:

```yaml
# Torrents added more than 7 days ago
- field: info.added_on
  operator: older_than
  value: 604800  # 7 days in seconds

# Torrents completed less than 24 hours ago
- field: info.completion_on
  operator: newer_than
  value: 86400  # 24 hours in seconds
```

#### Q: What does `info.state` return?

A: The current state string, one of:
- `downloading` - Actively downloading
- `uploading` - Actively seeding
- `pausedDL` - Paused while incomplete
- `pausedUP` - Paused after completion
- `stalledDL` - No download progress
- `stalledUP` - No upload activity
- `checkingUP` - Checking files after completion
- `checkingDL` - Checking files while incomplete
- `error` - Torrent has errors
- `missingFiles` - Files missing on disk
- `forcedUP` - Force seeding
- `forcedDL` - Force downloading

### Context Questions

#### Q: How often do scheduled context jobs run?

A: qbt-rules doesn't schedule anything itself — you control the schedule with cron, a systemd timer, or a sidecar container, and it submits a job to the server via the HTTP API or CLI client:

```bash
# Every hour
0 * * * * curl -s -X POST -H "X-API-KEY: $QBT_RULES_API_KEY" "http://qbt-rules:5000/api/execute?context=hourly"

# Every day at 3 AM
0 3 * * * curl -s -X POST -H "X-API-KEY: $QBT_RULES_API_KEY" "http://qbt-rules:5000/api/execute?context=nightly"

# Every Monday at 9 AM
0 9 * * 1 curl -s -X POST -H "X-API-KEY: $QBT_RULES_API_KEY" "http://qbt-rules:5000/api/execute?context=weekly"
```

#### Q: Can I test scheduled rules without waiting?

A: Yes! Submit a job with `--dry-run` right now instead of waiting for cron:

```bash
docker exec qbt-rules qbt-rules --dry-run --context hourly --wait
```

This evaluates every rule whose `context:` matches (or that has no `context:` at all) immediately.

#### Q: How do webhooks work?

A: Configure qBittorrent to call the server's HTTP API when torrents are added or completed:

1. Open qBittorrent → Tools → Options → Downloads
2. Set "Run external program on torrent added":
```bash
curl -X POST "http://qbt-rules:5000/api/execute?context=torrent-imported&hash=%I&key=YOUR_API_KEY"
```

3. Set "Run external program on torrent completion":
```bash
curl -X POST "http://qbt-rules:5000/api/execute?context=download-finished&hash=%I&key=YOUR_API_KEY"
```

4. Rules with `context: torrent-imported` or `context: download-finished` (a rule-level field, a sibling of `conditions:`/`actions:` — not nested inside `conditions:`) will be evaluated for that specific torrent.

#### Q: Can I filter which torrents a rule processes?

A: There's no separate pre-filter step — the engine fetches the full torrent list once per job and every rule's `conditions:` decides what it matches. To restrict a rule to a category or state, just add that as a condition using the free `info.*` fields:

```yaml
context: manual
conditions:
  all:
    - field: info.category
      operator: "=="
      value: "Movies"
    - field: info.state
      operator: "=="
      value: "downloading"
    - field: info.ratio
      operator: "<"
      value: 1.0
```

Since `info.*` fields are already loaded with the initial torrent list (zero extra API calls), this has no performance cost over a "real" pre-filter.

#### Q: What's the difference between `manual` and `scheduled` contexts?

A: There isn't one built into the engine — `manual`, `scheduled`, `on_added`, and `on_completed` were fixed trigger names in versions before v0.4.1. Since then, contexts are just strings you choose; `manual` and `scheduled` are naming *conventions*, not special cases the engine treats differently. Any rule with `context: manual` only runs when a job is submitted with `context=manual`, the same as any other context name:

```yaml
- name: "One-off cleanup, run by hand"
  context: manual
  conditions:
    all:
      - field: info.ratio
        operator: ">="
        value: 2.0
```

See [Contexts](Contexts) for the full picture, including why security-sensitive rules that inspect `files.*` often should omit `context:` entirely.

### Action Questions

#### Q: Will `stop` action pause a torrent that's already paused?

A: No - actions are **idempotent**. The engine checks the current state before acting and skips (logging that it did) if the torrent is already in the desired state.

#### Q: What's the difference between `start` and `force_start`?

A:
- **start** - Resume normal downloading/seeding (respects queue limits)
- **force_start** - Force the torrent to start regardless of queue limits (useful for private trackers or low-seeded content)

#### Q: Does `delete_torrent` remove files from disk?

A: Only if you specify `delete_files: true`:

```yaml
actions:
  - type: delete_torrent
    params:
      delete_files: true  # Remove from disk
```

If `false` or omitted, only removes from qBittorrent (files stay on disk).

#### Q: Can I set multiple tags at once?

A: Yes! Use `set_tags` with a `tags` **list** — there's no singular `tag` parameter, and a comma-separated string won't be split for you:

```yaml
actions:
  - type: set_tags
    params:
      tags: ["movies", "hd", "private"]
```

This **replaces** all existing tags. To add tags while keeping existing ones, use `add_tag` (same `tags:` list parameter).

#### Q: How do I remove all tags?

A: Use `set_tags` with an empty list:

```yaml
actions:
  - type: set_tags
    params:
      tags: []
```

#### Q: What does `limit: -1` mean for upload/download limits?

A: `-1` means **unlimited** (removes any speed limit).

#### Q: Can I run multiple actions for the same torrent?

A: Yes! Actions execute in order:

```yaml
actions:
  - type: set_category
    params:
      category: "Movies"
  - type: add_tag
    params:
      tags: ["auto-categorized"]
  - type: stop
```

All three actions will execute if conditions match.

#### Q: Can I change a torrent's queue position?

A: Yes — `increase_priority`, `decrease_priority`, `set_top_priority`, and `set_bottom_priority` adjust qBittorrent's torrent queue (relevant when queuing is enabled in qBittorrent's own settings). See [Actions](Actions) for the full parameter reference.

### Performance Questions

#### Q: How many API calls does the system make?

A: The system optimizes API calls through per-job caching:

**Per-Job API Calls:**
1. Initial torrent list fetch (1 call)
2. Per-torrent metadata fetches (only if fields accessed):
   - `trackers.*` → `/api/v2/torrents/trackers` (1 call per torrent)
   - `files.*` → `/api/v2/torrents/files` (1 call per torrent)
   - `properties.*` → `/api/v2/torrents/properties` (1 call per torrent)
   - `peers.*` → `/api/v2/sync/torrentPeers` (1 call per torrent)
   - `webseeds.*` → `/api/v2/torrents/webseeds` (1 call per torrent)

**Example:** If you have 100 torrents and rules only check `info.*` fields, that's **1 API call total**. If rules also check `trackers.url`, that's **1 + 100 = 101 calls**.

#### Q: How can I reduce API calls?

A: Optimize your rules:

1. **Check `info.category`/`info.state` early in an `all:` block** — there's no separate pre-fetch filter, but `info.*` fields cost nothing extra (already loaded with the initial torrent list), so putting them first means any expensive `trackers.*`/`files.*`/`peers.*` checks later in the same `all:` never even run for torrents that don't match:
```yaml
conditions:
  all:
    - field: info.category
      operator: "=="
      value: "Movies"
    # Expensive fields below only evaluated for torrents that passed the check above
```

2. **Avoid expensive fields** if possible:
   - `info.*` - Free (included in main list)
   - `trackers.*`, `files.*`, `properties.*` - Expensive (1 call per torrent)

3. **Use `stop_on_match: true`** to prevent redundant rule evaluation:
```yaml
- name: "First matching rule"
  stop_on_match: true
```

#### Q: Can I run this on a system with 10,000+ torrents?

A: Yes, but optimize carefully:

1. Put a cheap `info.state` (or other `info.*`) check first in each rule's `all:` block, so expensive fields never get evaluated for torrents that don't match:
```yaml
conditions:
  all:
    - field: info.state
      operator: "=="
      value: "downloading"
    # anything expensive below only runs for torrents still in the running
```

2. Avoid expensive fields in high-frequency rules

3. Run scheduled context jobs less frequently (every 6-12 hours instead of hourly)

4. Increase `server.workers` in `config.yml` if jobs are queuing up faster than they're being processed

#### Q: How long does execution take?

A: Depends on:
- Number of torrents
- Number of rules
- Fields accessed
- Network latency to qBittorrent

**Typical performance:**
- 100 torrents, simple rules (info.* only): **< 1 second**
- 100 torrents, complex rules (all fields): **5-10 seconds**
- 1000 torrents, simple rules: **2-5 seconds**
- 1000 torrents, complex rules: **30-60 seconds**

Use `--trace` to see timing breakdowns.

### Error & Troubleshooting Questions

#### Q: I'm getting `401 Unauthorized` errors

A: Check your credentials — either in `config/config.yml`:

```yaml
qbittorrent:
  username: "admin"
  password: "your_password"
```

or via `QBT_RULES_QBITTORRENT_USERNAME`/`QBT_RULES_QBITTORRENT_PASSWORD` environment variables, which take priority over the config file. Also verify qBittorrent Web UI authentication is enabled, and that the API key you're passing to `/api/execute` matches `QBT_RULES_SERVER_API_KEY`.

#### Q: Rules aren't matching torrents I expect

A: Enable `--trace` mode to see condition evaluation:

```bash
docker exec qbt-rules qbt-rules --dry-run --context manual --trace --wait
```

Look for lines like:
```
[TRACE] Evaluating condition: info.ratio >= 2.0
[TRACE] Result: False (actual value: 1.5)
```

#### Q: Getting unexpected `False` results when accessing fields

A: Not all fields exist for all torrents. Missing fields resolve to `None`, and the engine treats `None` as automatically satisfying `!=`/`not_in`/`not_contains` and failing every other operator — so a condition on a missing field quietly evaluates to `False` rather than raising an error. Check that you're using correct field names from the [Available Fields](Available-Fields) table, and use `--trace` to confirm what value was actually read.

#### Q: My scheduled context job isn't running

A: Context jobs don't run themselves - you need something external (cron, a systemd timer, or a sidecar container) submitting them:

**Cron example:**
```bash
0 * * * * curl -s -X POST -H "X-API-KEY: $QBT_RULES_API_KEY" "http://qbt-rules:5000/api/execute?context=hourly" >> /var/log/qbt-rules-cron.log 2>&1
```

Confirm the job actually landed in the queue with `--list-jobs`.

#### Q: Webhooks aren't triggering

A: Verify qBittorrent webhook configuration:

1. Check qBittorrent logs for errors running the external program
2. If you're using `curl` against the HTTP API (recommended), test the exact command manually first:
```bash
curl -X POST "http://qbt-rules:5000/api/execute?context=torrent-imported&hash=<actual_torrent_hash>&key=YOUR_API_KEY"
```
3. If you're using the CLI client via `docker exec` instead, confirm the container name is correct and the server is reachable from inside it.
4. Confirm `QBT_RULES_SERVER_API_KEY` matches the `key=`/`X-API-KEY` value you're sending.

#### Q: Changes aren't applying to torrents

A: Check:

1. **Dry-run mode**: Are you using `--dry-run`? Remove it to apply changes.
2. **Idempotency**: Action may be skipped if torrent already in desired state (check logs)
3. **Conditions**: Rule may not be matching (use `--trace`)
4. **stop_on_match**: Earlier rule may have matched first
5. **Context**: The job's context may not match the rule's `context:` field at all — a mismatched context means the rule is silently skipped, not evaluated-and-failed

### Docker & Deployment Questions

#### Q: Can I run this in Docker?

A: Docker is the only supported way to run qbt-rules — there's no PyPI package for end users. See [Quick Start](Quick-Start) for the full `docker-compose.yml`; the short version:

```yaml
services:
  qbt-rules:
    image: ghcr.io/andronics/qbt-rules:latest
    container_name: qbt-rules
    restart: unless-stopped
    ports:
      - "5000:5000"
    volumes:
      - ./config:/config
    environment:
      QBT_RULES_SERVER_API_KEY: "your-secure-api-key-here"
      QBT_RULES_QBITTORRENT_HOST: "http://qbittorrent:8080"
      QBT_RULES_QBITTORRENT_USERNAME: "admin"
      QBT_RULES_QBITTORRENT_PASSWORD: "adminpass"
```

The container runs the HTTP server and worker continuously — there's no cron loop to write yourself; scheduling is handled by whatever *submits* jobs to it (see below).

#### Q: How do I deploy scheduled jobs with systemd?

A: The qbt-rules server itself runs continuously inside its container — systemd here is only for triggering a job submission on a schedule, not for running the engine itself:

**`/etc/systemd/system/qbt-rules-cron.service`:**
```ini
[Unit]
Description=Submit qbt-rules scheduled job
After=network.target

[Service]
Type=oneshot
EnvironmentFile=/etc/qbt-rules-cron.env
ExecStart=/bin/sh -c 'curl -s -X POST -H "X-API-KEY: $QBT_RULES_API_KEY" "http://localhost:5000/api/execute?context=nightly"'
```
(`/etc/qbt-rules-cron.env` contains `QBT_RULES_API_KEY=your-secure-api-key-here`, readable only by root)

**`/etc/systemd/system/qbt-rules-cron.timer`:**
```ini
[Unit]
Description=Run qbt-rules nightly job submission

[Timer]
OnCalendar=daily
Persistent=true

[Install]
WantedBy=timers.target
```

Enable and start:
```bash
sudo systemctl enable qbt-rules-cron.timer
sudo systemctl start qbt-rules-cron.timer
```

#### Q: Can I run multiple instances?

A: You only need one qbt-rules server per qBittorrent instance — it's a persistent client-server deployment, not a per-schedule process you spin up and tear down. If jobs are backing up under load, increase `server.workers` in `config.yml` rather than running separate containers. Separate *workloads* (frequent webhook-driven categorization vs. a daily cleanup sweep) are handled by using different `context` values against the same server, not by running different instances — see [Advanced Topics](Advanced-Topics) for scaling guidance.

#### Q: How do I integrate with Sonarr/Radarr?

A: Configure qBittorrent webhooks to auto-categorize/tag torrents added by Sonarr/Radarr:

1. In qBittorrent → Tools → Options → Downloads
2. Set "Run external program on torrent added":
```bash
curl -X POST "http://qbt-rules:5000/api/execute?context=on_added&hash=%I&key=YOUR_API_KEY"
```

3. Create rules with `context: on_added` (a rule-level field) that match naming patterns:
```yaml
- name: "Auto-categorize Sonarr downloads"
  context: on_added
  conditions:
    all:
      - field: info.category
        operator: "=="
        value: "tv-sonarr"
  actions:
    - type: add_tag
      params:
        tags: ["sonarr", "tv"]
```
