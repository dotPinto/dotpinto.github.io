# Copilot instructions

Personal site/blog (Italian-language) built with React 19 + Vite 6, deployed to GitHub Pages.

## Commands

- `npm install` – install deps (CI uses `npm ci`, Node 22)
- `npm run dev` – local dev server
- `npm run build` – production build to `dist/`
- `npm run preview` – serve the built output

There is no test runner or linter configured.

## Architecture

- Single-page, single-component app: `src/App.jsx` renders every section (header/nav, hero, about, journal/articles, contact, footer) and is mounted by `src/main.jsx`.
- All content lives in `src/data/profile.js` (`profile` export: name, heroTitles, bio, location, social links, `articles[]`). Add or edit articles/text there rather than hardcoding in JSX.
- Styling is one global stylesheet, `src/styles.css`; no CSS modules or UI library.
- Static assets (`public/*.svg`) are referenced with root-absolute paths (e.g. `/rp-mark.svg`); site is served from the domain root.
- Navigation is in-page anchors (`#home`, `#about`, `#journal`, `#contact`), so section `id`s must match nav hrefs.
- Deployment: pushing to `main` triggers `.github/workflows/deploy.yml` (build → GitHub Pages).

## Conventions

- User-facing copy is in Italian; keep new content in Italian, matching the existing tone (uppercase eyebrow/category labels, e.g. `CERTIFICAZIONI`, dates like `CONSEGUITA · SETTEMBRE 2026`).
- Small presentational components (e.g. icons) are defined as functions in `App.jsx`; decorative SVGs use `aria-hidden="true"`, and nav/links carry Italian `aria-label`s.
- External links use `target="_blank" rel="noreferrer"`.
