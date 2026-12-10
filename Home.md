Welcome to the Kanb documentation. Kanb is a self-hosted Kanban board for a team or a small organization: see the
[README](https://github.com/Jadepat-C/kanb#readme) for what it is and how to try it in a few minutes.

**Using Kanb**
- [Features](Features): everything it does, by topic.
- [API reference](https://github.com/Jadepat-C/kanb/blob/master/docs/api.md): for scripts and other tools (also in
  the app under Profile → API).

**Running Kanb**
- [Installing on a server](Installing-on-a-Server): HTTPS, the first admin, and what to set up after signing in.
- [Your own docker-compose.yml](Docker-Compose): the whole setup in two files, without cloning the repository.
- [Configuration](Configuration): every setting in `deploy/.env`.
- [Backups](Backups) and [A standby copy](Standby-Copy).
- [Upgrading](Upgrading)
- [Admin commands](Admin-Commands): creating admins, resetting passwords and two-factor sign-in, changing `SECRET_KEY`.
- [Monitoring](Monitoring): health check, Prometheus metrics, fail2ban/CrowdSec.
- [Security](Security): how Kanb protects accounts, files and data.

**Working on Kanb**
- [Development](Development): running it from source, the tests, and how it's built.

What changed in each release is in [CHANGELOG.md](https://github.com/Jadepat-C/kanb/blob/master/CHANGELOG.md).
