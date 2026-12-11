# Codebase Structure

**Analysis Date:** 2026-12-11

## Directory Layout

```text
minifootballleagueanalyzer/
├── .agent/                      # Legacy/project-local agent rules & league analyst skill
│   └── skills/
├── .agents/                     # Project-committed AI agent skills (accessibility, seo, vercel, etc.)
│   └── skills/
├── .github/
│   └── workflows/               # Active GitHub Actions CI/CD pipelines (scraping.yml, tests.yml)
├── .planning/                   # GSD planning & codebase analysis docs (gitignored)
│   └── codebase/
├── backend/                     # Python scraping/ELO pipeline + AWS Lambda e-commerce functions
│   ├── lambda/                  # Node.js ESM AWS Lambda handlers & deployment guide
│   │   ├── checkout/            # POST /checkout Stripe session Lambda
│   │   └── webhook/             # POST /webhook Stripe -> DynamoDB Lambda
│   ├── analisis_enfrentamiento.py
│   ├── elo_system.py
│   ├── grafico_puntos.py
│   ├── league_scraping.py
│   ├── simulacion_final.py
│   └── sync_logos.py
├── frontend/                    # Astro 6 + React 19 web application & Vercel serverless APIs
│   ├── .github/workflows/       # Nested Playwright workflow (inactive; root .github/ is authoritative)
│   ├── api/                     # Vercel Serverless Functions (/api/chatbot, /api/list-models)
│   ├── dist/                    # Generated Astro static build output (gitignored)
│   ├── public/                  # Static web assets & pipeline output target (elo_rankings.json, stats/, images/)
│   │   ├── fonts/               # Self-hosted Inter variable WOFF2 font
│   │   └── stats/               # Local target directory for copied *_stats.json files
│   ├── src/
│   │   ├── assets/              # Bundled/optimized UI images (flags, logos)
│   │   ├── components/          # Feature-grouped React 19 islands (JSX + co-located CSS + unit tests)
│   │   │   ├── Auth/
│   │   │   ├── ChatbotWidget/
│   │   │   ├── FavoritesDashboard/
│   │   │   ├── Footer/
│   │   │   ├── Header/
│   │   │   ├── Home/
│   │   │   ├── Leaderboard/
│   │   │   ├── MatrixChart/
│   │   │   ├── PointsEvolution/
│   │   │   ├── Store/
│   │   │   ├── TeamScorers/
│   │   │   └── VenuesMap/
│   │   ├── data/                # Static domain data modules (venues.js)
│   │   ├── hooks/               # Custom React hooks (useTranslation.js)
│   │   ├── i18n/                # Bilingual ES/EN UI dictionary (traducciones.js)
│   │   ├── layouts/             # Astro page layouts (Layout.astro)
│   │   ├── lib/                 # External SDK clients (supabase.js)
│   │   ├── pages/               # Astro file-based routes (index.astro, store.astro, checkout/*)
│   │   ├── store/               # Legacy singular store directory (languageStore.js)
│   │   ├── stores/              # Primary Nanostores state modules (auth, cart, favorites)
│   │   ├── tests/               # Vitest integration & Lambda/store unit test suites
│   │   ├── index.css            # Global CSS reset, theme tokens, and base styles
│   │   └── test-setup.ts        # Vitest jsdom setup file
│   ├── tests/                   # Playwright E2E browser test specs
│   ├── astro.config.mjs         # Astro 6 & Vite proxy/build configuration
│   ├── eslint.config.js         # ESLint 9 flat configuration
│   ├── package.json             # Frontend scripts & dependencies
│   ├── playwright.config.ts     # Playwright E2E runner configuration
│   ├── tsconfig.json            # TypeScript/JSX & @/* alias configuration
│   ├── vercel.json              # Vercel redirects, CSP, and cache headers
│   └── vitest.config.ts         # Vitest runner & module alias configuration
├── images/                      # README documentation screenshots
├── jsons/                       # Raw scraped match data (inputs to ELO simulation)
│   ├── classification/          # Official scraped league point tables (*_class.json)
│   └── stats/                   # Scraped top scorer lists (*_stats.json)
├── localstack-init/             # LocalStack bootstrap scripts & seed product catalog
├── tests/                       # Backend pytest suite + AI security test script
│   └── data/                    # HTML scraping fixture (sample_league.html)
├── AGENTS.md                    # Repository engineering guide
├── docker-compose.yml           # LocalStack Docker setup for local S3/DynamoDB emulation
├── package.json                 # Root Node dependencies (AWS SDK, Stripe, JWT for root/lambda tests)
├── .pre-commit-config.yaml      # Pre-commit hook configuration
├── pyproject.toml               # Pytest & Pyright configuration (adds backend/ to pythonpath)
├── README.md / README_EN.md     # Bilingual root documentation (Spanish / English)
└── requirements.txt             # Python backend dependencies
```

## Directory Purposes

**`backend/`:**
- Purpose: Hosts the Python ETL/analytics scripts and the Node.js AWS Lambda e-commerce services.
- Contains: Python `.py` pipeline modules at the top level and Node.js ESM `.mjs` handlers inside `backend/lambda/`.
- Key files: `backend/league_scraping.py`, `backend/sync_logos.py`, `backend/elo_system.py`, `backend/simulacion_final.py`, `backend/lambda/checkout/index.mjs`, `backend/lambda/webhook/index.mjs`.

**`backend/lambda/`:**
- Purpose: Serverless e-commerce payment and order persistence microservices deployed behind AWS API Gateway.
- Contains: `checkout/index.mjs`, `webhook/index.mjs`, `package.json`, `README.md`, and `diagrama.png`.
- Key files: `backend/lambda/checkout/index.mjs`, `backend/lambda/webhook/index.mjs`, `backend/lambda/README.md`.

**`jsons/`:**
- Purpose: Raw scraped inputs for all 9 Spanish amateur divisions (Murcia and Granada).
- Contains: Match lists at `jsons/<league_id>.json`, official standings at `jsons/classification/<league_id>_class.json`, and top scorers at `jsons/stats/<league_id>_stats.json`.
- Key files: `jsons/prim_div_mur.json`, `jsons/classification/prim_div_mur_class.json`, `jsons/stats/prim_div_mur_stats.json`.

**`frontend/api/`:**
- Purpose: Vercel Serverless Functions served under `/api/*`.
- Contains: Node.js ESM HTTP handlers (`export default async function handler(req, res)`).
- Key files: `frontend/api/chatbot.js`, `frontend/api/list-models.js`.

**`frontend/src/pages/`:**
- Purpose: Astro file-based routing entry points compiled to static HTML.
- Contains: `.astro` pages wrapping React islands inside `Layout.astro`.
- Key files: `frontend/src/pages/index.astro` (`/`), `frontend/src/pages/store.astro` (`/store`), `frontend/src/pages/checkout/success.astro` (`/checkout/success`), `frontend/src/pages/checkout/cancel.astro` (`/checkout/cancel`).

**`frontend/src/layouts/`:**
- Purpose: Shared Astro document shell and persistent chrome.
- Contains: Single base layout mounting Vercel Analytics, Speed Insights, `Header`, `Footer`, and `ChatbotWidget`.
- Key files: `frontend/src/layouts/Layout.astro`.

**`frontend/src/components/`:**
- Purpose: Feature-scoped React 19 UI islands and subcomponents.
- Contains: One PascalCase folder per feature, each holding `<Component>.jsx`, co-located `<Component>.css`, and optionally `<Component>.test.jsx`.
- Key files: `frontend/src/components/Home/Home.jsx`, `frontend/src/components/Header/Header.jsx`, `frontend/src/components/Leaderboard/Leaderboard.jsx`, `frontend/src/components/MatrixChart/MatrixChart.jsx`, `frontend/src/components/PointsEvolution/PointsEvolution.jsx`, `frontend/src/components/TeamScorers/TeamScorers.jsx`, `frontend/src/components/ChatbotWidget/ChatbotWidget.jsx`, `frontend/src/components/Store/StoreWidget.jsx`, `frontend/src/components/Store/CartDrawer.jsx`, `frontend/src/components/Auth/AuthWidget.jsx`, `frontend/src/components/FavoritesDashboard/FavoritesDashboard.jsx`, `frontend/src/components/VenuesMap/VenuesModal.jsx`, `frontend/src/components/Footer/Footer.jsx`.

**`frontend/src/stores/` and `frontend/src/store/`:**
- Purpose: Shared cross-island state using Nanostores atoms.
- Contains: Auth, cart, and favorites stores in `frontend/src/stores/`; language atom in `frontend/src/store/languageStore.js`.
- Key files: `frontend/src/stores/authStore.js`, `frontend/src/stores/cartStore.js`, `frontend/src/stores/favoritesStore.js`, `frontend/src/store/languageStore.js`.

**`frontend/src/lib/`, `frontend/src/hooks/`, `frontend/src/i18n/`, `frontend/src/data/`:**
- Purpose: Lightweight client infrastructure, custom hooks, translations, and static domain datasets.
- Contains: Supabase singleton (`frontend/src/lib/supabase.js`), translation hook (`frontend/src/hooks/useTranslation.js`), ES/EN dictionary (`frontend/src/i18n/traducciones.js`), and Murcia/Granada pitch coordinates (`frontend/src/data/venues.js`).
- Key files: `frontend/src/lib/supabase.js`, `frontend/src/hooks/useTranslation.js`, `frontend/src/i18n/traducciones.js`, `frontend/src/data/venues.js`.

**`frontend/public/`:**
- Purpose: Unprocessed static assets served from `/` and local output target for generated analytics JSONs and WebP images.
- Contains: `fonts/inter-variable.woff2`, `robots.txt`, `sitemap.xml`, `MyGol_favicon.png`, `main_logo.jpg`, `googleb2f25b1532cd84e2.html`, and `stats/` directory.
- Key files: `frontend/public/robots.txt`, `frontend/public/sitemap.xml`, `frontend/public/fonts/inter-variable.woff2`.

**`tests/`, `frontend/src/tests/`, and `frontend/tests/`:**
- Purpose: Three-tier automated testing across Python backend, Vitest unit/integration (components + Lambda handlers), and Playwright E2E.
- Contains:
  - `tests/`: Pytest suites (`test_elo_system.py`, `test_pipeline.py`, `test_scraper.py`) and Node AI security script (`test_ai_security.mjs`).
  - `frontend/src/tests/`: Vitest suites testing cart/store UI and AWS Lambda checkout/webhook/DynamoDB flows (`cart.test.jsx`, `store.test.jsx`, `checkout.test.js`, `webhook.test.js`, `orders.test.js`, `integration.test.js`).
  - `frontend/src/components/<Feature>/<Component>.test.jsx`: Co-located component tests (`Home`, `Leaderboard`, `MatrixChart`, `ChatbotWidget`).
  - `frontend/tests/`: Playwright browser E2E specs (`checkout.spec.ts`).

**`localstack-init/`:**
- Purpose: Seeds local AWS S3 (`mfl-analyzer-data`) and DynamoDB (`orders` + `UserOrdersIndex`) when running `docker-compose.yml`.
- Contains: Shell bootstrap script and mock e-commerce product catalog.
- Key files: `localstack-init/init.sh`, `localstack-init/products.json`.

## Key File Locations

**Entry Points:**
- `frontend/src/pages/index.astro`: Main analytics dashboard route (`/`).
- `frontend/src/pages/store.astro`: Merchandising storefront route (`/store`).
- `frontend/src/pages/checkout/success.astro`: Post-Stripe payment confirmation & cart clearing (`/checkout/success`).
- `frontend/src/pages/checkout/cancel.astro`: Post-Stripe cancellation page (`/checkout/cancel`).
- `frontend/api/chatbot.js`: Vercel serverless AI analyst endpoint (`POST /api/chatbot`).
- `backend/lambda/checkout/index.mjs`: AWS Lambda Stripe Checkout session creator (`POST /checkout`).
- `backend/lambda/webhook/index.mjs`: AWS Lambda Stripe webhook & DynamoDB writer (`POST /webhook`).
- `backend/league_scraping.py`: Step 1 of Python ETL pipeline (web scraping).
- `backend/sync_logos.py`: Step 2 of Python ETL pipeline (image download & WebP conversion).
- `backend/simulacion_final.py`: Step 3 of Python ETL pipeline (ELO simulation & JSON export).

**Configuration:**
- `frontend/astro.config.mjs`: Astro 6 config, React integration, Vite dev proxies (`/s3-cdn`, `/checkout-api`), esbuild minification.
- `frontend/vercel.json`: Vercel deployment config, `/images/*` -> CloudFront redirect, strict CSP & cache headers.
- `frontend/tsconfig.json`: TypeScript/JSX compiler options and `@/*` -> `src/*` path alias.
- `frontend/eslint.config.js`: Frontend ESLint rules.
- `frontend/vitest.config.ts`: Vitest jsdom environment, setup file, and module aliases for Lambda testing.
- `frontend/playwright.config.ts`: Playwright E2E config targeting `http://localhost:4321`.
- `pyproject.toml`: Pytest discovery (`tests/`) and `pythonpath = ["backend"]`.
- `requirements.txt`: Python dependencies (`selenium`, `beautifulsoup4`, `numpy`, `Pillow`, `requests`, `pytest`, etc.).
- `docker-compose.yml`: LocalStack container configuration for local S3/DynamoDB development.
- `.github/workflows/scraping.yml`: Weekly scraping -> S3 sync -> CloudFront invalidation workflow.
- `.github/workflows/tests.yml`: CI workflow running `pytest`, `vitest`, and `playwright`.

**Core Logic:**
- `backend/elo_system.py`: `SistemaElo` rating engine.
- `backend/simulacion_final.py`: Multi-league ELO simulation, trend window calculation, and frontend JSON export.
- `frontend/src/components/Home/Home.jsx`: League/team selection, CDN data fetching, and H2H win probability computation.
- `frontend/src/components/MatrixChart/MatrixChart.jsx`: 7×7 Poisson scoreline matrix and xG calculator.
- `frontend/src/stores/authStore.js`, `frontend/src/stores/favoritesStore.js`, `frontend/src/stores/cartStore.js`: Core reactive client state and persistence logic.

**Testing:**
- `tests/test_elo_system.py`, `tests/test_scraper.py`, `tests/test_pipeline.py`: Python backend unit/pipeline tests.
- `tests/test_ai_security.mjs`: Chatbot prompt/topic security checks.
- `frontend/src/test-setup.ts`: Global Vitest/Testing Library setup.
- `frontend/src/components/*/*.test.jsx`: Co-located React island unit tests.
- `frontend/src/tests/*.test.{js,jsx}`: Store, cart, checkout, webhook, and DynamoDB integration tests.
- `frontend/tests/checkout.spec.ts`: Playwright E2E checkout test.

## Naming Conventions

**Files:**
- **Python backend modules:** `snake_case.py` in Spanish (`league_scraping.py`, `simulacion_final.py`, `elo_system.py`, `sync_logos.py`).
- **AWS Lambda handlers:** `index.mjs` inside lowercase action directories (`backend/lambda/checkout/index.mjs`, `backend/lambda/webhook/index.mjs`).
- **Astro pages & layouts:** `lowercase.astro` for routes (`index.astro`, `store.astro`, `success.astro`) and `PascalCase.astro` for layouts (`Layout.astro`).
- **React components & styles:** `PascalCase.jsx` paired with matching `PascalCase.css` (`Leaderboard.jsx`, `Leaderboard.css`).
- **Frontend JS utilities, stores, hooks:** `camelCase.js` (`authStore.js`, `cartStore.js`, `useTranslation.js`, `supabase.js`, `venues.js`).
- **Scraped league JSONs:** `<league_id>.json`, `classification/<league_id>_class.json`, `stats/<league_id>_stats.json` (e.g., `prim_div_mur.json`, `ter_div_murA_stats.json`).
- **Tests:** `test_<module>.py` (pytest), `<Component>.test.jsx` or `<feature>.test.js` (Vitest), `<flow>.spec.ts` (Playwright).

**Directories:**
- **React component folders:** `PascalCase` (`ChatbotWidget/`, `PointsEvolution/`, `VenuesMap/`).
- **All other directories:** `lowercase` or `kebab-case` (`backend/`, `frontend/`, `jsons/`, `localstack-init/`, `stores/`, `hooks/`).

## Where to Add New Code

**New Frontend Page / Route:**
- Page file: `frontend/src/pages/<route>.astro` (wrap content in `frontend/src/layouts/Layout.astro`).
- Primary React island: `frontend/src/components/<Feature>/<Feature>.jsx` + `<Feature>.css`.
- Tests: Co-locate component tests at `frontend/src/components/<Feature>/<Feature>.test.jsx` and E2E specs at `frontend/tests/<route>.spec.ts`.

**New React Component / Island:**
- Implementation: Create `frontend/src/components/<ComponentName>/<ComponentName>.jsx` and `frontend/src/components/<ComponentName>/<ComponentName>.css`.
- Translations: Add both `es` and `en` keys to `frontend/src/i18n/traducciones.js` and consume via `useTranslation()` from `frontend/src/hooks/useTranslation.js`.
- Tests: Add `frontend/src/components/<ComponentName>/<ComponentName>.test.jsx`.

**New Client State Store:**
- Implementation: Add `frontend/src/stores/<domain>Store.js` using `atom` from `nanostores` (do NOT add files to the legacy singular `frontend/src/store/` directory).
- Tests: Add unit tests in `frontend/src/tests/<domain>.test.js`.

**New Serverless API Endpoint:**
- **AI / Frontend-coupled Vercel endpoint:** Add `frontend/api/<endpoint>.js` (export default `(req, res)` handler with origin allowlist and input validation following `frontend/api/chatbot.js`).
- **AWS E-Commerce / Payment Lambda:** Add `backend/lambda/<service>/index.mjs`, register dependencies in `backend/lambda/package.json` and `frontend/package.json` (for Vitest), and add tests in `frontend/src/tests/<service>.test.js`.

**New League / Division:**
- Update league definitions in:
  1. `backend/league_scraping.py` (`competiciones` list)
  2. `frontend/src/components/Home/Home.jsx` (`LEAGUES` array)
  3. `frontend/src/components/ChatbotWidget/ChatbotWidget.jsx` (`LEAGUE_CONTEXTS` array)
  4. `frontend/api/chatbot.js` (`divisionLabels` and `DIVISION_LABELS` maps)
- Re-run `python backend/league_scraping.py`, `python backend/sync_logos.py`, and `python backend/simulacion_final.py` from the repository root.

**New Python Analytics / Pipeline Module:**
- Implementation: Add `backend/<module_name>.py` (use `Path(__file__).resolve().parent.parent` for paths as in `backend/sync_logos.py`).
- Tests: Add `tests/test_<module_name>.py` (imports resolve `backend/` automatically via `pyproject.toml`).

**Shared Frontend Utilities & Static Data:**
- SDK clients: `frontend/src/lib/<client>.js`
- React hooks: `frontend/src/hooks/use<Name>.js`
- Static datasets: `frontend/src/data/<dataset>.js`

## Special Directories

**`frontend/dist/` and `frontend/.astro/`:**
- Purpose: Astro SSG production bundle and generated TypeScript/route metadata.
- Generated: Yes (`npm run build` / `astro sync`).
- Committed: No (listed in `.gitignore` and `frontend/.gitignore`).

**`frontend/public/images/` and `frontend/public/elo_rankings.json`:**
- Purpose: Pipeline outputs (`sync_logos.py`, `simulacion_final.py`) uploaded directly to AWS S3/CloudFront in CI.
- Generated: Yes (by Python backend scripts).
- Committed: No (not tracked in repo; production loads from CloudFront and local dev proxies `/s3-cdn` via `frontend/astro.config.mjs`).

**`jsons/`:**
- Purpose: Raw scraped match calendars, player scorers, and official tables used as inputs to ELO simulation and backend tests.
- Generated: Yes (by `backend/league_scraping.py` and rewritten by `backend/sync_logos.py`).
- Committed: Yes (checked in as baseline data snapshot).

**`.agents/skills/` and `.agent/skills/`:**
- Purpose: Project-specific AI agent instructions and domain skills (`league-data-analyst.md`, `accessibility`, `frontend-design`, `nodejs-backend-patterns`, `seo`, `supabase-postgres-best-practices`, `deploy-to-vercel`).
- Generated: No.
- Committed: Yes (explicitly preserved in `.gitignore:38-39`).

**`.planning/`:**
- Purpose: GSD planning artifacts and codebase maps.
- Generated: Yes (by GSD workflows).
- Committed: No (excluded in `.gitignore:66-67`).

**`frontend/.github/workflows/`:**
- Purpose: Legacy nested `playwright.yml` file left inside `frontend/`.
- Generated: No.
- Committed: Yes (Note: GitHub Actions only executes workflows from root `.github/workflows/`; active Playwright CI lives in `.github/workflows/tests.yml`).

---

*Structure analysis: 2026-12-11*
