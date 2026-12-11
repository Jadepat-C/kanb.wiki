> [!IMPORTANT]
> Take a [backup](Backups) before upgrading.

## Upgrade to the latest release

From the `deploy` folder:

```bash
git pull
docker compose pull && docker compose up -d     # when using the published image
docker compose up -d --build                    # when building from source
```

Database changes are applied automatically when Kanb starts. Releases that need a configuration change say so under
**Upgrading** in the [changelog](https://github.com/Jadepat-C/kanb/blob/master/CHANGELOG.md).

## Checking for new releases

Admin → System shows the running version and the newest release. Kanb queries GitHub's public releases API only while
an administrator has that page open (at most every 6 hours), and sends no information about your server.

## Pinning a version

To stay on a release line, set `KANB_IMAGE` in `deploy/.env`:

| Tag | Follows |
|---|---|
| `ghcr.io/jadepat-c/kanb:latest` | Every release (the default) |
| `ghcr.io/jadepat-c/kanb:0.5` | Updates within 0.5 |
| `ghcr.io/jadepat-c/kanb:0.5.5` | Exactly one release |
| `ghcr.io/jadepat-c/kanb:edge` | The main branch (for testing only) |

From version 1.0, Kanb follows [semantic versioning](https://semver.org/), and `:1` will follow every 1.x update
safely.

Changes in each release are listed in
[CHANGELOG.md](https://github.com/Jadepat-C/kanb/blob/master/CHANGELOG.md) and on the
[releases page](https://github.com/Jadepat-C/kanb/releases).
