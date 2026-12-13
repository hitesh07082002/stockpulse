# StockPulse

Research any S&P 500 company in one place: 30 years of SEC financials, price charts, a DCF calculator, a stock screener, and an AI assistant that answers questions using the company's real numbers.

**Live:** [stockpulse.hiteshsadhwani.com](https://stockpulse.hiteshsadhwani.com)

## What it does

- **Search** any S&P 500 company by ticker or name.
- **Financials:** 30 years of annual and quarterly SEC filings, with margins, free cash flow and return on equity worked out for you.
- **Price charts** from one month to the full history, with an optional volume overlay.
- **DCF calculator** to value a company on earnings or cash flow, with assumptions you can change.
- **AI assistant** on every company page. It answers from StockPulse's own data first, and keeps going when an answer runs long.
- **Screener** to filter and sort all 500 companies by P/E, margins, growth, debt and free cash flow.
- **Accounts** with email and password (with email verification and password reset) or Google sign-in.
- **Works on phones**, with card layouts and a filter sheet for the screener.

## Built with

React 19, Django 6, PostgreSQL 16, Tailwind CSS, Recharts and lightweight-charts. The AI assistant can run on Gemini or Anthropic models.

## Run it locally

```bash
make dev
# Frontend: http://localhost:5173
# Backend:  http://localhost:8000
```

In development, verification and password-reset emails are printed in the backend terminal instead of being sent, so you can click the links from there.

To run the whole app in Docker instead:

```bash
make docker-up
make docker-down
```

### Admin

```bash
venv/bin/python backend/manage.py createsuperuser
```

Then sign in at [localhost:8000/admin](http://localhost:8000/admin/) to browse companies, financial data, prices, data imports and AI usage.

## Checks

Run these before opening a pull request:

```bash
make lint
make test
make build
make qa-smoke   # browser tests with Playwright
```

## Deployment

Every push to `main` runs the checks, builds a Docker image and deploys it to a server running Docker Compose, nginx and PostgreSQL. Scheduled jobs on the server refresh prices and recompute the screener data every 15 minutes. Production needs a real email service and `ENABLE_GOOGLE_OAUTH_MOCK=False`; see [`.env.production.example`](./.env.production.example) and the [deployment guide](./deploy/README.md).

## Docs

- [How it works](./docs/architecture.md)
- [Design system](./docs/design.md)
- [Deployment](./deploy/README.md)

Contributing notes are in [AGENTS.md](./AGENTS.md).

## License

MIT
