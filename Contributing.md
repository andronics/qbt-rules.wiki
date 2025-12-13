We welcome contributions to qBittorrent Automation!

### How to Contribute

1. **Fork the repository** on GitHub
2. **Create a feature branch:**
   ```bash
   git checkout -b feature/my-new-feature
   ```
3. **Install in editable mode:**
   ```bash
   pip install -e .
   ```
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

Before submitting PR:

```bash
# Run test suite
pytest

# Test with coverage
pytest --cov=qbt_rules --cov-report=term-missing

# Test imports
python -c "from qbt_rules.api import QBittorrentAPI"
python -c "from qbt_rules.engine import RulesEngine"

# Validate example configs
qbt-rules --validate --config-dir config

# Run with dry-run
qbt-rules --dry-run --config-dir config
```

### Reporting Issues

When reporting bugs, include:

1. **Environment details:**
   - Python version
   - qBittorrent version
   - Operating system

2. **Configuration:**
   - Sanitized `config.yml` (remove credentials!)
   - Relevant rules from `rules.yml`

3. **Error output:**
   - Full error message
   - Traceback if applicable
   - Logs with `--trace` flag

4. **Steps to reproduce**
