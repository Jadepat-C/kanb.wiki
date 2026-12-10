You need Rust 1.94 or newer, Node.js 22 or newer, and Docker for the database, file store and a mail catcher.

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

- Tests: `cargo test` in `backend/`, `npx tsc -b` in `frontend/`.
- Permission tests: with the server running, `KANB_URL=http://localhost:8080 ADMIN_USER=admin ADMIN_PASSWORD=… python3
  tests/authz.py` calls every API endpoint as six kinds of user (signed out, outsider, viewer, commenter, editor,
  owner) and checks each is refused or allowed as it should be, plus cross-board tricks. It cleans up after itself.
- Load tests: on a throwaway server, `python3 tests/perf/seed.py` (same variables) creates 20 people and ~3,000 cards,
  then [`tests/perf/load.js`](https://github.com/Jadepat-C/kanb/blob/master/tests/perf/load.js) runs a k6 load test (instructions at the top of the file).
- Mail: point Admin → Email settings at `127.0.0.1:51025` (no encryption) and read everything in Mailpit.
- Safe testing against real settings: `MAIL_REDIRECT=127.0.0.1:51025` sends all email to Mailpit, and
  `WEBHOOK_REDIRECT=http://127.0.0.1:<port>` sends all chat and webhook calls to a local catcher.
- Database changes go in `backend/migrations/` as new numbered files; they run at startup.
- GitHub Actions runs the tests on every push and pull request ([`ci.yml`](https://github.com/Jadepat-C/kanb/blob/master/.github/workflows/ci.yml)) and publishes
  the image to `ghcr.io` for x86-64 and ARM64 ([`docker.yml`](https://github.com/Jadepat-C/kanb/blob/master/.github/workflows/docker.yml)): `edge` from the main
  branch, and `latest` plus the version number when a tag like `v0.1.0` is pushed.

## How it's built

| | |
|---|---|
| Backend | Rust, Axum, SQLx (one binary that also serves the web app) |
| Database | PostgreSQL 18 |
| Files | Any S3-compatible store (SeaweedFS in the bundled setup), private behind the app |
| Frontend | React 19, Vite, TanStack Query, React Router, Tailwind CSS 4, Radix, dnd-kit, CodeMirror 6 |
| Languages | i18next (English, Thai); Anuphan font for Thai and Latin |
