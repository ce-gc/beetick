# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project status

This repository is currently empty of source code. It contains:

- `tickets_dataset.jsonl` — a JSON Lines dataset of support tickets. Each line is a JSON object with `ticket_id` (int), `subject` (string), and `first_message` (string, raw email/ticket body, often in Spanish and containing HTML/email artifacts like `\r\n` line endings and quoted-printable remnants).

There is no build system, package manifest, source directory, tests, or README yet. Update this file once the project's actual code and tooling exist.
