# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This repository is a single self-contained static HTML file, `index.html`, implementing "Literaturrecherche" — a German-language academic literature search UI that queries three external services from the browser: GBV/K10plus (via the Wikoscope/LUKIDA API), OpenAlex, and (as external deep-links only) JSTOR/BASE. There is no build system, package manager, server, or test suite — all HTML, CSS, and JavaScript live inline in `index.html`.

## Development Workflow

- There is nothing to install or build. Open `index.html` directly in a browser, or serve the directory with any static file server (e.g. `python3 -m http.server`) to avoid `file://` CORS restrictions when calling the APIs.
- There is no linter, formatter, or test runner configured. Verify changes manually in a browser: perform a search on both tabs, page through results, toggle advanced search fields, and expand an abstract.
- Since everything is one file, keep the existing top-level structure when editing: `<style>` block, then body markup, then a single `<script>` block. Search comments like `// ── Section Name ──` mark logical sections in the script.

## Architecture

The page has two independent search tabs sharing one search box and layout, switched via `switchTab('bib' | 'artikel')` and tracked in the `activeTab` global:

1. **Bücher & Bestände (bib tab)** — searches the GBV/K10plus catalog through Wikoscope's internal "LUKIDA" API.
   - `buildQuery()` assembles a LUKIDA query string from the free-text field plus advanced fields (author/title/subject/series/year range) using field-qualified syntax like `author("...")`, `year:[von TO bis]`.
   - `lukidaSearch()` POSTs to `API` (`https://lukidaapi.gbv.de/4/user/search`) with a hardcoded JWT in `TOKEN`. If the API responds with `apitokenmissing`, `refreshToken()` re-scrapes a fresh token by fetching Wikoscope's HTML, finding its bundled JS asset, and regex-matching a JWT out of it — this is a fragile scraping fallback, not a stable auth flow.
   - Result records arrive as nested `bibliographic.groupitems` objects; `extractRecord()` / `groupText()` pull fields out by matching group labels (title, author, series, ISBN, abstract, etc.) case-insensitively against multiple possible label spellings (German/English). `onlineLinks()` collects any inline full-text links.
   - Pagination is offset-based (`currentStart`, fixed `LIMIT = 20`).

2. **Aufsätze & Artikel (artikel tab)** — searches OpenAlex's public works API directly (no auth).
   - `openAlexSearch()` calls `https://api.openalex.org/works` with `search`, `per-page`, `page`, `select`, and optional `sort` params.
   - `reconstructAbstract()` rebuilds plain text from OpenAlex's inverted-index abstract format.
   - JSTOR-hosted works are detected heuristically by DOI prefix `10.2307`, producing a derived `jstor.org/stable/...` link and badge — OpenAlex is not JSTOR-authenticated, this is inference from DOI namespace only.
   - This tab also exposes an always-visible "JSTOR / BASE" bar (`openJstor()`, `openBase()`) that just opens external search URLs with the current query term — these are not API integrations, just deep-links.
   - Pagination is page-number based (`oaPage`, `OA_LIMIT = 20`), capped at OpenAlex's 200-page limit.

Both tabs funnel through a shared dispatcher `doSearch()` → `doLukidaSearch()` / `doOaSearch()` based on `activeTab`, and both render into the same `#resultsList`/`#pagination`/`#statusBar`/`#emptyState` DOM elements via tab-specific render functions (`renderRecords()` vs `renderOaRecords()`). Keep this parallel structure (state vars, search fn, extract/render fn, result-display fn) in sync if adding a third source or modifying one tab's behavior that should also apply to the other.

All user-supplied and API-supplied text is escaped via `esc()` before insertion into HTML — preserve this when adding any new rendering code to avoid XSS.
