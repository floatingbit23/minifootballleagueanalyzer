# Codebase Concerns

**Analysis Date:** 2026-12-11

## Tech Debt

**Duplicated League Configuration Across Stack:**
- Issue: League IDs, display names, and metadata are hardcoded in five separate locations instead of a single shared source of truth.
- Files: `backend/league_scraping.py` (lines 92–102), `frontend/api/chatbot.js` (lines 31–41 and duplicated again at lines 145–155), `frontend/src/components/Home/Home.jsx` (lines 16–26), `frontend/src/components/ChatbotWidget/ChatbotWidget.jsx` (lines 18–28)
- Impact: Adding a league, changing a season's `jornadas` count, or renaming a division requires synchronized edits across Python, serverless API, and React components; drifting keys break UI labels and chatbot context filtering.
- Fix approach: Centralize league definitions in a shared JSON config (e.g., `leagues.json` exported to S3/frontend) and remove the duplicate `divisionLabels`/`DIVISION_LABELS` maps inside `frontend/api/chatbot.js`.

**Top-Level Script Execution in ELO Pipeline:**
- Issue: `backend/simulacion_final.py` runs all I/O and processing at module top-level without functions or an `if __name__ == "__main__":` guard, imports unused `numpy` and `time` (lines 2–3), and tracks logos in a single global `escudos_equipos` dictionary across all leagues (line 17).
- Files: `backend/simulacion_final.py`
- Impact: Cannot be imported or unit-tested directly; identically named teams in different divisions overwrite each other's logos; failed league files are printed and swallowed (lines 154–156) while exiting with status code `0`.
- Fix approach: Refactor into pure functions (`process_league()`, `build_rankings()`, `main()`), scope `escudos_equipos` per league, remove unused imports, and return non-zero exit codes on processing errors.

**Legacy Scripts, Unused Dependencies, and Manifest Sprawl:**
- Issue: Dead code and unused or misplaced dependencies inflate install times across Python and Node environments.
  - `backend/grafico_puntos.py` is an unmaintained prototype referencing nonexistent `resultados_liga.json`, hardcoded team names, and 8 matchdays.
  - `requirements.txt` installs `matplotlib==3.10.9` and `numpy==2.2.6` solely for `backend/grafico_puntos.py` and the unused `numpy` import in `backend/simulacion_final.py`.
  - `frontend/package.json` includes unused `react-router-dom` (`^7.13.1`) and places build/check tools (`typescript`, `@astrojs/check`) under `dependencies` instead of `devDependencies`.
  - Root `package.json` is an unnamed manifest duplicating `@aws-sdk/client-dynamodb`, `@aws-sdk/lib-dynamodb`, `stripe`, `jsonwebtoken`, `@vercel/analytics`, and `@vercel/speed-insights`.
  - `backend/lambda/package.json` declares unused `jsonwebtoken` (`^9.0.2`).
  - Leftover scaffold assets (`frontend/public/vite.svg`, `frontend/public/astro.svg`) and duplicated `main_logo.jpg` (`frontend/public/main_logo.jpg` and `frontend/src/assets/main_logo.jpg`) remain committed.
- Files: `backend/grafico_puntos.py`, `requirements.txt`, `package.json`, `frontend/package.json`, `backend/lambda/package.json`, `frontend/public/vite.svg`, `frontend/public/astro.svg`
- Impact: Slower CI installs, larger attack surface, and confusion over which `package.json` governs Lambda vs. frontend dependencies.
- Fix approach: Delete `backend/grafico_puntos.py` and root `package.json` (plus root `package-lock.json` if unused), prune unused dependencies from `requirements.txt`, `frontend/package.json`, and `backend/lambda/package.json`, and move dev-only packages to `devDependencies`.

**Inconsistent Store Organization and Incomplete i18n:**
- Issue: Nanostores are split across `frontend/src/store/languageStore.js` (singular directory) and `frontend/src/stores/` (`authStore.js`, `cartStore.js`, `favoritesStore.js`). Additionally, `languageStore` does not persist to `localStorage`, and most UI widgets ignore `useTranslation()`.
- Files: `frontend/src/store/languageStore.js`, `frontend/src/stores/`, `frontend/src/components/Auth/AuthWidget.jsx`, `frontend/src/components/Store/CartDrawer.jsx`, `frontend/src/components/Store/StoreWidget.jsx`, `frontend/src/components/FavoritesDashboard/FavoritesDashboard.jsx`, `frontend/src/components/ChatbotWidget/ChatbotWidget.jsx`, `frontend/src/components/VenuesMap/VenuesModal.jsx`, `frontend/src/components/Footer/Footer.jsx`, `frontend/src/pages/checkout/success.astro`, `frontend/src/pages/checkout/cancel.astro`
- Impact: Switching to English leaves authentication, store, cart, checkout, favorites, venues, chatbot, and footer in Spanish, and resets back to Spanish on any navigation between `/` and `/store`.
- Fix approach: Consolidate `languageStore.js` into `frontend/src/stores/`, persist the active locale in `localStorage`, and migrate hardcoded UI strings into `frontend/src/i18n/traducciones.js`.

**Orphan Workflow File and Hardcoded Infrastructure Endpoints:**
- Issue: `frontend/.github/workflows/playwright.yml` sits inside `frontend/`, where GitHub Actions never executes workflows (duplicated by `.github/workflows/tests.yml`). Production AWS URLs (`d2j5qbs4vf6bj9.cloudfront.net`, `7ipt0cwr2h.execute-api.eu-west-1.amazonaws.com`, `mfl-analyzer-data.s3.eu-west-1.amazonaws.com`) and DynamoDB table name `'orders'` are hardcoded across source and config files. `AGENTS.md` documents a legacy `GH_PAT` commit-back pipeline that no longer matches `.github/workflows/scraping.yml` (which deploys to AWS S3/CloudFront via OIDC).
- Files: `frontend/.github/workflows/playwright.yml`, `frontend/astro.config.mjs`, `frontend/vercel.json`, `frontend/src/pages/store.astro`, `backend/lambda/checkout/index.mjs`, `backend/lambda/webhook/index.mjs`, `localstack-init/products.json`, `frontend/public/sitemap.xml`, `AGENTS.md`
- Impact: Rotating CloudFront/API Gateway/S3 infrastructure requires code changes in multiple files; `sitemap.xml` omits `/store` and carries a stale `lastmod` (`2026-03-19`).
- Fix approach: Remove `frontend/.github/workflows/playwright.yml`, parameterize infrastructure URLs and DynamoDB table names via environment variables, generate `sitemap.xml` at build time (e.g., `@astrojs/sitemap`), and update `AGENTS.md`.

## Known Bugs

**CSP Blocks Production Contact Form Submissions:**
- Symptoms: Submitting the feedback modal in production fails with `"Algo salió mal. Por favor, inténtalo de nuevo."` because the browser blocks the `fetch()` request to Formspree.
- Files: `frontend/src/components/Footer/Footer.jsx` (line 29), `frontend/vercel.json` (line 39)
- Trigger: Open the footer contact modal on the Vercel production deployment and submit a message; `https://formspree.io` is missing from `Content-Security-Policy` `connect-src`.
- Fix approach: Add `https://formspree.io` to `connect-src` in `frontend/vercel.json`.

**Cart Fails to Clear After Stripe Checkout Success (Auth Race Condition):**
- Symptoms: After completing payment and landing on `/checkout/success`, previously purchased items reappear in the cart badge and `CartDrawer`.
- Files: `frontend/src/pages/checkout/success.astro` (lines 172–176), `frontend/src/stores/cartStore.js` (lines 21–39, 90–101), `frontend/src/components/Auth/AuthWidget.jsx` (lines 27–29)
- Trigger: Complete Stripe Checkout and redirect to `/checkout/success`. The inline `<script>` calls `clearCart()` synchronously before `Header`/`AuthWidget` runs `initAuth()` and populates `userStore`. Because `userStore.get()` is `null`, `localStorage.removeItem(key)` is skipped; once `initAuth()` resolves, `userStore.listen` reloads the old cart from `localStorage`.
- Fix approach: Subscribe to `userStore` (or wait for `authLoadingStore` to become `false`) on `/checkout/success` before invoking `clearCart()`, or remove matching `mfl_cart_*` keys directly after verifying a valid session return.

**Stripe Idempotency Key Blocks Repeat Purchases and Retries for 24 Hours:**
- Symptoms: Users who cancel checkout and retry with the same cart, retry after session expiry, or reorder the same cart within 24 hours receive a stale/expired Stripe session URL or a 500 `IdempotencyError`.
- Files: `backend/lambda/checkout/index.mjs` (lines 186–193, 215)
- Trigger: Submit `POST /checkout` twice within 24 hours with the same `userId` and item quantities (e.g., cancel on Stripe, return to `/store`, click "Proceder al Pago" again, or change `success_url`/`cancel_url`).
- Fix approach: Derive the idempotency key from a client-generated checkout attempt UUID (reset on cart change or after redirect) or include a short time bucket/attempt nonce rather than hashing only `${userId}:${cartRepresentation}`.

**Null `supabase` Client Dereference When Environment Variables Are Missing:**
- Symptoms: Runtime `TypeError: Cannot read properties of null (reading 'auth')` leaves `authLoadingStore` stuck at `true` and breaks auth, favorites, and checkout flows.
- Files: `frontend/src/lib/supabase.js` (lines 12–15), `frontend/src/stores/authStore.js` (line 12), `frontend/src/stores/favoritesStore.js` (lines 23, 76, 84), `frontend/src/components/Auth/AuthWidget.jsx` (lines 40, 44, 66, 74), `frontend/src/components/Store/CartDrawer.jsx` (line 134)
- Trigger: Run the app in an environment where `PUBLIC_SUPABASE_URL` or `PUBLIC_SUPABASE_ANON_KEY` is unset; `supabase` is exported as `null` per `lib/supabase.js`, but callers never guard against `null`.
- Fix approach: Guard `if (!supabase)` in `initAuth()`, `fetchFavorites()`, `toggleFavorite()`, `AuthWidget`, and `CartDrawer`, setting `authLoadingStore.set(false)` cleanly when unconfigured.

**S3 One-Year Browser Cache Serves Stale Weekly Rankings and Stats:**
- Symptoms: Returning users continue seeing outdated ELO rankings and top scorers after weekly scrapes despite CloudFront invalidation.
- Files: `.github/workflows/scraping.yml` (lines 68–69, 77), `frontend/vercel.json` (lines 53–68)
- Trigger: `scraping.yml` uploads `elo_rankings.json` and `stats/*` to S3 with `--cache-control "max-age=31536000"`. CloudFront invalidation purges edge caches, but browsers honor `max-age=31536000` locally for a year.
- Fix approach: Use `max-age=300, s-maxage=86400, stale-while-revalidate=3600` (or `max-age=3600`) for `elo_rankings.json` and `stats/*` in `.github/workflows/scraping.yml`, reserving `max-age=31536000, immutable` strictly for content-hashed `/images/*` assets.

**Invalid Nested `<button>` Markup in `FavoritesDashboard`:**
- Symptoms: Console hydration warnings and broken keyboard/screen-reader interaction inside the favorites modal.
- Files: `frontend/src/components/FavoritesDashboard/FavoritesDashboard.jsx` (lines 38–77)
- Trigger: Open the favorites modal; `<button className="favorites-modal-overlay">` wraps child `<button>` elements (`favorites-modal-close` and `favorite-remove-btn`), violating HTML content model rules.
- Fix approach: Replace the modal wrapper with a native `<dialog>` (as done in `Footer.jsx`) or separate the backdrop click handler from the modal container.

**Duplicate Product IDs Bypass `< 10` Cart Quantity Limit:**
- Symptoms: A crafted request can purchase more than 9 units of a single product and create duplicate Stripe line items.
- Files: `backend/lambda/checkout/index.mjs` (lines 134–183)
- Trigger: Send `items: [{ id: "prod_mfl_bag", quantity: 9 }, { id: "prod_mfl_bag", quantity: 9 }]` to `POST /checkout`. Quantity validation checks each array element independently without deduplicating or capping `items.length`.
- Fix approach: Aggregate or reject duplicate `item.id` entries before validation and enforce a maximum cart line count.

**Webhook Fails on Base64-Encoded API Gateway Payloads and Truncates Large Orders:**
- Symptoms: Stripe webhook signature verification returns HTTP 400 whenever API Gateway/Function URL sends `event.isBase64Encoded === true`; orders with >10 line items silently drop items when saved to DynamoDB; stored item `id` is Stripe's ephemeral inline product ID (`prod_...`) instead of the S3 catalog ID.
- Files: `backend/lambda/webhook/index.mjs` (lines 40, 83–89)
- Trigger: Receive a base64-encoded webhook request from API Gateway, or complete an order containing >10 items.
- Fix approach: Decode `const rawBody = event.isBase64Encoded ? Buffer.from(event.body, 'base64').toString('utf8') : event.body`, verify `session.payment_status === 'paid'`, paginate `listLineItems` (`limit: 100` / auto-pagination), and pass the catalog product ID via `product_data.metadata`.

**H2H CLI Script Diverges From Pipeline ELO Ratings:**
- Symptoms: `backend/analisis_enfrentamiento.py` produces different ELO ratings and Poisson probabilities than `frontend/public/elo_rankings.json` for 9-, 14-, and 18-jornada leagues.
- Files: `backend/analisis_enfrentamiento.py` (lines 25–29), `backend/elo_system.py` (line 31)
- Trigger: Run `python backend/analisis_enfrentamiento.py prim_div_mur "Team A" "Team B"`. Matches are not sorted by `jornada` and `total_jornadas` is omitted (defaulting to `8`), skewing `k_tiempo`.
- Fix approach: Sort matches by `jornada` and pass `max_jornada` to `elo_liga.actualizar_ratings(...)`, or reuse a shared helper from `simulacion_final.py`.

**Race Condition in League Stats Fetch and Minor UI Edge Cases:**
- Symptoms: Rapidly switching leagues in `Home` can display scorers from the previously selected league; `AuthWidget` crashes if an OAuth user lacks an email; `venues.js` misspells `"Campo Municipal El Sicar"` (line 11); `chatbot.js` labels `tendencia` as "last 5 matchdays" (lines 47, 167) while `simulacion_final.py` calculates `round(max_jornada * 0.4)` (4 or 7 matchdays).
- Files: `frontend/src/components/Home/Home.jsx` (lines 187–224), `frontend/src/components/Auth/AuthWidget.jsx` (line 99), `frontend/src/data/venues.js` (line 11), `frontend/api/chatbot.js` (lines 47, 167, 181), `backend/simulacion_final.py` (line 62)
- Fix approach: Add an `AbortController` to `fetchStats` in `Home.jsx`, safely fallback `(user.email || '').split('@')[0]`, fix the venue typo, align trend wording with the dynamic 40% window, and remove the contradictory "search Wikipedia" prompt instruction in `chatbot.js`.

## Security Considerations

**Unauthenticated Debug Endpoint Exposed on Vercel (`/api/list-models`):**
- Risk: Any unauthenticated caller can repeatedly invoke `GET /api/list-models`, triggering live outbound requests using `process.env.GEMINI_API_KEY`, enumerating available Gemini models, consuming API quota, and leaking raw `error.message` strings.
- Files: `frontend/api/list-models.js` (lines 1–11)
- Current mitigation: None (no auth, no HTTP method restriction, no CORS check, no rate limiting).
- Recommendations: Delete `frontend/api/list-models.js` from production deployments (or move it to a local CLI script).

**Open Redirect via Unvalidated Stripe Checkout Return URLs:**
- Risk: Attackers can craft a checkout request with arbitrary `body.success_url` or `body.cancel_url` values, causing Stripe to redirect victims to phishing domains after payment.
- Files: `backend/lambda/checkout/index.mjs` (lines 212–213)
- Current mitigation: None; client-supplied URLs take precedence over `process.env.SUCCESS_URL` / `CANCEL_URL`.
- Recommendations: Validate `success_url` and `cancel_url` against a strict origin allowlist (e.g., `https://minifootballleagueanalyzer.vercel.app` and `http://localhost:4321` in non-prod) or derive them exclusively from server-side environment variables.

**SSRF and Prompt Context Poisoning via `X-Forwarded-Host`:**
- Risk: When `PUBLIC_CLOUDFRONT_URL` is unset, `loadEloRankings()` builds `url = "${proto}://${host}/elo_rankings.json"` directly from attacker-controlled `x-forwarded-proto` and `x-forwarded-host` headers and fetches it, enabling SSRF and injection of arbitrary JSON into the Gemini system prompt.
- Files: `frontend/api/chatbot.js` (lines 6–25)
- Current mitigation: Bypassed only when `PUBLIC_CLOUDFRONT_URL` is configured in production.
- Recommendations: Require a configured allowlisted base URL (or read from a fixed production hostname / `VERCEL_URL` validated against known domains) and never trust client-supplied `x-forwarded-host`.

**Unauthenticated, Unthrottled LLM Endpoint With Trivial Topic-Filter Bypass:**
- Risk: `POST /api/chatbot` has no authentication or rate limiting, exposing `GEMINI_API_KEY` to quota exhaustion and billing abuse. `isAllowedQuestion()` (lines 55–89) only checks Spanish substring inclusion (e.g., `"top"`, `"forma"`, `"puntos"`), allowing off-topic/injection prompts that include any keyword while rejecting valid English queries.
- Files: `frontend/api/chatbot.js` (lines 55–89, 128–133, 185–195)
- Current mitigation: 500-character input cap, `systemInstruction` isolation, and CORS origin allowlist (CORS does not stop non-browser HTTP scripts).
- Recommendations: Add IP/token-based rate limiting (e.g., Upstash Redis / Vercel Firewall), enforce strict preset-question ID matching if free-text input is not exposed in the UI (`ChatbotWidget.jsx` only sends `PRESET_QUESTIONS`), or expand validation properly.

**Permissive Wildcard CORS and Error Detail Leakage in Lambdas:**
- Risk: Both Lambda handlers return `Access-Control-Allow-Origin: '*'` on every response and echo raw internal `error.message` / `dbError.message` strings in HTTP 400/401/500 responses.
- Files: `backend/lambda/checkout/index.mjs` (lines 41, 84, 223, 239), `backend/lambda/webhook/index.mjs` (lines 30, 49, 138, 163)
- Current mitigation: Supabase JWT verification on checkout and Stripe signature verification on webhook.
- Recommendations: Restrict CORS on `checkout` to the frontend origin(s), return generic client error messages while logging details to CloudWatch, and catch `JSON.parse` errors as HTTP 400 instead of 500.

**Unsanitized Remote SVG Ingestion and Unbounded Downloads:**
- Risk: `backend/sync_logos.py` fetches any `http*` URL found in scraped JSONs without domain allowlist or response size limit and writes raw `.svg` files directly into `frontend/public/images/` (uploaded to S3/CloudFront). A compromised external asset could introduce malicious SVG scripts or exhaust runner memory.
- Files: `backend/sync_logos.py` (lines 71–112)
- Current mitigation: 10-second request timeout; non-SVG images are re-encoded via Pillow to WebP.
- Recommendations: Restrict downloads to expected hosts (`minifootballleagues.com` / known CDN), enforce a max byte size via streaming (`stream=True`), and either rasterize/sanitize SVGs or serve them with `Content-Security-Policy: sandbox`.

**Permissive CSP Script Policy:**
- Risk: `frontend/vercel.json` (line 39) includes `'unsafe-inline'` in `script-src`, weakening XSS mitigation.
- Files: `frontend/vercel.json` (line 39)
- Current mitigation: React JSX escaping, `X-Frame-Options: DENY`, `frame-ancestors 'none'`, `X-Content-Type-Options: nosniff`.
- Recommendations: Evaluate removing `'unsafe-inline'` from `script-src` using Astro/Vercel CSP hashes or nonces where feasible.

## Performance Bottlenecks

**1.7 MB Mapbox GL Bundle Eagerly Loaded on Every Route:**
- Problem: Every page loads `mapbox-gl` (`1.7 MB` minified in `frontend/dist/_astro/mapbox-gl.kPLDlSXu.js`, ~65% of the entire `2.6 MB` `_astro/` output) upfront even when users never open the venues map.
- Files: `frontend/src/layouts/Layout.astro` (line 59), `frontend/src/components/Header/Header.jsx` (line 10), `frontend/src/components/VenuesMap/VenuesModal.jsx` (lines 2–8)
- Cause: `Layout.astro` hydrates `<Header client:load />` globally, and `Header.jsx` statically imports `VenuesModal`, pulling `mapbox-gl`, `react-map-gl`, Mapbox CSS, and the CSP worker into the initial bundle.
- Improvement path: Lazy-load `VenuesModal` via `React.lazy(() => import('../VenuesMap/VenuesModal'))` wrapped in `<Suspense>` and render it only after `isVenuesOpen` becomes `true`.

**Monolithic `Home` Island Hydrated Upfront:**
- Problem: `frontend/dist/_astro/Home.CjRaniir.js` is `297 KB`, eagerly bundling `chart.js`, `react-chartjs-2`, `framer-motion`, `MatrixChart`, `PointsEvolution`, `Leaderboard`, and `TeamScorers` on initial page load before any league or team comparison is selected.
- Files: `frontend/src/pages/index.astro` (line 16), `frontend/src/components/Home/Home.jsx` (lines 10–13)
- Cause: Static top-level imports inside a single `client:load` island.
- Improvement path: Dynamically import `PointsEvolution` (which pulls in `chart.js`) and `MatrixChart` with `React.lazy()` only when two teams are selected for H2H analysis.

**Uncached Full-League Prompt Fetches in Chatbot API:**
- Problem: Every `POST /api/chatbot` request performs a fresh HTTP fetch of `elo_rankings.json` and serializes all 9 leagues into Gemini's `systemInstruction`, increasing latency and input token consumption.
- Files: `frontend/api/chatbot.js` (lines 6–52, 141–171)
- Cause: No in-memory TTL cache (unlike `backend/lambda/checkout/index.mjs`) and no filtering of `eloContext` when a specific `context` division is provided (unless the question asks across all leagues).
- Improvement path: Cache `elo_rankings.json` in module scope with a short TTL (e.g., 5–10 minutes) and scope prompt context to the active division when applicable.

**Sequential Selenium Scraping and Image Sync:**
- Problem: Weekly scraping executes ~117+ sequential headless Chrome page loads with fixed `time.sleep()` waits, and `backend/sync_logos.py` downloads images serially without HTTP keep-alive.
- Files: `backend/league_scraping.py` (lines 105–367), `backend/sync_logos.py` (lines 94, 248–249)
- Cause: Single-driver synchronous loops and standalone `requests.get()` calls.
- Improvement path: Reuse `requests.Session()` with a bounded `ThreadPoolExecutor` in `backend/sync_logos.py`, and skip future unplayed matchdays or stop early when a matchday returns no played matches in `backend/league_scraping.py`.

**Per-Request Stripe SDK Instantiation:**
- Problem: `new Stripe(process.env.STRIPE_SECRET_KEY)` is constructed inside the Lambda handler on every invocation instead of reusing the client across warm starts.
- Files: `backend/lambda/checkout/index.mjs` (line 196)
- Cause: Client initialized inside `export const handler` rather than module scope (unlike `backend/lambda/webhook/index.mjs` line 12).
- Improvement path: Initialize a lazy singleton Stripe client at module scope and add an `AbortSignal.timeout()` to `fetchProducts()` and Supabase auth calls.

## Fragile Areas

**Brittle Scraper Selectors and Hardcoded CSS Module Hash:**
- Files: `backend/league_scraping.py` (lines 19, 25–43, 182, 190, 208–273, 332–350)
- Why fragile: Relies on Next.js CSS Module prefixes (`styles_containerMatch`, `Ranking_topRankingContainer`), a hardcoded CSS Module hash (`DataTable_footerSectionButton__PVGss` at line 182), a magic SVG `path` attribute substring (`"16.4999"` at line 190) to detect expand state, and hardcoded table `<td>` column indices.
- Safe modification: Replace hashed class lookups with partial attribute/text selectors (`aria-label`, button text, `contains(@class, 'footerSectionButton')`) and inspect table headers instead of fixed column indices.
- Test coverage: Only `extraer_partidos_de_jornada()` is tested (`tests/test_scraper.py`); scorer expansion, Top #1 card parsing, and classification scraping have zero tests.

**Destructive Overwrite of Data Files on Scrape Failure:**
- Files: `backend/league_scraping.py` (lines 158–159, 314–315, 363–364), `.github/workflows/scraping.yml` (lines 44–77)
- Why fragile: If `minifootballleagues.com` is down, rate-limits the runner, or changes DOM markup, `league_scraping.py` writes empty `[]`/`{}` JSON files, exits `0`, and `.github/workflows/scraping.yml` uploads empty rankings to production S3 and invalidates CloudFront. Additionally, `driver.quit()` (line 369) is outside a `try...finally` block.
- Safe modification: Wrap `driver` in `try...finally`, refuse to overwrite existing files when extracted counts drop to zero (or below a sanity threshold), and add a pre-upload verification step in `.github/workflows/scraping.yml`.
- Test coverage: No automated failure-mode tests for empty or partial scrapes.

**Deprecated `apt-key add` in GitHub Actions Scraper Workflow:**
- Files: `.github/workflows/scraping.yml` (lines 25–37)
- Why fragile: Uses `sudo apt-key add -` on `ubuntu-latest` (Ubuntu 24.04), which is deprecated and prone to breaking Chrome installation during scheduled weekly runs.
- Safe modification: Use `browser-actions/setup-chrome` or GPG `--dearmor` into `/usr/share/keyrings/` with `[signed-by=...]`.
- Test coverage: Not exercised by `.github/workflows/tests.yml`.

**Build-Time Coupling to Live S3 in `/store`:**
- Files: `frontend/src/pages/store.astro` (lines 5–16)
- Why fragile: `astro build` fetches `https://mfl-analyzer-data.s3.eu-west-1.amazonaws.com/products/products.json` directly and silently falls back to `products = []` on network errors, shipping an empty store page without failing the build.
- Safe modification: Fail the production build if the catalog fetch fails (or load from a versioned fallback/CDN env var) and validate the response schema.
- Test coverage: Not covered by build smoke tests.

**String-Equality Joins Across Independently Scraped Datasets:**
- Files: `backend/simulacion_final.py` (lines 124–144), `frontend/src/components/TeamScorers/TeamScorers.jsx` (line 16)
- Why fragile: Matches teams across calendar, classification, and scorer feeds solely by exact `.title()` / lowercased string equality. Minor punctuation, spacing, or accent differences silently set `puntos_reales: 0` or hide a team's top scorers.
- Safe modification: Normalize team names (Unicode NFD accent stripping, collapsed whitespace, punctuation normalization) in a shared backend helper and log unmatched team names during pipeline runs.
- Test coverage: No tests covering name normalization or mismatched team names.

## Scaling Limits

**Unbounded S3 and Local Image Accumulation:**
- Current capacity: 9 leagues across Murcia and Granada; MD5-hashed logos/avatars stored in `frontend/public/images/` and synced to S3.
- Limit: `backend/sync_logos.py` never prunes unused images, and `.github/workflows/scraping.yml` (line 71) runs `aws s3 sync` without `--delete`, causing storage and git/workspace bloat across seasons.
- Scaling path: Track active image filenames during `sync_logos.py` and prune unreferenced assets (or configure S3 lifecycle expiration for obsolete prefixes).

**Single Monolithic `elo_rankings.json` Payload & Chatbot Context Window:**
- Current capacity: 9 divisions in one JSON file downloaded by every visitor and serialized in full into every Gemini system prompt.
- Limit: Expanding to additional Spanish regions/divisions increases initial Home page transfer size and drives up Gemini input token latency/cost per question.
- Scaling path: Split rankings into per-league JSON files (loaded on demand when a division is selected) plus a lightweight index file, and inject only relevant league data into Gemini prompts.

**Linear Selenium Scraping Runtime:**
- Current capacity: ~117 sequential page loads across 9 leagues (~105 matchdays + stats + classifications).
- Limit: Each unplayed future matchday waits up to 15 seconds (`WebDriverWait(driver, 15)` in `backend/league_scraping.py` line 126); adding more leagues pushes scheduled runs toward runner timeouts and site rate limits.
- Scaling path: Investigate whether `minifootballleagues.com` exposes a JSON/Next.js `_next/data` endpoint, or parallelize league scrapes and short-circuit unplayed future matchdays.

**Stripe `listLineItems` Single-Page Limit:**
- Current capacity: Up to 10 distinct line items per Checkout session.
- Limit: `stripe.checkout.sessions.listLineItems(session.id)` in `backend/lambda/webhook/index.mjs` (line 83) uses Stripe's default page limit of 10, truncating larger orders in DynamoDB.
- Scaling path: Pass `{ limit: 100 }` and iterate with `autoPagingToArray()` or pagination cursors.

## Dependencies at Risk

**Stripe SDK Version Drift Between Deployed Lambdas and Test Suite:**
- Risk: `backend/lambda/package.json` pins `stripe: ^14.25.0`, whereas `frontend/package.json` uses `stripe: ^22.1.1` and `frontend/vitest.config.ts` (line 10) aliases Lambda imports to `frontend/node_modules/stripe`.
- Impact: An 8-major-version discrepancy means Vitest tests do not verify behavior against the Stripe v14 SDK actually deployed to AWS Lambda (e.g., `session.collected_information?.shipping_details` vs. `session.shipping_details`, SDK error classes, webhook APIs).
- Migration plan: Align `backend/lambda/package.json` and `frontend/package.json` on a single current Stripe SDK major version, and run Lambda tests against `backend/lambda/node_modules`.

**Deprecated `@google/generative-ai` SDK:**
- Risk: `frontend/package.json` (line 18) depends on `@google/generative-ai` (`^0.24.1`), which Google deprecated in favor of `@google/genai`.
- Impact: No new feature support, security patches, or compatibility updates for newer Gemini models.
- Migration plan: Migrate `frontend/api/chatbot.js` to `@google/genai`.

**Undeclared AWS SDK Imports in Lambda Manifest:**
- Risk: `backend/lambda/webhook/index.mjs` (lines 2–3) imports `@aws-sdk/client-dynamodb` and `@aws-sdk/lib-dynamodb`, neither of which is listed in `backend/lambda/package.json`.
- Impact: Relies implicitly on the AWS Lambda Node.js managed runtime's bundled SDK versions, which change across runtime upgrades and break standalone Lambda packaging/testing.
- Migration plan: Declare `@aws-sdk/client-dynamodb` and `@aws-sdk/lib-dynamodb` explicitly in `backend/lambda/package.json` (or pin compatible peer/dev versions).

**Disabled Mapbox Attribution Control:**
- Risk: `frontend/src/components/VenuesMap/VenuesModal.jsx` (line 96) sets `attributionControl={false}` on `<Map>` without rendering custom Mapbox/OpenStreetMap attribution elsewhere.
- Impact: Potential Mapbox Terms of Service violation.
- Migration plan: Enable `attributionControl={true}` (compact mode) or display required Mapbox/OSM attribution inside the modal footer.

## Missing Critical Features

**User Order History & Post-Checkout Verification:**
- Problem: `localstack-init/init.sh` defines a `UserOrdersIndex` GSI on DynamoDB `orders` (`user_id`, `created_at`) and `backend/lambda/webhook/index.mjs` stores confirmed orders, but there is no API endpoint or UI for authenticated users to view their order history, and `/checkout/success` shows static confirmation copy (hardcoded `"Stripe Sandbox"`, line 19) without verifying a `session_id`.
- Blocks: Users cannot confirm order status, review past purchases, or distinguish failed/stale redirects from verified payments.

**Pre-Upload Scraping Validation Gate:**
- Problem: `.github/workflows/scraping.yml` uploads scraped outputs straight to production S3 and invalidates CloudFront without running sanity checks or schema assertions on the freshly generated JSONs.
- Blocks: Safe automated weekly updates without risking empty or corrupted production data.

**API Rate Limiting and Quota Protection:**
- Problem: Neither `frontend/api/chatbot.js` nor `backend/lambda/checkout/index.mjs` implements per-IP or per-user rate limiting.
- Blocks: Cost control and abuse resilience on paid third-party APIs (Gemini and Stripe).

## Test Coverage Gaps

**Zero Playwright E2E Tests Execute in CI:**
- What's not tested: The sole E2E spec (`frontend/tests/checkout.spec.ts`) skips when `STRIPE_SECRET_KEY` or `STRIPE_WEBHOOK_SECRET` is absent (line 148), and `.github/workflows/tests.yml` (lines 60–72) does not provide those secrets—so CI installs Chromium and executes `0` E2E tests. Core user flows (league selection, H2H Poisson matrix, ELO progression chart, leaderboard favorites, venues modal, chatbot, auth modal, language toggle) have no E2E tests at all.
- Files: `frontend/tests/checkout.spec.ts`, `.github/workflows/tests.yml`
- Risk: Regressions in Astro hydration, routing, CSP headers, and multi-island state synchronization (such as the `/checkout/success` cart-clearing race condition) pass CI undetected.
- Priority: High

**Test Theater in AI Security and Orders Persistence Suites:**
- What's not tested:
  - `tests/test_ai_security.mjs` is never run in CI, leaves `runChatbotTest()` as a no-op stub returning `true` (lines 8–19), and only greps `frontend/api/chatbot.js` source text via `fs.readFileSync`.
  - `frontend/src/tests/orders.test.js` mocks `@aws-sdk/lib-dynamodb` and asserts against its own mock without importing any application code.
- Files: `tests/test_ai_security.mjs`, `frontend/src/tests/orders.test.js`, `frontend/api/chatbot.js`
- Risk: False confidence in AI guardrails, CORS/SSRF defenses, and DynamoDB persistence logic.
- Priority: High

**Untested Backend Pipeline, Logo Sync, and Scraper Sub-Flows:**
- What's not tested:
  - `tests/test_pipeline.py` never imports or runs `backend/simulacion_final.py`; instead it re-implements a simplified ELO loop inline, leaving `ventana_tendencia`, `ratings_antes_tendencia`, `evolucion_elo`, `real_rank_map`, logo merging, and file export untested.
  - `backend/sync_logos.py`, `backend/analisis_enfrentamiento.py`, and scorer/classification scraping in `backend/league_scraping.py` (lines 164–367) have zero tests.
- Files: `backend/simulacion_final.py`, `backend/sync_logos.py`, `backend/analisis_enfrentamiento.py`, `backend/league_scraping.py`, `tests/test_pipeline.py`
- Risk: Silent data corruption in ELO trends, real-vs-ELO rank arrows, logos, or top scorers.
- Priority: High

**Untested Serverless APIs and Lambda Edge Cases:**
- What's not tested: `frontend/api/chatbot.js` has no unit tests for request validation, CORS, topic filtering, context injection, or Gemini error handling. `frontend/src/tests/webhook.test.js` omits duplicate-event idempotency (`ConditionalCheckFailedException`), missing `stripe-signature`, and base64-encoded bodies. `frontend/src/tests/checkout.test.js` omits malformed JSON bodies, duplicate `item.id` payloads, and idempotency-key collision behavior. `frontend/src/tests/integration.test.js` is skipped in CI.
- Files: `frontend/api/chatbot.js`, `backend/lambda/checkout/index.mjs`, `backend/lambda/webhook/index.mjs`, `frontend/src/tests/checkout.test.js`, `frontend/src/tests/webhook.test.js`, `frontend/src/tests/integration.test.js`
- Risk: Payment processing and AI endpoint regressions in production.
- Priority: High

**Untested Frontend Components and Stores:**
- What's not tested: `AuthWidget.jsx`, `FavoritesDashboard.jsx`, `PointsEvolution.jsx`, `TeamScorers.jsx`, `VenuesModal.jsx`, `Footer.jsx`, `authStore.js`, `favoritesStore.js`, `languageStore.js`, and `useTranslation.js` have zero unit tests.
- Files: `frontend/src/components/Auth/AuthWidget.jsx`, `frontend/src/components/FavoritesDashboard/FavoritesDashboard.jsx`, `frontend/src/components/PointsEvolution/PointsEvolution.jsx`, `frontend/src/components/TeamScorers/TeamScorers.jsx`, `frontend/src/components/VenuesMap/VenuesModal.jsx`, `frontend/src/components/Footer/Footer.jsx`, `frontend/src/stores/authStore.js`, `frontend/src/stores/favoritesStore.js`, `frontend/src/store/languageStore.js`, `frontend/src/hooks/useTranslation.js`
- Risk: Regressions in auth null-safety, optimistic favorite rollbacks, chart rendering, accessibility, and translations go undetected.
- Priority: Medium

---

*Concerns audit: 2026-12-11*
