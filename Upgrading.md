Take a backup first, then from the `deploy` folder:

```bash
git pull
docker compose pull && docker compose up -d     # download the new image
docker compose up -d --build                    # or, if you build from source: rebuild from what you just pulled
```

Admin → System shows the running version and the newest release. It asks GitHub's public releases API only while an
admin has that page open (at most every 6 hours) and sends nothing about your server.

Database changes are applied automatically when the app starts. To stay on a release, set `KANB_IMAGE` to a version
tag such as `ghcr.io/jadepat-c/kanb:0.5` (fixes only) or an exact version such as `:0.5.3`. From 1.0 on, Kanb follows
semantic versioning, and `:1` will follow every 1.x update safely. What changed in each release is in
[CHANGELOG.md](https://github.com/Jadepat-C/kanb/blob/master/CHANGELOG.md) and on the [releases page](https://github.com/Jadepat-C/kanb/releases).
