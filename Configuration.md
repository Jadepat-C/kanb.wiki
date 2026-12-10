All settings live in `deploy/.env`. `./setup.sh` asks for them and fills in the passwords; [`deploy/.env.example`](https://github.com/Jadepat-C/kanb/blob/master/deploy/.env.example)
explains each line.

| Setting | Default | What it does |
|---|---|---|
| `KANB_URL` | (required) | The address people use, e.g. `https://kanb.example.com`. Requests from any other address are refused. |
| `COOKIE_SECURE` | `true` | Keep `true` with HTTPS. Set `false` only to try Kanb over plain `http://` on another device. |
| `KANB_BIND` | `127.0.0.1:8080` | Where the app listens on the host. `0.0.0.0:8080` makes it reachable from your network. |
| `TRUST_PROXY` | `true` | Use the visitor address your reverse proxy passes on, for the sign-in limits. Set `false` if the app faces the internet with no proxy. |
| `SETUP_CODE` | (from `setup.sh`) | Needed to create the first admin in the browser. If empty, a code is printed by `docker compose logs app`. |
| `KANB_IMAGE` | `ghcr.io/jadepat-c/kanb:latest` | The app image. Pin a release with e.g. `:0.5`; `:edge` follows the main branch; `kanb:local` (any name not on a registry) builds from your checkout. |
| `KANB_DATA` | `./data` | Folder for the database (`postgres/`) and uploaded files (`files/`). |
| `TZ` | `UTC` | Time zone for chat posts, calendar feeds and recurring cards, e.g. `Asia/Bangkok`. |
| `POSTGRES_PASSWORD` | (required) | Database password. Letters and digits only. |
| `S3_ACCESS_KEY`, `S3_SECRET_KEY` | `kanb`, (required) | Credentials between the app and its file store. |
| `SECRET_KEY` | (required) | 64 hex characters. Encrypts the secrets stored in the database. Never lose it; to change it, use `kanban rekey` (see [Admin commands](Admin-Commands)). |
| `SESSION_DAYS` | `30` | How long a sign-in lasts without use. |
| `MAX_UPLOAD_MB` | `50` | Largest file people can upload. Raise your proxy's limit to match. |
| `UPLOAD_SLOTS` | `2` | How many uploads are received at the same time; the rest wait their turn. A large upload in progress takes tens of MB of memory, so this keeps a small server from running out. |
| `MAX_STORAGE_GB` | `0` (no limit) | Total space all uploaded files may take together, in GB. When it's full, new uploads are refused with a message until files are deleted. Admin → Storage shows how much is used and which boards use the most. |
| `ALLOW_SIGNUP` | `false` | Adds "Create an account" to the sign-in page (`/register`). In Admin → Users → Sign-up you choose whether an admin approves each new account (the default) or they can be used right away, and whether they may create boards. When email is set up, people confirm their address first; unconfirmed accounts are removed after a day. With it off, the page and its API don't exist. |
| `METRICS_ADDR` | (off) | Prometheus metrics at `http://<this address>/metrics`, e.g. `0.0.0.0:9091`. It's a separate port on purpose: publish it to your monitoring only, never through your reverse proxy. See [Monitoring](Monitoring). |
| `STANDBY_DATA_AS_OF` | (off) | Only on a standby copy while it stands in for the main server: when its data was copied, e.g. `2026-01-31T14:15:00+07:00`. See [A standby copy](Standby-Copy). |
| `STANDBY_FILES_DIR` | (off) | Only on a standby copy: a folder where it keeps files uploaded while it stands in. Off = no uploads on the standby. See [A standby copy](Standby-Copy). |
| `STANDBY_FILES_MAX_GB` | `2` | Only on a standby copy with `STANDBY_FILES_DIR`: how much those uploads may take together (GB). `0` = no limit. |

After editing `.env`, apply it with `docker compose up -d`.

In [your own docker-compose.yml](Docker-Compose) the app reads the same settings directly, except three
that only exist for the bundled setup: `KANB_URL` is `PUBLIC_ORIGIN`, `KANB_BIND` is the `ports:` entry, and
`KANB_DATA` is the folder in the `volumes:` entries.
