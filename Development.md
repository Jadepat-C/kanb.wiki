How to set up a development copy and run the tests. Before opening a pull request, read
[CONTRIBUTING.md](https://github.com/Jadepat-C/kanb/blob/master/CONTRIBUTING.md): it lists what a change needs
(tests, permissions, migrations, both languages, docs).

## Requirements

- Rust 1.94 or newer
- Node.js 22 or newer
- Docker, for the database, the file store and a mail catcher

## Running from source

```bash
docker compose -f dev/compose.yaml up -d      # Postgres :55432, SeaweedFS :58333, Mailpit :51025 (UI http://127.0.0.1:58025)

cd backend
cp .env.example .env
set -a; . ./.env; set +a
KANBAN_ADMIN_PASSWORD='devpassword1' cargo run -- create-admin --username admin
cargo run                                     # API on http://127.0.0.1:8080

cd ../frontend
npm install
npm run dev                                   # http://localhost:5173, with live reload
```

## Tests

| Suite | Command | What it covers |
|---|---|---|
| Backend unit tests | `cargo test` in `backend/` | Server logic, and that every route is documented in `docs/api.md` |
| Frontend type check | `npx tsc -b` in `frontend/` | The web app's types |
| Permission tests | `KANB_URL=http://localhost:8080 ADMIN_USER=admin ADMIN_PASSWORD=… python3 tests/authz.py` (with the server running) | Calls every API endpoint as six kinds of user (signed out, outsider, viewer, commenter, editor, owner), checks each is allowed or refused correctly, and tries cross-board access. Cleans up after itself. |
| Upgrade test | `dev/upgrade-test.sh` | Upgrades from an earlier release and checks that data, files and stored secrets survive |
| Load test | `python3 tests/perf/seed.py`, then [`tests/perf/load.js`](https://github.com/Jadepat-C/kanb/blob/master/tests/perf/load.js) with k6 | On a throwaway server: seeds 20 people and about 3,000 cards, then runs a load test (instructions at the top of the file) |

## Testing with email and webhooks

- Point Admin → Email settings at `127.0.0.1:51025` (no encryption) and read every message in Mailpit.
- To test safely against real settings, `MAIL_REDIRECT=127.0.0.1:51025` sends all email to Mailpit, and
  `WEBHOOK_REDIRECT=http://127.0.0.1:<port>` sends all chat and webhook calls to a local catcher.

## Database changes

Add a new numbered file in `backend/migrations/`. Migrations run automatically at startup. Released migrations must
not be edited; CI checks this.

## Continuous integration

GitHub Actions runs the tests on every push and pull request
([`ci.yml`](https://github.com/Jadepat-C/kanb/blob/master/.github/workflows/ci.yml)) and publishes the image to
`ghcr.io` for x86-64 and ARM64
([`docker.yml`](https://github.com/Jadepat-C/kanb/blob/master/.github/workflows/docker.yml)):

| Event | Image tags |
|---|---|
| Push to the main branch | `edge` |
| Tag such as `v0.5.5` | `0.5.5`, `0.5` and `latest` |

## Technology

| Component | Technology |
|---|---|
| Backend | Rust, Axum, SQLx; one binary that also serves the web app |
| Database | PostgreSQL 18 |
| Files | Any S3-compatible store (SeaweedFS in the bundled setup), private behind the application |
| Frontend | React 19, Vite, TanStack Query, React Router, Tailwind CSS 4, Radix, dnd-kit, CodeMirror 6 |
| Languages | i18next (English and Thai); Anuphan font for Thai and Latin |
