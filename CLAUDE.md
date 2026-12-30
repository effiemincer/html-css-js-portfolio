# effiemincer.dev

Effie's portfolio site. Plain HTML, CSS and JavaScript, one page, no build step, no tests. Preview: `python3 -m http.server 8000`.

- **Merging to `main` puts the site live** (Netlify).
- **This repository is public, and files in it, this one too, are served on the site.** Nothing private goes in here.

## Content
- Experience, skills and project texts must match `~/repos/job-applications/profile/career.md` and follow the `disclosure.md` beside it. No em dashes in the copy.
- Resume: `assets/Effie Mincer.pdf`, built from `~/repos/job-applications`. Replace the file and keep the name, both resume links use it.
- A project without a screenshot uses `.project__image--panel`, a card drawn in CSS from theme tokens. Its `overflow: visible` and `min-width: 0` let it grow on phones without widening the grid.

## Easy to break: things that must agree across files
- `toggleMenu()` is called inline in `index.html` and is a global in `script.js`.
- `SECTION_IDS` in `script.js` must match the `<section>` ids in `index.html`. The active navigation link depends on it.
- **Theme:** `data-theme` on `<html>`, `:root[data-theme="dark"]` in the CSS, and the `localStorage` key `theme-preference`, in both the inline script in `<head>` (prevents a flash) and `THEME_KEY` in `script.js`. Each `.theme-toggle` needs its sun and its moon icon.
- **Colours** are OKLCH custom properties in `style.css`, each with a light and a dark value. Never hard-code a colour.
- **Hero name:** `splitHeroName()` replaces the `<h1>` text with `.hero__letter` spans, and the CSS animations need that structure and `--char-i`. The double `requestAnimationFrame` makes sure that one paint happens first. Reduced motion turns off the entrance but keeps the colour glow.
- The navigation switches between mobile and desktop at 1023px/1024px.

## Pesukim search (`setupPesukim()` in `script.js`)
- Data: `data/tanach.json`. `scripts/build_tanach_data.py` rebuilds it from Sefaria **without the fame score `q`**. Run `scripts/score_pesukim.py` after it, or "Most famous first" breaks. About 929 API calls when cold, cached in `scripts/.cache/`. `--report` and `--dry-run` change nothing.
- Class names are the wiring: `.pesukim-lang-toggle`, `.pesukim-sort-toggle`, `.pesukim-score-toggle` and their `__btn`, `.pesukim-share` with its `--success` parts, `.pesukim-pagination__page` and `__arrow` with `data-page-key` and `data-page`. Rename them in the JS and the CSS together.
- The toolbar stays collapsed until `doSearch()` sets `data-visible="true"`.
- `?name=` is written by `doSearch()` and read by `runSearchFromUrl()`. Change both. A share link holds the whole live input, so several names give one link.
- Share opens the phone's share sheet only on touch-first phones (`shouldUseNativeShare()`, decided at click time), else it copies the link.
- Cantillation marks are removed when shown (`TAAMIM_RE`), nikud stays.
