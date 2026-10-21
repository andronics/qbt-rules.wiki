
### Prerequisites

- Docker and Docker Compose
- qBittorrent with Web UI enabled

### Installation

qbt-rules is distributed as a Docker image only (`ghcr.io/andronics/qbt-rules`) — there is no PyPI package to install for end users.

```bash
# Create directory structure
mkdir -p qbt-rules/config
cd qbt-rules
```

**Create `docker-compose.yml`:**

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
      # Server configuration
      QBT_RULES_SERVER_API_KEY: "your-secure-api-key-here"  # Change this!

      # qBittorrent connection
      QBT_RULES_QBITTORRENT_HOST: "http://qbittorrent:8080"
      QBT_RULES_QBITTORRENT_USERNAME: "admin"
      QBT_RULES_QBITTORRENT_PASSWORD: "adminpass"

      # Queue (SQLite default)
      QBT_RULES_QUEUE_BACKEND: "sqlite"
      QBT_RULES_QUEUE_SQLITE_PATH: "/config/qbt-rules.db"

      # Start in dry-run: rules only log what they would do. Set to "false"
      # once you've reviewed rules.yml -- the default rules include deletes
      QBT_RULES_DRY_RUN: "true"

      # User/group the container runs as and that owns ./config
      # (default 1000:1000; Unraid uses 99:100)
      # PUID: 1000
      # PGID: 1000
```

The CLI client (`docker exec qbt-rules qbt-rules ...`) uses the server's API key automatically, so one key is enough.

On first run, default configuration files (`config.default.yml` and `rules.default.yml`) are copied automatically into `/config` as `config.yml` and `rules.yml` if those don't already exist — you don't need to fetch example configs yourself before starting the container.

### Start the Server

```bash
# Start container
docker-compose up -d

# Check health
curl http://localhost:5000/api/health

# View logs
docker-compose logs -f qbt-rules
```

### Enable the qBittorrent Web UI

- Open qBittorrent → Tools → Options → Web UI
- Check "Web User Interface (Remote control)"
- Set the username and password you used in `QBT_RULES_QBITTORRENT_USERNAME`/`_PASSWORD` above
- Note the port (default: 8080)

### Your First Rule

Edit `config/rules.yml` (mounted from your host at `./config/rules.yml`):

```yaml
rules:
  - id: auto-categorize-hd-movies
    meta:
      description: "Auto-categorize HD movies"
    enabled: true
    stop_on_match: true
    context: torrent-imported   # sibling of conditions/actions — runs when torrents are added
    conditions:
      all:
        - field: info.name
          operator: matches
          value: '(?i).*(1080p|2160p|4k).*'
        - field: info.category
          operator: "=="
          value: ""
    actions:
      - type: set_category
        params:
          category: "Movies-HD"
      - type: add_tag
        params:
          tags:
            - hd
            - auto-categorized
```

**What this rule does:**
1. **Matches:** Torrents with "1080p", "2160p", or "4k" in the name (case-insensitive)
2. **AND:** Currently have no category assigned
3. **Actions:** Sets category to "Movies-HD" and adds tags

**Important:** Create the "Movies-HD" category in qBittorrent first!

### Testing Your Setup

Run the CLI client from inside the server's container — no separate install needed:

```bash
# Dry-run mode (see what would happen without making changes)
docker exec qbt-rules qbt-rules --dry-run --context torrent-imported --wait
```

> **Before v0.10.0, `--dry-run` on a client command was ignored and the job ran for real.** On an older version, preview with `QBT_RULES_DRY_RUN: "true"` on the server instead, or upgrade.

**Expected output (job runs, then reports results):**
```
2026-01-05 12:00:00 | INFO | Job abc123 queued (context=torrent-imported)
2026-01-05 12:00:00 | INFO | Successfully authenticated with qBittorrent
2026-01-05 12:00:00 | INFO | Loaded 1 rules (execute in file order)
2026-01-05 12:00:00 | INFO | Would set_category Movie.2160p.BluRay to Movies-HD (params={'category': 'Movies-HD'})
2026-01-05 12:00:00 | INFO | Would add_tag Movie.2160p.BluRay (params={'tags': ['hd', 'auto-categorized']})
2026-01-05 12:00:00 | INFO | Rule 'Auto-categorize HD movies' matched 1 torrent(s)
2026-01-05 12:00:00 | INFO | Job abc123 completed
```

**Run for real** (remove `--dry-run`):

```bash
docker exec qbt-rules qbt-rules --context torrent-imported --wait
```

**Using the HTTP API instead of the CLI client:**
```bash
# Queue a job
curl -X POST "http://localhost:5000/api/execute?context=torrent-imported&key=your-api-key"

# Check job status
curl "http://localhost:5000/api/jobs?key=your-api-key" | jq
```

**Other useful commands:**

```bash
# Validate rules syntax
docker exec qbt-rules qbt-rules --validate

# List all enabled rules
docker exec qbt-rules qbt-rules --list-rules

# Debug with trace logging
docker exec qbt-rules qbt-rules --dry-run --context torrent-imported --trace --wait

# Override log level
docker exec qbt-rules qbt-rules --dry-run --context torrent-imported --log-level DEBUG --wait
```

Congratulations! You've created your first automation rule. Continue reading for comprehensive documentation, starting with [Contexts](Contexts) to understand how jobs get triggered in the first place.
