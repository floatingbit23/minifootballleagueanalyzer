# External Integrations

**Analysis Date:** 2026-12-11

## APIs & External Services

**Data Source (Web Scraping):**
- **MiniFootball Leagues (`minifootballleagues.com`)** - Primary source of amateur football match schedules, scores, league classifications, player rankings (goals, assists, cards), team logos, and player avatars across 9 divisions in Murcia and Granada.
  - Client: Selenium WebDriver (`selenium==4.44.0` + headless Google Chrome) and BeautifulSoup4 (`beautifulsoup4==4.14.3`) in `backend/league_scraping.py`; `requests==2.34.2` + Pillow in `backend/sync_logos.py`
  - Endpoints scraped:
    - `https://minifootballleagues.com/tournaments/{id}?tab=calendar&stage=0&journey={jornada}`
    - `https://minifootballleagues.com/tournaments/{id}?tab=playersranking&stage=0&rankingFilter1=0&rankingFilter2=0`
    - `https://minifootballleagues.com/tournaments/{id}?tab=classification&stage=0`
  - Auth: None (public web pages)

**AI / LLM:**
- **Google Gemini AI (`gemini-2.5-flash`)** - Powers the Spanish-language MiniFootball League analyst chatbot with live ELO rankings injected into the system instruction (`frontend/api/chatbot.js`, called by `frontend/src/components/ChatbotWidget/ChatbotWidget.jsx` via `POST /api/chatbot`).
  - SDK/Client: `@google/generative-ai ^0.24.1` (`frontend/api/chatbot.js`) and direct REST call to `https://generativelanguage.googleapis.com/v1beta/models` (`frontend/api/list-models.js`)
  - Auth: `GEMINI_API_KEY` (server-side env var on Vercel)

**Payments (E-Commerce):**
- **Stripe** - Processes merchandising store payments via hosted Stripe Checkout sessions (EUR currency, card payments, Spain-only shipping address collection) and confirms paid orders via signed webhooks.
  - SDK/Client: `stripe` (`^14.25.0` in `backend/lambda/package.json`)
  - Usage:
    - `stripe.checkout.sessions.create` with SHA-256 idempotency key (`backend/lambda/checkout/index.mjs`)
    - `Stripe.webhooks.constructEvent` + `stripe.checkout.sessions.listLineItems` (`backend/lambda/webhook/index.mjs`)
  - Auth: `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET` (AWS Lambda env vars)

**Mapping & Geolocation:**
- **Mapbox** - Renders interactive tournament venue maps (dark & satellite styles) with markers and popups for Murcia and Granada fields (`frontend/src/components/VenuesMap/VenuesModal.jsx`).
  - SDK/Client: `mapbox-gl ^3.20.0` + `react-map-gl ^8.1.0` (using `mapbox-gl/dist/mapbox-gl-csp-worker?worker`)
  - Auth: `PUBLIC_MAPBOX_TOKEN` (client-side env var; CSP allows `api.mapbox.com`, `events.mapbox.com`, `*.tiles.mapbox.com` in `frontend/vercel.json`)
- **Google Maps Directions** - Outbound deep links (`https://www.google.com/maps/dir/?api=1&destination={lat},{lng}`) from venue popups (`frontend/src/components/VenuesMap/VenuesModal.jsx`)

**Forms & Contact:**
- **Formspree** - Receives user feedback and contact messages from the footer modal (`frontend/src/components/Footer/Footer.jsx`).
  - Client: Native browser `fetch` POST (`FormData`) to `https://formspree.io/f/xwvrzrqv`
  - Auth: Public form endpoint ID

**AWS API Gateway (E-Commerce HTTP API):**
- **Amazon API Gateway (`eu-west-1`)** - Exposes the serverless e-commerce Lambda handlers (`POST /checkout`, `POST /webhook`) over HTTPS.
  - Client: Native `fetch` from `frontend/src/components/Store/CartDrawer.jsx` (uses `/checkout-api` Vite proxy locally via `frontend/astro.config.mjs`, or `PUBLIC_API_GATEWAY_URL` in production)
  - Auth: `Authorization: Bearer <supabase_access_token>` for `/checkout`; `stripe-signature` header for `/webhook`

## Data Storage

**Databases:**
- **Supabase PostgreSQL** - Stores user-specific favorite teams in table `user_favorites` (`user_id`, `team_name`, `league_id`) with Row Level Security enforced per authenticated user (`frontend/src/stores/favoritesStore.js`).
  - Connection: `PUBLIC_SUPABASE_URL`, `PUBLIC_SUPABASE_ANON_KEY` (client); `POSTGRES_*` and `SUPABASE_*` vars documented in `frontend/.env.example`
  - Client: `@supabase/supabase-js ^2.99.2` initialized in `frontend/src/lib/supabase.js`
- **Amazon DynamoDB (`eu-west-1`)** - Stores confirmed e-commerce orders in table `orders` (Partition Key: `order_id` [Stripe session ID]; Global Secondary Index: `UserOrdersIndex` with Partition Key `user_id` and Sort Key `created_at`).
  - Connection: AWS IAM Execution Role in Lambda (`orders-db-access-policy`, documented in `backend/lambda/README.md`); `AWS_ENDPOINT_URL` override for LocalStack (`http://localhost:4566`)
  - Client: `@aws-sdk/client-dynamodb` + `@aws-sdk/lib-dynamodb` (`DynamoDBDocumentClient` + `PutCommand` with conditional idempotency check in `backend/lambda/webhook/index.mjs`)

**File Storage & CDN:**
- **Amazon S3 (`mfl-analyzer-data`, `eu-west-1`) + Amazon CloudFront (`d2j5qbs4vf6bj9.cloudfront.net`)**:
  - Hosts weekly updated `elo_rankings.json`, `stats/*_stats.json`, optimized team/player images (`images/teams/*`, `images/players/*`), and the store product catalog (`products/products.json` + product images).
  - Written by GitHub Actions (`.github/workflows/scraping.yml`) via AWS CLI (`aws s3 cp` / `aws s3 sync` + selective CloudFront invalidation of `/elo_rankings.json` and `/stats/*`).
  - Read by:
    - Frontend runtime via `PUBLIC_CLOUDFRONT_URL` (or `/s3-cdn` Vite dev proxy) in `frontend/src/components/Home/Home.jsx` and `frontend/src/components/Store/CartDrawer.jsx`
    - Astro SSG build-time fetch in `frontend/src/pages/store.astro` (`https://mfl-analyzer-data.s3.eu-west-1.amazonaws.com/products/products.json`)
    - Checkout Lambda (`PRODUCTS_JSON_URL` or S3 fallback with 5-minute in-memory cache) in `backend/lambda/checkout/index.mjs`
    - Chatbot Vercel API (`PUBLIC_CLOUDFRONT_URL`) in `frontend/api/chatbot.js`
    - Vercel redirect `/images/:path*` → CloudFront in `frontend/vercel.json`
- **Local Filesystem** - Intermediate raw scrape outputs in `jsons/` and local dev copies in `frontend/public/` (`elo_rankings.json`, `stats/`, `images/`).
- **Browser `localStorage`** - Client-side persistence for shopping cart (`mfl_cart_${user.id}` in `frontend/src/stores/cartStore.js`) and UI language preference (`frontend/src/store/languageStore.js`).

**Caching:**
- CloudFront edge caching (`max-age=31536000` on S3 objects; selective weekly invalidation for JSON data while images stay cached)
- Vercel HTTP cache headers (`frontend/vercel.json`): immutable 1-year cache on `/_astro/*`, 1-hour (`max-age=3600, s-maxage=3600`) on `/elo_rankings.json` and `/stats/*.json`
- In-memory 5-minute TTL cache (`CACHE_TTL = 300000`) for `products.json` inside `backend/lambda/checkout/index.mjs`

## Authentication & Identity

**Auth Provider:**
- **Supabase Auth** (`@supabase/supabase-js` in `frontend/src/lib/supabase.js`)
  - Implementation:
    - Email/password sign-up and sign-in (`supabase.auth.signUp`, `supabase.auth.signInWithPassword`) and Google OAuth (`supabase.auth.signInWithOAuth({ provider: 'google' })`) in `frontend/src/components/Auth/AuthWidget.jsx`
    - Reactive session sync via `supabase.auth.getSession()` and `supabase.auth.onAuthStateChange()` in `frontend/src/stores/authStore.js`
    - Cross-service verification: `frontend/src/components/Store/CartDrawer.jsx` sends `session.access_token` as a Bearer token to AWS API Gateway; `backend/lambda/checkout/index.mjs` validates the JWT directly against `${SUPABASE_URL}/auth/v1/user` using `SUPABASE_ANON_KEY` before creating a Stripe Checkout session.
- **AWS IAM OIDC Federation** - GitHub Actions assumes an AWS IAM role (`secrets.AWS_ROLE_TO_ASSUME`) via `id-token: write` and `aws-actions/configure-aws-credentials@v4` without long-lived static AWS keys (`.github/workflows/scraping.yml`).

## Monitoring & Observability

**Error Tracking:**
- None (no Sentry, Datadog, or Rollbar detected)

**Analytics & Performance:**
- **Vercel Analytics** (`@vercel/analytics/astro`) and **Vercel Speed Insights** (`@vercel/speed-insights/astro`) mounted globally in `frontend/src/layouts/Layout.astro`

**Logs:**
- Serverless functions log via `console.error` / `console.warn` to Vercel Function Logs (`frontend/api/chatbot.js`) and AWS CloudWatch Logs (`backend/lambda/checkout/index.mjs`, `backend/lambda/webhook/index.mjs` via `AWSLambdaBasicExecutionRole`).
- Python ETL scripts log stdout progress messages to GitHub Actions workflow logs (`backend/league_scraping.py`, `backend/sync_logos.py`, `backend/simulacion_final.py`).

## CI/CD & Deployment

**Hosting:**
- **Vercel** - Hosts the Astro static site (`frontend/dist/`) and serverless API routes (`frontend/api/`), configured via `frontend/vercel.json`. Production domain whitelisted in `frontend/api/chatbot.js` is `https://minifootballleagueanalyzer.vercel.app`.
- **AWS Lambda & API Gateway** - Deployed manually via ZIP archive upload (`aws lambda update-function-code`) as documented in `backend/lambda/README.md`.

**CI Pipeline (GitHub Actions):**
- **`.github/workflows/scraping.yml` ("Scraping Nocturno")** - Runs weekly on Wednesdays at 02:00 UTC (`cron: '0 2 * * 3'`) and on `workflow_dispatch`. Installs Python 3.10 + Google Chrome, executes `backend/league_scraping.py`, `backend/sync_logos.py`, and `backend/simulacion_final.py`, assumes an AWS IAM role via OIDC, syncs JSONs and images to S3, and invalidates CloudFront `/elo_rankings.json` and `/stats/*`.
- **`.github/workflows/tests.yml` ("Integration & E2E Tests")** - Runs on pushes and PRs to `main`/`master`. Two parallel jobs:
  1. `backend-tests`: Python 3.10 + `pytest -v`
  2. `frontend-tests`: Node 22 + `npm ci` + `npx vitest run` + `npx playwright test` (uploads `frontend/playwright-report/` artifact for 30 days)
- **`frontend/.github/workflows/playwright.yml`** - Standalone Playwright workflow template nested inside `frontend/` (note: GitHub Actions only executes workflows from root `.github/workflows/`).

**Local Infrastructure Emulation:**
- **LocalStack (`docker-compose.yml`, `localstack-init/init.sh`)** - Emulates AWS S3 (`mfl-analyzer-data` seeded with `localstack-init/products.json`) and DynamoDB (`orders` table with `UserOrdersIndex`) on `127.0.0.1:4566` for integration testing (`frontend/src/tests/integration.test.js`).

## Environment Configuration

**Required Env Vars — Frontend & Vercel Serverless (`frontend/.env.example`, `frontend/src/`, `frontend/api/`):**
- `PUBLIC_SUPABASE_URL` - Supabase project URL (client)
- `PUBLIC_SUPABASE_ANON_KEY` - Supabase public anon key (client)
- `PUBLIC_MAPBOX_TOKEN` - Mapbox GL access token (client)
- `PUBLIC_CLOUDFRONT_URL` - CloudFront distribution base URL for JSONs, images, and catalog (client & `frontend/api/chatbot.js`)
- `PUBLIC_API_GATEWAY_URL` - AWS API Gateway base URL for checkout (client)
- `GEMINI_API_KEY` - Google Gemini API key (server-side in `frontend/api/chatbot.js` and `frontend/api/list-models.js`)
- Additional Supabase/PostgreSQL vars listed in `frontend/.env.example`: `PUBLIC_SUPABASE_PUBLISHABLE_KEY`, `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_JWT_SECRET`, `SUPABASE_PUBLISHABLE_KEY`, `SUPABASE_SECRET_KEY`, `SUPABASE_SERVICE_ROLE_KEY`, `POSTGRES_DATABASE`, `POSTGRES_HOST`, `POSTGRES_PASSWORD`, `POSTGRES_PRISMA_URL`, `POSTGRES_URL`, `POSTGRES_URL_NON_POOLING`, `POSTGRES_USER`

**Required Env Vars — AWS Lambda (`backend/lambda/checkout/index.mjs`, `backend/lambda/webhook/index.mjs`):**
- `STRIPE_SECRET_KEY` - Stripe secret API key (both Lambdas)
- `STRIPE_WEBHOOK_SECRET` - Stripe webhook signing secret (`webhook`)
- `SUPABASE_URL` - Supabase project URL for `/auth/v1/user` validation (`checkout`)
- `SUPABASE_ANON_KEY` - Supabase anon key header for `/auth/v1/user` (`checkout`)
- `PRODUCTS_JSON_URL` - Optional override URL for `products.json` (`checkout`, defaults to S3 URL)
- `SUCCESS_URL`, `CANCEL_URL` - Optional fallback Stripe redirect URLs (`checkout`)
- `AWS_ENDPOINT_URL` - Optional DynamoDB endpoint override for LocalStack (`webhook`)

**Required Secrets — GitHub Actions (`.github/workflows/scraping.yml`):**
- `AWS_ROLE_TO_ASSUME` - IAM Role ARN for OIDC authentication
- `AWS_REGION` - AWS region (e.g., `eu-west-1`)
- `AWS_S3_BUCKET` - Target S3 bucket name
- `AWS_CLOUDFRONT_DISTRIBUTION_ID` - CloudFront distribution ID for cache invalidation

**Required Env Vars — LocalStack (`docker-compose.yml`):**
- `LOCALSTACK_AUTH_TOKEN` - LocalStack authentication token

**Secrets Location:**
- Local development: gitignored `.env.local` (repo root, present) and `frontend/.env.local` (present); pre-commit guarded by Gitleaks (`.pre-commit-config.yaml`).
- Production: Vercel Environment Variables, AWS Lambda Function Configuration, and GitHub Repository Secrets.

## Webhooks & Callbacks

**Incoming:**
- **Stripe Webhook (`POST /webhook` on AWS API Gateway → `backend/lambda/webhook/index.mjs`)**
  - Verifies `stripe-signature` via `Stripe.webhooks.constructEvent` using `STRIPE_WEBHOOK_SECRET`.
  - Handles `checkout.session.completed`: fetches line items from Stripe, extracts `shipping_details` and `metadata.user_id`, and performs an idempotent `PutCommand` (`ConditionExpression: 'attribute_not_exists(order_id)'`) into DynamoDB `orders`.
  - Returns HTTP `200` on duplicates or unhandled event types, and HTTP `500` on transient DB failures to trigger Stripe exponential-backoff retries.
- **Stripe Checkout Redirect Callbacks (Frontend pages):**
  - `/checkout/success` (`frontend/src/pages/checkout/success.astro`) - Confirmation screen that clears `cartStore` and `localStorage`
  - `/checkout/cancel` (`frontend/src/pages/checkout/cancel.astro`) - Cancellation screen returning user to `/store`
- **Google OAuth Redirect Callback (Supabase Auth):**
  - Redirects back to `window.location.origin` (`frontend/src/components/Auth/AuthWidget.jsx`)

**Outgoing:**
- **Checkout Initiation:** `frontend/src/components/Store/CartDrawer.jsx` → `POST ${PUBLIC_API_GATEWAY_URL}/checkout` → AWS Lambda → Stripe API (`checkout.sessions.create`)
- **Chatbot Queries:** `frontend/src/components/ChatbotWidget/ChatbotWidget.jsx` → `POST /api/chatbot` → Vercel Serverless → CloudFront (`elo_rankings.json`) & Google Gemini API
- **Feedback Form:** `frontend/src/components/Footer/Footer.jsx` → `POST https://formspree.io/f/xwvrzrqv`

---

*Integration audit: 2026-12-11*
