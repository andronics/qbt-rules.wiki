We welcome contributions to qbt-rules! Questions and rule help go in [Discussions](https://github.com/andronics/qbt-rules/discussions); bugs and feature requests in [issues](https://github.com/andronics/qbt-rules/issues/new/choose). Issues labelled [`good first issue`](https://github.com/andronics/qbt-rules/labels/good%20first%20issue) are a good place to start.

### How to Contribute

1. **Fork the repository** on GitHub
2. **Create a feature branch:**
   ```bash
   git checkout -b feature/my-new-feature
   ```
3. **Install in editable mode:**
   ```bash
   pip install -e ".[dev]"
   ```
   New to the codebase? [Architecture Internals](Architecture-Internals) maps out which module does what before you start digging through source.
4. **Make your changes** with clear commit messages:
   ```bash
   git commit -m "feat: Add custom operator for field comparison"
   ```
5. **Test your changes:**
   ```bash
   pytest
   qbt-rules --dry-run --validate
   ```
6. **Push to your fork:**
   ```bash
   git push origin feature/my-new-feature
   ```
7. **Create a Pull Request** with description of changes

### Code Style

- Follow PEP 8 style guide
- Use descriptive variable names
- Add docstrings to functions
- Keep functions focused and modular

### Testing

Before submitting a PR:

```bash
# Run test suite
pytest

# Skip slow/Redis-dependent tests for a fast local loop
pytest -m "not slow and not redis"

# Test imports
python -c "from qbt_rules.api import QBittorrentAPI"
python -c "from qbt_rules.engine import RulesEngine"

# Validate example configs
qbt-rules --validate --config-dir config

# Run with dry-run
qbt-rules --dry-run --config-dir config
```

See [Testing Guide](Testing-Guide) for the full test layout, coverage reporting, and what's expected when you add a new operator, action, or queue backend.

### Reporting Issues

For a **security vulnerability** in the engine, server, or API, don't open a public issue — see [Security](Security#reporting-a-vulnerability) for the private reporting path.

For everything else, when reporting bugs, include:

1. **Environment details:**
   - qBittorrent version
   - Deployment method (Docker tag/image)
   - Operating system

2. **Configuration:**
   - Sanitized `config.yml` (remove credentials!)
   - Relevant rules from `rules.yml`

3. **Error output:**
   - Full error message
   - Traceback if applicable
   - Logs with `--trace` flag (scrub tracker URLs and credentials first — see [Security](Security#log-hygiene))

4. **Steps to reproduce**
