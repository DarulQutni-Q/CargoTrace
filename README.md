# CargoTrace

Real-time supply chain and shipment visibility web application for the Web Programming 2 final project (UAS). Built with Laravel 12 and MySQL 8, Blade views, Sanctum API tokens, Leaflet with OpenStreetMap, and Chart.js.

Live deployment: **https://cargotrace.16-16-196-20.sslip.io/**

## Screenshots

![Login](docs/screenshots/login.png)

![Dashboard](docs/screenshots/dashboard.png)

## What it does

- **Roles and authorization.** Three roles: Admin, Logistics Operator, and Customer. Every route is authorized server-side. Customers only ever see their own shipments, enforced by policy and query scoping, and covered by automated tests.
- **Shipment lifecycle.** CREATED to BOOKED to PICKED_UP to IN_TRANSIT to DELIVERED (terminal). Only the next status is allowed, and skipping a status is rejected with 422. Tracking events are append-only and must be in chronological order.
- **Delay rule.** Deterministic and configurable. A delay at or under the low threshold is LOW, at or under the high threshold is MEDIUM, and anything beyond is HIGH. Default thresholds are 6 h and 24 h (see Group scenario).
- **Exceptions.** The six types from the brief (CUSTOMS_HOLD, WEATHER_DELAY, PORT_CONGESTION, DAMAGED, MISROUTED, DOCUMENTATION_ISSUE), each with a severity, moving from OPEN to INVESTIGATING to RESOLVED, with detection and resolution times recorded.
- **Map.** Leaflet with OpenStreetMap tiles and attribution, showing origin and destination markers, transit stops, and the corridor route. The 3D globe renders real OpenStreetMap raster tiles on the sphere (no vector map). No API key needed.
- **External integrations.** Nominatim geocoding and Open-Meteo weather through the Laravel HTTP Client (5 s timeout; errors and empty responses are handled, and fallback values are labelled "cached"). Weather is informational only and is never used as delay evidence.
- **Dashboard.** Real data from the database: counts by status, on-time vs delayed by carrier, a priority attention queue (delayed shipments and open exceptions, worst delay first), and three charts (status mix, by carrier, 6-month corridor volume).
- **Search and filter.** By reference, status, carrier, origin, destination, date range, delay status, and sorting, with server-side pagination (10 per page).
- **Notifications and audit log.** In-app notifications (unread badge, mark read / read all) and an audit trail recording actor, action, time, entity, and changes.
- **REST API.** Full CRUD under `/api/v1` with Sanctum Bearer tokens, one JSON envelope, and status codes 200/201/401/403/404/422. The exact unversioned paths from the brief (slide 12) work too: `/api/register`, `/api/login`, `/api/shipments`, `/api/shipments/{id}/tracking`, `/api/carriers`, `/api/locations`, `/api/shipments/{id}/exceptions`, and `PATCH /api/exceptions/{id}`. A Postman collection lives in `postman/CargoTrace.postman_collection.json` (login auto-saves the token).

## Tech stack

| Layer | Choice |
| --- | --- |
| Language / framework | PHP 8.3+, Laravel 12 |
| Database | MySQL 8 (Docker, localhost-only) |
| Auth | Laravel Sanctum personal access tokens (API) + session login (web) |
| Views | Blade + Tailwind via CDN, no build step |
| Map | Leaflet 1.9.4 + OpenStreetMap tiles |
| Charts | Chart.js 4.4.1 |
| Fonts | Plus Jakarta Sans + IBM Plex Mono (Google Fonts) |
| Tests | PHPUnit 11 via `php artisan test` (SQLite in-memory) |

Business rules live in one place each: `ShipmentLifecycleService` (transitions + chronology), `DelayClassifierService` (delay rule), `ExternalTelemetryService` (geocoding + weather), `IndonesianPortCatalog` (presets + 38 provinces). Thresholds live in `config/cargotrace.php` and `.env` (`CARGOTRACE_*`), never in code.

```mermaid
flowchart LR
    Browser --> Routes["Routes + Middleware"]
    Routes --> Controllers
    Controllers --> Services["Service Layer"]
    Services --> Models["Models / Eloquent"]
    Models --> DB[(MySQL)]
    Services --> Ext["External APIs (Nominatim + Open-Meteo)"]
```

## Data model

```mermaid
erDiagram
    USERS ||--o{ SHIPMENTS : "is customer of"
    CARRIERS ||--o{ SHIPMENTS : "carries"
    LOCATIONS ||--o{ SHIPMENTS : "origin / destination"
    SHIPMENTS ||--o{ SHIPMENT_ITEMS : "contains"
    SHIPMENTS ||--o{ TRACKING_EVENTS : "journey history"
    SHIPMENTS ||--o{ EXCEPTIONS : "disruptions"
    USERS ||--o{ TRACKING_EVENTS : "records"
    USERS ||--o{ NOTIFICATIONS : "receives"
    USERS ||--o{ AUDIT_LOGS : "acts in"
```

### Data dictionary

| Table | Key columns | Notes |
| --- | --- | --- |
| users | id, name, email (unique), password (bcrypt), role (ADMIN / LOGISTICS_OPERATOR / CUSTOMER) | Sanctum tokens in `personal_access_tokens` |
| carriers | id, name, code (unique), service_type (SEA / AIR / ROAD), contact_email, is_active | |
| locations | id, name, code (unique), city, country, province, latitude, longitude | WGS84 coordinates, indexed for map queries |
| shipments | id, shipment_number (unique), customer_id (FK users), carrier_id (FK), origin_location_id / destination_location_id (FK locations), current_status, cargo_type, weight_kg, volume_m3, expected_departure_at, expected_arrival_at, estimated_arrival_at, archived_at (nullable) | Status enum CREATED/BOOKED/PICKED_UP/IN_TRANSIT/DELIVERED; DELETE archives instead of removing the row |
| shipment_items | id, shipment_id (FK), description, quantity, weight_kg, volume_m3 | Cargo manifest, at least one item per shipment |
| tracking_events | id, shipment_id (FK), event_type, occurred_at, location_name, latitude, longitude, description, created_by (FK users, nullable) | Append-only; occurred_at must be after the previous event |
| exceptions | id, shipment_id (FK), type (6 brief types), severity (LOW/MEDIUM/HIGH), status (OPEN/INVESTIGATING/RESOLVED), detected_at, resolved_at (nullable), description | resolved_at is stamped automatically on RESOLVED |
| notifications | id, user_id (FK), shipment_id (FK, nullable), type, title, body, read_at (nullable) | In-app only |
| audit_logs | id, actor_id (FK users, nullable), action, entity_type, entity_id, changes (JSON, nullable), created_at | Actor, action, time, entity + change set |
| scenario_configs | id, group_code, route_corridor, low_threshold_hours, high_threshold_hours, primary_exception, kpi_focus | One active row; edited from the Scenario page |
| sessions / cache / jobs | Laravel framework tables | Session driver and cache store are `database` by default |

## Setup

Requirements: PHP 8.3+ with mbstring, xml, sqlite3, mysql, curl, zip, bcmath, intl; Composer 2; Docker (for MySQL) or a local MySQL 8 server.

```bash
git clone <repository-url> && cd cargotrace
composer install
cp .env.example .env            # set DB_PASSWORD to your MySQL password
php artisan key:generate

# MySQL 8 (Docker, localhost-only, named volume)
docker run -d --name cargotrace-db --restart unless-stopped \
  -e MYSQL_ROOT_PASSWORD=<root-password> \
  -e MYSQL_DATABASE=cargotrace \
  -e MYSQL_USER=cargotrace -e MYSQL_PASSWORD=<app-password> \
  -p 127.0.0.1:3306:3306 -v cargotrace-mysql:/var/lib/mysql mysql:8.0

php artisan migrate --seed      # schema + demo data
php artisan serve --host=0.0.0.0 --port=3000   # http://localhost:3000
```

No Node build step: Tailwind, Leaflet and Chart.js load from CDN.

### Demo accounts (password: `password123`)

| Role | Email |
| --- | --- |
| Administrator | admin@cargotrace.io |
| Logistics Operator | operator@cargotrace.io |
| Customer | customer@cargotrace.io |

The seeder builds a Southeast Asia to Europe and Indonesian regional corridor: 3 users, 4 carriers (SEA/AIR/ROAD), 6 port locations with WGS84 coordinates, 14 shipments across every status (on-time and delayed), 14 manifest items, 39 tracking events, 3 exceptions covering three of the six brief types, 4 notifications, and 4 audit log entries. Newly registered accounts start as Customer with 0 shipments and can request new bookings.

## Tests

```bash
php artisan test        # 51 tests, 274 assertions: auth, CRUD,
                        # authorization, transitions, chronology, ETA/delay
                        # rule, exceptions, API (incl. the brief's
                        # unversioned aliases), map data, web flows
```

The suite runs on SQLite in-memory for speed; the application itself runs on MySQL 8. Negative cases are covered too: invalid logins, invalid status transitions, out-of-order events, foreign-resource access (customer isolation), and geocoding timeouts, errors, and empty responses.

## API

`postman/CargoTrace.postman_collection.json` covers every endpoint. Set `{{base_url}}`, run **Login** (the token is captured automatically), and explore. Highlights:

```
POST   /api/v1/register              POST   /api/v1/login
POST   /api/v1/logout                GET    /api/v1/user
GET    /api/v1/shipments?status=&delayed=&sort=&q=&date_from=&date_to=
POST   /api/v1/shipments             GET    /api/v1/shipments/{id}
PUT/PATCH /api/v1/shipments/{id}     DELETE /api/v1/shipments/{id}   (archive)
GET    /api/v1/shipments/map         GET    /api/v1/shipments/{id}/tracking
POST   /api/v1/shipments/{id}/tracking-events
GET    /api/v1/shipments/{id}/exceptions
POST   /api/v1/shipments/{id}/exceptions
PATCH  /api/v1/exceptions/{id}       GET/POST /api/v1/carriers
GET    /api/v1/locations             POST   /api/v1/locations
GET    /api/v1/locations/catalog     GET    /api/v1/health
```

Errors use one JSON envelope (`status` + `message`, validation failures add field `errors`). Validation failures return 422, unauthenticated access 401, forbidden 403, and unknown or foreign-owned resources 404. Customers may create shipments (forced under their own id, status CREATED). Only Admin and Logistics Operator may advance status, add tracking events, raise or resolve exceptions, or create carriers and locations.

## Group scenario

Delay thresholds, route, primary exception, and KPI come from `config/cargotrace.php` + `.env` (`CARGOTRACE_*`) and from the **Scenario & users** page (admin only), never from code. Presets follow the AI Studio preview (the brief's slide 23 gives the same thresholds as examples, with different example corridors/KPIs per group):

| Preset | Route | Low / High | Primary exception | KPI |
| --- | --- | --- | --- | --- |
| DEFAULT | Jakarta / Surabaya to Singapore to Rotterdam / Hamburg | 6 h / 24 h | Port congestion | Average Delay Duration (hours) |
| GROUP_A | Surabaya to Singapore to Rotterdam | 12 h / 24 h | Port congestion | Average Delay Duration (hours) |
| GROUP_B | Jakarta to Colombo to Hamburg | 18 h / 36 h | Customs hold | On-Time Delivery Rate (%) |
| GROUP_C | Bangkok to Dubai to Antwerp | 24 h / 48 h | Weather delay | Shipments with Open Exceptions per Carrier |

The seeded active rule is DEFAULT 6 h / 24 h, corridor "Southeast Asia to Europe", primary exception CUSTOMS_HOLD, KPI "On-Time Delivery & Exception Rate". Pick the preset for your group on the Scenario page, or set a custom rule (high threshold must be greater than low). Changing the rule writes a `scenario.updated` audit entry.

## Deployment

The live deployment runs on a VPS (Ubuntu 24.04) as a systemd service:

- MySQL 8 in Docker (`cargotrace-db`, `mysql:8.0`, volume `cargotrace-mysql`, bound to 127.0.0.1:3306 only).
- App: `cargotrace.service` runs `php artisan serve --host=0.0.0.0 --port=3000` from the repo directory, `Restart=always`, `APP_ENV=production`, `APP_DEBUG=false`.
- Secrets live only in the server `.env` (never committed; see `.env.example` for the full list). No secrets are committed to the repo.

## Known limitations & future work

- Notifications are in-app only; external email/webhook delivery is future work.
- Live weather telemetry (Open-Meteo) is strictly informational and is explicitly **not** used as delay evidence (delays are determined solely by `estimated_arrival_at` vs `expected_arrival_at`); when the API is unreachable the page shows fallback values labelled "cached".
- `DELETE /api/v1/shipments/{id}` archives the shipment (`archived_at`) instead of removing it, so history and audit references stay intact; archived shipments are excluded from lists.
- Positions on the map are port coordinates and corridor waypoints, not live GPS positions of vehicles or vessels.
- The app is served with `php artisan serve` behind no reverse proxy; a production setup would use nginx + PHP-FPM and HTTPS.

## Attribution

All libraries, fonts, icons, tile providers, and external sources are recorded in [ATTRIBUTION.md](ATTRIBUTION.md), as the project brief requires.
