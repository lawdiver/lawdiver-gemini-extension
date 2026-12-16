# Security Policy

## Supported versions

Only the latest release on the default branch is supported.

## Reporting a vulnerability

Please do not open a public issue for security problems.

- Use GitHub's private vulnerability reporting: https://github.com/lawdiver/lawdiver-gemini-extension/security/advisories/new
- Or email support@lawdiver.com with "SECURITY" in the subject, a description, reproduction steps, and the affected version.

We aim to acknowledge reports within 3 business days and to ship a fix or mitigation for confirmed issues promptly.

## Scope

In scope: this repository's manifest, context file, skills, commands, and subagent definition (for example prompt-injection exposure, over-broad tool grants, or misleading instructions).

Out of scope: vulnerabilities in the LawDiver service itself or in Gemini CLI. Report LawDiver service issues to the same contacts above, and Gemini CLI issues to Google through its own channels.

## Design notes

- The extension ships no executable code, no hooks, and no secrets.
- The only network endpoint it configures is `https://lawdiver.com/mcp` over HTTPS with OAuth.
- The subagent is limited to `mcp_lawdiver_*` tools and has no shell or file access.
- Every LawDiver tool is read-only.
