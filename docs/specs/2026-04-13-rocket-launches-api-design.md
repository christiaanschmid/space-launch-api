# Rocket Launches API — Design Spec

## Overview

A public, read-only REST API that aggregates rocket launch data from around the world (SpaceX, NASA, ESA, JAXA, etc.) and serves it through a clean, versioned Laravel API. Data is pulled from Launch Library 2 (thespacedevs.com) on a schedule and stored locally in MySQL.

The API is both a portfolio piece and a public service — clean architecture, good documentation, API key auth, and tiered rate limiting are all first-class concerns.

## Architecture

**Approach:** Monolithic Laravel 12 application. Single codebase handles API serving, data sync, auth, and rate limiting. Queue workers handle sync jobs.

**Database:** MySQL
**External Data Source:** Launch Library 2 API (thespacedevs.com)
**Auth:** API key-based with tiered rate limiting

## Data Model

### Agencies
SpaceX, NASA, ESA, JAXA, Roscosmos, etc.

| Column | Type | Notes |
|--------|------|-------|
| id | bigint (PK) | |
| name | string | |
| slug | string (unique) | URL-friendly identifier |
| abbreviation | string (nullable) | e.g. "NASA" |
| type | string | government / commercial |
| country_code | string | ISO 3166-1 alpha-2 |
| description | text (nullable) | |
| logo_url | string (nullable) | |
| website_url | string (nullable) | |
| external_id | integer (unique) | Launch Library 2 ID |
| created_at | timestamp | |
| updated_at | timestamp | |

### Vehicles (Rockets)
Falcon 9, SLS, Ariane 6, etc.

| Column | Type | Notes |
|--------|------|-------|
| id | bigint (PK) | |
| agency_id | bigint (FK) | Manufacturer |
| name | string | |
| slug | string (unique) | |
| variant | string (nullable) | e.g. "Block 5" |
| family | string (nullable) | e.g. "Falcon" |
| full_name | string (nullable) | e.g. "Falcon 9 Block 5" |
| description | text (nullable) | |
| image_url | string (nullable) | |
| maiden_flight | date (nullable) | |
| height_meters | decimal (nullable) | |
| diameter_meters | decimal (nullable) | |
| mass_kg | integer (nullable) | |
| stages | integer (nullable) | |
| leo_capacity_kg | integer (nullable) | |
| gto_capacity_kg | integer (nullable) | |
| successful_launches | integer | default 0 |
| failed_launches | integer | default 0 |
| active | boolean | default true |
| external_id | integer (unique) | Launch Library 2 ID |
| created_at | timestamp | |
| updated_at | timestamp | |

### Launch Pads
Kennedy LC-39A, Baikonur, Kourou, etc.

| Column | Type | Notes |
|--------|------|-------|
| id | bigint (PK) | |
| agency_id | bigint (FK, nullable) | Operator |
| name | string | |
| slug | string (unique) | |
| location_name | string (nullable) | |
| country_code | string (nullable) | |
| latitude | decimal(10,6) (nullable) | |
| longitude | decimal(10,6) (nullable) | |
| map_url | string (nullable) | |
| total_launches | integer | default 0 |
| external_id | integer (unique) | Launch Library 2 ID |
| created_at | timestamp | |
| updated_at | timestamp | |

### Missions
Starlink Group 12-5, Artemis I, etc.

| Column | Type | Notes |
|--------|------|-------|
| id | bigint (PK) | |
| name | string | |
| slug | string (unique) | |
| type | string (nullable) | communications, science, human spaceflight, etc. |
| orbit | string (nullable) | LEO, GTO, SSO, etc. |
| description | text (nullable) | |
| external_id | integer (unique) | Launch Library 2 ID |
| created_at | timestamp | |
| updated_at | timestamp | |

### Astronauts

| Column | Type | Notes |
|--------|------|-------|
| id | bigint (PK) | |
| agency_id | bigint (FK, nullable) | |
| name | string | |
| slug | string (unique) | |
| nationality | string (nullable) | |
| date_of_birth | date (nullable) | |
| bio | text (nullable) | |
| profile_image_url | string (nullable) | |
| status | string | active / retired |
| external_id | integer (unique) | Launch Library 2 ID |
| created_at | timestamp | |
| updated_at | timestamp | |

### Launches (Central Entity)

| Column | Type | Notes |
|--------|------|-------|
| id | bigint (PK) | |
| agency_id | bigint (FK) | Launch service provider |
| vehicle_id | bigint (FK, nullable) | |
| launch_pad_id | bigint (FK, nullable) | |
| mission_id | bigint (FK, nullable) | |
| name | string | |
| slug | string (unique) | |
| status | string | go / tbd / success / failure / partial_failure / in_flight |
| net | datetime | No Earlier Than |
| window_start | datetime (nullable) | |
| window_end | datetime (nullable) | |
| image_url | string (nullable) | |
| webcast_url | string (nullable) | |
| details | text (nullable) | |
| external_id | integer (unique) | Launch Library 2 ID |
| created_at | timestamp | |
| updated_at | timestamp | |

### Launch-Astronaut Pivot

| Column | Type | Notes |
|--------|------|-------|
| launch_id | bigint (FK) | |
| astronaut_id | bigint (FK) | |
| role | string (nullable) | commander, pilot, mission specialist, etc. |

### API Keys

| Column | Type | Notes |
|--------|------|-------|
| id | bigint (PK) | |
| user_name | string | |
| user_email | string | |
| key_hash | string | bcrypt hash of the API key |
| key_prefix | string | First 8 chars for identification |
| tier | string | free / pro / admin |
| last_used_at | timestamp (nullable) | |
| created_at | timestamp | |
| updated_at | timestamp | |

### Sync Logs

| Column | Type | Notes |
|--------|------|-------|
| id | bigint (PK) | |
| entity | string | launches / agencies / vehicles / etc. |
| started_at | timestamp | |
| completed_at | timestamp (nullable) | |
| records_synced | integer | default 0 |
| errors | text (nullable) | |
| status | string | running / completed / failed |
| created_at | timestamp | |
| updated_at | timestamp | |

## API Endpoints

All endpoints prefixed with `/api/v1/`. Read-only — no POST/PUT/DELETE (except registration).

### Authentication
- `POST /api/v1/register` — Register for an API key (name, email). Returns the plaintext key once.

### Launches
- `GET /api/v1/launches` — List (paginated, filterable)
- `GET /api/v1/launches/upcoming` — Upcoming launches by NET ascending
- `GET /api/v1/launches/previous` — Past launches by NET descending
- `GET /api/v1/launches/{slug}` — Single launch with all relations

### Agencies
- `GET /api/v1/agencies` — List (paginated, filterable)
- `GET /api/v1/agencies/{slug}` — Single agency with vehicles and launches

### Vehicles
- `GET /api/v1/vehicles` — List (paginated, filterable)
- `GET /api/v1/vehicles/{slug}` — Single vehicle with launch history

### Launch Pads
- `GET /api/v1/launch-pads` — List (paginated, filterable)
- `GET /api/v1/launch-pads/{slug}` — Single pad with launch history

### Missions
- `GET /api/v1/missions` — List (paginated, filterable)
- `GET /api/v1/missions/{slug}` — Single mission

### Astronauts
- `GET /api/v1/astronauts` — List (paginated, filterable)
- `GET /api/v1/astronauts/{slug}` — Single astronaut with launch history

### Common Query Parameters (all list endpoints)
- `page`, `per_page` — Pagination (max 100 per page)
- `sort` — Sort field with `-` prefix for descending (e.g. `sort=-net`)
- `search` — Full-text search on name/description
- `include` — Eager-load relations (e.g. `include=agency,vehicle`)

### Launch-Specific Filters
- `status` — Filter by launch status
- `agency` — Filter by agency slug
- `vehicle` — Filter by vehicle slug
- `launch_pad` — Filter by pad slug
- `date_from`, `date_to` — Date range on NET

## Authentication & Rate Limiting

### API Key Flow
1. Consumer calls `POST /api/v1/register` with `name` and `email`
2. API returns the plaintext key (shown once, stored hashed)
3. Consumer sends `X-API-Key: <key>` header on all subsequent requests

### Rate Tiers

| Tier | Requests/hour | Access |
|------|--------------|--------|
| Free | 100 | All read endpoints |
| Pro | 1,000 | All read endpoints |
| Admin | Unlimited | All endpoints + sync status |

### Implementation
- `ApiKeyAuth` middleware validates the key and attaches the ApiKey model to the request
- `RateLimitByTier` middleware enforces per-tier limits using Laravel's `RateLimiter`
- Response headers: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`
- 429 response with `Retry-After` header when exceeded

## Data Sync System

### Source
Launch Library 2 API (thespacedevs.com) — free tier: 15 requests/minute.

### Sync Commands
- `php artisan sync:launches` — Upcoming and recently updated launches
- `php artisan sync:agencies` — All active agencies
- `php artisan sync:vehicles` — All rocket configurations
- `php artisan sync:launch-pads` — All launch pads
- `php artisan sync:astronauts` — All active astronauts

### Schedule
- Launches: every 15 minutes
- Agencies, Vehicles, Launch Pads, Astronauts: daily

### Sync Logic
- Map `external_id` to Launch Library 2 ID
- `updateOrCreate` on `external_id` — idempotent, safe to re-run
- Missions synced as part of launches (embedded in launch response)
- One `SyncService` class per entity handles API call, response mapping, persistence
- `LaunchLibraryClient` wraps the HTTP client with throttling (respects 15 req/min)

### Error Handling
- Retry failed HTTP requests up to 3 times with exponential backoff
- Log failures but don't halt — partial syncs are acceptable
- `sync_logs` table tracks each run

## Response Format

### Success (list)
```json
{
  "data": [{ ... }],
  "meta": {
    "current_page": 1,
    "per_page": 25,
    "total": 342,
    "last_page": 14
  },
  "links": {
    "first": "/api/v1/launches?page=1",
    "last": "/api/v1/launches?page=14",
    "prev": null,
    "next": "/api/v1/launches?page=2"
  }
}
```

### Success (single)
```json
{
  "data": { ... }
}
```

### Error
```json
{
  "error": {
    "status": 404,
    "message": "Launch not found"
  }
}
```

### HTTP Status Codes
- 200 — Success
- 401 — Missing or invalid API key
- 404 — Resource not found
- 422 — Validation error
- 429 — Rate limit exceeded
- 500 — Server error

## Caching
- Response caching on list endpoints with 5-minute TTL
- Cache invalidated when sync completes
- `launches:` key prefix for targeted cache flushing

## Project Structure

```
app/
  Http/
    Controllers/Api/V1/    — One controller per entity
    Middleware/              — ApiKeyAuth, RateLimitByTier
    Resources/V1/           — API Resource classes per entity
    Requests/               — Form requests for query validation
  Models/                   — Eloquent models
  Services/
    Sync/                   — One SyncService per entity
    LaunchLibraryClient.php — HTTP client wrapper for LL2
  Console/
    Commands/Sync/          — Artisan sync commands
database/
  migrations/               — One migration per table
routes/
  api.php                   — All API routes (v1 prefix group)
config/
  launchlibrary.php         — External API config
tests/
  Feature/                  — Endpoint tests per entity
  Unit/                     — Sync service tests, model tests
```

### Key Patterns
- Thin controllers — filtering via Eloquent scopes on models
- Slug-based routing for clean URLs
- Versioned under `v1` in routes and resource classes
- Laravel API Resources shape all JSON output
- `whenLoaded()` for conditional relation inclusion (no N+1)
