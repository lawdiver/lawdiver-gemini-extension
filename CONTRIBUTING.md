# Contributing

Thanks for helping improve the LawDiver extension for Gemini CLI.

## Ground rules

- Keep the extension free of executable code, hooks, and secrets. Context, skills, commands, and agent definitions are plain text.
- Keep tool grants minimal. The subagent may use only `mcp_lawdiver_*`.
- Never add instructions that tell the model to invent citations, skip jurisdiction scoping, or present research as legal advice.
- Write everything in English.
- Follow Semantic Versioning. Bump `version` in `gemini-extension.json`, add a `CHANGELOG.md` entry, and tag the release `vX.Y.Z` so the manifest version and the tag match.

## Test locally

```bash
gemini extensions validate .
gemini extensions link .
```

Restart Gemini CLI, run `/extensions list`, `/mcp list`, and `/skills list`, then `/mcp auth lawdiver` and try a prompt from the README.

## Pull requests

Open an issue first for larger changes. The `Validate` workflow must pass.
