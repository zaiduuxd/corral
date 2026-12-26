# Contributing to corral

Thank you for helping improve corral, a tmux sidebar for coding-agent sessions.

## Development setup

1. Install `uv` and make sure `tmux` is available on your system.
2. Clone the repository.
3. Install the project environment from `pyproject.toml` and `uv.lock`:

```bash
uv sync
```

## Running tests

Run the test suite before submitting a change:

```bash
uv run pytest
```

Add or update tests under `tests/` when session status, recovery, spend reporting, or tmux integration behaviour changes.

## Pull requests

- Keep each pull request focused on one change.
- Describe how you tested the change in a real tmux session when the sidebar, key bindings, or recovery flow is affected.
- Update `README.md` and `CHANGELOG.md` when user-visible behaviour changes.
- Do not commit API keys, agent credentials, local session data, or spend records.

## Issues

For a bug report, include your operating system, tmux version, the coding agent involved, the steps that reproduce the problem, and any relevant terminal output with secrets and private paths removed.
