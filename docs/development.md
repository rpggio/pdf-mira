# Development guide

Setup is in the [README](../README.md). This page is the index: read only the guide your task needs.

| Task | Read |
| --- | --- |
| Any change | [Contributing](contributing.md): verification, help upkeep, conventions |
| Product behavior or UI copy | [`public/help.html`](../public/help.html), the reference for what the product does |
| Reader, graph layout, PDF highlights | [Reader internals](reader.md) |
| Import, storage, API, map generation | [Paper pipeline](paper-pipeline.md) |
| Sharing beyond localhost, invite gate, social previews | [Deployment](deployment.md) |
| Testing without credentials or network | [Mock development](mock-development.md) |

## Commands

| Command | Purpose |
| --- | --- |
| `pnpm typecheck` / `pnpm test` / `pnpm build` | Standard checks; tests use controlled upstream responses |
| `pnpm build && pnpm preview` | Smoke-test the built app (preview also mounts the paper API) |
| `pnpm verify:ingestion` | With `pnpm dev` running: sample library, reader, polling, retries, offline recovery |
| `pnpm verify:pdf-viewer` | Build and test the internal PDF viewer in Chromium |
| `pnpm dev:mock` / `pnpm verify:mock` | Isolated mock reader on port 5188 / check it headlessly |
| `pnpm verify:live -- <arxiv-id>` | Real acquisition, extraction, publication, and cache reuse (writes to `PAPERS_DIR`; calls the model) |
| `pnpm help:shots` | Recapture help and social screenshots (needs `pnpm dev` and Chrome) |
| `node scripts/audit-map.mjs <map>...` | Audit saved maps for topology problems |
| `node scripts/regenerate-papers.mjs [id...]` | Regenerate maps in `PAPERS_DIR`; calls the model |
| `node scripts/pdf-text.mjs <pdf>` | Print a PDF’s text per page, for fixtures |
| `node scripts/make-sample-pdf.mjs <txt> <pdf>` | Typeset a two-column sample PDF with headless Chrome |

For browser checks and screenshots, point `PAPERS_DIR` at a new directory to get a fresh seeded library.

## Environment variables

| Variable | Purpose |
| --- | --- |
| `PAPERS_DIR` | Library directory, default `data/papers`. Keep it outside the workspace or under `data/` |
| `SAMPLES_DIR` | Seed library copied into an empty library, default `samples/papers` |
| `OPENROUTER_API_KEY` | Server-only credential for generating maps. Never in Git, arguments, logs, or `VITE_` variables |
| `MIRA_MODEL` | OpenRouter model override, default `openai/gpt-6.1-sol` |
| `PDF_MIRA_CONTACT_EMAIL` | Shows **Feedback** and **Request access**; public through `/api/access` |
| `PDF_MIRA_ORIGIN`, `PDF_MIRA_INVITES_FILE`, `PDF_MIRA_SIGNING_KEY_FILE`, `CREDENTIALS_DIRECTORY` | Invite gate; see [Deployment](deployment.md) |
| `CHROME`, `HELP_BASE` | Browser scripts: Chrome path (default macOS) and server URL (default `http://localhost:5178/`) |
| `MOCK_PORT` | Port for `pnpm verify:mock`, default 5189 |
| `VERIFY_LIVE_PAPER_ID` | Paper ID for the live check in `verify:ingestion` |
