# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Current state

This repository is very small: a README and one JSON file. There is no source code, package manifest, build system, linter, or test suite, so there are no build, lint, or test commands to run. Do not invent them. If tooling is added later, update this file with the real commands.

## What the repo is

"Template_Library" is described in `README.md` as a database for a Template Library Manager. The application that reads and writes this database is not in the repository. `TemplateLibrary.json` is the database itself.

## Data model (`TemplateLibrary.json`)

The file is a single JSON document with these top-level sections:

- `metadata`: `database_name`, `database_version` (currently 1), `created_at`, `updated_at`. Timestamps are empty strings in the current file.
- `settings`: defaults applied to new templates (`default_category`, `default_series`, `default_volume`, `default_default_version`) and the `sorting` key order, `"Title-Series-Volume-Version"`.
- `counters`: ID sequence state, `global_ids` (object), `edit_id`, `generated_id`, `audit_id`. Any new record ID presumably comes from these, so keep them consistent when adding records.
- Record collections: `official_templates`, `draft_templates`, `generated_templates`, `audit_reports`, `history`, `relationships`. All are empty arrays now.

The record schemas are not defined anywhere in the repo. Infer any field conventions from existing records before adding new ones, and do not assume a schema that is not present.

## Working in this repo

- Preserve the JSON structure and key names exactly. Other tools may depend on them.
- Keep the file valid JSON after every edit. Check it with a parser (for example `python3 -m json.tool TemplateLibrary.json > /dev/null`) before committing.
- Update `counters` when you add records that use them, and update `metadata.updated_at` if you are maintaining it.
- Note that the current file has a few oddities that may be intentional or may be bugs: `default_default_version` is an unusual key name, and the `counters` block is indented differently from the rest of the file. Ask before renaming keys or reformatting.
