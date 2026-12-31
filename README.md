# AI Capability Atlas

The interactive companion to **The Periodic Table of Your AI Colleague**.

The poster remains the stable map. The atlas adds canonical explanations, four reading depths, bilingual navigation, semantic search, learning paths, and relationship metadata without changing the printed poster.

## Release files

- `../AI-Capability-Atlas-v1.1.html` — the complete standalone artifact. It contains the application, poster, styles, data, and all 120 localized chapters in one file.
- `../AI-Capability-Atlas-v1.0.html` and `../ai-capability-atlas-v1.0-github-pages.zip` — the previous release, kept unchanged. No v1.1 zip has been built.
- This folder — editable source, Markdown content, build scripts, and validation tools.

## v1.1 coverage

- 60 canonical capability and concept routes
- 60 English chapters and 60 Traditional Chinese chapters
- Eight sections per chapter: overview, mental model, purpose, examples, misconceptions, exercise, deep dive, and references
- Four reading depths: 30 seconds, 3 minutes, 15 minutes, and deep dive
- 62 accessible poster hotspots; poster v1.1 adds a Harness Controls band with five tiles
- A `layer` label on every node: model, harness, or you
- Browsing by capability, question, use case, and problem
- Curated concept search, including ordered results for `hallucination` and `remember`
- Two guided journeys, six capability stacks, and six boundary comparisons
- Cross-linked relationship metadata and generated SVG relationship views
- Responsive navigation, keyboard access, print styles, dark/light themes, and on-device progress
- A bilingual interpretation note that distinguishes teaching shorthand from claims about consciousness or human-like understanding

## Use the standalone artifact

Double-click `AI-Capability-Atlas-v1.1.html` to open it in a browser. It has no runtime file dependencies and does not need a local server.

To publish it as a one-file GitHub Pages site:

1. Rename or copy it to `index.html`.
2. Put `index.html` at the repository root.
3. In GitHub, open **Settings → Pages**.
4. Select **Deploy from a branch**, then choose the branch and `/ (root)`.

Hash routes such as `#/capability/memory` work without server redirects.

## Edit and rebuild

The editable source keeps content and presentation separate:

```text
ai-capability-atlas/
├── index.html
├── assets/
│   ├── app.js
│   ├── styles.css
│   ├── favicon.svg
│   └── periodic-table-ai-colleague.png
├── content/
│   ├── en/        # 60 Markdown chapters
│   └── zh-TW/     # 60 Markdown chapters
├── data/
│   ├── atlas.js   # taxonomy, relationships, search, journeys
│   └── content.js # generated embedded chapter data
└── scripts/
    ├── build-release.mjs
    ├── validate.mjs
    └── validate-release.mjs
```

After editing content or data:

```sh
node scripts/build-release.mjs
node scripts/validate.mjs
node scripts/validate-release.mjs
```

Definitions belong in the canonical node or chapter. Search, browse pages, journeys, stacks, and relationship panels link to those sources rather than creating duplicate explanations.

## Privacy and APIs

The site calls no OpenAI API, no AI service, and no backend. Search and chapter rendering run locally. The browser stores only language, theme, reading depth, and voluntary learning-progress marks.

## Release evidence

See `CONTENT-COVERAGE.md`, `QA-REPORT.md`, `RELEASE-NOTES-v1.1.md`, and `RELEASE-NOTES-v1.0.md`.

## Attribution

Concept and framework: Tom Lin. The supplied poster retains its existing attribution. Confirm the desired public license before accepting outside contributions.
