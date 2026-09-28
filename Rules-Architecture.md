
This page walks through what actually happens when a job runs — from the moment it's submitted to the moment actions land on a torrent — plus how conditions are evaluated and how field data is fetched and cached along the way.

### Execution Flow

Every job is a nested loop: **for each enabled, context-matching rule, for each torrent, check the conditions and act if they match.** The diagram below traces that path end to end, including the reference-resolution step that expands any `$ref`/`${vars.x}` in a rule before it's evaluated.

```mermaid
flowchart TD
    A(["Job submitted<br/>context = X"]) --> B["Load torrent(s)<br/>all torrents, or one via hash=%I"]
    B --> C["Load rules.yml<br/>expand $ref / substitute vars<br/>rules run in file order"]
    C --> D[["For each rule"]]
    D --> E{"enabled?"}
    E -- no --> D
    E -- yes --> F{"context matches?"}
    F -- no --> D
    F -- yes --> G[["For each torrent"]]
    G --> H{"conditions match?<br/>all / any / none"}
    H -- no --> G
    H -- yes --> I["Execute actions"]
    I --> J{"stop_on_match?"}
    J -- yes --> K["Skip remaining rules<br/>for this torrent"]
    J -- no --> G
```

**Reading the diagram:**
- Rounded oval — entry point (job received).
- Double-bordered box — a loop; everything downstream repeats once per item in the set (rules first, then torrents within each matching rule).
- Diamond — a branch; follow the edge matching the outcome.
- Rectangle — a single step, no branching.

**Reference Resolution:** If `rules.yml` has a `refs:` block, every rule's `conditions:`/`actions:` is expanded before evaluation — `$ref: conditions.name`/`$ref: actions.name` are replaced with the structure they point to, and `${vars.x}` placeholders are substituted with their values. This happens once per rule, per job, before that rule is checked against any torrent. See [Reusable References](Reusable-References) for the full mechanics.

### Rule Identity: `id` vs `name`

A rule's `name:` is required and is what you see in logs, but it's just a
display label — nothing stops you from renaming it. As of v0.7, a rule can
optionally also set `id:`, a value that's meant to stay constant across
renames:

```yaml
rules:
  - id: force-start-public-capped     # optional, stable
    name: "Force-start queued public torrents"  # can change freely
    conditions: ...
    actions: ...
```

Wherever qbt-rules needs to identify *which* rule something is about — today,
that's just the per-rule breakdown in a job's result (`by_rule` — see
[HTTP-API-Reference](HTTP-API-Reference#get-apijobsjob_id)) — it uses `id` if
the rule has one, falling back to `name` otherwise. A rule with no `id` keeps
working exactly as before; nothing requires you to add one. It matters once
something starts *tracking* a rule over time (job history, a future rule
editor) — renaming a rule with a stable `id` doesn't orphan that history,
where renaming an `id`-less rule (tracked by `name`) starts a new one.

### Condition Evaluation Logic

Rules support three logical groups that can be combined:

- **`all`:** Every condition in the list must be true (**AND** logic)
- **`any`:** At least one condition must be true (**OR** logic)
- **`none`:** No conditions can be true (**NOT** logic)

**Evaluation Order:**
1. All three groups are evaluated independently
2. The rule matches only if **all groups pass**
3. Empty/missing groups are skipped (treated as pass)

**Examples:**

```yaml
# Only "all" group
conditions:
  all:
    - field: info.ratio
      operator: ">="
      value: 2.0
    - field: info.state
      operator: ==
      value: uploading
# Result: ratio >= 2.0 AND state = uploading
```

```yaml
# Only "any" group
conditions:
  any:
    - field: info.state
      operator: ==
      value: error
    - field: info.state
      operator: ==
      value: missingFiles
# Result: state = error OR state = missingFiles
```

```yaml
# Combining groups
conditions:
  all:
    - field: info.ratio
      operator: ">="
      value: 2.0
  none:
    - field: info.category
      operator: ==
      value: keep
# Result: (ratio >= 2.0) AND NOT (category = keep)
```

```yaml
# Complex combination
conditions:
  all:
    - field: info.size
      operator: ">"
      value: 10737418240  # 10 GB
  any:
    - field: info.name
      operator: contains
      value: "1080p"
    - field: info.name
      operator: contains
      value: "2160p"
  none:
    - field: info.category
      operator: in
      value: [keep, seedbox]
# Result: (size > 10GB) AND (name has 1080p OR 2160p) AND NOT (category in [keep, seedbox])
```

### Field Resolution & Caching

The engine uses **dot notation** to access different qBittorrent API endpoints efficiently.

**Dot Notation Format:** `endpoint.property`

**Examples:**
- `info.name` → Torrent name from torrents/info endpoint
- `trackers.url` → Tracker URLs from torrents/trackers endpoint
- `files.name` → File names from torrents/files endpoint

**API Call Patterns:**

| Field Category | API Endpoint | When Called | Cache Scope | Cost |
|----------------|--------------|-------------|-------------|------|
| `info.*` | /torrents/info | Pre-loaded | Per execution | **Free** |
| `trackers.*` | /torrents/trackers | First use per torrent | Per execution | 1 call/torrent |
| `files.*` | /torrents/files | First use per torrent | Per execution | 1 call/torrent |
| `peers.*` | /sync/torrentPeers | First use per torrent | Per execution | 1 call/torrent |
| `properties.*` | /torrents/properties | First use per torrent | Per execution | 1 call/torrent |
| `webseeds.*` | /torrents/webseeds | First use per torrent | Per execution | 1 call/torrent |
| `transfer.*` | /transfer/info | First use (global) | Per execution | 1 call total |
| `app.*` | /app/preferences | First use (global) | Per execution | 1 call total |

**Caching Behavior:**
- **info.***: Already loaded, zero cost
- **Per-torrent fields**: Called once per torrent, then cached for that execution
- **Global fields**: Called once total, shared across all torrents

**Performance Tips:**
- Use `info.*` fields whenever possible (free)
- Avoid expensive fields (`files.*`, `trackers.*`) in high-frequency webhooks
- Global fields (`transfer.*`, `app.*`) are cheap to use

**Collection Field Behavior:**

Some fields return **lists** (collections):
- `trackers.*` - List of trackers
- `files.*` - List of files
- `peers.*` - List of peers
- `webseeds.*` - List of web seeds

**Positive operators check if ANY item matches:**

```yaml
- field: trackers.url
  operator: contains
  value: ".private"
# Returns TRUE if ANY tracker URL contains ".private"
```

```yaml
- field: files.name
  operator: matches
  value: '(?i)\.rar$'
# Returns TRUE if ANY file name ends with .rar
```

**Negation operators (`!=`, `not_in`, `not_contains`) are the exception — they check if ALL items satisfy the negation:**

```yaml
- field: trackers.url
  operator: not_contains
  value: ".private"
# Returns TRUE only if NO tracker URL contains ".private" (i.e. every item fails to match)
```

If ANY-match semantics applied here too, a torrent with even one non-matching tracker would trivially satisfy the negation, which defeats the point of the check. See [Conditions](Conditions) for a worked example.