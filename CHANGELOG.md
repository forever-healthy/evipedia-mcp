# Evipedia MCP - Change Log


### v0.1.34 — 2026-11-30

* `search_reviews` ranks a review's own name above a keyword match again. Evipedia now publishes keywords (drug classes, categories of use) for every review; with the old weight a review with a short keyword list could outrank the one that was asked for by name ("low-level light therapy for skin rejuvenation" returned the general review first). The keyword weight is halved; class searches such as "statins" or "GLP-1" find their reviews as before. The search on evipedia.ai uses the same weight

### v0.1.33 — 2026-11-30

* `search_reviews`: the description no longer promises a search by category. The search covers names, synonyms and keywords (drug classes such as "statins" or "GLP-1"); a category was never a searchable field
* README: the table of endpoints lists the fields as served today (`doi`, `doi_url`; no `ep_category`), and says that a search returns topic and URL, not conclusions

### v0.1.32 — 2026-11-28

* Hosted server: an unexpected error now returns a generic `{"error":"internal server error"}` instead of the internal error text (found by code scanning)

### v0.1.31 — 2026-11-28

* **Security: updated all dependencies with known vulnerabilities.** `@modelcontextprotocol/sdk` 1.29 → 1.32.2 (request-body and batch size limits, memory exhaustion during validation, cross-origin redirect handling) and `zod` 3 → 4.6.7 (memory exhaustion on oversized collections); the hosted server's HTTP stack (`express`, `body-parser`, `proxy-addr`, `hono`, `qs`, `fast-uri`, `ip-address`) moves to patched versions with it. No change to tools, arguments or responses
* The repository now ships `package-lock.json`, runs CI (build, type check, server start) on every push, and has Dependabot alerts enabled

### v0.1.30 — 2026-09-09

* **Sharpened the tool descriptions** so an agent picks the right tool first time. `get_review` and `get_conclusion` were one-liners; both now name the sibling to reach for instead, and disclose that they are read-only and raise `Review not found: {slug}`. `get_review` warns that a full review often runs 10k+ tokens
* Clarified that `list_updates`' 100-entry cap applies only to the default 7-day window — an explicit `days` is uncapped
* Documented `suggest_review`'s response, and that it is **not idempotent** — calling it twice files two suggestions
* Listed the server on [Glama](https://glama.ai/mcp/servers/forever-healthy/evipedia-mcp) with a `glama.json` manifest, and added the quality-score badge to the README

### v0.1.29 — 2026-08-25

* **Renamed `suggest_intervention` → `suggest_review`** (breaking). The tool proposes a *review* for evipedia to write, so the old name described its argument rather than its effect. Arguments and behaviour are unchanged — `suggest_review(intervention, goal?, references?, email?)` still POSTs to the same public suggestion form. No alias is kept: MCP clients read the tool list on connect, so a reconnect picks up the new name

### v0.1.28 — 2026-08-19

* Added `list_updates(days?)` — the catalogue's change feed, newest first, backed by evipedia.ai's new `/updates.json`. Returns `{title, slug, status, date}` per entry, where `status` is `new` (first publication) or `updated` (an existing review revised). Called with no arguments it returns the **last 7 days, capped at 100 entries** (the raw feed spans the whole catalogue — 600+ rows, ~15k tokens, nearly all of it months old); pass `days` for a wider window. Answers recency questions — "what's new on evipedia?", "anything updated this week?" — that previously had no tool

### v0.1.26 — 2026-07-16

* `search_reviews` / `GET /search` results now report the **full canonical topic** verbatim (e.g. "Vitamin D for Health & Longevity", "Low-Level Light Therapy for Skin Rejuvenation") instead of the bare intervention name, so multiple reviews of the same intervention are distinguishable and the shape matches the evipedia site's search API. Dropped the internal `category` field. Each hit is now simply `{topic, url}`

### v0.1.23 — 2026-07-16

* Made `search_reviews` (and the REST `GET /search`) **discovery-only**: they now return the matching reviews (name + URL, ranked by relevance) so you can tell whether a review exists, instead of embedding each match's full conclusion. Results are ~15× smaller for broad queries; read a specific review with `get_conclusion`/`get_review` (MCP) or `https://evipedia.ai/{slug}.md`

### v0.1.22 — 2026-07-16

* Hosted server ([`mcp.evipedia.ai`](https://mcp.evipedia.ai)): added permissive **CORS** headers (with `OPTIONS` preflight) so browser-based clients can call the REST `GET /search` and the `/mcp` endpoint cross-origin, and added lightweight **per-IP rate limiting** (default 60 requests/minute) to `/search` and `/mcp`. Health checks and the stdio package are unaffected

### v0.1.21 — 2026-07-16

* Rebuilt `search_reviews` (and the hosted `GET /search`) on **Lunr**, configured identically to the evipedia.ai homepage search — same fields, boosts, and ranking, so the MCP tool, the REST endpoint, and the website return consistent results. Fixes natural-language queries that previously returned nothing: e.g. "low-level light therapy for skin rejuvenation" now finds the Skin review, and "vitamin d" ranks Vitamin D first

### v0.1.18 — 2026-07-15

* Added a hosted **remote MCP server** over Streamable HTTP at [`https://mcp.evipedia.ai/mcp`](https://mcp.evipedia.ai/mcp) — web-based and non-terminal MCP clients can connect with just a URL, no local Node/`npx` install needed. It serves the same read + suggest tools as the stdio package

### v0.1.15 — 2026-07-12

* Removed the internal env-var overrides (`EVIPEDIA_BASE_URL`, `EVIPEDIA_SUGGEST_ENDPOINT`) from the MCP Registry listing — they are optional dev-only knobs users never need to set
* Restructured the README headings (Tools, Install, Try it, Architecture › Public API Surface) and simplified the example config to bare `evipedia-mcp` (no `@latest` — `npx` already resolves the latest version)

### v0.1.14 — 2026-07-12

* Enriched the MCP Registry listing with a display title (“Evipedia”), `websiteUrl`, and icons (SVG + 192/512 px PNG served from evipedia.ai)

### v0.1.13 — 2026-07-12

* Published to the official [MCP Registry](https://registry.modelcontextprotocol.io) as `io.github.forever-healthy/evipedia-mcp`, so MCP-aware clients can discover and install the server automatically

### v0.1.12 — 2026-07-12

* Added `get_metadata` — structured medical metadata as JSON (review dates `datePublished`/`dateModified`/`lastReviewed`, the typed `about` entity with alternate names, and an ordered `citation` list with PubMed PMIDs), sourced from evipedia's `/{slug}.meta.json` endpoint — data not present in the raw Markdown
* Documented that `get_review`/`get_conclusion` accept a slug or a full evipedia.ai URL, and that `search_reviews` returns each match's URL and conclusion
* Collapsed the duplicate MCP client config blocks in the README into one

### v0.1.10 — 2026-07-10

* Standardized the review identifier on `slug` across all tools — `get_review` and `get_conclusion` now take a `slug` parameter (was `permalink`), matching what `list_reviews` returns (a full evipedia.ai URL is still accepted)

### v0.1.9 — 2026-07-10

* Added `list_reviews` — enumerate the full catalogue as `{topic, slug}` pairs (bare topic implies the default Health & Longevity goal)
* Added server-level instructions so a connecting agent learns what evipedia is, when to use it, and the discover → read → contribute workflow
* Ordered the tools to follow that workflow (search → list → conclusion → review → suggest → version)

### v0.1.0 — 2026-07-06

* 1st public release
