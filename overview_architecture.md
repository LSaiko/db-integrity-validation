# Overview and architecture

Three tiers: **High** (why and what), **Medium** (layout and how to run), **Low** (file and function notes).

---

## HIGH LEVEL

### Purpose

Show database-level test verification: a successful API response proves little about what was persisted. These tests drive the API, then read the Postgres row directly and compare it to what was sent, and also check the schema and stored data for structural problems.

### What is tested

- **API to DB sync**: create persists exact values for several date shapes; update changes the row without adding one; partial update keeps untouched columns; delete removes the row and is idempotent; the API response equals the stored row
- **Negative persistence**: invalid creates and updates, and updates or deletes of missing ids, leave the table unchanged
- **Overlap**: overlapping bookings for one room are rejected with 409 and write nothing; adjacent or other-room bookings are allowed; update into an overlap is rejected
- **Boundary values**: unicode, long and quoted names round-trip exactly; blank names are rejected
- **Concurrency**: parallel creates all persist; parallel racers for one slot yield exactly one row
- **Schema and data integrity**: columns and named constraints match a frozen expectation; no NULLs in required columns, unique ids, checkout after checkin

### System under test

A stand-in Flask booking API (`server/app.py`, restful-booker-shaped endpoints) backed by Postgres 16 with CHECK and EXCLUDE constraints. It exists because the public demo's database is not reachable. The suite can be pointed at a real service via `API_URL` and `DB_URL`.

### Fit in a QA strategy

A data-layer verification complement to API and UI suites. It catches silent rollbacks, column mapping errors, date shifting, update-as-insert, soft deletes and constraint gaps that response-only checks cannot see.

### CI flow

`.github/workflows/tests.yml` (name "tests") on push and pull request:

```
checkout -> Python 3.12 (pip cache) -> pip install -r requirements.txt
  -> docker compose -f db/docker-compose.yml up -d --build --wait
  -> pytest -v
  -> upload pytest-report (reports/report.html), always
  -> docker compose down -v, always
```

### Key design decisions

- **Read-only DB access enforced by Postgres** (`reader` role with SELECT only), not just by omission in the client
- **All writes through the API** so every observed row came from the real write path
- **Constraints in the database first** (CHECK, EXCLUDE), API-level 4xx second
- **Parallel safety** via per-worker room id blocks and worker-scoped row snapshots
- **Leak guard**: the session fixture fails the run if a test leaves rows behind

---

## MEDIUM LEVEL

### Module map

| Path | Role |
|---|---|
| `api/booking_client.py` | HTTP client for the API under test |
| `db/db_client.py` | read-only psycopg client |
| `db/init.sql` | schema, constraints, `reader` role |
| `db/docker-compose.yml` | Postgres (port 5433) and API (port 5001) |
| `server/app.py`, `server/Dockerfile` | stand-in API |
| `conftest.py` | fixtures and wait loops |
| `tests/test_*.py` | seven test modules |
| `pytest.ini` | HTML report options |
| `to_do.md` | backlog, history of what each round caught, known ceilings |

### Data and fixture flow

1. `api_client` (session): polls `GET /booking/0` until the API answers 404 (up to 30 s)
2. `db_client` (session): retries connecting for up to 30 s, snapshots this worker's rows, and after the session asserts no new rows leaked
3. `roomid` (function): next unused room id from this worker's block (`1000 * (worker + 1)` upward)
4. `booking` (function): creates a booking through the API with its own room, yields the payload plus `bookingid`, deletes it via the API
5. `rows` (function): callable returning this worker's current rows, for before/after comparisons

### Running locally

Start the compose stack, install requirements, run pytest (commands in `CLAUDE.md`). Serial is fast; `to_do.md` records that `-n 4` is slower for the current size but supported.

### Running in CI

Described above. `--wait` relies on the compose healthcheck for Postgres.

### Reporting

`reports/report.html` (pytest-html, self-contained), uploaded as the `pytest-report` artifact. Failure messages include the full stored row.

---

## LOW LEVEL

### `conftest.py`

- `WORKER` is parsed from `PYTEST_XDIST_WORKER` (default `gw0`); `ROOM_BASE = 1000 * (WORKER + 1)`; `_rooms` is an `itertools.count`
- `mine(row)`: true when the row's room id is inside this worker's block
- The fixture caches per test, so a test requesting `roomid` and `booking` gets different rooms because `booking` draws its own

### `db/db_client.py`

- `DbClient(dsn=DB_URL)`: autocommit, `dict_row`, `connect_timeout=3`
- `_select` runs parameterised SELECTs; `get_booking_by_id` returns a dict or `None`; `get_all_bookings` orders by id

### `db/init.sql`

- `bookings(id SERIAL PK, firstname, lastname, checkin_date, checkout_date, roomid)`, all NOT NULL
- Named constraints: `checkout_after_checkin`, `names_not_blank`, `no_double_booking` (GiST EXCLUDE on `roomid =` and overlapping `daterange`, needs `btree_gist`)
- Role `reader` with `GRANT SELECT` only

### `server/app.py`

- `merge(body, row=None)` overlays the request on the existing row (partial PUT), validates required fields, non-blank names, ISO dates and checkout after checkin; aborts 400 otherwise
- `ExclusionViolation` handler returns 409
- Endpoints: `POST /api/booking` (201), `GET` (200/404), `PUT` (200/404), `DELETE` (202/404)
- Known ceiling: one global psycopg2 connection shared across threads (test double only)

### `api/booking_client.py`

- `BookingClient(base_url=API_URL)`; `payload(...)` builds the request body; methods return raw responses

### Waits and retries

| Where | What |
|---|---|
| `api_client` fixture | poll up to 30 s |
| `db_client` fixture | retry connect up to 30 s |
| `DbClient` | `connect_timeout=3` |

No pytest-level reruns. There are no browser waits.

### Environment variables

| Variable | Default |
|---|---|
| `API_URL` | `http://localhost:5001/api` |
| `DB_URL` | `postgresql://reader:reader@localhost:5433/bookings` |
| `PYTEST_XDIST_WORKER` | set by xdist |

### Extension points

- New table: add `get_*` methods to `DbClient`, grant SELECT to `reader`, extend the schema freeze in `test_schema.py`, add FK orphan checks (see `to_do.md`)
- New scenario: use `roomid` and `rows`, create via the API, assert in the DB
- Real service: set `API_URL` and `DB_URL`, re-freeze `test_schema.py`, prune stand-in-only tests
