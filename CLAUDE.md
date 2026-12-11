# CLAUDE.md

Guidance for AI assistants working in this repo. See also `README.md`, `overview_architecture.md` and `to_do.md`.

## What this is

pytest suite that drives a booking API through its normal write path (create, update, delete) and then verifies the result directly in Postgres with a read-only DB client, plus structural checks on the schema and stored data. A stand-in Flask API (`server/`) and Postgres run via Docker Compose as the system under test.

## Commands

```bash
docker compose -f db/docker-compose.yml up -d --build    # Postgres :5433 + Flask API :5001
pip install -r requirements.txt
pytest                                                   # or: pytest -n auto
docker compose -f db/docker-compose.yml down -v
```

Env overrides: `API_URL` (default `http://localhost:5001/api`), `DB_URL` (default `postgresql://reader:reader@localhost:5433/bookings`).

## Layout

- `api/booking_client.py`: `BookingClient` (create/get/update/delete, `payload()`), raw `requests.Response`s
- `db/db_client.py`: `DbClient`, SELECT-only (`get_booking_by_id`, `get_all_bookings`)
- `db/init.sql`: table, named CHECK and EXCLUDE constraints, SELECT-only `reader` role
- `server/`: stand-in Flask API and Dockerfile
- `conftest.py`: session `api_client` / `db_client` with wait loops, `roomid`, `booking`, `rows` fixtures
- `tests/`: sync, negative persistence, overlap, boundary values, concurrency, schema, data integrity

## Conventions

- The tests never write to the database. All setup and cleanup go through the API; the `reader` role enforces this in Postgres
- Use the `roomid` fixture (unique per test and per xdist worker) so tests never collide on the overlap constraint
- Snapshot comparisons use the `rows()` fixture (this worker's rows only)
- Any test that creates a booking must delete it; the `db_client` fixture fails the session if rows leak
- Constraints are named in `init.sql` because `test_schema.py` freezes the names; update both together
- If you point at a real service, prune tests that document stand-in-only behaviour instead of weakening them (see README)
- Update `Changelog.md` for notable changes; do not claim test results you did not run
