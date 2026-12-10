# Atomic History: The Savannah River Story

**Live explorer: [internetarchivecanada.github.io/Explorer-Atomic-History-SRS-Story](https://internetarchivecanada.github.io/Explorer-Atomic-History-SRS-Story/)**

**A history of the Savannah River Plant in South Carolina, from 1950 to a
site still cleaning up its past and gearing up for new weapons work, told
from government resources held in Democracy's Library, the Wayback Machine
and Internet Archive collections, with every source labeled by where it is
held.**

This repository holds only what the published site needs to run: the pages,
scripts, styles, images and the two ebooks. It is generated output, not
edited by hand — see **Development**, below.

## What it does

Six pages, under a banner with the Internet Archive and Democracy's Library
logos:

- **Home** (`index.html`): the four chapters, each with its sections and
  source count; a search box that finds passages in all four chapters,
  events on the timeline and matching sources; and a panel charting where
  each chapter's sources are held.
- **Chapters 1–4** (`chapter-1.html` to `chapter-4.html`, with each section
  on its own page, such as `chapter-1-2.html`, linked by Previous and Next):
  the history, with a tag on every citation: **DL** Democracy's Library,
  **WB** the Wayback Machine, **IA** the Internet Archive outside Democracy's
  Library, **OL** a book cataloged in Open Library,
  **EXT** held elsewhere. Each tag links to its source. Chapter 1 covers
  building the plant (1950–1969), Chapter 2 the reactors under scrutiny
  (1970–1992), Chapter 3 the years after bomb making (1992–2020) and
  Chapter 4 what is happening now (2020 to today), including the
  controversies of each period. Every chapter has a *Living with the Plant*
  section on jobs, charity and the towns around the site, and an *SRS and
  Ecology* section on the land and wildlife.
- **Timeline** (`timeline.html`): 69 events from the story in five lanes
  (land and people, production, environment and science, oversight and law,
  cleanup and legacy), the working lives of the five production reactors, and
  labeled milestones. Each mark's shape and color say where its source is
  held, and the marks can be filtered by holder. The same events follow as a
  list, by chapter.
- **Sources** (`sources.html`, linked from About as the bibliography, not in
  the menu): all 466 sources behind the story, filterable
  by where they are held, by chapter and by word. The filters are kept in the
  URL, for example `sources.html?tag=WB&chapter=3&q=DWPF`.
- **Glossary** (`glossary.html`): the technical words, agencies and places in
  the story.
- **Controversies** (`controversies.html`): the arguments over the plant,
  each linked to the story, and the places where the sources disagree.
- **Search** (`search.html`, in the menu on every page): search the story,
  the timeline and the sources, from `data/passages.json`, `data/sources.json`
  and `data/timeline.json`.
- **Ebook Download** (`read.html`, in the menu on every page): all four
  chapters as one ebook, with images and citations, in two formats. The EPUB
  (`books/atomic-history-savannah-river-plant.epub`) reflows to fit any screen and
  adds the glossary and an index. The PDF
  (`books/atomic-history-savannah-river-plant.pdf`) keeps the printed page layout,
  is tagged for screen readers, has a bookmark outline and is also shown in
  the browser's own PDF viewer.
- **On Television** (`television.html`): broadcasts about the plant in the
  Internet Archive's TV News Archive, by chapter, each opening at the moment
  the plant comes up.
- **About** (`about.html`): the project, where the sources are held, images
  and how it was built.

**Facts:**

- **Source of materials:** archive.org items (Democracy's Library and
  others), Wayback Machine captures, and a few outside
  holders. Wherever an outside page has a working Wayback capture, the
  capture is cited instead of the live page.
- **Years covered:** 1950 to 2026.
- **Size:** 466 sources: 68 DL, 259 WB, 121 IA, 15 TV, 3 OL, 0 EXT. Counted
  November 8, 2026.

## Running it locally

Every page reads completely without its scripts. To preview:

```bash
python3 -m http.server 8000
```

then open http://localhost:8000/.

## Published from

Published with GitHub Pages from the `main` branch, root folder. The same
build goes to this repository and to
[`internetarchivecanada/Explorer-Atomic-History-SRS-Story`](https://github.com/internetarchivecanada/Explorer-Atomic-History-SRS-Story),
whose Pages site is the canonical, linked-to URL above.

## Development

This is generated output, not edited by hand. The story, sources, build
scripts and research notes live in the development repository,
[`Robin-IA/savannah-river-plant-explorer-dev`](https://github.com/Robin-IA/savannah-river-plant-explorer-dev) —
open an issue or pull request there to suggest a change, report a source
problem, or collaborate. That repository's README has the full build and
research process.

### Who built it

Robin Fay, Project Manager, Digital Collections, Democracy's Library, with
[Claude Code](https://claude.com/claude-code) (Claude Opus 5.5), in November
2026. Robin chose the story and how sources are labeled; Claude did the
searching, drafted the story and wrote the code.

Feedback on the story itself? Email info@archive.org with the subject
*Democracy's Library Explorer*. Want to collaborate on the project, or have
a question about the code? Open an issue at
[`Robin-IA/savannah-river-plant-explorer-dev`](https://github.com/Robin-IA/savannah-river-plant-explorer-dev) —
Robin Fay maintains it.
