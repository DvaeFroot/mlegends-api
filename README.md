# mlegends-api

REST API for **Mobile Legends: Bang Bang** game data: champions, items, and a full history of every data refresh.
It scrapes the community wiki on a schedule, stores the results in Postgres (Supabase), records what changed
between runs, and serves it behind per-tier rate limits for distribution through RapidAPI.

Frontend: [mlegends-ui](https://github.com/DvaeFroot/mlegends-ui)

## Stack

NestJS 11 · TypeScript · Supabase (Postgres) · Cheerio · `@nestjs/schedule` · `@nestjs/throttler` · Swagger/OpenAPI · Docker · Fly.io

## What it does

- **Scheduled ingestion.** Cron jobs scrape champions (02:00) and items (02:30) daily from the
  Mobile Legends Fandom wiki through the MediaWiki API, parse each page with Cheerio, and upsert by slug.
  About 135 champions and 131 items per run.
- **Change tracking.** Every run is logged in `scrape_runs` (status, counts, duration, errors), and each
  created or updated record writes a `change_history` row listing the fields that changed.
- **Pluggable sources.** Scraping sits behind an `IScraper` interface; `FandomAdapter` is the current
  implementation, so a second data source does not touch the services.
- **Access control.**
  - Read endpoints require the `x-rapidapi-proxy-secret` header (the secret RapidAPI's proxy injects).
  - Scrape triggers require a separate admin `x-api` key.
  - Both keys are compared as SHA-256 digests with `timingSafeEqual`.
- **Tiered rate limiting.** A custom `ThrottlerGuard` tracks callers by `x-rapidapi-user` and applies daily limits
  from `x-rapidapi-subscription`: FREE 50, BASIC 500, PRO 5,000, MEGA 50,000.
- **Validation.** Global `ValidationPipe` with whitelisting and typed query DTOs; a global exception filter
  keeps error responses consistent.

## Endpoints

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/health` | none | Liveness check (used by Fly health checks) |
| GET | `/champions` | proxy secret | List champions; filter by `role`, `specialty`; paginate with `page`, `limit` |
| GET | `/champions/:slug` | proxy secret | Champion with base stats, abilities, skins |
| POST | `/champions/scrape` | proxy secret + admin key | Start a champion scrape (202 Accepted) |
| GET | `/items` | proxy secret | List items; filter by `type`, `tier` |
| GET | `/items/:slug` | proxy secret | Item with stats, passive, recipe components |
| POST | `/items/scrape` | proxy secret + admin key | Start an item scrape (202 Accepted) |
| GET | `/history` | proxy secret | Scrape runs; filter by `resource_type`, `status` |
| GET | `/history/:id` | proxy secret | One scrape run |
| GET | `/history/:id/changes` | proxy secret | Per-record changes made by that run |

Interactive docs are served at `/api` (Swagger UI). A static copy lives in [`api-docs.md`](api-docs.md) and
[`openapi.json`](openapi.json) (regenerate with `node scripts/generate-openapi.mjs`). A [Bruno](https://www.usebruno.com/)
collection for every endpoint is in [`bruno/`](bruno).

## Data model

```mermaid
erDiagram
  scrape_runs ||--o{ change_history : records
  champions ||--o{ change_history : "changed in"
  items ||--o{ change_history : "changed in"
  champions { uuid id text slug text name text[] role jsonb base_stats jsonb abilities jsonb skins }
  items { uuid id text slug text name text type int tier int cost jsonb stats }
  scrape_runs { uuid id text resource_type text status int records_scraped int records_created int records_updated }
  change_history { uuid id uuid scrape_run_id text resource_type text change_type text[] changed_fields }
```

Migrations are in [`supabase/migrations`](supabase/migrations).

## Running locally

```bash
cp .env.example .env.local   # fill in Supabase URL/key and the two secrets
npm ci
set -a && . ./.env.local && set +a
npm run start:dev            # http://localhost:3003, Swagger at /api
```

Example request:

```bash
curl -H "x-rapidapi-proxy-secret: $RAPIDAPI_PROXY_SECRET" "http://localhost:3003/champions?role=Marksman&limit=5"
```

Maintenance scripts in [`scripts/`](scripts) re-scrape missing records and backfill hero spotlight videos.

## Deployment

Multi-stage `Dockerfile` (build, then a slim production image with only runtime dependencies), deployed to
Fly.io in Singapore (`sin`) with a `/health` check. Secrets are set with `fly secrets set`:

```bash
fly secrets set SUPABASE_URL=... SUPABASE_SERVICE_ROLE_KEY=... API_KEY=... RAPIDAPI_PROXY_SECRET=...
fly deploy
```
