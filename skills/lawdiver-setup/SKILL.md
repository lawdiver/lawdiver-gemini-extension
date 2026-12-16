---
name: lawdiver-setup
description: Connect and authenticate the LawDiver MCP server in Gemini CLI. Use when LawDiver tools are missing, return authorization errors, or the user asks how to connect or sign in to LawDiver.
---

# Set up LawDiver in Gemini CLI

This extension ships no API keys. The `lawdiver` MCP server (`https://lawdiver.com/mcp`) authenticates with OAuth.

## Authenticate

1. Run `/mcp list` and confirm the `lawdiver` server is listed. If it is not, run `/extensions list` to confirm the `lawdiver` extension is enabled, then restart the CLI.
2. Run `/mcp auth lawdiver`.
3. Sign in to (or create) a LawDiver account at https://lawdiver.com in the browser that opens, then approve access.
4. Run `/mcp list` again. The server should show as connected with its tools.

OAuth needs a local browser that can reach `http://localhost`. It will not work over a headless SSH session or inside a container without a browser.

## Headless or browserless environments

Use a LawDiver API key instead. The user creates the key at https://lawdiver.com and registers it in their own terminal (not in chat):

```bash
gemini mcp add --scope user --transport http --header "Authorization: Bearer $LAWDIVER_API_KEY" lawdiver https://lawdiver.com/mcp
```

A server of the same name in `settings.json` takes precedence over the extension's entry.

## Verify

Ask: "Using LawDiver, is Chevron v. NRDC still good law?" Expect calls to `retrieve_case` and `get_good_law`.

## Do not

- Ask the user to paste an API key or token into the conversation.
- Claim the tools work before authentication succeeds.
