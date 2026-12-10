# Security and accessibility checks

**Status: passing.** All three checks passed on 2026-12-10 at commit `7933aa120a`. Nothing is open. Advisory items below are optional.

> The checkout had uncommitted changes when this ran, so it describes a working tree, not a commit.

| | |
|---|---|
| Explorer | https://github.com/Robin-IA/savannah-river-plant-story |
| Commit | `7933aa120a` on `explorer-checks` |
| Date | 2026-12-10 |
| Pages checked | `./`, `chapter-1.html`, `timeline.html`, `sources.html`, `glossary.html`, `controversies.html`, `search.html`, `read.html`, `television.html`, `about.html` |
| Served from | repository root, served locally |
| Live site (headers) | https://internetarchivecanada.github.io/Explorer-Atomic-History-SRS-Story/ |
| Standard | WCAG 2.2 Level AA |
| Security references | OWASP Top 10:2025 and ASVS 5.0.0 |
| Tools | axe-core 4.14.0, html5lib, ruff, bandit, pip-audit, headless Chromium |
| Reviewed by | Claude (claude-sonnet-5) via the explorer-checks skill |
| Skill version | 2026.11.14.1 |

## Summary

| Check | Result | Must fix | Needs review | Advisory |
|---|---|---:|---:|---:|
| Code validity | Pass | 0 | 0 | 1 |
| Code security | Pass | 0 | 0 | 1 |
| Accessibility (WCAG 2.2 AA) | Pass | 0 | 0 | 0 |

## Standards met

Checked December 10, 2026 at commit `7933aa120a`, on the pages listed above:

- **WCAG 2.2 Level AA**: every Level A and AA success criterion, by automated tests and a manual review of each criterion (checklists under each check below).
- **WCAG 2.1 Level AA** and **WCAG 2.0 Level AA**, which WCAG 2.2 includes. 4.1.1 Parsing, dropped from 2.2 but still in 2.0 and 2.1, is covered by the code validity check (no HTML parse errors, no duplicate ids).
- These are the web content requirements of **Section 508** (US federal; WCAG 2.0 AA) and **EN 301 549** clause 9 (WCAG 2.1 AA).
- Security was checked against the OWASP Top 10:2025 risks and ASVS 5.0.0 chapters that apply to an explorer; each finding and checklist item names its category. That is not an ASVS verification at any level.

## What a pass means

Each check combines automated tools with a review of the code and pages against a written checklist. A pass means neither found anything open on the date and commit above. The standards are met as far as those checks can establish: it is a self-assessment, not third-party certification. Automated testing finds a minority of accessibility barriers. Testing with people who use assistive technology is still worth doing, and a change to the explorer needs a re-run.

## Code validity

No open items.

<details><summary>Cleared on review (1)</summary>

| Id | Item | Where | Why cleared |
|---|---|---|---|
| `V-17114f` | Request failed (net::ERR_ABORTED): /books/atomic-history-savannah-river-plant.pdf | `/read.html` | Not a broken path: books/atomic-history-savannah-river-plant.pdf is tracked and served (verified via direct HTTP fetch: 200, Content-Type application/pdf, Content-Length 12427699). read.html shows it in an <iframe>; headless Chromium's built-in PDF viewer takes over that subframe navigation and the  |

</details>

## Code security

No open items.

<details><summary>Manual checklist (6 pass, 0 fail, 14 n/a)</summary>

| Item | Result | Note |
|---|---|---|
| No secrets | pass | Searched every tracked file for credential/token/key patterns; only match is the word "secret" in the narrative text (chapter-3-4.html, index.html). The only address in the repo is the Feedback mailto: link. |
| Untrusted data is escaped | pass | No archive.org or Wayback data reaches the page at view time; this repo has no runtime fetch of external data at all. Build-time values (in the dev repo) go through html.escape() or markdown. search.js and timeline.js (the only two scripts that touch the DOM beyond toggling classes) build results an |
| URLs from data are safe | pass | search.js builds only '#'+id, 'timeline.html#ev-'+number and 'sources.html?q='+encodeURIComponent(query) — no data-built href/src in this repo. The dev repo's build.py (check_links(), not in this repo) refuses any href/src at build time that is not http(s), mailto:, an anchor or one of the explorer' |
| Harvested data is validated | n/a | This repository is generated output with no build step and nothing harvested at runtime; validation happens in the generator, build/build.py in Robin-IA/savannah-river-plant-explorer-dev, via check_links() as above. |
| Third-party code is pinned | n/a | No CDN or third-party scripts; app.js, search.js, timeline.js and frame-focus.js are the only scripts, all served from this repo. |
| No mixed content | pass | Checked every *.html for href="http://" and any src= pointing off-origin: none. http: appears only in outbound citation links (plain text, not loaded by the page). A Content-Security-Policy meta (default-src 'self'; script-src 'self'; style-src 'self'; img-src 'self'; object-src 'none'; base-uri 'no |
| Dependencies are pinned and maintained | n/a | No requirements.txt, package.json or CI workflow in this repo (those live in the dev repo, which builds the pages this repo serves). |
| Dependencies have no known vulnerabilities | n/a | No dependencies in this repo. |
| Third parties a visitor's browser contacts | pass | None: images, CSS and JS are all served from this repo; archive.org/web.archive.org only appear as plain <a href> citation links the visitor chooses to follow. |
| What Pages publishes | pass | Repository is public by design. The served folder now holds only what the published site needs (pages, scripts, styles, img/, data/, books/) — the story's research notes, build scripts and check reports were moved out to the dev repo in this same change, so Pages no longer serves content/ or build/  |
| Server input is validated | n/a | Static site, no server. |
| Configuration is safe to serve | n/a | Static site. |
| Errors are handled and do not leak | n/a | Static site; search is a substring filter in the browser with no query syntax. |
| Commands built from data | n/a | No subprocess calls in this repo. |
| Who can write | n/a | No contributions accepted by this repo; it is generated output, not edited by hand. |
| Fetches of submitted URLs | n/a | No contributions. |
| Scope of writes | n/a | No uploads. |
| Limits | n/a | No queue. |
| Model output is untrusted | n/a | No AI component at runtime; the story was drafted with Claude and is static, reviewed text. |
| Models are pinned | n/a | No models. |

</details>

<details><summary>Cleared on review (4)</summary>

| Id | Item | Where | Why cleared |
|---|---|---|---|
| `S-d1a00b` | String rendered as markup or code (html) | `sources.html:218` | Not a script sink: sources.html is static HTML written at build time by build/build.py (in the development repo, Robin-IA/savannah-river-plant-explorer-dev) and no script in this repo writes markup at runtime (app.js only sets row.hidden and count.textContent). The flagged rows come from the hand-wr |
| `S-f296f3` | String rendered as markup or code (html) | `sources.html:227` | Same as S-d1a00b: static, build-time markup from build.py, escaped fields, owner-authored content only. |
| `S-b18eba` | String rendered as markup or code (html) | `sources.html:245` | Same as S-d1a00b: static, build-time markup from build.py, escaped fields, owner-authored content only. |
| `S-1cd70a` | String rendered as markup or code (html) | `sources.html:257` | Same as S-d1a00b: static, build-time markup from build.py, escaped fields, owner-authored content only. |

</details>

## Accessibility (WCAG 2.2 AA)

No open items.

<details><summary>Manual checklist (33 pass, 0 fail, 20 n/a)</summary>

| Item | Result | Note |
|---|---|---|
| 1.1.1 Non-text content | pass | Logos have alt naming their destination; the banner map is decorative (alt="") and the same map appears in the story with full alt text; the holder chart has a title and a visually hidden data table; timeline marks are links whose accessible names give date, event and holder, with the same events re |
| 1.3.1 Info and relationships | pass | h1 in the banner, then h2/h3 in order; legends are lists; sources and reactor tables use th scope; filters are a fieldset with legend; timeline filters are a labelled group of toggle buttons. |
| 1.3.2 Meaningful sequence | pass | DOM order is header, intro, contents, article; no grid/flex reordering. |
| 1.4.1 Use of color | pass | Holder tags carry text, not just color; timeline marks differ in shape (circle, square, diamond, triangle, ring) as well as color; story citations are underlined. |
| 1.4.11 Non-text contrast | pass | Input borders #8a8a8a on white (3.5:1); focus ring 3px #4b64ff on every background checked. |
| 1.4.4 Resize text / 1.4.12 Text spacing | pass | At 320px (mobile emulation) no horizontal scroll introduced on read.html, sources.html or timeline.html. |
| 1.4.10 Reflow | pass | At 320px wide the page scrolls vertically only; the sources table and timeline SVG scroll independently within their own containers, reachable from the keyboard. |
| 1.4.3 Contrast (minimum) | pass | Settled the axe 'incomplete' color-contrast findings by measurement; see resolutions above (A-6c64c1 and the pages grouped with it). |
| 2.4.4 Link purpose | pass | Citation links read as holder tag plus title (e.g. 'WB: SRS at Fifty ch. 7'); chapter cards and the chapter list link with the chapter's full title; Previous/Next name the chapter they lead to. |
| 2.4.6 Headings and labels | pass | Each page has one h1 in the banner; chapter pages use h2 for sections; Chapter and Search labels are visible text on sources.html. |
| 3.1.1 Language of page | pass | lang="en" present on the pages checked; content is English. |
| 2.1.1 Keyboard | pass | Native links, buttons, checkboxes, select and inputs only. Timeline marks are SVG links in the tab order; holder filters are buttons. No clickable div/span. |
| 2.1.2 No keyboard trap | pass | No widget holds focus; tabbed through the PDF iframe on read.html without getting stuck (Shift+Tab leaves it). |
| 2.4.1 Bypass blocks | pass | Skip link to #main on every page checked; header, nav, main and footer landmarks present. |
| 2.4.3 Focus order | pass | Tab order follows reading order; filtering does not move focus. |
| 2.4.7 Focus visible | pass | Every link, button and summary shows the 3px #4b64ff :focus-visible outline; the PDF frame gets it via frame-focus.js, keyboard-verified this run (see A-bf27cf resolution). |
| 2.4.11 Focus not obscured | pass | No sticky header; nothing covers the focused element on the pages checked. |
| 2.5.8 Target size | pass | Checkboxes sit inside labels whose whole text is the clickable target, comfortably over 24x24px and spaced apart. |
| 1.4.13 Content on hover or focus | n/a | No hover/focus tooltips or popups in this version of the site (the timeline's labels are static text, not hover-triggered). |
| 2.2.2 Pause, stop, hide | n/a | Nothing moves or auto-updates. |
| 3.2.2 On input | pass | Filters and search update results in place; submitting search scrolls to the results panel on explicit submit only. |
| 3.3.2 Labels or instructions | pass | The 'Held in' legend and the Chapter/Search labels are visible text, not placeholders. |
| 4.1.2 Name, role, value | pass | Timeline filters are buttons with aria-pressed following their state; chapter menu uses native details/summary; nav uses aria-current="page"; filtered-out marks leave the tab order. |
| 4.1.3 Status messages | pass | Sources count and the home page's search result count are role="status" with aria-live="polite"; typing in search does not move focus. |
| 1.2.2 Captions | n/a | No video with speech hosted by this site; television.html links out to the TV News Archive's own player. |
| 1.2.1 Audio-only transcript | n/a | No audio-only media. |
| 1.2.3 / 1.2.5 Audio description | n/a | No video hosted by this site. |
| 1.2.4 Captions (live) | n/a | No live media. |
| 1.4.2 Audio control | n/a | Nothing plays sound. |
| 1.3.3 Sensory characteristics | pass | Instructions reference labels and link text, not shape/color/position alone. |
| 1.3.4 Orientation | pass | Fluid layout, no orientation lock; reflow already checked at 320px. |
| 1.3.5 Identify input purpose | n/a | No fields asking for the visitor's own details. |
| 1.4.5 Images of text | pass | All text is real text; images are photos, maps and logos, each with appropriate alt. |
| 2.1.4 Character key shortcuts | n/a | No single-key shortcuts. |
| 2.2.1 Timing adjustable | n/a | No time limits. |
| 2.3.1 Three flashes | n/a | Nothing flashes. |
| 2.4.2 Page titled | pass | Each page's <title> names the page and the site, e.g. 'Ebook Download · Atomic History: The Savannah River Story'. |
| 2.4.5 Multiple ways | pass | Top nav, the home page's chapter cards, and site search all reach every page. |
| 2.5.1 Pointer gestures | n/a | No multipoint/path gestures. |
| 2.5.2 Pointer cancellation | pass | All actions are standard link/button clicks firing on click, not press. |
| 2.5.3 Label in name | pass | Button/link accessible names start with their visible text (e.g. 'Download the EPUB', 'Start reading: Chapter 1'). |
| 2.5.4 Motion actuation | n/a | Nothing triggered by device motion. |
| 2.5.7 Dragging movements | n/a | No drag interactions. |
| 3.1.2 Language of parts | n/a | No foreign-language passages; quoted sources are in English. |
| 3.2.1 On focus | pass | Focusing a control never navigates or changes the page by itself. |
| 3.2.3 Consistent navigation | pass | Same top nav, in the same order, on every page checked. |
| 3.2.4 Consistent identification | pass | Holder tags (DL/WB/IA/TV/OL/EXT) and nav labels are named identically across pages. |
| 3.2.6 Consistent help | pass | Feedback/collaborate links sit in the same About/footer location on every page. |
| 3.3.1 Error identification | n/a | No form submits that can error; search with no results states 'No results' in text (role=status), not by color. |
| 3.3.3 Error suggestion | n/a | No inputs with validation errors. |
| 3.3.4 Error prevention | n/a | Read-only explorer, no submissions that commit the visitor to anything. |
| 3.3.7 Redundant entry | n/a | No multi-step process. |
| 3.3.8 Accessible authentication | n/a | No sign-in. |

</details>

<details><summary>Cleared on review (11)</summary>

| Id | Item | Where | Why cleared |
|---|---|---|---|
| `A-6c64c1` | Elements must meet minimum color contrast ratio thresholds | `/ color-contrast` | Measured 2026-12-10 on index.html: h1, .lede and the search label's max-width/vw clamps (style.css) keep this text within the banner gradient's solid-to-88%-opacity dark-navy region (.banner-veil stops at 0-34% solid var(--night), 34-48% to rgba(12,31,46,.88)); confirmed by screenshot and by measuri |
| `A-1ac6d2` | Elements must meet minimum color contrast ratio thresholds | `/chapter-1.html color-contrast` | Same banner/gradient component as A-6c64c1; chapter-1.html uses the same head()-generated markup and style.css rules. |
| `A-fcf340` | Elements must meet minimum color contrast ratio thresholds | `/timeline.html color-contrast` | Same banner/gradient component as A-6c64c1. |
| `A-2d464c` | Elements must meet minimum color contrast ratio thresholds | `/sources.html color-contrast` | Same banner/gradient component as A-6c64c1. |
| `A-9a4ed8` | Elements must meet minimum color contrast ratio thresholds | `/glossary.html color-contrast` | Same banner/gradient component as A-6c64c1. |
| `A-8cf8fd` | Elements must meet minimum color contrast ratio thresholds | `/controversies.html color-contrast` | Same banner/gradient component as A-6c64c1. |
| `A-693f1d` | Elements must meet minimum color contrast ratio thresholds | `/search.html color-contrast` | Same banner/gradient component as A-6c64c1; the .search label text (#f1ede6) sits in the same solid-dark region. |
| `A-5e3201` | Elements must meet minimum color contrast ratio thresholds | `/read.html color-contrast` | Same banner/gradient component as A-6c64c1. |
| `A-bf27cf` | Focused elements look the same as unfocused ones | `/read.html` | Keyboard-tested in the browser 2026-12-10: tabbing to the PDF iframe on read.html sets document.activeElement to the iframe and frame-focus.js toggles class has-focus on it (confirmed via a JS check of document.activeElement.className immediately after 15 Tab presses), which style.css (.pdf-frame.ha |
| `A-5f06b7` | Elements must meet minimum color contrast ratio thresholds | `/television.html color-contrast` | Same banner/gradient component as A-6c64c1. |
| `A-2c8611` | Elements must meet minimum color contrast ratio thresholds | `/about.html color-contrast` | Same banner/gradient component as A-6c64c1. |

</details>

## Advisory (2)

Optional. These items never block a pass.

| Id | Check | Item | Where | Reference | Suggestion |
|---|---|---|---|---|---|
| `V-79f52b` | validity | No "Last updated" date and time in the footer's HTML | `index.html` |  | Write the line into the footer at build time, not by script, so it shows even if JavaScript fails: <p>Last updated <time datetime="2026-11-14T11:51-05:00">November 14, 2026, 11:51 AM EST</time></p>. Explorers are rebuilt as data arrives, so readers need to know how fresh the counts are. A best pract |
| `S-cf7b89` | security | No x-content-type-options header | `https://internetarchivecanada.github.io/Explorer-Atomic-History-SRS-Story/` | A02:2025 · ASVS V3 | Set it; it stops browsers guessing content types. It has no <meta> form, so on a host that cannot set headers (GitHub Pages) it stays open; the explorer's owners decide whether that matters enough to change host. |

<!-- explorer-checks:state {"passing": true, "date": "2026-12-10", "commit": "7933aa120a4610d34d1452ab857d0ff76b735b32", "open": [], "titles": {}} -->
