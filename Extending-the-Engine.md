The condition operators and action types documented in [Conditions](Conditions) and [Actions](Actions) cover common cases, but the engine is small enough to extend directly if you need something built-in doesn't offer. See [Architecture Internals](Architecture-Internals) for how `engine.py` fits into the rest of the codebase.

### Adding Custom Operators

Operator comparison logic lives in `ConditionEvaluator._apply_operator` inside `src/qbt_rules/engine.py`:

```python
def _apply_operator(self, actual, operator, expected, field):
    # ... existing code ...

    elif operator == "starts_with":
        return str(actual).startswith(str(expected))
    elif operator == "ends_with":
        return str(actual).endswith(str(expected))
```

Then use it in rules like any built-in operator:

```yaml
- field: info.name
  operator: starts_with
  value: "Ubuntu"
```

Remember that `_apply_operator` is called per-item for collection fields (`trackers.*`, `files.*`, `peers.*`, `webseeds.*`) — your new operator automatically inherits the ANY/ALL-match semantics described in [Conditions](Conditions#collection-field-behavior) without any extra work, as long as it's a simple `actual`/`expected` comparison.

### Adding Custom Actions

Action types are dispatched from `ActionExecutor` inside the same file. Add a method and register it in the dispatch table:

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

### Building and Deploying Your Changes

qbt-rules is Docker-only distribution — there's no `pip install qbt-rules` path for end users, so a code change doesn't ship until it's baked into an image. To run modified code:

```bash
docker build -t qbt-rules:custom .
```

Then point your `docker-compose.yml` at `qbt-rules:custom` instead of `ghcr.io/andronics/qbt-rules:latest`. `pip install -e .` is still the right way to iterate locally while developing and running the test suite (see [Contributing](Contributing) and [Testing Guide](Testing-Guide)) — it's just not how the change reaches a running deployment.

If you think the change is broadly useful, consider opening a pull request instead of maintaining a private fork — see [Contributing](Contributing) for the workflow, and [Release Process](Release-Process) for how a merged change eventually reaches a tagged image.
