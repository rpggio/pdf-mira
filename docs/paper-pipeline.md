# Paper pipeline

How an arXiv ID becomes a published map. Code: [`server/`](../server/).

## Acquisition

The backend resolves an arXiv URL or ID to a specific version through the [arXiv Atom API](https://info.arxiv.org/help/api/user-manual.html). The browser loads the versioned PDF directly from arXiv.

Text comes from [arxiv2md](https://github.com/timf34/arxiv2md#rest-api) (HTML-derived Markdown with references and contents). Only `NO_USABLE_HTML` triggers the fallback: download the PDF and extract text with pdf.js, keeping page boundaries. Other acquisition errors stay retryable instead. `provenance.markdown` records `provider: "pdfjs"`, `format: "pdf-text"`, the PDF URL, and page count for the fallback. PDFs without text fail with `NO_USABLE_PDF_TEXT`; there is no OCR.

## Storage

Each paper is a base64url-named directory under `PAPERS_DIR` holding `record.json`, a private `paper.md` cache, `paper.mira.jsonld`, `extraction-report.json`, and `processing.log`.

- Artifacts publish by atomic rename.
- A per-paper lock prevents duplicate jobs across processes on one host. Shared storage across hosts is unsupported.
- Startup and a 30-second sweep turn abandoned jobs into retryable errors and restore ready records from interrupted regenerations.
- Retry reuses completed acquisition artifacts; known landing-page caches are replaced automatically.

The browser caches records in local storage and polls processing jobs. Maps added with **+ graph** stay in IndexedDB.

## API

| Route | Behavior |
| --- | --- |
| `GET /api/papers` | Records by capture time, errors last |
| `POST /api/papers` | `{"arxiv":"2501.11120v1"}` → 202 processing, or 200 for a cached record; `Location` is the polling URL |
| `GET /api/papers/{encoded-id}` | A record at any status, or 404 |
| `POST /api/papers/{encoded-id}/retry` | Retry under the job lock; 409 if not retryable |
| `GET /api/papers/{encoded-id}/artifacts/{file}` | Published maps and bundled example PDFs |

Errors carry a stage, code, message, and retryability flag. `progress.fraction` and `progress.estimatedRemainingSeconds` are estimated from input length and elapsed time, and are null during acquisition or once generation outlasts the estimate.

## Map generation

[`server/converter.ts`](../server/converter.ts) calls the pinned [MIRA-extraction](https://github.com/MIRA-science/MIRA-extraction) `decompose` API in one streamed OpenRouter request. The [prompt](../server/extraction-prompt.ts) scales map size to substantive content. PDF text uses a separate prompt version: infer reading order, preserve uncertainty, never invent missing text. Inputs over 400,000 characters are rejected.

Before publishing, the server validates the JSON-LD and drops cards with no link to another card. If none remain: retryable `NO_CONNECTED_RECORDS`. Provenance records input hash, arXiv version, extractor version, model, and prompt version. The extraction report records validation, usage, and topology.

The extractor has no published license; get upstream permission before redistributing a package or image that includes it.

## Audit and regeneration

`node scripts/audit-map.mjs <map>...` reports hashes, parser warnings, isolated cards, components, and paths to questions, without a model call. It checks structure only; judge the argument in the reader.

`node scripts/regenerate-papers.mjs [id...]` reuses saved text and publishes a new map after validation; with no IDs it regenerates every ready arXiv paper. A failure restores the previous record.
