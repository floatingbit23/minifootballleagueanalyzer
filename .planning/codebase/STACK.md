# Technology Stack

**Analysis Date:** 2026-12-11

## Languages

**Primary:**
- JavaScript (ESM / JSX, ES2020+) - Frontend application (`frontend/src/**/*.jsx`, `frontend/src/**/*.js`), Vercel Serverless API (`frontend/api/*.js`), and AWS Lambda handlers (`backend/lambda/checkout/index.mjs`, `backend/lambda/webhook/index.mjs`)
- Python 3.10 - Automated scraping, image optimization, ELO calculation, and data analysis scripts (`backend/*.py`, `tests/*.py`)
- Astro (`.astro`) - Static site pages and layouts (`frontend/src/pages/*.astro`, `frontend/src/layouts/Layout.astro`)

**Secondary:**
- TypeScript 5.9.3 - Frontend tooling configs and test setup (`frontend/vitest.config.ts`, `frontend/playwright.config.ts`, `frontend/src/test-setup.ts`, `frontend/tsconfig.json`)
- CSS3 - Component-scoped stylesheets (`frontend/src/components/**/*.css`, `frontend/src/index.css`) and `<style>` blocks inside `.astro` pages
- Shell (`sh`) - LocalStack bootstrap provisioning (`localstack-init/init.sh`)
- YAML / JSON - CI/CD workflows (`.github/workflows/*.yml`, `frontend/.github/workflows/playwright.yml`), Docker Compose (`docker-compose.yml`), pre-commit hooks (`.pre-commit-config.yaml`), Vercel config (`frontend/vercel.json`)

## Runtime

**Environment:**
- Node.js 22 (required `>= 22.12.0` by Astro 6; CI pins `node-version: 22` in `.github/workflows/tests.yml`; local workspace observed `v22.22.3`)
- Python 3.10 (CI pins `python-version: '3.10'` in `.github/workflows/scraping.yml` and `.github/workflows/tests.yml`; local workspace observed `3.10.12`)
- AWS Lambda Node.js ESM runtime (`"type": "module"` in `backend/lambda/package.json`) for e-commerce checkout and webhook handlers
- Vercel Serverless Functions (Node.js ESM) for `frontend/api/chatbot.js` and `frontend/api/list-models.js`
- Google Chrome (headless) - Required at runtime for Selenium scraping in `backend/league_scraping.py`

**Package Manager:**
- npm (Node.js) - Present in three independent package roots:
  - `frontend/package.json` with lockfile `frontend/package-lock.json` (present)
  - `backend/lambda/package.json` with lockfile `backend/lambda/package-lock.json` (present)
  - `package.json` (repo root) with lockfile `package-lock.json` (present)
- pip (Python) - Dependencies pinned in `requirements.txt` (no Poetry/uv lockfile)

## Frameworks

**Core:**
- Astro `^6.2.1` (`frontend/package.json`) - Static Site Generation (SSG) with Islands Architecture (`frontend/astro.config.mjs`)
- React `^19.2.0` & React DOM `^19.2.0` via `@astrojs/react ^5.0.0` - Interactive islands (`client:load`, `client:visible`, `client:idle`) across `frontend/src/components/`
- Nanostores `^1.2.0` + `@nanostores/react ^1.1.0` - Lightweight cross-island reactive state management (`frontend/src/stores/authStore.js`, `frontend/src/stores/favoritesStore.js`, `frontend/src/stores/cartStore.js`, `frontend/src/store/languageStore.js`)

**Testing:**
- pytest `9.0.3` (`requirements.txt`, configured in `pyproject.toml`) - Backend Python unit and data-integrity test runner (`tests/test_*.py`)
- Vitest `^3.0.7` (`frontend/vitest.config.ts`) + jsdom `^26.0.0` - Frontend unit, component, and Lambda/LocalStack integration tests (`frontend/src/**/*.test.{js,jsx}`, `frontend/src/tests/*.test.{js,jsx}`)
- React Testing Library `^16.2.0` (`@testing-library/react`) + `@testing-library/jest-dom ^6.6.3` - Component rendering and DOM assertions (`frontend/src/test-setup.ts`)
- Playwright `^1.60.0` (`@playwright/test`, configured in `frontend/playwright.config.ts`) - End-to-End browser tests on Desktop Chrome (`frontend/tests/`)

**Build/Dev:**
- Vite (bundled with Astro 6 + `@vitejs/plugin-react ^4.3.4` for Vitest) - Dev server (`127.0.0.1:4321`), dev proxy (`/s3-cdn`, `/checkout-api`), ESBuild JS minification, CSS minification (`frontend/astro.config.mjs`)
- ESLint `^9.39.1` (`@eslint/js`, `eslint-plugin-react-hooks ^7.0.1`, `eslint-plugin-react-refresh ^0.4.24`, `globals ^16.5.0`) - Flat config linting in `frontend/eslint.config.js`
- `@astrojs/check ^0.9.9` + TypeScript `^5.9.3` - Astro and TypeScript checking
- Gitleaks `v8.18.2` (`.pre-commit-config.yaml`) - Pre-commit secret scanning (`gitleaks protect --verbose --redact --staged`)
- Docker Compose + LocalStack (`localstack/localstack:latest` in `docker-compose.yml`) - Local AWS S3 & DynamoDB emulation on `127.0.0.1:4566`

## Key Dependencies

**Critical (Frontend - `frontend/package.json`):**
- `@supabase/supabase-js ^2.99.2` - Client authentication (email/password + Google OAuth) and Postgres `user_favorites` CRUD (`frontend/src/lib/supabase.js`)
- `@google/generative-ai ^0.24.1` - Gemini AI SDK powering the league analyst chatbot (`frontend/api/chatbot.js` using `gemini-2.5-flash`)
- `chart.js ^4.5.1` + `react-chartjs-2 ^5.3.1` - Line chart rendering for team ELO/points evolution (`frontend/src/components/PointsEvolution/PointsEvolution.jsx`)
- `mapbox-gl ^3.20.0` + `react-map-gl ^8.1.0` - Interactive tournament venues map with CSP worker bundling (`frontend/src/components/VenuesMap/VenuesModal.jsx`)
- `framer-motion ^12.35.2` - UI animations and transitions (`Home.jsx`, `MatrixChart.jsx`, `TeamScorers.jsx`)
- `lucide-react ^0.577.0` - Icon library across UI components
- `@vercel/analytics ^2.0.1` + `@vercel/speed-insights ^2.0.0` - Traffic analytics and Core Web Vitals telemetry (`frontend/src/layouts/Layout.astro`)
- `prop-types ^15.8.1` - Runtime prop validation on React components (`MatrixChart.jsx`, `TeamScorers.jsx`)
- `react-router-dom ^7.13.1` - Listed in `frontend/package.json` dependencies (routing is handled via Astro file-based pages under `frontend/src/pages/`)

**Critical (Serverless E-Commerce & Root/Test - `backend/lambda/package.json`, `package.json`, `frontend/package.json` devDependencies):**
- `stripe` (`^14.25.0` in `backend/lambda/package.json`; `^22.1.1` in root `package.json` and `frontend/package.json` devDependencies) - Stripe Checkout session creation and webhook signature verification (`backend/lambda/checkout/index.mjs`, `backend/lambda/webhook/index.mjs`)
- `@aws-sdk/client-dynamodb ^3.1053.0` + `@aws-sdk/lib-dynamodb ^3.1053.0` - DynamoDB DocumentClient for persisting confirmed orders (`backend/lambda/webhook/index.mjs`; bundled via AWS Lambda runtime in production, installed in root `package.json` and `frontend/package.json` devDependencies for tests)
- `jsonwebtoken` (`^9.0.2` in `backend/lambda/package.json`; `^9.0.3` in root `package.json` and `frontend/package.json` devDependencies) - JWT utilities (note: `backend/lambda/checkout/index.mjs` currently verifies tokens via Supabase's `/auth/v1/user` endpoint)

**Critical (Python Data Pipeline - `requirements.txt`):**
- `selenium==4.44.0` - Headless Chrome browser automation for scraping `minifootballleagues.com` (`backend/league_scraping.py`)
- `beautifulsoup4==4.14.3` - HTML parsing of match calendars, classifications, and player rankings (`backend/league_scraping.py`)
- `requests==2.34.2` - HTTP downloading of team logos and player avatars (`backend/sync_logos.py`)
- `Pillow==12.2.0` - Image resizing (`MAX_DIMENSION = 128`) and WebP conversion (`backend/sync_logos.py`)
- `numpy==2.2.6` - Numerical operations in ELO simulation (`backend/simulacion_final.py`)
- `matplotlib==3.10.9` - Offline points-evolution plotting utility (`backend/grafico_puntos.py`)

## Configuration

**Environment:**
- Local `.env.local` files exist at repo root (`.env.local`) and frontend (`frontend/.env.local`) — both gitignored.
- Template documented in `frontend/.env.example` covering Gemini AI, Supabase/PostgreSQL, Mapbox, AWS CloudFront, and AWS API Gateway variables.
- Frontend public variables use Astro's `PUBLIC_*` prefix (`import.meta.env.PUBLIC_*`); serverless endpoints read `process.env.*`.
- Local development proxies `/s3-cdn` → CloudFront and `/checkout-api` → AWS API Gateway via Vite dev server (`frontend/astro.config.mjs`).

**Build & Tooling Config Files:**
- `frontend/astro.config.mjs` - Astro + React integration, static output (`./dist`), HTML/CSS/ESBuild minification, Vite dev proxies
- `frontend/tsconfig.json` - Extends `astro/tsconfigs/base`, sets `@/*` path alias to `src/*`, `jsxImportSource: "react"`
- `frontend/eslint.config.js` - ESLint 9 flat config for `**/*.{js,jsx}` with Node globals override for `api/` and test files
- `frontend/vitest.config.ts` - Vitest jsdom environment, setup file `frontend/src/test-setup.ts`, explicit `node_modules` aliases for Lambda test imports, excludes `tests/` (Playwright)
- `frontend/playwright.config.ts` - Playwright Chromium config, auto-starts `npm run dev` on `http://localhost:4321`
- `frontend/vercel.json` - Vercel v2 build config, `/images/:path*` redirect to CloudFront, strict security headers (CSP, HSTS, X-Frame-Options), and cache headers for `/_astro/`, `/stats/*.json`, and `/elo_rankings.json`
- `pyproject.toml` - Pytest (`testpaths = ["tests"]`, `pythonpath = ["backend"]`) and Pyright (`extraPaths = ["backend"]`)
- `.pre-commit-config.yaml` - Gitleaks secret scanning pre-commit hook
- `.vscode/settings.json` - VS Code pytest and Python extraPaths settings

**Scripts:**
- Frontend (`frontend/package.json`): `npm run dev` (`astro dev`), `npm run build` (`astro build`), `npm run preview` (`astro preview`), `npm run lint` (`eslint .`), `npm test` (`vitest`)
- E2E (`frontend/`): `npx playwright test`
- Backend (repo root): `python backend/league_scraping.py`, `python backend/sync_logos.py`, `python backend/simulacion_final.py`, `pytest -v`

## Platform Requirements

**Development:**
- Node.js `>= 22.12.0` and npm (commands for frontend run inside `frontend/`)
- Python 3.10+ with `requirements.txt` installed (scripts run from repository root)
- Google Chrome installed locally for Selenium headless scraping
- Docker + Docker Compose (optional, required for running LocalStack S3/DynamoDB integration tests in `frontend/src/tests/integration.test.js`)
- Local static assets (`frontend/public/fonts/inter-variable.woff2`) self-hosted to eliminate external font latency

**Production:**
- **Frontend & Chatbot API:** Vercel (static Astro site from `frontend/dist/` + Node.js serverless functions from `frontend/api/`)
- **Static Data & Media CDN:** AWS S3 (`mfl-analyzer-data`, `eu-west-1`) fronted by AWS CloudFront (`d2j5qbs4vf6bj9.cloudfront.net`)
- **E-Commerce Backend:** AWS API Gateway (HTTP API, `eu-west-1`) + AWS Lambda (`ecommerce-checkout`, `ecommerce-webhook`) + Amazon DynamoDB (`orders` table with `UserOrdersIndex` GSI)
- **Auth & User Data:** Supabase (managed PostgreSQL + Auth in `eu-west-1`)
- **Scheduled ETL:** GitHub Actions (`ubuntu-latest` runner with Chrome + Python 3.10 + AWS OIDC federation)

---

*Stack analysis: 2026-12-11*
