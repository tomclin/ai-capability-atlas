# AI Capability Atlas v1.0

Release date: 2026-07-31

## What changed

- Replaced the public editorial scaffold with complete bilingual chapters for all 55 nodes.
- Added the full 30-second, 3-minute, 15-minute, and deep-dive learning layers to every capability.
- Separated the content canon from rendering: editable Markdown remains the source, while the release builder embeds it for offline use.
- Removed runtime Markdown fetching and all external runtime dependencies.
- Added a bilingual interpretation note to qualify anthropomorphic teaching language.
- Revised chapter analogies to identify where each analogy breaks.
- Revised exercises to state what they cannot prove.
- Corrected relationship validation to match the actual data model.
- Strengthened deterministic semantic search ordering for `hallucination` and `remember`.
- Corrected standalone build replacement handling so the application’s selector helpers compile unchanged.
- Added exhaustive source and release validators.
- Added a one-file standalone release and GitHub Pages upload package.

## Release artifacts

- `AI-Capability-Atlas-v1.0.html`
- `ai-capability-atlas-v1.0-github-pages.zip`
- Editable source in `ai-capability-atlas/`
- `CONTENT-COVERAGE.md`
- `QA-REPORT.md`

## Compatibility

The release uses standard HTML, CSS, and vanilla JavaScript. It has no backend and calls no OpenAI API or other AI service.

## Known verification boundary

The automated browser environment does not permit `file://` navigation. Offline readiness is established through dependency validation plus interactive testing of the exact standalone file over localhost; one direct double-click smoke test remains an owner-environment acceptance step.
