# Coding Conventions

**Analysis Date:** 2026-12-11

## Naming Patterns

**Files:**
- **Python backend scripts**: Use `snake_case.py` with Spanish domain names (e.g., `backend/elo_system.py`, `backend/league_scraping.py`, `backend/simulacion_final.py`, `backend/analisis_enfrentamiento.py`, `backend/grafico_puntos.py`, `backend/sync_logos.py`).
- **AWS Lambda handlers**: Use directory-per-function with `index.mjs` entry points (e.g., `backend/lambda/checkout/index.mjs`, `backend/lambda/webhook/index.mjs`).
- **Vercel API routes**: Use `kebab-case.js` or lowercase `.js` inside `frontend/api/` (e.g., `frontend/api/chatbot.js`, `frontend/api/list-models.js`).
- **React components & co-located styles**: Place each component in a `PascalCase` folder under `frontend/src/components/<Feature>/` with matching `PascalCase.jsx` and `PascalCase.css` filenames (e.g., `frontend/src/components/Leaderboard/Leaderboard.jsx`, `frontend/src/components/Leaderboard/Leaderboard.css`, `frontend/src/components/MatrixChart/MatrixChart.jsx`). Multi-component feature folders share one directory (e.g., `frontend/src/components/Store/StoreWidget.jsx` and `frontend/src/components/Store/CartDrawer.jsx`).
- **Astro layouts & pages**: Use `PascalCase.astro` for layouts (`frontend/src/layouts/Layout.astro`) and `lowercase.astro` for file-based routes (`frontend/src/pages/index.astro`, `frontend/src/pages/store.astro`, `frontend/src/pages/checkout/success.astro`).
- **Hooks, stores, libs & data**: Use `camelCase.js` (`frontend/src/hooks/useTranslation.js`, `frontend/src/stores/cartStore.js`, `frontend/src/stores/authStore.js`, `frontend/src/stores/favoritesStore.js`, `frontend/src/store/languageStore.js`, `frontend/src/lib/supabase.js`, `frontend/src/data/venues.js`, `frontend/src/i18n/traducciones.js`). Note: `languageStore.js` resides in singular `frontend/src/store/` while newer stores live in plural `frontend/src/stores/` — place new Nanostores in `frontend/src/stores/`.
- **Assets**: Use `snake_case` filenames under `frontend/src/assets/` (`default_team_logo.png`, `granada_flag.png`, `murcia_flag.jpeg`, `main_logo.jpg`).

**Functions:**
- **Python**: Use `snake_case` (Spanish domain names in core ELO/scraping modules like `obtener_elo`, `probabilidad_esperada`, `actualizar_ratings`, `extraer_partidos_de_jornada`; English helper names in `backend/sync_logos.py` like `get_extension`, `download_image`, `print_progress_bar`).
- **JavaScript / React**: Use `camelCase` for functions, hooks (`useTranslation`), event handlers (`handleBuy`, `handleAuth`, `handleIncrement`, `handleDecrement`, `handleOpenCart`, `handleReset`, `handleKeyDown`), and store actions (`addToCart`, `updateQuantity`, `clearCart`, `removeFromCart`, `initAuth`, `fetchFavorites`, `toggleFavorite`, `toggleLanguage`).
- **React Components**: Use `PascalCase` arrow functions assigned to `const` (`const Leaderboard = (...) => { ... }`, `const StoreWidget = (...) => { ... }`) or `export default function ComponentName()` (`frontend/src/components/ChatbotWidget/ChatbotWidget.jsx`).
- **Serverless Handlers**: Name AWS Lambda exports `export const handler = async (event) => { ... }` (`backend/lambda/checkout/index.mjs`, `backend/lambda/webhook/index.mjs`) and Vercel API routes `export default async function handler(req, res) { ... }` (`frontend/api/chatbot.js`, `frontend/api/list-models.js`).

**Variables:**
- **Python**: Use `snake_case` for local variables (`equipo_local`, `goles_local`, `k_tiempo`, `evolucion_elo`) and `UPPER_SNAKE_CASE` for module-level path/numeric constants (`BASE_DIR`, `JSONS_DIR`, `PUBLIC_DIR`, `MAX_DIMENSION` in `backend/sync_logos.py`).
- **JavaScript / React**: Use `camelCase` for state, props, and locals (`cartItems`, `loadingCatalog`, `isOpen`, `activeContext`). Use `UPPER_SNAKE_CASE` for module-level constants (`LEAGUES` in `frontend/src/components/Home/Home.jsx`, `PRESET_QUESTIONS` and `LEAGUE_CONTEXTS` in `frontend/src/components/ChatbotWidget/ChatbotWidget.jsx`, `ALLOWED_TOPICS` in `frontend/api/chatbot.js`, `CACHE_TTL` in `backend/lambda/checkout/index.mjs`).
- **Nanostores atoms**: Suffix store atoms with `Store` (`userStore`, `authLoadingStore`, `cartStore`, `favoritesStore`, `languageStore`) or prefix boolean atoms with `is` (`isCartOpen`, `isFavoritesLoading`).
- **JSON / API payloads**: Use `snake_case` keys across Python-generated JSONs, DynamoDB items, and Supabase tables (`equipo_local`, `goles_local`, `posicion_real`, `puntos_reales`, `team_name`, `league_id`, `order_id`, `user_id`, `total_amount`, `shipping_address`, `success_url`, `cancel_url`).
- **CSS classes & custom properties**: Use `kebab-case` for CSS classes and custom properties in `frontend/src/index.css` (`--bg-primary`, `--accent-color`, `--fluid-padding`). Use component-scoped prefixes (`.leaderboard-container`, `.store-card`, `.cart-drawer-overlay`) or BEM-style modifiers (`chatbot-bubble--user`, `chatbot-header__btn` in `frontend/src/components/ChatbotWidget/ChatbotWidget.jsx`).

**Types:**
- **Python**: Use `PascalCase` for classes (`SistemaElo` in `backend/elo_system.py`). Type annotations are not used in Python source files; Pyright is minimally configured in `pyproject.toml` with `[tool.pyright] extraPaths = ["backend"]`.
- **Frontend JavaScript/TypeScript**: Application source code in `frontend/src/` is written in plain JavaScript/JSX (`.js` / `.jsx`) despite `typescript` (`^5.9.3`) and `frontend/tsconfig.json` (extending `astro/tsconfigs/base`) being installed. TypeScript is currently used only for config and test harness files (`frontend/vitest.config.ts`, `frontend/playwright.config.ts`, `frontend/src/test-setup.ts`, `frontend/tests/checkout.spec.ts`).
- **Runtime prop validation**: Core data-display components use `prop-types` (`PropTypes`) at the bottom of the file before `export default`: `frontend/src/components/Leaderboard/Leaderboard.jsx`, `frontend/src/components/MatrixChart/MatrixChart.jsx`, `frontend/src/components/TeamScorers/TeamScorers.jsx`, and `frontend/src/components/Home/Home.jsx`. Newer e-commerce components (`StoreWidget.jsx`, `CartDrawer.jsx`, `AuthWidget.jsx`) rely on default parameter destructuring without `PropTypes`.

## Code Style

**Formatting:**
- **Formatter**: Not detected — no Prettier (`.prettierrc*`), Biome (`biome.json`), Black, or Ruff formatter configuration exists in the repository.
- **Observed JS/JSX style**:
  - 2-space indentation across `frontend/src/`, `frontend/api/`, and `backend/lambda/`.
  - Single quotes (`'...'`) are predominant in React components, stores, and Lambdas; double quotes (`"..."`) appear in `frontend/api/chatbot.js` and JSX attributes.
  - Semicolons are used consistently in `frontend/src/`, `frontend/api/`, and `backend/lambda/` (omitted only in `frontend/eslint.config.js`).
- **Observed Python style**:
  - 4-space indentation following PEP 8 basics.
  - No Ruff, Flake8, or Black config; adhere to PEP 8 when editing `backend/*.py`.

**Linting:**
- **Frontend ESLint**: Configured via ESLint 9 flat config in `frontend/eslint.config.js` (`npm run lint` inside `frontend/`).
  - Extends `@eslint/js` recommended, `eslint-plugin-react-hooks` (`flat.recommended`), and `eslint-plugin-react-refresh` (`vite`).
  - Ignores `dist/`.
  - Applies browser globals to `**/*.{js,jsx}` and adds Node.js globals (`globals.node`) specifically to `api/**/*.js`, `src/tests/**/*.{js,jsx}`, `src/**/*.test.{js,jsx}`, and `src/components/**/*.test.{js,jsx}`.
  - Custom rule:
    ```js
    'no-unused-vars': ['error', { varsIgnorePattern: '^[A-Z_]|motion' }]
    ```
    This permits unused uppercase component/constant bindings and Framer Motion's `motion` namespace in JSX.
- **SonarQube-aligned JS hygiene**: Avoid nested ternary expressions (extract `let` variables instead, as documented in `frontend/src/components/Auth/AuthWidget.jsx:22`), prefer `Number.parseFloat` over global `parseFloat` (`frontend/src/components/MatrixChart/MatrixChart.test.jsx:56`), prefer `globalThis` over `window` for cross-environment globals (`frontend/src/components/Store/CartDrawer.jsx:27,61`), and use `node:` protocol prefixes for built-in Node modules (`import crypto from 'node:crypto'` in `backend/lambda/checkout/index.mjs:2`, `import fs from 'node:fs/promises'` in `frontend/tests/checkout.spec.ts:2`).
- **Python linting**: Not detected (no `ruff`, `flake8`, or `pylint` configuration).
- **Pre-commit hooks**: Configured in `.pre-commit-config.yaml` with `gitleaks` (`v8.18.2`) running `gitleaks protect --verbose --redact --staged` to prevent committing hardcoded secrets.

## Import Organization

**Order:**
In React components (`frontend/src/components/`), follow this observed grouping:
1. React core & hooks (`import React, { useState, useEffect } from 'react';`) and `PropTypes` when used
2. Third-party libraries (`@nanostores/react`, `lucide-react`, `framer-motion`, `chart.js`)
3. Internal hooks, stores, and lib clients (`../../hooks/useTranslation`, `../../stores/...`, `../../lib/supabase`)
4. Sibling/child components and local assets (`../Leaderboard/Leaderboard`, `../../assets/murcia_flag.jpeg`)
5. Co-located component stylesheet (`import './ComponentName.css';` — placed either immediately after React or at the end of the import block)

In Python scripts (`backend/*.py`), imports combine standard library and third-party packages at the top of the file, followed by local backend modules (`from elo_system import SistemaElo`). Because scripts are executed from the repo root while `pyproject.toml` adds `backend` to `pythonpath`, tests explicitly insert `backend/` onto `sys.path`.

In Node.js ESM (`backend/lambda/*/index.mjs`, `frontend/api/*.js`), all packages use `"type": "module"` with static ES `import` statements; Node built-ins use the `node:` prefix (`node:crypto`, `node:fs/promises`, `node:path`).

**Path Aliases:**
- `frontend/tsconfig.json` defines `"@/*": ["src/*"]`, **but no source files use `@/`**. Always use explicit relative paths (`../../stores/cartStore`, `../Leaderboard/Leaderboard`) to stay compatible with both Astro/Vite and Vitest (`frontend/vitest.config.ts` does not configure a `@` alias).

## Error Handling

**Patterns:**
- **React UI components**: Wrap async `fetch` and Supabase calls in `try / catch / finally`. Store user-facing error strings in component state (`const [error, setError] = useState(null);`) and toggle loading flags in `finally` (`frontend/src/components/Auth/AuthWidget.jsx:37-60`, `frontend/src/components/ChatbotWidget/ChatbotWidget.jsx:55-73`, `frontend/src/components/Store/CartDrawer.jsx:23-49`).
- **Optimistic UI with rollback**: Mutate Nanostores optimistically before Supabase writes and re-fetch on failure (`frontend/src/stores/favoritesStore.js:65-94`).
- **SSR / SSG defensive guards**:
  - Guard browser APIs (`localStorage`, `window`, `document`) with `typeof window === 'undefined'` (`frontend/src/stores/cartStore.js:23,43,92`) or `!import.meta.env.SSR` (`frontend/src/components/Store/CartDrawer.jsx:26,67,75`).
  - `frontend/src/lib/supabase.js` returns `null` if `PUBLIC_SUPABASE_URL` or `PUBLIC_SUPABASE_ANON_KEY` is missing at build/CI time rather than throwing at import time.
  - Astro build-time fetches (`frontend/src/pages/store.astro:7-16`) catch network failures and fall back to an empty array (`products = []`).
- **AWS Lambda handlers** (`backend/lambda/checkout/index.mjs`, `backend/lambda/webhook/index.mjs`):
  - Wrap the entire handler in a top-level `try / catch` returning structured API Gateway responses (`{ statusCode, headers: { 'Content-Type': 'application/json', 'Access-Control-Allow-Origin': '*' }, body: JSON.stringify(...) }`).
  - Use explicit status codes by failure class: `401` for missing/invalid Supabase bearer tokens, `400` for validation or Stripe signature errors, `200` for idempotent duplicate webhooks (`ConditionalCheckFailedException`) or ignored event types, and `500` for unhandled or DynamoDB write failures (deliberately triggering Stripe webhook retries).
- **Vercel API routes** (`frontend/api/chatbot.js`): Enforce CORS origin allow-listing, method checks (`OPTIONS` → `200`, non-`POST` → `405`), input validation (`400`), topic guardrails, and return JSON `{ error: ... }` on `500`.
- **Python pipeline scripts**: Wrap per-file or per-match parsing in `try / except` blocks so a single malformed match row or missing JSON file does not abort the entire multi-league run (`backend/league_scraping.py:23-66`, `backend/simulacion_final.py:36`, `backend/sync_logos.py:92`).

## Logging

**Framework:** Native `console` in JavaScript/Node.js and `print()` in Python — no structured logging library (such as Winston, Pino, or Python `logging`) is installed.

**Patterns:**
- **Frontend**: Avoid `console.log` in production components. Use `console.error(...)` only in `catch` blocks or non-OK HTTP responses; newer components gate client error logging behind `if (import.meta.env.DEV)` (`frontend/src/components/Store/CartDrawer.jsx:39-45`).
- **Serverless (Lambda / Vercel)**: Use `console.error` for unexpected failures (`backend/lambda/checkout/index.mjs:121,231`, `backend/lambda/webhook/index.mjs:128,155`, `frontend/api/chatbot.js:198`) and `console.warn` for expected edge cases like duplicate webhook deliveries (`backend/lambda/webhook/index.mjs:117`). Sanitize errors before logging external API failures (`err instanceof Error ? err.message : "Unknown error"` in `frontend/api/chatbot.js:198`).
- **Python CLI scripts**: Use Spanish `print(...)` progress messages with section dividers (`========================================`) and custom terminal progress bars (`print_progress_bar` in `backend/sync_logos.py:58-66`).

## Comments

**When to Comment:**
- **Language**: Write all inline comments, section headers, and docstrings in **Spanish** (matching the entire codebase and UI default language).
- **Style**: The codebase uses descriptive, pedagogical Spanish comments explaining *why* a formula, guard, or architectural constraint exists (e.g., ELO time-decay math in `backend/elo_system.py`, SSR guards in `frontend/src/stores/cartStore.js`, Stripe idempotency and DynamoDB `ConditionalCheckFailedException` handling in `backend/lambda/webhook/index.mjs`).
- **Section separators**: Use banner comments to separate logical phases:
  - Python: `# --- SECTION NAME ---` in scripts and `# ============================================================` in test files.
  - JavaScript: `// ── Section Name ─────────` (`frontend/api/chatbot.js`) or numbered step comments (`// 1. ...`, `// 2. ...` in `backend/lambda/*/index.mjs`).

**JSDoc / Python Docstrings:**
- **JSDoc**: Used on exported store helpers (`frontend/src/stores/cartStore.js:11-18,54-106`), Lambda handlers (`backend/lambda/checkout/index.mjs:23-26`, `backend/lambda/webhook/index.mjs:14-18`), and API route helpers (`frontend/api/chatbot.js:5,27`) with `@param` and `@returns` tags where appropriate.
- **Python docstrings**: Triple-quoted Spanish docstrings are used on key public functions (`extraer_partidos_de_jornada` in `backend/league_scraping.py:12-14`, `get_extension` in `backend/sync_logos.py:35-38`) and test modules/methods (`tests/test_elo_system.py`, `tests/test_pipeline.py`).

## Function Design

**Size:**
- Store actions, hooks, and math utilities are short, single-purpose functions (5–35 lines, e.g., `frontend/src/stores/cartStore.js`, `backend/elo_system.py`).
- Page-level React islands and Lambda handlers (`frontend/src/components/Home/Home.jsx` at 419 lines, `frontend/src/components/Store/CartDrawer.jsx` at 340 lines, `backend/lambda/checkout/index.mjs` at 244 lines) combine state, data fetching, and rendering/orchestration in a single module. Extract pure calculations (such as `factorial` and `poissonProbability` in `frontend/src/components/MatrixChart/MatrixChart.jsx:10-20`) to module-level helpers above the component.

**Parameters:**
- React components destructure props with sensible defaults directly in the parameter list:
  ```jsx
  const Leaderboard = ({ rankings = [], leagueId = '', selectedTeamA = '', selectedTeamB = '' }) => {
  ```
- Python functions use positional arguments with keyword defaults for configurable parameters (`def __init__(self, k_factor=32):`, `def actualizar_ratings(..., total_jornadas=8):` in `backend/elo_system.py`).

**Return Values:**
- React components return early (`if (!isOpen) return null;` in `frontend/src/components/Store/CartDrawer.jsx:82` or empty-state JSX in `frontend/src/components/Leaderboard/Leaderboard.jsx:27-33`) before the main JSX tree.
- Hooks return plain objects (`return { t, language };` in `frontend/src/hooks/useTranslation.js:22`).
- Lambda handlers always return `{ statusCode, headers, body }` with `JSON.stringify(...)` bodies.

## Module Design

**Exports:**
- **React components**: Always use a single `export default ComponentName;` at the bottom of the file (or inline `export default function ChatbotWidget()`).
- **Stores, hooks, utilities, and data**: Always use named exports (`export const cartStore`, `export function addToCart`, `export function useTranslation`, `export const supabase`, `export const ui`, `export const venues`).
- **AWS Lambda handlers**: Named `export const handler = async (event) => ...`.
- **Vercel API endpoints**: Default `export default async function handler(req, res) ...`.

**Barrel Files:**
- Not used. Do not create `index.js` re-export barrels under `frontend/src/components/` or `frontend/src/stores/`; import directly from the concrete module path (`../Leaderboard/Leaderboard`, `../../stores/cartStore`).

**Astro Islands & Hydration Directives:**
- Follow the explicit hydration hierarchy in `frontend/src/layouts/Layout.astro` and `frontend/src/pages/*.astro`:
  - `client:load` for immediately interactive above-the-fold islands (`Header`, `HomeReact`, `StoreWidget`).
  - `client:visible` for below-the-fold interactive islands (`Footer`).
  - `client:idle` for non-critical floating widgets (`ChatbotWidget`).

**Internationalization (i18n) & Styling:**
- Access translated strings via `const { t } = useTranslation();` (`frontend/src/hooks/useTranslation.js`) backed by flat dotted keys in `frontend/src/i18n/traducciones.js` (`'home.title'`, `'leaderboard.empty'`, `'matrix.title'`). Note: E-commerce UI strings in `StoreWidget.jsx`, `CartDrawer.jsx`, and `AuthWidget.jsx` are currently hardcoded in Spanish rather than routed through `useTranslation`.
- Style components with co-located plain CSS files consuming CSS variables from `frontend/src/index.css` (dark theme `--bg-primary: #121212`, `--accent-color: #00d26a`, local `Inter` variable font). No Tailwind CSS or CSS-in-JS library is used.

---

*Convention analysis: 2026-12-11*
