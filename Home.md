# qbt-rules

**Stop babysitting your torrents.** qbt-rules is a client-server automation engine that watches qBittorrent and reacts to events, on a schedule, or on demand — categorizing, tagging, cleaning up, and re-prioritizing torrents so you don't have to.

```yaml
- id: delete-well-seeded-torrents
  meta:
    description: "Delete well-seeded torrents automatically"
  context: weekly-cleanup
  conditions:
    all:
      - field: info.ratio
        operator: ">="
        value: 2.0
  actions:
    - type: delete_torrent
      params:
        delete_files: false
```

That's a real, complete rule — no code, just YAML. A few things people actually use it for:

- 🎬 **Auto-categorize** new downloads by name pattern the moment they're added
- 🧹 **Clean up** anything that's hit ratio/seeding-time targets, on whatever schedule you want
- 🔒 **Block or quarantine** unwanted file types before they finish downloading
- 📊 **Enforce ratio rules** on private trackers without checking in manually
- ⏫ **Re-prioritize** the queue when something urgent lands

One Docker container, one YAML file, and qBittorrent does the rest. **[Get started in 5 minutes →](Quick-Start)**

## Table of Contents

- [Introduction](introduction)
- [Quick Start](quick-start)
- [Rules Architecture](rules-architecture)
- [Contexts](contexts)
- [Conditions](conditions)
- [Available Fields](available-fields)
- [Actions](actions)
- [Reusable References](reusable-references)
- [HTTP API Reference](http-api-reference)
- [Dashboard](dashboard)
- [Metrics](metrics)
- [Security](security)
- [In-Depth Configuration](in‐depth-configuration)
- [Scheduling](scheduling)
- [Examples](examples)
- [Advanced Topics](advanced-topics)
- [Frequently Asked Questions](frequently-asked-questions)
- [Troubleshooting](troubleshooting)
- **For Developers**
  - [Contributing](contributing)
  - [Architecture Internals](architecture-internals)
  - [Extending the Engine](extending-the-engine)
  - [Testing Guide](testing-guide)
  - [Release Process](release-process)
- [License](license)
