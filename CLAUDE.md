# CLAUDE.md

This file provides guidance for AI assistants working in this repository.

## Project Overview

**pixel7** is a minimal static web utility that displays and copies the visitor's browser user agent string. It is deployed to GitHub Pages at `https://khagesh1998.github.io/pixel7/pixel7`.

The project is scaffolded on [HTML5 Boilerplate v8.0.0](https://html5boilerplate.com/) and uses Parcel for bundling.

## Repository Structure

```
pixel7/
├── pixel7/             # Core application (the actual tool)
│   ├── index.html      # App entry point
│   └── index.js        # App logic (user agent display + clipboard copy)
├── css/
│   ├── main.css        # H5BP base styles + author custom styles section
│   └── normalize.css   # Browser normalization
├── js/
│   ├── main.js         # Placeholder for root-level custom JS (currently empty)
│   ├── plugins.js      # Console polyfill for older browsers
│   └── vendor/
│       └── modernizr-3.11.2.min.js  # Feature detection
├── doc/                # HTML5 Boilerplate documentation (do not modify)
├── img/                # Image assets (gitignored)
├── index.html          # H5BP root template (not the app entry point)
├── 404.html            # Custom error page
├── .htaccess           # Apache server configuration
├── package.json        # npm scripts and devDependencies
└── site.webmanifest    # PWA manifest
```

The **active application** lives entirely in `pixel7/index.html` and `pixel7/index.js`. The root `index.html` is the H5BP boilerplate template and is separate from the app.

## Development Commands

```bash
npm run dev    # Start Parcel dev server (hot reload, opens browser)
npm run build  # Production build into dist/
npm start      # Build then open dev server
```

No test suite is configured (`npm test` exits with an error).

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Markup | HTML5 |
| Styling | CSS3 (no preprocessor) |
| JavaScript | Vanilla JS + jQuery 3.6.1 (CDN) |
| Bundler | Parcel v1 (`parcel-bundler`) |
| Deployment | GitHub Pages |

## Key Application Logic

`pixel7/index.js` runs on DOM ready and:

1. Reads `navigator.userAgent` and writes it into `#userAgent`.
2. Defines `writeToClipboard(value)` — uses `navigator.clipboard.writeText()` with an `alert()` confirmation on success/failure.
3. Wires click handlers on `#userAgentButton` (copy UA string) and `#urlButton` (copy the GitHub Pages URL).

> **Note:** The two copy buttons are currently commented out in `pixel7/index.html`. The `#platform` display is also commented out. This is intentional — the project was simplified to display-only.

## Code Conventions

- **Indentation:** 2 spaces (enforced by `.editorconfig`)
- **Encoding:** UTF-8
- **Line endings:** Auto-converted via `.gitattributes`
- **Commit style:** Conventional prefixes (`feat:`, `chore:`, `fix:`)
- **No linter/formatter** configured; follow the style of existing files

## Git Workflow

- Default branch: `master`
- Feature branches follow the pattern `claude/<description>-<id>`
- Push with: `git push -u origin <branch-name>`
- Keep commits focused and use conventional commit prefixes

## Deployment

The app is served as-is from GitHub Pages. The `dist/` directory (Parcel output) is gitignored and not used for deployment — the raw source files in `pixel7/` are served directly.

## What to Avoid

- Do not modify files under `doc/` — these are upstream H5BP documentation.
- Do not add dependencies without good reason; the project is intentionally minimal.
- Do not introduce a CSS preprocessor, TypeScript, or additional frameworks unless explicitly requested.
- The `img/` directory is gitignored; do not commit binary image files.
