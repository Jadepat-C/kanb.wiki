# Kanb documentation

Kanb is a self-hosted Kanban board for teams and small organizations. It runs as a single application container
alongside PostgreSQL and an S3-compatible file store, and keeps all data, including attachments, on your own server.

For a short introduction and a five-minute local trial, see the
[README](https://github.com/Jadepat-C/kanb#readme).

## Using Kanb

| Page | Contents |
|---|---|
| [Features](Features) | Everything Kanb does, grouped by area |
| [API reference](https://github.com/Jadepat-C/kanb/blob/master/docs/api.md) | The REST API for scripts and integrations (also available in the app under Profile → API) |

## Running Kanb

| Page | Contents |
|---|---|
| [Installing on a server](Installing-on-a-Server) | Requirements, configuration, HTTPS and the first administrator account |
| [Your own docker-compose.yml](Docker-Compose) | A complete two-file setup that does not need the repository |
| [Configuration](Configuration) | Every setting in `deploy/.env` |
| [Backups](Backups) | What to back up, and how to back up and restore |
| [A standby copy](Standby-Copy) | Keeping a second server ready to take over during an outage |
| [Upgrading](Upgrading) | Moving to a new release and pinning versions |
| [Admin commands](Admin-Commands) | Command-line tasks: administrators, passwords, two-factor sign-in, encryption keys |
| [Monitoring](Monitoring) | Health checks, Prometheus metrics and brute-force protection |
| [Security](Security) | How Kanb protects accounts, sessions, files and stored secrets |

## Contributing

| Page | Contents |
|---|---|
| [Development](Development) | Running Kanb from source, the test suites and the technology stack |

## Releases

Changes in each release are listed in
[CHANGELOG.md](https://github.com/Jadepat-C/kanb/blob/master/CHANGELOG.md) and on the
[releases page](https://github.com/Jadepat-C/kanb/releases).
