# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

This project uses [uv](https://docs.astral.sh/uv/) for Python environment and dependency management (Python >=3.14).

- `uv sync` — install/update dependencies and the local `.venv`
- `uv run main.py` — run the entry-point script
- `uv add <package>` — add a dependency
- `uv run python -c "..."` — run ad-hoc Python in the project environment

## Data

- `tickets_dataset.jsonl` — a JSON Lines dataset of ~68k Teixo (Teimas's waste-management software) support tickets. Each line has `ticket_id` (int), `subject` (string), `first_message` (string, raw ticket/email body in Spanish/Galician, `\r\n` line endings, no HTML).
  - ~64% of records are automated system alerts (subjects like `[Teixo] [TEIXO - DelayedJob ERROR] ...` or `DOWN | Teixo: ...`), not human-authored tickets.
  - Contains personal data (names, emails, GDPR notices) — it is gitignored and must not be committed or pushed.
