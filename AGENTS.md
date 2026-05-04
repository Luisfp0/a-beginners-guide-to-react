# AGENTS.md

## Cursor Cloud specific instructions

This codebase is **The Beginner's Guide to React** by Kent C. Dodds — a collection of 26 standalone HTML lesson files. There is no build system, no `package.json`, no linter, and no automated test suite.

### Running the dev server

The only service is a `browser-sync` static file server. Start it with:

```
npx browser-sync start --server --files "./*.html" --no-open --no-notify --directory
```

Or run the `./start` script (same command). The server listens on `http://localhost:3000` (directory listing) and `http://localhost:3001` (browser-sync UI).

### Key notes

- All dependencies (React, ReactDOM, Babel, MSW, prop-types) are loaded via CDN (`unpkg.com`) at runtime — nothing is installed locally.
- Lessons 25–26 (`25-http.html`, `26-http-errors.html`) use a Mock Service Worker (`mockServiceWorker.js` + `pokemon-api.js`) that intercepts network requests in-browser. These require the files to be served over HTTP (not opened as local files).
- There are **no lint checks, no automated tests, and no build step**. Validation is manual: open a lesson in the browser and verify it renders correctly.
- `npx browser-sync` will prompt to install the package on first run; use `npx -y browser-sync` to skip the confirmation prompt.
