# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Run the app
python app.py                        # starts on http://localhost:5001

# Run tests
python -m pytest                     # full suite
python -m pytest tests/test_foo.py   # single file
python -m pytest -k "test_name"      # single test by name
```

Activate the virtual environment first on Windows: `venv\Scripts\Activate.ps1`

## Architecture

**Entry point:** `app.py` — the Flask app instance and all route definitions live here. Routes are thin: they call `database/db.py` for data and pass results to templates.

**Database layer:** `database/db.py` — raw SQLite via Python's `sqlite3`. Three functions to implement/extend:
- `get_db()` — returns a connection with `row_factory = sqlite3.Row` and `PRAGMA foreign_keys = ON`
- `init_db()` — creates tables with `CREATE TABLE IF NOT EXISTS`
- `seed_db()` — inserts sample data for development

The database file is `expense_tracker.db` at the project root (gitignored).

**Templates:** Jinja2 with inheritance — all pages `{% extends "base.html" %}` and fill `{% block content %}`. `base.html` renders the navbar and footer and loads `style.css` / `main.js`. Flash/error messages are passed as the `error` template variable.

**Auth pattern (planned):** Session-based via Flask's `session` object. Login/register forms POST to `/login` and `/register` with `email` + `password` fields (register also sends `name`).

**Planned routes and their step numbers** (stubs exist in `app.py`):
- Step 3: `/logout`
- Step 4: `/profile`
- Step 7: `/expenses/add`
- Step 8: `/expenses/<int:id>/edit`
- Step 9: `/expenses/<int:id>/delete`

## Shell / Environment

This project runs on Windows. Use PowerShell syntax for shell commands (path separators, venv activation). Bash is available via the Bash tool but PowerShell is the primary shell.
