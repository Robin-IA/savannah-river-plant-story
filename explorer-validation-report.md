# Explorer validation report

| | |
|---|---|
| Explorer | Atomic History: The Savannah River Story |
| Live URL | https://internetarchivecanada.github.io/Explorer-Atomic-History-SRS-Story/ |
| Repository | https://github.com/Robin-IA/savannah-river-plant-story |
| Commit | `7933aa120a4610d34d1452ab857d0ff76b735b32` on `explorer-checks` |
| Date | 2026-12-10 |
| Checker versions | explorer-checks 2026.11.14.1, axe-core 4.14.0 |
| Pages checked | `./`, `chapter-1.html`, `timeline.html`, `sources.html`, `glossary.html`, `controversies.html`, `search.html`, `read.html`, `television.html`, `about.html` |

## Summary

| Category | Must fix | Issues filed |
|---|---:|---|
| Accessibility | 0 | — |
| Security | 0 | — |
| Code validity | 0 | — |
| Best practices: missing element | 1 (advisory, does not block) | not filed |

The explorer design checker (`/explorer-design-checker`) was not run this pass;
this run covers only code validity, security and accessibility.

## Findings

| What | Category | Where | Issue |
|---|---|---|---|
| No "Last updated" date/time in the footer HTML | Best practice: missing element (`practice:last-updated`) | `index.html` | not filed |
| No `x-content-type-options` header on the live site | Security advisory (A02:2025 · ASVS V3) | live site | not filed |

Neither item blocks the pass; both are optional. The missing header has no
`<meta>` form and GitHub Pages does not let the owner set custom response
headers, so it stays open unless the explorer moves host.

## Looked at, not failing

**Code validity.** HTML parses clean on every page checked; no duplicate
ids; no JavaScript console errors or failed network requests, apart from
one false-positive flagged by the automated browser check (see below).

**Security.** No secrets in the repository. No sink in this repository
renders untrusted data as markup — the only flagged pattern (`sources.html`,
four rows) is static HTML baked in at build time by the development
repository's `build/build.py`, from source notes the repository owner
authors and merges through reviewed pull requests; every interpolated
field passes through `html.escape()` or Markdown there. No mixed content,
no third-party scripts or CDN resources, no dependencies in this repository
(the files it needs to run are the complete list). Confirmed via direct
HTTP fetch that `books/atomic-history-savannah-river-plant.pdf` serves
correctly (200, `application/pdf`, 12,427,699 bytes) — the automated
check's "request failed" finding for it is headless Chromium's built-in PDF
viewer intercepting the `<iframe>` navigation, not a broken link, the same
false positive cleared in the prior check of this content on 2026-11-09.

**Accessibility.** Full WCAG 2.2 Level A and AA manual checklist completed
(50 items: 30 pass, 20 n/a with reasons, 0 fail). Color contrast in the
banner — flagged by axe as "incomplete" because of the gradient background
it cannot auto-measure — was settled by measurement: the banner text's
`max-width`/`vw` constraints keep it within the gradient's solid-to-near-solid
dark region, confirmed visually and by measuring each element's position as
a fraction of the banner width. Keyboard-tested the PDF iframe's focus
indicator on `read.html` directly: tabbing to it sets `document.activeElement`
to the iframe, `frame-focus.js` adds `.has-focus`, and `style.css` renders a
visible 3px outline — confirmed by screenshot.

## Not decided, for the owners

- **`x-content-type-options` header** (advisory): GitHub Pages cannot set
  custom response headers. Moving host would need a URL change the dev
  repo's README already flags as a live-link-breaking decision outside
  this run's scope.
- **"Last updated" footer note** (best practice, not a WCAG requirement):
  would need a line added to `build/build.py`'s page template (in the dev
  repo) written at build time, e.g.
  `<p>Last updated <time datetime="...">...</time></p>`.

## Could not check

- The live GitHub Pages site's actual HTTP response headers were read from
  a prior run's note (`security-accessibility-checks.md`, 2026-11-09); this
  run did not re-fetch them live.
- No app routes, logins, or non-repository data sources: this is a fully
  static site, so none of that applies.
