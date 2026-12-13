# How StockPulse works

StockPulse is one Django app and one PostgreSQL database. Django serves both the API and the built React frontend. Scheduled jobs pull data from SEC EDGAR and Yahoo Finance into the database, and every page reads from there.

```text
Browser (React 19)
   │  HTTPS
   ▼
nginx ──► Django 6 + DRF (Gunicorn) ──► Anthropic or Gemini (AI assistant)
                 │
                 ▼
           PostgreSQL 16
                 ▲
                 │  scheduled jobs (cron)
   SEC EDGAR ────┤
   Yahoo Finance ┘
```

There is no Celery, Redis or vector database. The hard part of this app is getting the SEC numbers right, not running jobs, so a few cron jobs are enough.

## Data

| Table | What it holds |
|---|---|
| `Company` | The 500 companies: ticker, name, sector, description, latest quote |
| `FinancialFact` | One cleaned-up SEC number per company, metric and period. This is the data everything else is built from. |
| `MetricSnapshot` | Precomputed figures per company (P/E, margins, growth and so on) so the screener and overview load fast |
| `PriceCache` | Price history per company and chart range |
| `RawSecPayload` | The raw SEC response, kept so financials can be rebuilt without downloading again |
| `IngestionRun` | A record of each import job and whether it worked |
| `AIUsageCounter` | How many AI questions each user or visitor asked today |

## Jobs

All jobs are Django management commands in `backend/stocks/management/commands/`.

| Command | What it does | When it runs |
|---|---|---|
| `ingest_companies` | Loads the S&P 500 list from `backend/stocks/data/sp500.csv` | Weekly |
| `enrich_company_metadata` | Adds descriptions, websites and exchanges from Yahoo Finance, with manual fixes from `company_metadata_overrides.csv` | Weekly |
| `ingest_financials` | Downloads SEC XBRL data and turns it into `FinancialFact` rows | Nightly |
| `update_prices` | Refreshes each company's current price, market cap and 52-week range | Every 15 minutes |
| `compute_snapshots` | Rebuilds `MetricSnapshot` from the latest facts and prices | After the jobs above |

`ingest_financials --from-cache --force` rebuilds all financials from the saved raw SEC data without calling the SEC again.

### Cleaning up SEC data

SEC filings report the same number under different names and units, and companies amend old filings. `ingest_financials` maps the different names to one metric (see `metric_registry.py` and `xbrl_mapping.py`), converts units, picks the latest amended value, and works out the missing quarter when a company only reports the year total. Every saved fact keeps a note of which filing it came from.

## Prices

The price chart endpoint reads from `PriceCache`. If the cached range is missing or old, it fetches it again from Yahoo Finance. If that fails, it shows the old data with a "stale" badge instead of an empty chart. Long ranges are thinned out: 5Y uses weekly points and MAX uses monthly points.

## Sign-in

Browsing is open to everyone. An account only raises the AI question limit.

- Email and password, with email verification before the first sign-in and email-based password reset.
- Google sign-in, handled by the backend (redirect and callback).
- Login tokens live in `httpOnly` cookies, so the frontend never stores them. Changing your password signs out old sessions.
- In local development without Google keys, a fake Google consent page stands in. It is turned off in production.

## AI assistant

Each question is answered from the company's own StockPulse data: company details, the latest quote, the snapshot, 10 years of annual figures and 8 recent quarters. The model may add general finance knowledge to explain the numbers. It does not read filing text and there is no search across companies.

- **Limits:** 10 questions a day for visitors, 50 for signed-in users, and at most 3 a minute per IP address. If the AI provider fails before sending any text, the question does not count.
- **Provider:** set `AI_PROVIDER` to `anthropic` or `gemini`, and choose the model with `ANTHROPIC_MODEL` or `GEMINI_MODEL`.
- **Streaming:** answers stream to the browser as server-sent events (`meta`, `text`, `error`, `done`). If an answer hits the length limit, the assistant continues it once.
- Chats are not saved on the server.

## When something breaks

- **SEC import fails:** the failure is recorded in `IngestionRun` and the site keeps showing the last good data.
- **Price refresh fails:** the old prices are shown with a stale badge.
- **AI provider fails or the limit is reached:** the chat shows a clear error instead of hanging.
- **Sign-in session expires:** the user is signed out and can keep browsing.

## Hosting

One Linux server runs everything. See [deploy/README.md](../deploy/README.md).

```text
Server
├── nginx: HTTPS, forwards to 127.0.0.1:8000
├── Docker Compose
│   ├── stockpulse-web: Gunicorn + Django + the built React app
│   └── stockpulse-db: PostgreSQL 16
└── cron: the jobs above
```
