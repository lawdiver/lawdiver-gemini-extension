# Privacy

This extension is a thin client configuration for the LawDiver MCP server. It does not run code on your machine.

## What the extension does

- Registers one remote MCP server, `https://lawdiver.com/mcp`.
- Adds instructions (`GEMINI.md`), skills, commands, and a subagent definition as plain text.
- Contains no hooks, scripts, analytics, or telemetry, and bundles no credentials.

## What is sent to LawDiver

When Gemini calls a LawDiver tool, the arguments of that call are sent to LawDiver over HTTPS: search queries, jurisdiction filters, citations, case or authority identifiers, and your OAuth bearer token. LawDiver processes this data to return results and to operate and secure the service, as described in the [LawDiver Privacy Policy](https://lawdiver.com/privacy) and [Terms of Service](https://lawdiver.com/terms).

The extension does not send your files, your working directory, your shell environment, or your full conversation to LawDiver. Whatever the model places in a tool argument is sent, so avoid including privileged, confidential, or personally identifying client information in research queries.

## What is stored locally

Gemini CLI stores the OAuth token for the `lawdiver` server on your machine (`~/.gemini/mcp-oauth-tokens.json`). Remove it by uninstalling the extension and deleting that entry, or by revoking access in your LawDiver account.

## Google

Prompts, tool results, and context you send to Gemini are handled by Google under Google's terms and privacy notices for the Gemini product you use. This extension does not change that.

## Contact

support@lawdiver.com
