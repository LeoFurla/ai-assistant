# Changelog

All notable changes to the AI Assistant are documented here.

## [0.5.0] - 2026-11-29

### Added
- **Explicit model loading (Model card):** a model dropdown (all models discovered by the llama.cpp router, with ctx-size/vision badges), **Load model** and **Unload** buttons, a progress bar fed by the router's SSE stream (with polling fallback and a 180 s timeout that names the likely OOM/strata conflict), and a status pill covering `backend offline` / `none loaded` / `loading …%` / `loaded` / `failed (exit code)`; while the first status request is still pending, the pill and card show a looping `. .. ...` placeholder.
- New proxy routes `GET /api/models`, `POST /api/models/load|unload`, `GET /api/models/sse` (llama.cpp router API; model ids are whitelist-validated before forwarding). Requires direct `LLM_URL` (router mode); with Open WebUI routing the card shows "management unavailable".

### Changed
- **One selected model for everything:** autocomplete, plugin matching, feature check and translations now all run on the model selected in the UI (`FEATURE_MODEL` removed; `LLM_MODEL` is only the default selection).
- Page-load warm-up is gated behind an `AUTO_WARM` constant in `server.js` and `index.html` (default off — loading is explicit now).

## [0.4.1] - 2026-11-29

### Fixed
- **Request body cap:** POST bodies larger than `MAX_BODY_BYTES` (default 64 KB) are rejected with 413 instead of being buffered without limit (memory DoS guard).
- **Sanitized error responses:** upstream LLM failures now return a generic `internal error` to clients; the full detail (backend host, status, response excerpt) is only written to the server log. `/api/status` catalog errors and translate stream errors likewise no longer leak internal paths or upstream messages.

### Changed
- **Hardened container mount:** the container now bind-mounts only `server.js`, `public/` and `catalog/` read-only instead of the whole project folder — `.env` and `.git` are no longer inside the container.
- **Base image:** `node:20-alpine` (end of life) → `node:22-alpine`.

## [0.4.0] - 2026-10-18

### Changed
- **Knowledge base decoupled from Open WebUI.** The KB is now an in-memory BM25 keyword index built directly from the `catalog/` folder on first use. No seeding, no external data service. The catalog folder is the single source of truth.
- **Bilingual knowledge base documents.** Each plugin document merges the JSON catalog entry with the TSV feature catalog's English summary and keywords, so English queries match the (mostly German) JSON catalog entries.
- **LLM query expansion for plugin matching.** Before the keyword search, the model rewrites the requirement into 3-5 short bilingual (EN/DE) keyword phrases - the keyword-world equivalent of semantic search. Falls back to plain keyword search if the expansion call fails.
- **Open WebUI is now optional.** It is only used as an LLM chat router when `LLM_URL` is not set. With a direct `LLM_URL` the app has no Open WebUI dependency at all.

### Removed
- The `/api/kb/seed` endpoint and the "Load ACRIS catalog" seed button (nothing to seed anymore).
- The `KB_NAME` and `KB_ID` environment variables.

### Notes
- After editing files in `catalog/`, restart the container to rebuild the index.
- The feature check already ran on a local BM25 index over the TSV and is unchanged.

## [0.3.0] - 2026-10-18

### Added
- README: tech stack, features, environment variables, usage.

## [0.1.0] - 2026-10-18

### Added
- Initial release: text autocomplete, ACRIS plugin suggestions, feature check and translations, powered by a local LLM (llama.cpp, optionally routed through Open WebUI) and an Open WebUI knowledge base seeded from the ACRIS plugin catalog.
