# StockPulse

Stock research app for the S&P 500. React 19 frontend, Django 6 + DRF backend, PostgreSQL 16.

Read [README.md](./README.md) for what it does, [docs/architecture.md](./docs/architecture.md) for how it works, and [docs/design.md](./docs/design.md) before any UI change.

## Layout

- `backend/config/`: Django settings and URLs.
- `backend/stocks/`: models, API views, SEC import, prices, screener, AI assistant, tests (`test_*.py`).
- `backend/stocks/management/commands/`: the data jobs.
- `frontend/src/`: the React app. `frontend/tests/e2e/`: Playwright smoke tests.
- `deploy/`: server setup, nginx and cron. See [deploy/README.md](./deploy/README.md).

## Commands

```bash
make dev        # frontend on :5173, backend on :8000
make lint
make test
make build
make qa-smoke   # Playwright smoke tests
```

Run lint, test and build before calling work done.

## Rules

- `FinancialFact` is the source of truth for financial numbers. The screener and overview read `MetricSnapshot`, never raw facts.
- The AI assistant only uses StockPulse's own data for company figures. It may add general finance knowledge to explain them.
- Browsing stays open. Signing in only raises the AI limit (10 a day for visitors, 50 signed in, 3 a minute per IP).
- Keep it simple: cron plus management commands, no Celery or Redis.
- Not in scope: watchlists, saved chats, live quotes, news, candlestick charts, vector search.
- Follow `docs/design.md` for fonts, colours, spacing and charts.
- If you change how something works, update the matching doc in the same change.

## Local notes

- The frontend calls `/api`, and Vite forwards it to Django on `localhost:8000`.
- Sign-in state loads from `GET /api/auth/session/`, which also sets the CSRF cookie.
- Without Google keys, local Google sign-in uses a fake consent page.
- With `GEMINI_API_KEY` set and `DEBUG` on, the AI assistant uses Gemini. Otherwise it uses Anthropic. Override with `AI_PROVIDER`.
- Verification and password-reset emails print to the backend terminal in development.
