# Changelog

All notable changes to this project are documented here. This project follows [Semantic Versioning](https://semver.org/).

## [1.0.1] - 2026-12-15

### Changed

- MCP server entry now uses `url` with `"type": "http"` instead of the deprecated `httpUrl`, as reported by `gemini extensions validate`.
- README links the full setup guide at https://lawdiver.com/connectors/connect-gemini-cli.
- CI runs the official `gemini extensions validate` command.

## [1.0.0] - 2026-12-15

### Added

- Remote MCP server `lawdiver` (`https://lawdiver.com/mcp`) with OAuth discovery.
- `GEMINI.md` context with research rules and a tool map.
- Skills: `lawdiver-caselaw-research`, `lawdiver-check-citation`, `lawdiver-retrieve-opinion`, `lawdiver-retrieve-statute`, `lawdiver-open-viewer`, `lawdiver-setup`.
- Commands: `/lawdiver:research`, `/lawdiver:verify`, `/lawdiver:statute`.
- Subagent: `lawdiver-researcher`.
