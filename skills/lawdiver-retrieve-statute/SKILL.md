---
name: lawdiver-retrieve-statute
description: Retrieve U.S. statute, regulation, or court-rule section text from LawDiver by Bluebook citation or authorityKey. Use when the user wants the text of a code or rule section. Not for opinions, and never for guessing statutory language.
---

# Retrieve statute or rule text

1. Call `retrieve_statute` with a Bluebook cite that includes the section (for example `42 U.S.C. § 1983`), or with an `authorityKey`.
2. If the section is missing from the request, ask before calling.
3. Optionally call `get_statute_citing_cases` or `browse_statute` with the `authorityKey`, and `view_authority` for a summary.
4. Some state court rules and constitutions return `unavailable` with an official URL and no body. Do not retry the same cite expecting text. Give the user the URL.
5. On a miss, say the section was not found in LawDiver. Do not guess or reconstruct the text.
