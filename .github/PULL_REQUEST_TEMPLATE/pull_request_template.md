## Summary

<!-- One sentence: what does this PR do? -->

## Motivation

<!-- Why is this change needed? Reference the issue it addresses. -->

Closes #<!-- issue number -->

## Type of Change

- [ ] Bug fix — a test that fails without this fix is included
- [ ] New feature — tests for the new behaviour are included
- [ ] Documentation — typo, clarification, or example improvement
- [ ] Refactor — no functional change
- [ ] CI / tooling

## Changes Made

<!-- Key files touched and what changed in each. -->

- `src/fastmcp/...` — ...
- `tests/...` — ...

## Testing

- [ ] `uv run pytest -m "not integration"` passes
- [ ] Manually tested with a real MCP client
- [ ] No runtime change — documentation / CI only

```bash
# Paste test output or manual test steps
uv run pytest tests/... -v
```

## Checklist

- [ ] Follows existing code style (`uv run ruff check . && uv run ruff format --check .`)
- [ ] Type hints added to new public functions
- [ ] Docstrings added/updated
- [ ] `CHANGELOG.md` updated under `[Unreleased]`
- [ ] No `.env` or secrets committed
- [ ] I have read [CONTRIBUTING.md](../CONTRIBUTING.md)
