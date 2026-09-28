
### What is qbt-rules?

qbt-rules is a **client-server automation engine** for qBittorrent. A small HTTP server (backed by a persistent SQLite or Redis job queue and a background worker) evaluates declarative YAML rules against your torrents and executes actions — categorize, tag, pause, resume, delete, throttle — with no manual intervention once configured.

A rule is just a condition and a list of actions:

```yaml
- id: clean-up-well-seeded-torrents
  meta:
    description: "Clean up well-seeded torrents"
  context: weekly-cleanup
  conditions:
    all:
      - field: info.ratio
        operator: ">="
        value: 2.0
      - field: info.category
        operator: "!="
        value: "keep"
  actions:
    - type: delete_torrent
      params:
        delete_files: false
```

See [Quick Start](Quick-Start) to get this running.

### Why Use This?

**Save Time & Effort:**
- Automatically categorize torrents based on content patterns (movies, TV shows, resolution)
- Clean up old or completed torrents to save disk space
- Tag and organize torrents from specific trackers
- Enforce ratio requirements for private trackers
- Block unwanted or malicious content immediately upon arrival
- Manage bandwidth limits dynamically based on conditions
- Handle hundreds of torrents without manual work

**Flexible & Powerful:**
- Declarative YAML configuration (no coding required)
- Reusable references (`refs:` + `$ref` + `${vars.x}`) — define a condition or action sequence once, reuse it across every rule that needs it
- Rich condition operators (equality, comparison, regex, time-based, list membership)
- Access to 8 different qBittorrent API endpoint categories
- Any number of execution contexts you define yourself (webhooks, cron, manual)
- Dry-run mode for safe testing
- Idempotent actions prevent unnecessary operations

### Key Features

✅ **Declarative YAML Configuration** - Define rules in easy-to-read YAML files

✅ **Client-Server Architecture** - HTTP API + persistent job queue + background worker; jobs survive server restarts

✅ **Reusable References** - Define variables, conditions, and action sequences once under `refs:`, reference them anywhere with `$ref`/`${vars.x}`

✅ **Free-Form Execution Contexts** - No fixed trigger list; webhooks, cron, and manual runs all just pass whatever context string you choose

✅ **Rich Condition Operators** - Equality, comparison, regex, time-based, list operations (`contains`/`not_contains`/`in`/`not_in` all accept list values)

✅ **Dot Notation Field Access** - Access 8 API categories: info, trackers, files, peers, properties, webseeds, transfer, app

✅ **File-Order Execution** - Rules execute top-to-bottom for predictable behavior (no priority/ordering field — file position *is* the order)

✅ **Idempotent Actions** - Smart skipping prevents redundant operations

✅ **Dry-Run Mode** - Test rules safely without making changes

✅ **Comprehensive Logging** - Detailed logs with optional trace mode

✅ **User-Friendly Errors** - Clear error messages with fix suggestions

✅ **Docker-First Deployment** - Multi-platform images (amd64, arm64) on GHCR

✅ **Multi-Version qBittorrent Support** - v4.1 through v5.1+ via `qbittorrent-api`'s auto-detection

✅ **Human-Readable Sizes** - Use intuitive syntax like `"50GB"` or `"100MB"`

✅ **Nested Conditions** - Complex boolean logic with nested `all`/`any`/`none` groups

### Requirements

- **Docker** and Docker Compose (recommended — the only supported distribution method)
- **qBittorrent** with Web UI enabled
- **System:** anywhere Docker runs (Linux, macOS, Windows, NAS, homelab servers)
