# LawDiver tool map

Server `lawdiver` at `https://lawdiver.com/mcp`. In Gemini CLI each tool is exposed as `mcp_lawdiver_<tool>`. The live catalog is at https://lawdiver.com/mcp/toolspec.json.

| Tool | Call when |
|---|---|
| `search_cases` | Topic, doctrine, or fact-pattern search (`jurisdiction` required) |
| `retrieve_case` | Resolve a citation or name to metadata and `caseId` |
| `get_case` | Metadata for a known `caseId` |
| `get_opinion_text` | Full body; paginate with `offset` / `nextOffset` (`maxChars` up to 250000) |
| `get_good_law` | Good-law status for one case |
| `goodlaw_check` | Citing cases and treatment (`limit` 10/50/100/unlimited; `order` recent/negative) |
| `check_citation` | Batch-verify case, statute, or specialty cites (max 50) |
| `retrieve_statute` | Section text by Bluebook cite or `authorityKey` |
| `get_statute_citing_cases` | Cases citing a statute (`authorityKey`) |
| `browse_statute` | Neighbouring sections and breadcrumbs |
| `list_jurisdictions` | Published jurisdiction codes |
| `view_case` | Case summary with good-law and citing cases (rich viewer in MCP Apps hosts) |
| `view_authority` | Statute, regulation, rule, or constitution summary (rich viewer in MCP Apps hosts) |
| `search_agency_decisions` | Immigration agency decisions and guidance |

## Boolean connectors (`searchType: "boolean"`)

`AND`, `&`, `OR`, `NOT`, `BUT NOT`, `%`, `"phrase"`, `!`, `*`, `/s` (about 25 words), `/p` (about 80 words), `w/N`. `NOT`, `BUT NOT`, and `%` are one exclusion family. `keyword` is an alias for `boolean`.

## Jurisdiction object

```json
{ "type": "one_state", "state": "FL" }
{ "type": "federal_circuit", "circuit": "11" }
{ "type": "us_supreme_court" }
{ "type": "all_federal" }
{ "type": "all_states_and_federal" }
```

`type` values: `all_states`, `all_states_and_federal`, `all_federal`, `one_state`, `one_state_plus_federal`, `federal_circuit`, `federal_district`, `us_supreme_court`.

## Citation statuses

Case statuses may be `overruled`, `overruled_in_part`, `reversed`, `reversed_in_part`, `superseded`, `abrogated`, and vacated variants. `reversed` means reversed on appeal; `overruled` means a later court rejected the precedent. `not adverse` means no treatment was recorded.
