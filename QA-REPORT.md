# QA report

## v1.1

Artifact: `AI-Capability-Atlas-v1.1.html`  
Test date: 2026-12-31  
Verdict: **Passes automated validation and the browser checks listed below. A second AI review pass was applied and its corrections (overclaims, wording, reference titles) are in this build. Most references in the new chapters were checked at summary level, not read in full. No independent human edit yet.**

### Automated validation

| Check | Result |
| --- | --- |
| Canonical nodes | Pass: 60 |
| Nodes with a valid layer | Pass: 60 |
| Poster hotspots | Pass: 62 (57 recalculated for the taller poster, 5 new) |
| Localized chapters | Pass: 120, eight sections each |
| Chapter headings mapped to a reading depth | Pass |
| Links between chapters | Pass: no missing targets |
| Search intents | Pass: 12 |
| Journeys, stacks, comparisons | Pass: 2, 6, 6 |
| Runtime `fetch` calls and external assets | Pass: none |
| Source repair | Pass: rebuild from repaired v1.0 source was byte-identical to the live page |

### Browser checks

A copy of the standalone file was served over localhost.

| Scenario | Result |
| --- | --- |
| All 60 nodes, both languages, four depths | Pass: 2, 5, 6, and 8 sections; relationship graph drawn |
| Five new nodes: title, category, layer label, links | Pass in both languages |
| Capability index | Pass: nine groups, 60 nodes |
| Search for the new concepts, plus `hallucination` and `remember` | Pass: order preserved for both required cases |
| One new node at 375 px width | Pass: no horizontal overflow |
| Console errors | None recorded |

### Not tested in v1.1

- Direct double-click opening, printing, and real phones.
- Screen readers and measured colour contrast.
- Reference links in the 55 earlier chapters. Only the sources cited in the five new chapters were opened.
- Learner comprehension.
- Publication to GitHub Pages.

---

## v1.0 (historical record)

Artifact: `AI-Capability-Atlas-v1.0.html`  
Test date: 2026-07-31  
Verdict: **Release candidate passes automated structure and interactive browser acceptance, with one explicitly unexecuted environment-specific check.**

### Automated validation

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

### Interactive browser acceptance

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

### Offline boundary

The controlled browser rejects navigation to `file://` URLs by policy. Direct double-click execution was therefore **not** recorded as an automated browser pass.

Evidence supporting offline use:

- the standalone file contains all CSS and JavaScript inline;
- the poster and favicon are embedded as data URLs;
- all 110 chapters and the graph data are embedded;
- there are no runtime `fetch` calls;
- there are no external or relative runtime script, stylesheet, or image dependencies;
- the same unchanged file passed the interactive tests above over localhost.

Recommended owner acceptance: double-click `AI-Capability-Atlas-v1.0.html` once on the target Mac and confirm the poster, Search, and 繁中 switch. This is an environment acceptance check, not missing implementation work.

### Not claimed

- External reference links were not exhaustively checked for current availability.
- Learner comprehension was not tested with representative high-school graduate, business, and AI-beginner cohorts.
- GitHub Pages production deployment was not performed in this release run.
