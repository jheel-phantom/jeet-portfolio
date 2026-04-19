# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Single-page static portfolio site for Jeet Rathod (Creative Content Strategist). Two files only: `portfolio.html` and `style.css`. No build system, no package manager, no tests. Inline JS lives at the bottom of `portfolio.html`.

## Running locally

Open `portfolio.html` directly in a browser, or serve the directory with any static server (e.g. `python -m http.server`). Fonts load from Google Fonts CDN — the site needs network access to render typography correctly.

## Architecture

**Page sections** (in order in `portfolio.html`): `nav` → `hero` → `about` → `experience` (brand card grid) → `skills` → `contact` → `footer`. Nav links hash to section IDs; the inline script at the bottom of the HTML drives (1) active-link highlighting on scroll, (2) a `nav--scrolled` class toggle past 60px, and (3) staggered `.visible` class application to `.brand-card` elements via IntersectionObserver.

**Styling system** (`style.css`): design tokens are CSS custom properties declared on `:root` — colors (`--bg-*`, `--accent-*`, `--text-*`), typography (`--font-display: Syne`, `--font-body: DM Sans`), spacing (`--section-gap`, `--container-max: 1140px`), and motion (`--ease`, `--duration`). Prefer editing these variables over hardcoding values. Class naming follows BEM-ish conventions (`.brand-card__name`, `.hero__title`, `.nav--scrolled`).

**Visual motifs:** dark theme with neon blue/purple/cyan accents, glowing `.orb` elements, SVG noise overlay on `body` and `.noise-overlay`, gradient text via `.gradient-text`, and a CSS-only marquee ticker (`.skills__ticker` — duplicate content inside `.ticker__inner` for the seamless loop).

## Editing notes

- When adding a brand to the experience grid, duplicate an existing `.brand-card` block in `portfolio.html`; add `brand-card--featured` for emphasis. The IntersectionObserver picks up new cards automatically.
- When adding a nav section, give the `<section>` an `id` — the scroll-spy script queries `section[id]` and matches against `.nav__links a[href="#..."]`.
- Section numbering (`01`, `02`, ...) in `.section-label__num` is manual; renumber if reordering sections.
