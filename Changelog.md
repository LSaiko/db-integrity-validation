# Changelog

Format loosely follows [Keep a Changelog](https://keepachangelog.com/). The repo has no tags or releases; entries under "Earlier work" are summarised from `to_do.md` and the README.

## [Unreleased]

### Added
- MIT `LICENSE` (copyright LSaiko, 2026)
- `CLAUDE.md`, `Changelog.md` and `overview_architecture.md` (high / medium / low level documentation)
- README badges (CI, license, Python) and a Documentation section

## Earlier work

- API-to-DB sync tests (create, update, delete, partial update, response equals stored row, idempotent delete)
- Negative persistence, overlap (409), boundary-value and concurrency tests
- Schema freeze (columns and named constraints) and data-integrity scans
- SELECT-only `reader` Postgres role; `DbClient` read-only access
- xdist-safe room id blocks per worker; leak guard on the session `db_client` fixture
- `API_URL` / `DB_URL` overrides for running against a real service
- GitHub Actions workflow with pytest-html report artifact
