# Testing Patterns

**Analysis Date:** 2026-12-11

## Test Framework

**Runners:**
- **Backend (Python)**: `pytest` `9.0.3` (pinned in `requirements.txt`)
  - Config: `pyproject.toml` (`[tool.pytest.ini_options]`: `testpaths = ["tests"]`, `pythonpath = ["backend"]`, `addopts = "-v --tb=short"`).
  - VS Code integration: `.vscode/settings.json` enables `pytest` on `tests/` with `python.analysis.extraPaths = ["./backend"]`.
- **Frontend & Node.js Lambdas (Unit + Integration)**: `vitest` `^3.0.7` (`frontend/package.json`)
  - Config: `frontend/vitest.config.ts` (`globals: true`, `environment: 'jsdom'`, `setupFiles: ['./src/test-setup.ts']`, `exclude: ['node_modules', 'dist', '.astro', 'tests']`).
  - Includes `resolve.alias` entries pointing `jsonwebtoken`, `stripe`, `@aws-sdk/client-dynamodb`, and `@aws-sdk/lib-dynamodb` to `frontend/node_modules/` so Vitest can import and test `backend/lambda/*/index.mjs` directly from `frontend/`.
- **End-to-End (Browser)**: `@playwright/test` `^1.60.0` (`frontend/package.json`)
  - Config: `frontend/playwright.config.ts` (`testDir: './tests'`, Chromium Desktop Chrome project, auto-launches `npm run dev` on `http://localhost:4321`, `retries: process.env.CI ? 2 : 0`, `trace: 'on-first-retry'`, HTML reporter).
- **Standalone AI Security Script**: Node.js ESM script at `tests/test_ai_security.mjs` (runs via `node tests/test_ai_security.mjs`, not wired into pytest or Vitest).

**Assertion Libraries:**
- **Python**: Native `assert` statements with `pytest.approx` for floating-point comparisons (`tests/test_elo_system.py`).
- **Vitest**: Vitest `expect` augmented with `@testing-library/jest-dom` (`^6.6.3`, loaded globally in `frontend/src/test-setup.ts`) and `@testing-library/react` (`^16.2.0`).
- **Playwright**: `@playwright/test` `expect` with web-first assertions (`toBeVisible`, `toHaveText`, `toHaveURL`, `toContainText`).

**Run Commands:**
```bash
# Backend Python tests (run from repo root)
pytest                           # Run all Python tests (-v --tb=short from pyproject.toml)
pytest tests/test_elo_system.py  # Run a single Python test module

# Standalone AI prompt-security check (run from repo root)
node tests/test_ai_security.mjs

# Frontend & Lambda unit/integration tests (run from frontend/)
npm test                         # Vitest watch mode
npx vitest run                   # Single CI run (non-watch)
npx vitest run src/tests/checkout.test.js  # Single test file

# Frontend linting (run from frontend/)
npm run lint                     # ESLint flat config check

# Playwright E2E tests (run from frontend/)
npx playwright install --with-deps  # First-time Chromium install
npx playwright test                 # Run headless E2E suite
npx playwright test --ui            # Interactive UI mode
```

## Test File Organization

**Location:**
The repository uses three distinct test locations by layer:
1. **Root `tests/`**: Python backend unit/integration tests (`test_*.py`), HTML scraping fixtures (`tests/data/`), and the standalone Node AI security check (`tests/test_ai_security.mjs`).
2. **Co-located in `frontend/src/components/<Feature>/`**: Component unit tests live next to their `.jsx` and `.css` files (`ChatbotWidget.test.jsx`, `Home.test.jsx`, `Leaderboard.test.jsx`, `MatrixChart.test.jsx`).
3. **Centralized in `frontend/src/tests/`**: Cross-cutting e-commerce UI integration tests (`cart.test.jsx`, `store.test.jsx`), Lambda handler unit tests (`checkout.test.js`, `webhook.test.js`), DynamoDB contract tests (`orders.test.js`), and gated LocalStack+Stripe integration tests (`integration.test.js`).
4. **Separate `frontend/tests/`**: Playwright E2E specs (`checkout.spec.ts`), explicitly excluded from Vitest via `exclude: [..., 'tests']` in `frontend/vitest.config.ts`.

**Naming:**
- Python: `test_<module>.py` with `Test<Topic>` classes and `test_<behavior>` methods in Spanish.
- Vitest React component tests: `<ComponentName>.test.jsx` (co-located) or `<feature>.test.jsx` (under `frontend/src/tests/`).
- Vitest non-JSX / Lambda tests: `<module>.test.js` under `frontend/src/tests/`.
- Playwright E2E tests: `<flow>.spec.ts` under `frontend/tests/`.

**Structure:**
```text
├── tests/
│   ├── __init__.py
│   ├── data/
│   │   └── sample_league.html          # Saved HTML fixture for BeautifulSoup scraper tests
│   ├── test_elo_system.py              # Unit tests for backend/elo_system.py
│   ├── test_pipeline.py                # Data schema & real-data ELO pipeline tests
│   ├── test_scraper.py                 # HTML parsing tests for backend/league_scraping.py
│   └── test_ai_security.mjs            # Static prompt-guardrail regression check
└── frontend/
    ├── src/
    │   ├── test-setup.ts               # Global jsdom polyfills & icon/i18n/motion mocks
    │   ├── components/
    │   │   ├── ChatbotWidget/ChatbotWidget.test.jsx
    │   │   ├── Home/Home.test.jsx
    │   │   ├── Leaderboard/Leaderboard.test.jsx
    │   │   └── MatrixChart/MatrixChart.test.jsx
    │   └── tests/
    │       ├── cart.test.jsx           # Header + CartDrawer + Nanostores integration
    │       ├── store.test.jsx          # StoreWidget + cartStore + authStore tests
    │       ├── checkout.test.js        # Unit tests for backend/lambda/checkout/index.mjs
    │       ├── webhook.test.js         # Unit tests for backend/lambda/webhook/index.mjs
    │       ├── orders.test.js          # DynamoDB PutCommand/GetCommand unit tests
    │       └── integration.test.js     # Live LocalStack + Stripe Sandbox integration (env-gated)
    └── tests/
        └── checkout.spec.ts            # Playwright E2E Stripe Checkout spec (env-gated)
```

## Test Structure

**Suite Organization (Python / Pytest):**
Group tests into feature classes (`TestInicializacion`, `TestProbabilidadEsperada`, `TestActualizacionRatings`, `TestTimeDecay`, `TestMargenVictoria`, `TestMultiplesPartidos`) with Spanish docstrings and fixtures (`tests/test_elo_system.py:21-71`):
```python
@pytest.fixture
def elo():
    """Instancia limpia del sistema Elo para cada test."""
    return SistemaElo()

class TestProbabilidadEsperada:
    def test_equipos_iguales_tienen_probabilidad_50_pct(self, elo):
        """Dos equipos con el mismo Elo deben tener exactamente un 50% de probabilidad."""
        prob = elo.probabilidad_esperada(1500, 1500)
        assert prob == pytest.approx(0.5, abs=1e-6)
```

**Suite Organization (Vitest + React Testing Library):**
Use `describe` / `it` blocks with `beforeEach` resetting mocks, `localStorage`, and Nanostores atoms (`frontend/src/tests/store.test.jsx:60-88`):
```jsx
describe('Componente StoreWidget', () => {
  beforeEach(() => {
    vi.clearAllMocks();
    if (typeof localStorage !== 'undefined') {
      localStorage.clear();
    }
    userStore.set(null);
    clearCart();
  });

  it('debería mostrar un mensaje de error/advertencia si un usuario no autenticado intenta comprar', async () => {
    render(<StoreWidget products={mockProducts} />);
    const buyButtons = screen.getAllByRole('button', { name: /Comprar/i });
    fireEvent.click(buyButtons[0]);
    expect(await screen.findByText(/Debes iniciar sesión para comprar/i)).toBeInTheDocument();
  });
});
```

**Suite Organization (Vitest Lambda Unit Tests):**
Import the real `.mjs` Lambda `handler`, mock SDKs at module top level, construct API Gateway-shaped `{ headers, body }` events, and assert on `response.statusCode` and `JSON.parse(response.body)` (`frontend/src/tests/checkout.test.js:52-61`):
```js
it('debería retornar 401 si falta la cabecera Authorization', async () => {
  const event = {
    headers: {},
    body: JSON.stringify({ items: [] })
  };

  const response = await handler(event);
  expect(response.statusCode).toBe(401);
  expect(JSON.parse(response.body).error).toContain('Falta la cabecera Authorization');
});
```

**Patterns:**
- **Setup & Teardown**: Always call `vi.clearAllMocks()` in `beforeEach`; reset shared Nanostores atoms (`userStore.set(null)`, `clearCart()`, `isCartOpen.set(false)`) and `localStorage.clear()` between tests (`frontend/src/tests/cart.test.jsx:82-90`). Restore `global.fetch` in `afterEach` when monkey-patched directly (`frontend/tests/checkout.spec.ts:140-144`).
- **Assertions**: Prefer Testing Library accessible queries (`getByRole`, `getByLabelText`, `getByText`, `findByText`) and fall back to `container.querySelector` only for CSS state classes without semantic roles (e.g., `.golden` in `frontend/src/components/MatrixChart/MatrixChart.test.jsx:46`, `.chatbot-bubble--user` in `frontend/src/components/ChatbotWidget/ChatbotWidget.test.jsx:56`).
- **Translation key assertions**: Because `frontend/src/test-setup.ts` mocks `useTranslation` to return the key verbatim (`t: (key) => key`), assert against raw i18n keys (`expect(screen.getByText('home.title')).toBeInTheDocument()` in `frontend/src/components/Home/Home.test.jsx:39`, `'leaderboard.empty'` in `frontend/src/components/Leaderboard/Leaderboard.test.jsx:24`, `'matrix.title'` in `frontend/src/components/MatrixChart/MatrixChart.test.jsx:17`).

## Mocking

**Framework:** Vitest `vi.mock` / `vi.fn` (unit & integration tests) and Playwright `page.route` (E2E network interception). Python tests do not use `unittest.mock`; they isolate pure logic or parse local HTML/JSON fixtures directly.

**Global Mocks (`frontend/src/test-setup.ts`):**
Automatically applied to every Vitest file:
- `window.HTMLElement.prototype.scrollIntoView = vi.fn()` (jsdom polyfill).
- `lucide-react` icons replaced with lightweight string stubs (`StarIcon`, `ShoppingBagIcon`, etc.).
- `./hooks/useTranslation` stubbed to identity `t: (key) => key`.
- `framer-motion` `motion.*` elements replaced with plain `React.createElement` wrappers and `AnimatePresence` passthrough.

**Module & SDK Mocking Patterns:**
- **Mocking child components in parent tests** (`frontend/src/components/Home/Home.test.jsx:7-17`):
  ```jsx
  vi.mock('../MatrixChart/MatrixChart', () => ({
    default: ({ equipoHome, equipoAway }) =>
      React.createElement('div', {
        'data-testid': 'mock-matrix',
        'data-equipohome': equipoHome,
        'data-equipoaway': equipoAway,
      })
  }));
  ```
- **Mocking Supabase & Nanostores before component import** (`frontend/src/components/Leaderboard/Leaderboard.test.jsx:5-19`):
  ```jsx
  vi.mock('@nanostores/react', () => ({
    useStore: vi.fn(() => []),
  }));
  vi.mock('../../stores/favoritesStore', () => ({
    favoritesStore: { get: () => [], listen: () => () => {} },
    toggleFavorite: vi.fn(),
    isFavoritesLoading: { get: () => false, listen: () => () => {} }
  }));
  import Leaderboard from './Leaderboard';
  ```
- **Mocking Stripe & DynamoDB SDKs for Lambda handlers** (`frontend/src/tests/webhook.test.js:6-36`):
  ```js
  vi.mock('@aws-sdk/lib-dynamodb', () => {
    const mockSend = vi.fn();
    return {
      DynamoDBDocumentClient: {
        from: vi.fn(() => ({ send: mockSend }))
      },
      PutCommand: vi.fn(function (params) { this.params = params; })
    };
  });
  ```
- **Mocking `globalThis.fetch` and `globalThis.location`** (`frontend/src/tests/cart.test.jsx:32-76`): Route by URL substring (`url.includes('/products.json')`, `url.includes('/checkout')`) and redefine `globalThis.location` with `{ assign: vi.fn(), origin: 'http://localhost:3000' }`.
- **Playwright hybrid interception** (`frontend/tests/checkout.spec.ts:51-137`): Intercepts Supabase Auth/REST (`**/auth/v1/**`, `**/rest/v1/**`), S3 catalog (`**/s3-cdn/products/products.json`), and `/checkout-api/checkout` (invoking `backend/lambda/checkout/index.mjs` locally inside the test runner) while allowing real navigation to `checkout.stripe.com` when Stripe sandbox keys are set.

**What to Mock:**
- External HTTP/cloud dependencies: Supabase client/auth endpoints, Stripe SDK (in unit tests), AWS DynamoDB DocumentClient (in unit tests), S3/CloudFront product catalog fetches, and `/api/chatbot`.
- Animation and icon libraries (`framer-motion`, `lucide-react`) via `frontend/src/test-setup.ts`.
- Heavy child charts when testing container orchestration (`Home.test.jsx`).

**What NOT to Mock:**
- Pure domain calculations: `SistemaElo` (`tests/test_elo_system.py`), Poisson xG matrix math (`frontend/src/components/MatrixChart/MatrixChart.test.jsx`), and BeautifulSoup DOM extraction (`tests/test_scraper.py`).
- Real Nanostores state transitions when testing store+UI integration (`cart.test.jsx`, `store.test.jsx` import and drive the real `cartStore`, `isCartOpen`, and `userStore`).
- Real Stripe Sandbox and LocalStack DynamoDB/S3 inside `frontend/src/tests/integration.test.js` (when `STRIPE_SECRET_KEY` and `STRIPE_WEBHOOK_SECRET` are provided).

## Fixtures and Factories

**Test Data:**
- **Python pytest fixtures**: Module-scoped fixtures load committed JSON files from `jsons/` and skip cleanly when absent (`tests/test_pipeline.py:26-42`):
  ```python
  @pytest.fixture(scope="module")
  def partidos_primera_murcia():
      ruta = os.path.join(JSONS_DIR, "prim_div_mur.json")
      if not os.path.exists(ruta):
          pytest.skip("Datos de Primera División Murcia no disponibles localmente.")
      with open(ruta, "r", encoding="utf-8") as f:
          return json.load(f)
  ```
- **HTML scraping fixture**: `tests/data/sample_league.html` (31 KB captured tournament page) loaded directly in `tests/test_scraper.py:14-18`, paired with inline minimal HTML strings for edge cases like unplayed matches (`tests/test_scraper.py:41-47`).
- **E-commerce catalog fixtures**: Inline `mockProducts` arrays in `frontend/src/tests/cart.test.jsx:41-56` and `frontend/src/tests/store.test.jsx:36-58`, plus the shared LocalStack seed file `localstack-init/products.json` read directly by `frontend/tests/checkout.spec.ts:38,94`.

**Location:**
- No dedicated factories directory exists; keep small fixture objects inline in each test file and store static binary/HTML/JSON fixtures under `tests/data/` or `localstack-init/`.

## Coverage

**Requirements:** None enforced — neither `pytest-cov` nor `@vitest/coverage-v8` / `@vitest/coverage-istanbul` is installed, and no coverage thresholds exist in `pyproject.toml`, `frontend/vitest.config.ts`, or `.github/workflows/tests.yml`.

**View Coverage:**
Not configured out of the box. Install `@vitest/coverage-v8` (frontend) or `pytest-cov` (backend) before running coverage reports.

## Test Types

**Unit Tests:**
- **Python ELO math** (`tests/test_elo_system.py`): Initialization, expected probability bounds/symmetry, zero-sum rating updates, victory margin (`k_goles`), time-decay (`k_tiempo`), and multi-match sequences.
- **Python HTML scraper parser** (`tests/test_scraper.py`): `extraer_partidos_de_jornada` against `tests/data/sample_league.html` and unplayed fixture HTML.
- **React components** (`ChatbotWidget.test.jsx`, `Home.test.jsx`, `Leaderboard.test.jsx`, `MatrixChart.test.jsx`): Rendering, user interaction, Poisson xG calculations, and API error fallbacks.
- **Lambda handlers & DynamoDB commands** (`checkout.test.js`, `webhook.test.js`, `orders.test.js`): Auth validation, cart fail-fast limits (`1..9`), idempotency key passing, Stripe webhook signature verification, and DynamoDB error propagation.

**Integration Tests:**
- **Python real-data pipeline** (`tests/test_pipeline.py`): Validates schema integrity across all `jsons/*.json`, `jsons/classification/*.json`, and `jsons/stats/*_stats.json`, plus end-to-end ELO ranking calculation over real league data (auto-skipped via `@pytest.mark.skipif(not DATA_AVAILABLE, ...)` if `jsons/` is empty).
- **Frontend UI + Nanostores** (`frontend/src/tests/cart.test.jsx`, `frontend/src/tests/store.test.jsx`): Drives real `Header`, `CartDrawer`, `StoreWidget`, `cartStore`, and `userStore` together across add/increment/decrement/remove/logout/checkout flows.
- **Real LocalStack + Stripe Sandbox** (`frontend/src/tests/integration.test.js`): Gated behind `describe.runIf(hasKeys)` checking `process.env.STRIPE_SECRET_KEY && process.env.STRIPE_WEBHOOK_SECRET`; executes Checkout Lambda → Stripe Sandbox session retrieval → signed Webhook Lambda → DynamoDB `GetCommand` verification on `http://localhost:4566`.

**E2E Tests:**
- **Playwright (`frontend/tests/checkout.spec.ts`)**: Full browser checkout flow (`/store` → login modal → add to cart → CartDrawer checkout → live Stripe Sandbox payment form → `/checkout/success`). Gated with `test.skip(!hasKeys, ...)` when Stripe secrets are absent so CI passes cleanly without live Stripe credentials.

**Security / Static Regression Check:**
- `tests/test_ai_security.mjs`: Reads `frontend/api/chatbot.js` from disk and verifies presence of prompt-injection guardrails and `systemInstruction` isolation (exits non-zero on failure).

## Common Patterns

**Async Testing:**
Use `async/await` with `waitFor`, `findBy*`, and `act` for state updates and resolved fetches (`frontend/src/components/ChatbotWidget/ChatbotWidget.test.jsx:42-64`):
```jsx
it('sends a question and displays the response', async () => {
  fetch.mockResolvedValueOnce({
    ok: true,
    json: async () => ({ answer: 'El xG son los Goles Esperados.' }),
  });

  const { container } = render(<ChatbotWidget />);
  fireEvent.click(screen.getByLabelText('Abrir chatbot'));
  fireEvent.click(screen.getByText('¿Qué es el xG?'));

  await waitFor(() => {
    const assistantBubbles = container.querySelectorAll('.chatbot-bubble--assistant');
    expect(Array.from(assistantBubbles).some(b => b.textContent === 'El xG son los Goles Esperados.')).toBe(true);
  });
});
```

**Error Testing:**
- **UI error handling**: Reject `fetch` with `mockRejectedValueOnce(new Error('Network error'))` and assert the fallback message (`frontend/src/components/ChatbotWidget/ChatbotWidget.test.jsx:66-78`).
- **Lambda failure & retry semantics**: Reject `mockDocClientSend.mockRejectedValueOnce(new Error(...))` and assert HTTP `500` so Stripe retries webhook delivery (`frontend/src/tests/webhook.test.js:142-169`); verify `expect(mockStripeSessionCreate).not.toHaveBeenCalled()` on fail-fast `400` validation errors (`frontend/src/tests/checkout.test.js:256-289`).

**Environment-Gated & CI Execution:**
- `.github/workflows/tests.yml` runs on `push`/`pull_request` to `main`/`master` with two jobs:
  1. `backend-tests`: Python 3.10, `pip install -r requirements.txt`, `pytest -v`.
  2. `frontend-tests`: Node.js 22, `npm ci`, `npx vitest run`, `npx playwright install --with-deps`, `npx playwright test` — passing placeholder `PUBLIC_SUPABASE_URL` and `PUBLIC_SUPABASE_ANON_KEY` env vars and uploading `frontend/playwright-report/` as a 30-day artifact.
- Note: `frontend/.github/workflows/playwright.yml` is a nested workflow file inside `frontend/` (GitHub Actions only executes workflows from root `.github/workflows/`). Neither `npm run lint` nor `node tests/test_ai_security.mjs` is currently run in `.github/workflows/tests.yml`.

---

*Testing analysis: 2026-12-11*
