# AI Capability Atlas v1.1 — Harness update

Build date: 2026-12-31
Status: built, validated locally, and published 2026-12-31.

## What changed

- Added a ninth category, **Harness Controls**, with five new bilingual nodes: Model and Harness, Prompt Injection, Defaults, Revocation, and Skills. Poster v1.1 adds them as a new band; the rest of the poster is pixel-identical to v1.0 apart from one legend row and the version number.
- Added a `layer` field (`model`, `harness`, `you`) to all 60 nodes, shown as a small label in the node metadata panel. There is no layer filter yet.
- Added relationship links from existing nodes to the new ones, four search intents, and Chinese labels for the new question and problem routes.
- Revised 11 existing chapters in both languages (agents, delegation, actions, services, accountability, memory, personalization, privacy, connectors, messages, safety): standing agents, prompt injection, where memory is viewed and deleted, MCP, and other people's data.
- Footer credit now reads "Built with AI tools (Claude Code & Codex)".
- Replaced an outdated sentence on the capability index that said most nodes still awaited full chapters.

## Source repair

The live v1.0 site carried manual edits that the source did not. They are now in source: the “Keep exploring” links and their styles, the footer credit line, and the revised Chinese purpose heading in the four limitation chapters together with its reading-depth entry. Before any v1.1 change, a rebuild from the repaired source was byte-identical to the live page.

## Validation changes

- Every node must declare a known `layer`.
- Every chapter heading must have a reading depth in `app.js`.
- Limitation chapters must use the limitation heading in Traditional Chinese.
- Links between chapters must resolve to existing nodes.

## Unchanged

The two journeys, six stacks, and six comparisons are unchanged. `AI-Capability-Atlas-v1.0.html` and the v1.0 zip remain in place. No v1.1 zip was built.

## Known boundary

See `QA-REPORT.md` for what was and was not tested.
