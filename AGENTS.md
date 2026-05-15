## Cursor Cloud specific instructions

This is a simple teaching repository with 26 standalone HTML files for [The Beginner's Guide to React](https://kcd.im/beginner-react). There is no `package.json`, no build step, and no test framework.

### Running the dev server

```
browser-sync start --server --files "./*.html" --no-open --no-notify --directory --port 3000
```

Or use the `start` file in the repository root (runs the same command without `--port`).

The server serves the HTML files from the repository root directory and provides live-reload when any `.html` file changes.

### Key notes

- **No lint/test/build commands exist.** The repo has no `package.json`, no ESLint config, no test runner. Verification is purely visual (open HTML files in a browser).
- **All JS dependencies are loaded from CDN** (`unpkg.com`): React, ReactDOM, Babel, prop-types, MSW. No local `npm install` is needed for the HTML files themselves.
- **`browser-sync`** is the only dev dependency. It is installed globally via `npm install -g browser-sync` in the update script.
- **Lessons 25–26** use Mock Service Worker (`mockServiceWorker.js` + `pokemon-api.js`) for in-browser HTTP mocking. These are static files served by browser-sync — no separate process needed.
- **No database, no backend, no Docker** required.
