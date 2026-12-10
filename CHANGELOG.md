# Changelog

## v0.2.1

- The Claude Code marketplace is now named `immport-skills`, like the repository: install with
  `claude plugin install immport@immport-skills`. If you added the marketplace before, remove it and
  add it again: `claude plugin marketplace remove immport`, then
  `claude plugin marketplace add ImmPortDB/immport-skills`.
- `immport-study-explorer`: search filters are no longer case-sensitive (ImmPort search API
  change), so the rule now asks for the full stored value instead of exact lowercase, and points to
  the `hint` and `suggestions` a zero-result search returns.

## v0.2.0

- `immport-study-explorer`: search rules that avoid empty results (exact lowercase disease
  names from facets, short terms, `age_range` instead of `min_age`), and checks before
  answering (account for every result, flag description vs. data mismatches, sizes in bytes).
- `immport-tab-analysis`: a coding agent on your computer downloads the Tab.zip itself, with
  your approval; hosted chats give you the link.

## v0.1.0

- `immport-study-explorer`: find, compare and assess ImmPort studies with the ImmPort MCP tools.
- `immport-tab-analysis`: load Tab.zip packages into SQLite (`scripts/load_tab.py`) and analyse them
  with joins from the ImmPort data model.
- Claude Code marketplace `immport` with the `immport` plugin (skills + the `immport-mcp` server).
