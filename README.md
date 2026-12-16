# LawDiver for Gemini CLI

[LawDiver](https://lawdiver.com) caselaw research inside [Gemini CLI](https://github.com/google-gemini/gemini-cli). Search U.S. federal and state court opinions, read full opinion text, retrieve statutes and rules, verify citations, and check good-law status, all through LawDiver's remote [Model Context Protocol](https://modelcontextprotocol.io) server.

This extension is configuration and Markdown only. It contains no executable code, no hooks, and no API keys.

## Install

```bash
gemini extensions install https://github.com/lawdiver/lawdiver-gemini-extension
```

Full setup guide, prompts, and troubleshooting: https://lawdiver.com/connectors/connect-gemini-cli

Restart Gemini CLI, then sign in:

```text
/mcp auth lawdiver
```

A browser opens for LawDiver sign-in (create a free account at https://lawdiver.com if you do not have one). Confirm the connection with `/mcp list`.

Try it:

```text
Using LawDiver, is Chevron v. NRDC still good law?
Search Florida DCA opinions since 2024 on arbitration agreements, then check good-law on the top hits.
Retrieve 42 U.S.C. § 1983 and list recent citing cases in the Eleventh Circuit.
```

## What's included

| Component | Name | Purpose |
|---|---|---|
| MCP server | `lawdiver` | Remote Streamable HTTP server at `https://lawdiver.com/mcp`, OAuth |
| Context | `GEMINI.md` | Research rules: always scope by jurisdiction, never invent citations |
| Skills | `lawdiver-caselaw-research`, `lawdiver-check-citation`, `lawdiver-retrieve-opinion`, `lawdiver-retrieve-statute`, `lawdiver-open-viewer`, `lawdiver-setup` | On-demand workflows |
| Commands | `/lawdiver:research`, `/lawdiver:verify`, `/lawdiver:statute` | Shortcuts for common tasks |
| Subagent | `lawdiver-researcher` | Multi-search research kept out of the main context (preview feature in Gemini CLI) |

### MCP tools

`search_cases`, `retrieve_case`, `get_case`, `get_opinion_text`, `get_good_law`, `goodlaw_check`, `check_citation`, `retrieve_statute`, `get_statute_citing_cases`, `browse_statute`, `list_jurisdictions`, `view_case`, `view_authority`, `search_agency_decisions`

Every tool is read-only. The live catalog is at https://lawdiver.com/mcp/toolspec.json. In Gemini CLI the tools appear as `mcp_lawdiver_<tool>`.

## Commands

```text
/lawdiver:research <issue and jurisdiction>
/lawdiver:verify <one or more citations>
/lawdiver:statute <Bluebook cite, for example 42 U.S.C. § 1983>
```

## Headless environments (API key)

OAuth needs a local browser. On a headless machine, create an API key in your LawDiver account and register it in your own terminal:

```bash
gemini mcp add --scope user --transport http --header "Authorization: Bearer $LAWDIVER_API_KEY" lawdiver https://lawdiver.com/mcp
```

A server named `lawdiver` in your `settings.json` takes precedence over this extension's entry. Never paste a key into a chat.

## Privacy and data handling

- Your prompts stay between you and Gemini. When the model calls a LawDiver tool, the tool arguments (for example a search query, citation, or case ID) are sent to `https://lawdiver.com/mcp` and processed under the [LawDiver Privacy Policy](https://lawdiver.com/privacy) and [Terms of Service](https://lawdiver.com/terms).
- Do not put privileged or confidential client information in a search query.
- The extension itself runs no code, collects no telemetry, and stores no credentials. Gemini CLI stores your OAuth token locally (`~/.gemini/mcp-oauth-tokens.json`).
- Details: [PRIVACY.md](./PRIVACY.md).

## Limits

- LawDiver is a research aid, not a law firm, and nothing it returns is legal advice. Read and verify every authority before relying on it.
- Coverage varies by jurisdiction and court. An empty result is not proof that an authority does not exist.
- `view_case` and `view_authority` open an interactive viewer only in hosts that render MCP Apps. Gemini CLI shows the text summary.

## Security

Report vulnerabilities as described in [SECURITY.md](./SECURITY.md).

## Support

- Extension issues: https://github.com/lawdiver/lawdiver-gemini-extension/issues
- Setup guide: https://lawdiver.com/connectors/connect-gemini-cli
- Account and product: support@lawdiver.com, https://lawdiver.com/connectors

## Trademarks

Gemini and Gemini CLI are trademarks of Google LLC. LawDiver is an independent product and is not affiliated with, sponsored by, or endorsed by Google.

## License

MIT. See [LICENSE](./LICENSE).
