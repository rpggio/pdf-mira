# Deployment

The API has no accounts, quotas, or generation budget. Every client that can reach it can read the library and start imports.

## Trusted LAN

Bind with `pnpm dev --host 0.0.0.0` and use the Network address Vite prints. For a custom hostname, set `__VITE_ADDITIONAL_SERVER_ALLOWED_HOSTS`. The dev server can serve workspace files directly; the default configuration blocks `data/` and `output/`. Internet-facing use would need a production server, access controls, and request, storage, and cost limits.

## Optional invite gate

The gate exists only in `pnpm preview`. Build, then run preview with `PDF_MIRA_ORIGIN` set to the exact public HTTPS origin, behind a TLS-terminating proxy. Preview binds to localhost unless you pass `--host`.

Two files, from `PDF_MIRA_INVITES_FILE` and `PDF_MIRA_SIGNING_KEY_FILE`, or `invites.json` and `session-key` in `CREDENTIALS_DIRECTORY`. Keep them outside Git and readable only by the service account. A missing or invalid file prevents startup.

- **Invite file:** a JSON array with exactly one entry: `name`, `sha256` (hex digest of the key string), optional ISO 8601 `expiresAt`. Generate the key as 32 random bytes in lowercase hex. Share only `<origin>/invite#access=<key>`. The key grants full access, including imports.
- **Signing key:** persistent 32-byte hex. Rotating it revokes all sessions.

The entry page strips the fragment and redeems the key once for a signed cookie valid 90 days, surviving restarts and invite expiry. Replacing the key digest revokes existing sessions.

Public: the app shell, build assets, favicon, preview images, and the access status endpoint (session state and contact address). Everything else, including full help and all paper data, requires a session.

Logs are JSON events for visits, redemptions, and authenticated API requests: time, invite name, route category, method, status. Never keys, cookies, query strings, or bodies.

## Social previews

`index.html` carries the description, Open Graph, and Twitter card tags. Under the gate, the server builds absolute image, canonical, and `og:url` values from `PDF_MIRA_ORIGIN` only, never from request hosts or query strings. Ungated, the image URL is relative. `pnpm help:shots` also captures the 1200 × 630 `/social-preview.png`.
