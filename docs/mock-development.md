# Local mock development

`pnpm dev:mock` serves the bundled sample on `http://127.0.0.1:5188/` with no credentials or external providers. The sample is a fictional four-page, two-column paper chosen to exercise anchoring edge cases; see [`samples/README.md`](../samples/README.md).

The mock server's `/mock/ai` endpoint returns a fixed Rain Gardens graph. Importing any numeric arXiv ID returns that paper, labeled **Mock import**. Results reset on restart. It does not mount the production API, read the paper library, read `.env` files, or bind beyond loopback.

`pnpm verify:mock` starts its own server on `MOCK_PORT` (default 5189), checks the sample and a mock import, and fails on any external browser request.

This harness tests rendering and import UI, not extraction quality or OpenRouter streaming, which the extractor tests cover with mocked responses.
