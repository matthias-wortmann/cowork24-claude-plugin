# Changelog

## 1.1.0 — 2026-12

- Listing text for the plugin directory: the plugin's own README is now the directory
  description, with example requests that return results today.
- The plugin folder no longer contains web addresses, e-mail addresses or install commands, as
  the directory policy requires. Links stay in the link fields of `plugin.json` and in this
  repository's top-level README.
- Icon moved to `.claude-plugin/icon.png`, where the directory reads it.
- The `cowork24` connector uses the endpoint built for Claude (`/mcp/claude`), which shows the
  map, photo cards and booking summary inline. The ChatGPT app keeps its own endpoint.
- Skills refer to "the cowork24 website" instead of a domain. Their behaviour is unchanged.

## 1.0.0 — 2026-11

- First release: skills `find-workspace`, `book-space`, `plan-team-day`, `manage-bookings` and
  the connectors `cowork24` and `cowork24-account`.
