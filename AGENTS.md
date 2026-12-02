# DAZ Free Item Monitor — Project Context

## Goal

A Dockerized Python service that periodically checks the DAZ 3D store for
free items, filters out already-owned products, and sends Discord webhook
notifications with direct links to new free items.

# MANDATORY CHANGE PROCESS

1. After any change in the repository, run `make lintfix && make lint && make test`.
2. Any errors or warnings must be resolved before proceeding.
3. Update all affected documentation: `README.md`, `AGENTS.md` (directory layout, pseudocode, env var tables, risk table), and any relevant files under `docs/`. This is mandatory for every code change.
4. Update the version (patch/Z only — see Versioning Rules) and run `make lint` again.
5. Add a new entry in CHANGELOG.md, and commit and push via a pull request (never push directly to `master`).
6. Use squash merge when merging pull requests.
7. After merging, CI automatically creates and pushes the git tag — do not create tags manually.

## Git Workflow

- Never push commits directly to `master`. Always open a pull request from a feature/fix branch.
- Use squash merge strategy when merging pull requests.
- After merging any pull request, monitor the GitHub Actions workflow runs to confirm CI passes.

## Versioning Rules

- Version format is `X.Y.Z` (semver). Only the patch number (Z) may be bumped
  without explicit human approval. Bumping X (major) or Y (minor) requires the
  user to approve first — ask if you believe a bump is warranted.
- **Never modify or move a tag after it has been created.** Tags are immutable.
  If a release needs a fix, create a new version and a new tag.

## Timezone Behavior

- All timestamps (DB storage, Discord notifications, log output) use the
  timezone configured via the `DISPLAY_TIMEZONE` environment variable.
- Default: `America/Los_Angeles`. Valid values are IANA timezone names
  (e.g. `America/New_York`, `Europe/London`, `UTC`).
- The helper `src/config.py:get_display_tz()` reads this env var and falls
  back to the default for missing or invalid values.
- Do **not** hardcode `timezone.utc` or `datetime.UTC` anywhere; always call
  `get_display_tz()`. The only exception is if UTC is explicitly required for
  interoperability with an external system (document the reason in a comment).

## Architecture

Same pattern as `adult_sub_monitor`: Playwright scraping, SQLite persistence,
Discord webhook notifications, Docker Compose deployment on TrueNAS SCALE
(Goldeye).

## Deployment Access

- **SSH**: `ssh truenas` (192.168.1.25, user `morgan`)
- **Container name**: `ix-daz-monitor-daz-monitor-1`
- **Data volume**: `/mnt/myzmirror/daz_data/` — contains `daz_monitor.db` and `.env`
- **Local `.env`**: `.env` in the repo root (gitignored) mirrors the deployed config
- **Container logs**: indexed in OpenSearch through the `container-logs-write` alias
  into rollover indices; `container-logs` is a stale pre-rollover index.

### Useful commands

```bash
# Live container logs
ssh truenas "docker logs ix-daz-monitor-daz-monitor-1 --tail 50 -f"

# Query SQLite DB (sqlite3 not in container image; use python3 via docker exec)
ssh truenas "docker exec ix-daz-monitor-daz-monitor-1 python3 -c \"
import sqlite3; conn = sqlite3.connect('/app/data/daz_monitor.db')
for r in conn.execute('SELECT title, first_seen, is_active FROM free_items ORDER BY first_seen DESC LIMIT 20'): print(r)
\""

# Search logs via OpenSearch API (on TrueNAS, port 9200)
curl -s 'http://192.168.1.25:9200/container-logs-write/_search' \
  -H 'Content-Type: application/json' \
  -d '{
    "size": 20,
    "query": {"term": {"container_name.keyword": "ix-daz-monitor-daz-monitor-1"}},
    "sort": [{"@timestamp": {"order": "desc"}}],
    "_source": ["@timestamp", "log"]
  }' | python3 -m json.tool
```

OpenSearch Dashboards is available at `https://opensearch.jasmer.tools/` (LAN only).
Use Data Explorer Discover and select the container log index pattern; filter by
`container_name: ix-daz-monitor-daz-monitor-1`.

## Stack

- **Python 3.12**
- **Playwright** (async, Chromium) — for JS-rendered DAZ store pages
- **SQLite** (`data/daz_monitor.db`) — persists seen items and owned SKUs
- **APScheduler** or simple `asyncio.sleep` loop — hourly cadence
- **Discord webhook** — notification delivery
- **Docker Compose** — deployment

## Directory Layout

```
daz-monitor/
├── AGENTS.md
├── CLAUDE.md
├── docker-compose.yml
├── Dockerfile
├── .github/
│   └── workflows/
│       ├── ci.yml           # lint, tests, and image release
│       ├── codeql.yml       # required Actions and Python CodeQL scans
│       └── dependabot-auto-merge.yml
├── docs/
│   ├── mark_owned.md       # guide on marking items as owned
│   └── authorize_daz.md    # human sign-in and session-file setup
├── LICENSE                 # MIT License
├── Makefile
├── README.md
├── requirements.txt        # modules actually required to run the app
├── requirements-dev.txt    # dev tools: ruff, mypy, pylint, includes requirements.txt
├── scripts/
│   ├── mark_owned.py       # mark items as owned by URL or SKU slug
│   ├── authorize_daz.py    # open a visible DAZ sign-in flow and save session state
│   ├── probe_claim.py      # read-only auto-claim selector inspection
│   ├── probe_selectors.py  # validate scraper CSS selectors; dumps rendered HTML
│   └── query_sku.py        # inspect DB state for a product by URL or SKU slug
└── src/
    ├── main.py             # entrypoint, scheduler loop
    ├── claimer.py          # Playwright-based DAZ store auto-claimer
    ├── config.py           # pydantic-settings config, timezone helper
    ├── scraper.py          # Playwright-based DAZ store scraper
    ├── db.py               # SQLite schema and queries
    ├── notifier.py         # Discord webhook sender
    └── version.py          # app version constant
```

## SQLite Schema

```sql
-- Active/inactive free listing tracker (replaces simple seen_items)
-- notified_at NULL = pending delivery; timestamp = successfully delivered
CREATE TABLE IF NOT EXISTS free_items (
    sku         TEXT PRIMARY KEY,
    title       TEXT NOT NULL,
    url         TEXT NOT NULL,
    first_seen  TEXT NOT NULL,      -- ISO8601, when first seen as free
    last_seen   TEXT NOT NULL,      -- ISO8601, last time seen on free list
    is_active   INTEGER NOT NULL DEFAULT 1,  -- 1 = currently on free list
    notified_at TEXT                -- NULL until Discord delivery succeeds
);

-- Items you already own — permanently suppress all notifications
CREATE TABLE IF NOT EXISTS owned_skus (
    sku         TEXT PRIMARY KEY,
    title       TEXT,
    added_at    TEXT
);
```

## Scraping Strategy

### Free Listings Page

Target URL: `https://www.daz3d.com/free-3d-models`

- Paginate through all pages (URL param: `?page=N`)
- For each product card, extract:
  - SKU (from product URL slug or data attribute)
  - Title
  - Product URL
  - Price confirmation (assert "FREE" / "$0.00" to avoid false positives)
- Stop paginating when a page returns no products or a page is entirely
  composed of owned SKUs (early-exit optimization)

### Owned Items

- No CSV export exists on DAZ's site
- Use `scripts/mark_owned.py` to manually mark items as owned by URL or SKU
- With `AUTO_CLAIM=1`, the claimer loads `DAZ_STORAGE_STATE`, a browser session
  previously authorized by a human through `scripts/authorize_daz.py`
- The service does not submit credentials or automate DAZ's Turnstile challenge;
  when the saved session expires, claims fail cleanly until a human authorizes a
  fresh session
- Successfully claimed items are marked owned automatically
- With `AUTO_CLAIM=1`, items already in the DAZ library (detected via product page
  button) are also added to `owned_skus` and suppressed without Discord notification
- Items in `owned_skus` are permanently suppressed — never notified about them

## Main Loop (src/main.py)

```
on startup:
  init db (runs schema migration from v0.1.0 if needed)

every CHECK_INTERVAL_SECONDS:
  owned_skus = db.get_owned_skus()
  result = scraper.scrape_with_retry(owned_skus)   # paginate free listings

  db.sync_free_items(result.items)
    → upsert all current items as is_active=1
    → reset notified_at=NULL for items that were inactive (reactivated)
    → set is_active=0 for items no longer on the free list

  pending = db.get_pending_notifications(owned_skus)
    → active items with notified_at IS NULL, excluding owned_skus

  if AUTO_CLAIM and pending:
    claimer.claim_items(pending)
      → load the DAZ login page and confirm the saved human-authorized session is active
      → for each item: navigate to product page → Add to Cart (domcontentloaded)
      → one $0 checkout at the end (domcontentloaded)
    for each successfully claimed item:
      db.insert_owned_sku(sku)   # suppress future notifications
    for each already-owned item (skipped by claimer):
      db.insert_owned_sku(sku)   # record in our DB
      db.mark_notified(sku)      # suppress Discord notification
    notifier.send_claim_result(result)   # single summary embed (claimed + failed)
    pending = pending − (claimed ∪ skipped)   # remove handled items

  for each batch of ≤10 remaining pending items (failed claims only):
    ok = notifier.send(batch)   # Discord notification
    if ok:
      db.mark_notified(sku) for each item in batch
    else:
      log error with SKU list — retry next cycle
```

**Notification guarantees:**
- Item appears → notified ✓
- Item stays on list next cycle → no duplicate ✓
- Item removed → marked inactive ✓
- Item reappears later → notified again ✓ (reset on reactivation)
- Discord delivery failure → retried every cycle until success ✓
- Item in owned_skus → never notified ✓
- AUTO_CLAIM enabled → item claimed and marked owned automatically ✓
- AUTO_CLAIM: already-owned item detected → added to owned_skus, no Discord noise ✓
- AUTO_CLAIM: claimed items → covered by send_claim_result summary, no individual embed ✓

## Discord Notification Format

Each new free item gets an embed:

```
🆓 New Free DAZ Item

**[Product Title]**
https://www.daz3d.com/...
```

Up to 10 embeds are batched per webhook call. Rate-limit (429) responses are
retried with the `retry_after` delay. Failed batches are retried each poll cycle.

## Dockerfile Notes

- Base: `mcr.microsoft.com/playwright/python:v1.65.0-noble` + `playwright install chromium --with-deps`; the Noble image provides Python 3.12, matching CI and the `pydantic-settings>=2.16.0` dependency.
- CI passes the release version as the `APP_VERSION` Docker build argument; the image exposes it to the application so startup logs match the published image tag.
- Run as non-root UID/GID 1000 so the process can read the TrueNAS mode-600
  `.env` file and write to the mounted data directory (both owned by 1000:1000)
- `data/` directory should be a host mounted volume so SQLite persists across
  container restarts
- Configuration is supplied via a `.env` file bind-mounted at `/app/.env` (see Docker Compose section)

## Docker Compose (sketch)

All configuration is supplied via a `.env` file bind-mounted at `/app/.env`.
The data volume and `.env` share the same host directory so only one path needs
to be managed.

```yaml
services:
  daz-monitor:
    image: ghcr.io/jasmeralia/daz-free-content-monitor:latest
    restart: unless-stopped
    volumes:
      - /mnt/myzmirror/daz_data:/app/data
      - /mnt/myzmirror/daz_data/.env:/app/.env:ro
    environment: {}
```

Example `.env`:
```ini
DISCORD_WEBHOOK_URL=https://discord.com/api/webhooks/...
CHECK_INTERVAL_SECONDS=3600
DISPLAY_TIMEZONE=America/Los_Angeles
# AUTO_CLAIM=1
# DAZ_STORAGE_STATE=/app/data/daz-auth.json
```

Create the session on a desktop with `python scripts/authorize_daz.py`; install
Playwright's Chromium browser first if needed. Complete sign-in and any DAZ
challenge manually in the visible browser. The saved file
contains reusable session cookies and must be kept private. Mount it under the
data volume so the container can read and refresh it. Do not attempt to bypass
DAZ's Turnstile/authentication flow.

## scripts/mark_owned.py

Marks one or more DAZ products as owned, permanently suppressing notifications.
Accepts DAZ product URLs or SKU slugs as positional arguments.

Usage:
```
docker compose run --rm daz-monitor python scripts/mark_owned.py \
  https://www.daz3d.com/genesis-9-starter-essentials

docker compose run --rm daz-monitor python scripts/mark_owned.py \
  some-product-slug another-product-slug
```

See `docs/mark_owned.md` for full details.

## Known Risks / Mitigations

| Risk | Mitigation |
| Dependabot PRs do not run CodeQL under default setup, leaving required analysis checks absent | Keep `.github/workflows/codeql.yml` in advanced setup with `pull_request` scans and required Actions/Python checks |
|---|---|
| DAZ changes page structure | Scraper selectors in one file (`scraper.py`) — run `probe_selectors.py` to identify new ones |
| DAZ challenges or blocks automated listing access | Keep 2–5s delays between pages; respect the challenge and do not disguise automation or bypass it |
| Free item disappears before you claim it | Re-notification when item reappears on free list; `owned_skus` suppresses permanently |
| SQLite corruption on hard shutdown | WAL mode enabled; volume is on TrueNAS ZFS |
| Auto-claim selectors break after DAZ store update | Product and checkout selectors live in `claimer.py`; use a manual selector probe and avoid submitting orders during inspection |
| DAZ login pages keep background requests active | Load the saved session and wait for DOM content; sign-in itself is done manually |
| DAZ expires or rejects the saved session | Require the logged-in marker; report failed claims without crashing the cycle, then reauthorize in the visible browser flow |
| DAZ flags automated checkout activity | Per-item delays (1.5–3.5s); one checkout per cycle; do not bypass DAZ security challenges |
| Container base image has an older Python than app dependencies require | Keep the Playwright image's Ubuntu variant on Noble (Python 3.12) and aligned with the Python version used by CI |

## Notes

- Similar architecture to `adult_sub_monitor` — reuse session management
  and webhook patterns where possible
- DAZ SKUs are stable identifiers; use them (not titles) as primary keys
- The free page does not require login to scrape — Phase 1 avoids auth
entirely

## Makefile

Implement lint checking with a combination of ruff, pylint, and mypy.
Create a Makefile that has a `lint` target to run these from within
the virtual environment. 

All Makefile targets should accept a PYTHON argument so that it
can be run via `make lint PYTHON=.venv/bin/python` or `make lint
PYTHON=.venv-win/Scripts/python.exe`.

Add Makefile targets `venv` and `venv-win` which bootstrap the
virtual environment for WSL or Windows, and then install the
pip requirements.

Add support for `make help` that works on Windows, and a `make
image` that builds the Docker image.

Unit testing and test coverage reporting via `make test` is
also desired.

## GitHub Action

A GitHub Action should run linting on all master commits. A new
tag should trigger linting, testing, and building the Docker image,
with that new image being uploaded to GHCR as `:<TAG>` and `:latest`
