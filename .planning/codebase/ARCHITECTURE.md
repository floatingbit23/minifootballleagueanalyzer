<!-- refreshed: 2026-12-11 -->
# Architecture

**Analysis Date:** 2026-12-11

## System Overview

MiniFootballLeagueAnalyzer is a decoupled, three-subsystem platform combining an automated Python analytics pipeline, an Astro 6 + React 19 Static Site Generation (SSG) web application with Vercel serverless AI endpoints, and an AWS serverless e-commerce backend.

```text
┌────────────────────────────────────────────────────────────────────────────┐
│                  1. Offline Scraping & Analytics Pipeline                  │
│             GitHub Actions (Wed 02:00 UTC) / Local Python CLI              │
├──────────────────────┬───────────────────────┬─────────────────────────────┤
│  league_scraping.py  │     sync_logos.py     │     simulacion_final.py     │
│  Selenium + BS4      │  Pillow -> 128px WebP │  SistemaElo (elo_system.py) │
│  `backend/`          │  `backend/`           │  `backend/`                 │
└──────────┬───────────┴───────────┬───────────┴──────────────┬──────────────┘
           │ writes `jsons/`       │ writes `frontend/public/ │ writes `elo_rankings.json`
           │                       │ images/{teams,players}/` │ & `stats/*_stats.json`
           ▼                       ▼                          ▼
┌────────────────────────────────────────────────────────────────────────────┐
│                    AWS S3 + Amazon CloudFront CDN                          │
│   `/elo_rankings.json` · `/stats/*` · `/images/*` · `/products/products.json`
└──────────────┬───────────────────────────────────────┬─────────────────────┘
               │ runtime fetch / SSG build fetch       │ catalog validation
               ▼                                       ▼
┌─────────────────────────────────────────┐ ┌────────────────────────────────┐
│   2. Frontend & AI Layer (Vercel)       │ │ 3. E-Commerce Serverless (AWS) │
├────────────────────┬────────────────────┤ ├───────────────┬────────────────┤
│ Astro 6 SSG Pages  │ Vercel API Routes  │ │ API Gateway   │ Stripe API &   │
│ + React 19 Islands │ `/api/chatbot`     │ │ HTTP API      │ Webhooks       │
│ `frontend/src/`    │ `/api/list-models` │ │ POST /checkout│ POST /webhook  │
│                    │ `frontend/api/`    │ │ `backend/lambda/`              │
└────┬──────────┬────┴─────────┬──────────┘ └───────┬───────┴────────┬───────┘
     │          │              │                    │                │
     ▼          ▼              ▼                    ▼                ▼
┌──────────┐ ┌────────┐ ┌─────────────┐      ┌─────────────┐  ┌──────────────┐
│ Supabase │ │ Mapbox │ │ Google      │      │ Supabase    │  │ Amazon       │
│ Auth &   │ │ GL JS  │ │ Gemini 2.5  │      │ /auth/v1/   │  │ DynamoDB     │
│ Postgres │ │ Tiles  │ │ Flash API   │      │ user (JWT)  │  │ `orders`     │
└──────────┘ └────────┘ └─────────────┘      └─────────────┘  └──────────────┘
```

## Component Responsibilities

| Component | Responsibility | File |
|-----------|----------------|------|
| Web Scraper | Scrapes match results, top scorers, and official standings for 9 leagues from `minifootballleagues.com` | `backend/league_scraping.py` |
| Asset Optimizer | Downloads team logos & player avatars, converts to 128px MD5-named WebP, rewrites JSON paths | `backend/sync_logos.py` |
| ELO Engine | Implements goal-margin & time-decay ELO rating updates and win-probability formula | `backend/elo_system.py` |
| Batch Simulator | Runs ELO chronologically per league, computes trends & history, exports frontend JSONs | `backend/simulacion_final.py` |
| CLI H2H Analyzer | Standalone CLI tool computing Poisson scoreline probabilities from raw match JSONs | `backend/analisis_enfrentamiento.py` |
| Checkout Lambda | Verifies Supabase JWT, validates cart against S3 catalog, creates idempotent Stripe Checkout session | `backend/lambda/checkout/index.mjs` |
| Webhook Lambda | Verifies Stripe signature, fetches line items, persists paid orders idempotently in DynamoDB | `backend/lambda/webhook/index.mjs` |
| Base Astro Layout | Renders HTML shell, preloads local fonts/CloudFront, mounts persistent Islands (`Header`, `Footer`, `ChatbotWidget`) | `frontend/src/layouts/Layout.astro` |
| Analytics Dashboard Island | Fetches ELO rankings & league scorers, computes client-side H2H ELO probabilities, coordinates visualizations | `frontend/src/components/Home/Home.jsx` |
| Poisson Matrix Visualizer | Computes and renders 7×7 Poisson scoreline grid and 1X2 / xG summary panels | `frontend/src/components/MatrixChart/MatrixChart.jsx` |
| Power Ranking Table | Renders ELO vs. real classification table with optimistic favorite toggles | `frontend/src/components/Leaderboard/Leaderboard.jsx` |
| ELO Evolution Chart | Renders matchday-by-matchday Chart.js line chart and 4-match form comparison | `frontend/src/components/PointsEvolution/PointsEvolution.jsx` |
| Navigation & Modals Shell | Coordinates navigation, language toggle, `AuthWidget`, `FavoritesDashboard`, `VenuesModal`, and `CartDrawer` | `frontend/src/components/Header/Header.jsx` |
| Storefront & Cart | Build-time S3 catalog grid (`store.astro` + `StoreWidget.jsx`) and client-side checkout drawer (`CartDrawer.jsx`) | `frontend/src/components/Store/StoreWidget.jsx`, `frontend/src/components/Store/CartDrawer.jsx` |
| AI Analyst Endpoint | Serverless RAG-lite proxy injecting CloudFront ELO rankings into Gemini `gemini-2.5-flash` | `frontend/api/chatbot.js` |
| Cross-Island State Stores | Reactive Nanostores atoms for i18n, Supabase auth session, favorites, and per-user cart | `frontend/src/store/languageStore.js`, `frontend/src/stores/*.js` |

## Pattern Overview

**Overall:** Jamstack / Astro Islands Architecture backed by an asynchronous batch ETL pipeline and domain-segregated serverless functions (Vercel Functions for AI, AWS Lambda for payments).

**Key Characteristics:**
- **Static-first delivery with CDN-backed JSON data:** Astro pre-renders static HTML shells (`frontend/dist/`), while dynamic league datasets (`elo_rankings.json`, `stats/*_stats.json`) and optimized WebP assets are served from AWS S3 via Amazon CloudFront.
- **Zero-backend analytical interactivity:** ELO win probabilities and the 7×7 Poisson scoreline matrix are calculated instantaneously in the browser (`Home.jsx`, `MatrixChart.jsx`), avoiding server round-trips when users switch leagues or H2H matchups.
- **Selective Island Hydration:** Astro hydrates components by priority — `Header`, `Home`, and `StoreWidget` use `client:load`, `Footer` uses `client:visible`, and `ChatbotWidget` uses `client:idle`.
- **Framework-agnostic cross-island state:** Independent React islands share state without a shared React root context by subscribing to Nanostores atoms via `@nanostores/react`.
- **Server-side price & payment integrity:** Cart items live in browser `localStorage`, but checkout validates item IDs, quantities, and prices strictly against the S3 catalog inside AWS Lambda before creating a Stripe session.

## Layers

**Data Ingestion & Analytics Layer (Python):**
- Purpose: Extract external match/player/table data, optimize media assets, and compute time-decayed ELO ratings and trend histories.
- Location: `backend/`
- Contains: Selenium scraper (`league_scraping.py`), Pillow asset synchronizer (`sync_logos.py`), ELO math class (`elo_system.py`), batch exporter (`simulacion_final.py`), and ad-hoc CLI scripts (`analisis_enfrentamiento.py`, `grafico_puntos.py`).
- Depends on: `minifootballleagues.com`, Chrome WebDriver, `jsons/` raw data directory.
- Used by: `.github/workflows/scraping.yml` (uploads outputs to AWS S3 + invalidates CloudFront) and local developers refreshing `frontend/public/`.

**Static Distribution & CDN Layer (AWS S3 + CloudFront + Vercel Edge):**
- Purpose: Serve immutable images, weekly-refreshed analytics JSONs, and the e-commerce product catalog with edge caching and security headers.
- Location: Configured via `.github/workflows/scraping.yml`, `frontend/vercel.json`, and `frontend/astro.config.mjs` (local dev proxy).
- Contains: `elo_rankings.json`, `stats/*_stats.json`, `images/{teams,players}/*`, `products/products.json`.
- Depends on: Python pipeline outputs and S3 bucket `mfl-analyzer-data`.
- Used by: `frontend/src/components/Home/Home.jsx`, `frontend/src/pages/store.astro`, `frontend/src/components/Store/CartDrawer.jsx`, `frontend/api/chatbot.js`, `backend/lambda/checkout/index.mjs`.

**Presentation & Islands Layer (Astro + React):**
- Purpose: Render multi-page routes (`/`, `/store`, `/checkout/success`, `/checkout/cancel`) and interactive dashboards, charts, maps, and drawers.
- Location: `frontend/src/layouts/`, `frontend/src/pages/`, `frontend/src/components/`
- Contains: Astro layouts/pages, React 19 components with co-located CSS files, static venue coordinates (`frontend/src/data/venues.js`), and bilingual UI strings (`frontend/src/i18n/traducciones.js`).
- Depends on: Nanostores (`store/`, `stores/`), `useTranslation` hook (`frontend/src/hooks/useTranslation.js`), `supabase` client (`frontend/src/lib/supabase.js`), CloudFront JSONs, `/api/chatbot`, AWS API Gateway.
- Used by: End-user browser sessions.

**Client State & Integration Layer:**
- Purpose: Coordinate reactive state across Astro islands and encapsulate Supabase Auth, Postgres favorites, and `localStorage` persistence.
- Location: `frontend/src/stores/`, `frontend/src/store/`, `frontend/src/lib/`, `frontend/src/hooks/`
- Contains: `authStore.js`, `favoritesStore.js`, `cartStore.js`, `languageStore.js`, `supabase.js`, `useTranslation.js`.
- Depends on: `nanostores`, `@supabase/supabase-js`, browser `localStorage`.
- Used by: React islands across all pages.

**Serverless API & E-Commerce Layer (Vercel Functions + AWS Lambda):**
- Purpose: Protect secret API keys (`GEMINI_API_KEY`, `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`), enforce auth/input rules, and persist confirmed e-commerce orders.
- Location: `frontend/api/` (Vercel), `backend/lambda/` (AWS Lambda)
- Contains: Gemini chatbot handler (`frontend/api/chatbot.js`), Gemini model lister (`frontend/api/list-models.js`), Stripe checkout creator (`backend/lambda/checkout/index.mjs`), Stripe webhook processor (`backend/lambda/webhook/index.mjs`).
- Depends on: Google Generative AI SDK, Stripe SDK, AWS SDK DynamoDB DocumentClient, Supabase Auth REST API, CloudFront/S3 JSONs.
- Used by: `ChatbotWidget.jsx`, `CartDrawer.jsx`, and Stripe webhook delivery.

## Data Flow

### 1. Weekly Scraping to Live Dashboard Path

1. GitHub Actions triggers `.github/workflows/scraping.yml` every Wednesday at 02:00 UTC (or via `workflow_dispatch`).
2. `backend/league_scraping.py` launches headless Chrome, iterates 9 configured leagues (`competiciones` at `backend/league_scraping.py:92`), and writes raw files to `jsons/<league>.json`, `jsons/stats/<league>_stats.json`, and `jsons/classification/<league>_class.json`.
3. `backend/sync_logos.py` walks `jsons/` (plus existing `frontend/public/` JSONs), downloads unique team crest and player avatar URLs, resizes to max 128px WebP under `frontend/public/images/{teams,players}/<md5>.webp`, and overwrites JSON URLs with `/images/...` paths.
4. `backend/simulacion_final.py` globs `jsons/*.json`, sorts matches by `jornada`, feeds each match into `SistemaElo.actualizar_ratings()` (`backend/elo_system.py:31`), snapshots pre-trend ratings at the 60% matchday mark (`jornada_corte`), joins official standings from `jsons/classification/`, writes `frontend/public/elo_rankings.json`, and copies `*_stats.json` to `frontend/public/stats/`.
5. Workflow assumes an AWS IAM role via OIDC, uploads `elo_rankings.json`, `stats/`, and `images/` to S3 with `max-age=31536000`, and invalidates CloudFront only for `/elo_rankings.json` and `/stats/*`.
6. In the browser, `frontend/src/components/Home/Home.jsx` (`Home.jsx:153-224`) fetches `elo_rankings.json` on mount and `<league>_stats.json` on league selection (via Vite proxy `/s3-cdn` locally or `PUBLIC_CLOUDFRONT_URL` in production), rewrites `/images/` paths to CloudFront URLs, and derives H2H probabilities + Poisson matrices in-memory (`MatrixChart.jsx:35`, `PointsEvolution.jsx:28`).

### 2. AI Chatbot Query Path

1. User selects an optional league filter chip and clicks a preset question in `frontend/src/components/ChatbotWidget/ChatbotWidget.jsx` (`ChatbotWidget.jsx:49`).
2. Widget sends `POST /api/chatbot` with `{ question, context }` to `frontend/api/chatbot.js`.
3. Handler validates CORS origin, HTTP method, question length (≤ 500 chars), and Spanish topic allowlist (`ALLOWED_TOPICS` at `frontend/api/chatbot.js:55`).
4. Handler fetches `elo_rankings.json` from `PUBLIC_CLOUDFRONT_URL` (or the request host fallback) and serializes all 9 leagues into plain text inside the Gemini `systemInstruction`.
5. Handler calls `@google/generative-ai` (`gemini-2.5-flash`) and returns `{ answer }` to the widget.

### 3. E-Commerce Checkout & Order Persistence Path

1. At Astro SSG build time, `frontend/src/pages/store.astro` (`store.astro:5-16`) fetches `products/products.json` directly from S3 and passes `products` to `StoreWidget.jsx`.
2. Authenticated users add items to `cartStore` (`frontend/src/stores/cartStore.js`), which persists per-user carts in `localStorage` under `mfl_cart_<user.id>` and synchronizes automatically with `userStore`.
3. `frontend/src/components/Store/CartDrawer.jsx` (`CartDrawer.jsx:22-52`) independently fetches `products/products.json` at runtime via CloudFront (`/s3-cdn` locally) to resolve item names/prices/images.
4. Clicking "Proceder al Pago" (`CartDrawer.jsx:116`) retrieves the active Supabase JWT via `supabase.auth.getSession()` and sends `POST /checkout` with `Authorization: Bearer <access_token>` and `{ items, success_url, cancel_url }` to API Gateway (`/checkout-api` locally, `PUBLIC_API_GATEWAY_URL` in prod).
5. `backend/lambda/checkout/index.mjs` validates the JWT against `${SUPABASE_URL}/auth/v1/user`, fetches/caches (5-min TTL) `products/products.json` from S3, enforces integer quantities `[1..9]`, hashes `${userId}:${sortedItems}` with SHA-256 as a Stripe `idempotencyKey`, creates a Stripe Checkout Session (EUR, `ES` shipping, `metadata.user_id`), and returns `{ url }`.
6. Browser redirects to Stripe Checkout. Upon payment completion:
   - Stripe redirects the user to `frontend/src/pages/checkout/success.astro`, whose inline `<script>` calls `clearCart()` (`success.astro:172-176`).
   - Stripe asynchronously delivers `checkout.session.completed` to `POST /webhook` (`backend/lambda/webhook/index.mjs`), which verifies `stripe-signature`, calls `stripe.checkout.sessions.listLineItems(session.id)`, and writes the order to DynamoDB `orders` with `ConditionExpression: 'attribute_not_exists(order_id)'`.

### 4. Authentication & Favorites Sync Path

1. `Header` (`client:load`) mounts `AuthWidget.jsx`, which calls `initAuth()` (`frontend/src/stores/authStore.js:9`) in `useEffect` to read the existing Supabase session and subscribe to `supabase.auth.onAuthStateChange`.
2. `favoritesStore.js` (`favoritesStore.js:39`) and `cartStore.js` (`cartStore.js:21`) attach module-level `userStore.listen()` subscribers: on login, favorites load from Supabase table `user_favorites` and the user's cart hydrates from `localStorage`; on logout, both clear.
3. Clicking a star in `Leaderboard.jsx` or removing an item in `FavoritesDashboard.jsx` calls `toggleFavorite()` (`favoritesStore.js:54`), which applies an optimistic Nanostores update before executing Supabase `insert`/`delete`, rolling back via `fetchFavorites()` on failure.

**State Management:**
- **Global cross-island state:** Nanostores atoms (`languageStore`, `userStore`, `authLoadingStore`, `favoritesStore`, `isFavoritesLoading`, `cartStore`, `isCartOpen`) consumed via `useStore()` from `@nanostores/react`.
- **Component-local UI state:** React `useState`/`useMemo` inside `Home.jsx` (selected league/teams, fetched rankings/stats), `ChatbotWidget.jsx` (chat transcript, league context), `VenuesModal.jsx` (Mapbox style & selected venue), and `Footer.jsx` (native `<dialog>` contact modal).

## Key Abstractions

**`SistemaElo` (`backend/elo_system.py`):**
- Purpose: Encapsulates rating storage (default `1500`), expected win probability (`1 / (1 + 10^((Rb - Ra) / 400))`), goal-margin multiplier (`1 + 0.5 * sqrt(|gd|)`), and linear time-decay (`0.5 + (jornada / total_jornadas) * 0.5`).
- Examples: `backend/elo_system.py`, consumed by `backend/simulacion_final.py` and `backend/analisis_enfrentamiento.py`.
- Pattern: Stateful per-league domain service (instantiated fresh per league to isolate ratings).

**Nanostores Reactive Store + Auth Listener Pattern (`frontend/src/stores/*.js`):**
- Purpose: Share state across isolated Astro React islands while synchronizing automatically with Supabase authentication lifecycle events.
- Examples: `frontend/src/stores/authStore.js`, `frontend/src/stores/favoritesStore.js`, `frontend/src/stores/cartStore.js`, `frontend/src/store/languageStore.js`.
- Pattern: Module-level `atom()` singletons with side-effectful `userStore.listen(...)` subscriptions and exported action functions (`initAuth`, `toggleFavorite`, `addToCart`, `updateQuantity`, `removeFromCart`, `clearCart`, `toggleLanguage`).

**Environment-Aware CDN / API Resolution Helper:**
- Purpose: Route browser requests through Astro/Vite dev proxies (`/s3-cdn`, `/checkout-api`) during local development (`localhost`, `127.0.0.1`, `.ngrok-free.app`) to bypass CORS, while targeting `PUBLIC_CLOUDFRONT_URL` and `PUBLIC_API_GATEWAY_URL` in production.
- Examples: `frontend/src/components/Home/Home.jsx:160-171`, `frontend/src/components/Store/CartDrawer.jsx:26-34`, `frontend/src/components/Store/CartDrawer.jsx:139-146`, paired with proxy rules in `frontend/astro.config.mjs:23-34`.
- Pattern: Inline runtime hostname check (`import.meta.env.DEV || isLocal`).

**`useTranslation` i18n Hook (`frontend/src/hooks/useTranslation.js`):**
- Purpose: Provide reactive ES/EN string lookup across React islands from `frontend/src/i18n/traducciones.js`.
- Examples: Used in `Header.jsx`, `Home.jsx`, `Leaderboard.jsx`, `MatrixChart.jsx`, `PointsEvolution.jsx`, `TeamScorers.jsx`.
- Pattern: Custom hook wrapping `useStore(languageStore)` with fallback-to-key lookup `ui[language][key] || key`.

## Entry Points

**Web Application Pages (`frontend/src/pages/`):**
- Location: `frontend/src/pages/index.astro`, `frontend/src/pages/store.astro`, `frontend/src/pages/checkout/success.astro`, `frontend/src/pages/checkout/cancel.astro`
- Triggers: Static routes served by Vercel (or `astro dev` on `127.0.0.1:4321`).
- Responsibilities: Wrap page-specific islands inside `frontend/src/layouts/Layout.astro`, fetch build-time S3 catalog for `/store`, and clear cart state on `/checkout/success`.

**Vercel Serverless API Endpoints (`frontend/api/`):**
- Location: `frontend/api/chatbot.js`, `frontend/api/list-models.js`
- Triggers: HTTP requests to `/api/chatbot` (POST) and `/api/list-models` (GET) on Vercel deployment.
- Responsibilities: Execute server-side Google Gemini API calls with ELO context injection.

**AWS Lambda Functions (`backend/lambda/`):**
- Location: `backend/lambda/checkout/index.mjs`, `backend/lambda/webhook/index.mjs`
- Triggers: Amazon API Gateway HTTP API routes `POST /checkout` and `POST /webhook`.
- Responsibilities: Authenticate checkout requests, create Stripe sessions, verify Stripe webhooks, and persist orders to DynamoDB.

**Python Pipeline Scripts (`backend/`):**
- Location: `backend/league_scraping.py`, `backend/sync_logos.py`, `backend/simulacion_final.py`, `backend/analisis_enfrentamiento.py`, `backend/grafico_puntos.py`
- Triggers: Weekly GitHub Actions cron (`.github/workflows/scraping.yml`) or manual CLI invocation from the repository root (`python backend/<script>.py`).
- Responsibilities: Scrape raw data, optimize logos/avatars, compute ELO rankings, and export JSON artifacts.

## Architectural Constraints

- **Threading / Execution Model:**
  - Python scraping (`backend/league_scraping.py`) runs sequentially in a single headless Chrome WebDriver session with explicit sleeps (`WebDriverWait` + `time.sleep`).
  - Frontend runs on the browser main thread, with Mapbox GL explicitly offloaded to a Vite CSP Web Worker (`mapboxgl.workerClass = MapboxWorker` in `frontend/src/components/VenuesMap/VenuesModal.jsx:4-8`) to comply with the strict CSP in `frontend/vercel.json:39` (`worker-src 'self' blob:`).
- **Global State:**
  - Frontend module-level singletons: `frontend/src/lib/supabase.js` (`supabase` client), `frontend/src/store/languageStore.js` (`languageStore`), `frontend/src/stores/authStore.js` (`userStore`, `authLoadingStore`), `frontend/src/stores/favoritesStore.js` (`favoritesStore`, `isFavoritesLoading`), `frontend/src/stores/cartStore.js` (`cartStore`, `isCartOpen`).
  - Lambda warm-start module-level state: `cachedProducts` / `lastFetchTime` (5-min in-memory cache) in `backend/lambda/checkout/index.mjs:4-6`; `ddbClient`, `docClient`, and `stripe` singletons in `backend/lambda/webhook/index.mjs:6-12`.
- **Circular Imports:** None detected across `frontend/src/` or `backend/`. Store dependency graph is strictly acyclic (`lib/supabase.js` -> `stores/authStore.js` -> `stores/favoritesStore.js` and `stores/cartStore.js`).
- **Working-Directory Coupling:** `backend/league_scraping.py`, `backend/simulacion_final.py`, and `backend/analisis_enfrentamiento.py` rely on relative paths (`jsons/`, `frontend/public/`) and must be executed from the repository root (only `backend/sync_logos.py` resolves `BASE_DIR = Path(__file__).resolve().parent.parent`).
- **Runtime Environment Constraints:** Astro 6 requires Node.js `>= 22.12.0`; Python backend targets Python `3.10` with system Google Chrome installed for Selenium; Vercel enforces strict CSP headers in `frontend/vercel.json` whitelisting only Supabase, Google Accounts, CloudFront (`d2j5qbs4vf6bj9.cloudfront.net`), Mapbox, Vercel Live, and AWS API Gateway (`*.execute-api.eu-west-1.amazonaws.com`).
- **Data Freshness vs. Git Repository:** Generated analytics files (`frontend/public/elo_rankings.json`, `frontend/public/stats/*`, `frontend/public/images/*`) are published directly to S3/CloudFront by CI and are not present in git; local dev relies on the Vite `/s3-cdn` proxy unless `simulacion_final.py` is run locally.

## Anti-Patterns

### Split Nanostores Directories (`store/` vs `stores/`)

**What happens:** `languageStore.js` lives under `frontend/src/store/languageStore.js` (singular), while `authStore.js`, `cartStore.js`, and `favoritesStore.js` live under `frontend/src/stores/` (plural).
**Why it's wrong:** Forces contributors to remember two directory conventions for identical Nanostores modules and breaks mental consistency when adding new client stores.
**Do this instead:** Place all new Nanostores modules in `frontend/src/stores/` (following `frontend/src/stores/cartStore.js`) and consolidate `languageStore.js` there when refactoring.

### Duplicated Hardcoded League Registries & Infrastructure URLs

**What happens:** The 9 league IDs and labels are duplicated across `backend/league_scraping.py:92-102`, `frontend/src/components/Home/Home.jsx:16-26`, `frontend/src/components/ChatbotWidget/ChatbotWidget.jsx:18-28`, and twice inside `frontend/api/chatbot.js:31-41` and `145-155`. Similarly, CloudFront/S3/API Gateway hostnames are hardcoded in `frontend/astro.config.mjs`, `frontend/vercel.json`, `frontend/src/pages/store.astro:5`, and `backend/lambda/checkout/index.mjs:13`.
**Why it's wrong:** Adding a new division or rotating an S3/CloudFront/API Gateway domain requires editing 4–6 files across Python and JavaScript, risking silent drift.
**Do this instead:** Centralize league metadata in a shared frontend module (e.g. `frontend/src/data/leagues.js`) and read all CDN/S3/API endpoints exclusively from environment variables (`PUBLIC_CLOUDFRONT_URL`, `PUBLIC_API_GATEWAY_URL`, `PRODUCTS_JSON_URL`).

### Unchecked Nullable `supabase` Singleton in `authStore.js`

**What happens:** `frontend/src/lib/supabase.js:12-15` explicitly exports `supabase = null` when `PUBLIC_SUPABASE_URL` or `PUBLIC_SUPABASE_ANON_KEY` are absent, documenting that callers must check `supabase !== null`. However, `frontend/src/stores/authStore.js:12` calls `supabase.auth.getSession()` unconditionally without a null guard.
**Why it's wrong:** Causes an unhandled runtime TypeError during client hydration whenever Supabase environment variables are omitted.
**Do this instead:** Guard `if (!supabase) { authLoadingStore.set(false); return; }` at the start of `initAuth()` in `frontend/src/stores/authStore.js` and before Supabase queries in `frontend/src/stores/favoritesStore.js`.

### Unauthenticated Diagnostic Serverless Endpoint

**What happens:** `frontend/api/list-models.js` is deployed alongside `/api/chatbot` and proxies `GET https://generativelanguage.googleapis.com/v1beta/models?key=${process.env.GEMINI_API_KEY}` with no authentication, method restriction, or CORS policy.
**Why it's wrong:** Exposes a public unauthenticated relay consuming server-side Gemini API quota and leaks raw upstream error messages (`error.message`).
**Do this instead:** Remove diagnostic endpoints from `frontend/api/` before deployment or gate them behind explicit environment/auth checks like `frontend/api/chatbot.js`.

### Inconsistent Product Catalog Fetching (Build-Time S3 vs. Runtime CloudFront)

**What happens:** `frontend/src/pages/store.astro:5` fetches `products.json` directly from a hardcoded S3 URL at Astro SSG build time, whereas `frontend/src/components/Store/CartDrawer.jsx:34` fetches `products.json` at runtime from CloudFront (`/s3-cdn` or `PUBLIC_CLOUDFRONT_URL`).
**Why it's wrong:** Price or product updates in S3 immediately appear in the cart drawer and Lambda checkout validation, while the rendered `/store` product cards display stale build-time prices until the next Vercel rebuild.
**Do this instead:** Fetch the catalog from a single canonical CDN source (`PUBLIC_CLOUDFRONT_URL/products/products.json`) consistently, or trigger a Vercel deploy hook when `products.json` changes.

## Error Handling

**Strategy:** Defensive try/catch boundaries per layer with graceful UI fallbacks and HTTP status semantics tuned to upstream retry policies.

**Patterns:**
- **Python Pipeline (`backend/`):** Per-match and per-league `try/except` blocks print Spanish diagnostic messages and skip malformed entries without aborting the batch (`league_scraping.py:65`, `simulacion_final.py:154`); `sync_logos.py:139` falls back to retaining the original external image URL on download/Pillow errors.
- **Frontend Islands (`frontend/src/`):** Data fetches fail softly to empty arrays (`setStatsData([])` in `Home.jsx:215`), broken images swap to local province flags or default logos via `onError` handlers (`Leaderboard.jsx:104`, `MatrixChart.jsx:132`, `TeamScorers.jsx:44`), and optimistic favorite writes roll back via `fetchFavorites()` on Supabase errors (`favoritesStore.js:90-94`).
- **Vercel AI API (`frontend/api/chatbot.js`):** Returns structured HTTP `400`/`405`/`500` JSON errors, logs only `err.message` to avoid secret leakage, and returns a polite `200` deflection message for out-of-scope topics.
- **AWS Lambda E-Commerce (`backend/lambda/`):**
  - `checkout/index.mjs` returns `401` on missing/invalid Supabase JWT, `400` on invalid cart/quantities/product IDs, and `500` on S3/Stripe failures.
  - `webhook/index.mjs` returns `400` on invalid Stripe signature, `200` on ignored event types or duplicate DynamoDB `ConditionalCheckFailedException` (idempotent acknowledgement), and intentionally returns `500` on transient DynamoDB write failures so Stripe retries with exponential backoff (`webhook/index.mjs:130-139`).

## Cross-Cutting Concerns

**Logging:**
- Python scripts log progress and errors to stdout via `print()` (including an ASCII progress bar in `backend/sync_logos.py:58`).
- Frontend components use `console.error()` (gated by `if (import.meta.env.DEV)` in `CartDrawer.jsx`, ungated in `Home.jsx`, `Footer.jsx`, and stores).
- Serverless handlers (`frontend/api/chatbot.js`, `backend/lambda/*/index.mjs`) use `console.error()`/`console.warn()` routed to Vercel Logs and AWS CloudWatch Logs.

**Validation:**
- Checkout cart validation is enforced both in client UI (`cartStore.js:75` bounds quantities to `[1..9]`) and authoritatively server-side in `backend/lambda/checkout/index.mjs:105-170` (array check, integer `0 < q < 10`, S3 catalog membership, server-sourced EUR unit price).
- Chatbot input validation enforces string non-emptiness, ≤ 500 characters, origin allowlisting, and keyword topic allowlisting in `frontend/api/chatbot.js:95-133`.
- React components use runtime `PropTypes` validation in `Home.jsx`, `Leaderboard.jsx`, `MatrixChart.jsx`, and `TeamScorers.jsx`.

**Authentication:**
- Managed by Supabase Auth (`frontend/src/lib/supabase.js`, `frontend/src/components/Auth/AuthWidget.jsx`), supporting Email/Password and Google OAuth.
- Client favorites rely on Supabase Row-Level Security / `user_id` matching (`favoritesStore.js`).
- E-commerce checkout passes the Supabase JWT in `Authorization: Bearer <token>`, which `backend/lambda/checkout/index.mjs:60-74` verifies live against `${SUPABASE_URL}/auth/v1/user` before stamping `metadata.user_id` onto the Stripe Checkout Session.

---

*Architecture analysis: 2026-12-11*
