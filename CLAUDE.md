# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Marketing site for BAIT Consult AG (AI business consulting / agentic software development), hosted on GitHub Pages (`b-ai-t.github.io`). There is no build system, package manager, linter, or test suite: the whole site is a single hand-written `index.html` with inline CSS and vanilla JS, deployed by pushing to `main`.

To preview locally, serve the directory statically, e.g. `python -m http.server` and open http://localhost:8000.

`robots.txt` intentionally disallows all crawlers — don't change that unless asked.

## Architecture of `index.html`

Everything lives in one file, in this order: `<style>` (design tokens as CSS custom properties on `:root`, dark theme only) → markup (header, `main` with sections `#services`, `#about`, `#insights`, `#projects`, `#contact`, footer, `<dialog id="impressum-dialog">`) → one `<script>` at the end.

The script has a few cooperating pieces that you must keep in sync when editing content:

- **`CONFIG`** — single source of truth for the scheduling link (`calendlyUrl`), `contactEmail`, and Impressum legal data. These values are injected into the DOM by ID (`calendly-link`, `imp-*`, `year`) at load; don't hard-code them in markup.
- **`I18N` + `setLang()`** — bilingual EN/DE. Every translatable element carries `data-i18n="<key>"`; `setLang` replaces its `innerHTML` with `I18N[key][lang]` (falling back to `en`). Consequences:
  - Any new visible text needs a `data-i18n` key **and** an entry with both `en` and `de` in `I18N`. The English text in the markup is only the pre-JS fallback.
  - Values are inserted as HTML, so entities like `&amp;` are written escaped in the strings.
  - Language choice persists in `localStorage['bait-lang']`; default is derived from `navigator.language`.
- **Projects (`#projects`)** — the only data-driven section. Cards are generated at load from the `PROJECTS` array; `renderProjects()` registers each text field (incl. `org`) as an `I18N` key `projects.<id>.*` and must run before the scroll-reveal observer is set up. Edit the array, not the markup. Client names are deliberately anonymised (generic descriptors, neutral `id`s): do not re-sync from kic.github.io, which still lists real names. The first two entries (garage platform, AI-CAD proof of concept) are own developments written for this site.
- **Contact form** — no backend. Submit builds a `mailto:` to `CONFIG.contactEmail` with a prefilled subject/body. The topic `<select>` options reuse the `services.card*.title` i18n keys.
- **Scroll reveal** — elements with class `reveal` get `in-view` added once via `IntersectionObserver`.
- **Mobile nav** — `#burger-btn` toggles `.open` on `#mobile-panel`.

## Icons

The primary favicon is the inline data-URI SVG in `<head>`; `favicon.ico` (declared with `sizes="32x32"` so modern browsers still prefer the SVG) is the fallback. `apple-touch-icon.png` and `site.webmanifest` (which points at the `android-chrome-*` PNGs) cover home-screen icons. The PNG/ICO set is generated artwork of the BAIT wordmark — if the logo changes, regenerate the set rather than editing one file.
