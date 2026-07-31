# QA report

Artifact: `AI-Capability-Atlas-v1.0.html`  
Test date: 2026-07-31  
Verdict: **Release candidate passes automated structure and interactive browser acceptance, with one explicitly unexecuted environment-specific check.**

## Automated validation

| Check | Result |
| --- | --- |
| Canonical nodes | Pass: 55 |
| Poster hotspots | Pass: 57 |
| Localized chapters | Pass: 110 |
| Required sections | Pass: eight substantive sections in every chapter |
| Relationship targets | Pass: no unresolved canonical slugs |
| Search intents | Pass: eight |
| Learning journeys | Pass: two |
| Capability stacks | Pass: six |
| Boundary comparisons | Pass: six |
| Duplicate HTML IDs | Pass: none |
| Runtime `fetch` calls | Pass: none |
| External runtime scripts, styles, or images | Pass: none |
| Public placeholder copy | Pass: none |
| JavaScript syntax | Pass |

## Interactive browser acceptance

The exact standalone HTML release was served unchanged over localhost for controlled browser testing.

| Scenario | Result |
| --- | --- |
| English 30-second routes | Pass: 55 of 55 |
| English 3-minute routes | Pass: 55 of 55 |
| English 15-minute routes | Pass: 55 of 55 |
| English deep-dive routes | Pass: 55 of 55 |
| Traditional Chinese 3-minute routes | Pass: 55 of 55 |
| Traditional Chinese 15-minute routes | Pass: 55 of 55 |
| Traditional Chinese deep-dive routes | Pass: 55 of 55 |
| `hallucination` semantic results | Pass: Knowledge, Reasoning, Verification, RAG |
| `remember` semantic results | Pass: Memory, Context Window, RAG, Storage |
| Learning page composition | Pass: two journeys, six stacks, six comparisons |
| Light/dark theme | Pass |
| Mark understood / progress state | Pass |
| 390 × 844 responsive layout | Pass: compact header and accessible mobile menu |
| Mobile menu destinations | Pass: poster, learning paths, capabilities, questions, use cases, problems |

Traditional Chinese 30-second content is sourced from the same 55 verified localized chapter records; the full localized 3-, 15-minute, and deep-dive route sweeps exercised every route and language switch.

## Offline boundary

The controlled browser rejects navigation to `file://` URLs by policy. Direct double-click execution was therefore **not** recorded as an automated browser pass.

Evidence supporting offline use:

- the standalone file contains all CSS and JavaScript inline;
- the poster and favicon are embedded as data URLs;
- all 110 chapters and the graph data are embedded;
- there are no runtime `fetch` calls;
- there are no external or relative runtime script, stylesheet, or image dependencies;
- the same unchanged file passed the interactive tests above over localhost.

Recommended owner acceptance: double-click `AI-Capability-Atlas-v1.0.html` once on the target Mac and confirm the poster, Search, and 繁中 switch. This is an environment acceptance check, not missing implementation work.

## Not claimed

- External reference links were not exhaustively checked for current availability.
- Learner comprehension was not tested with representative high-school graduate, business, and AI-beginner cohorts.
- GitHub Pages production deployment was not performed in this release run.
