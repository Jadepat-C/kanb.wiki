## What to back up

Kanb keeps everything in two places:

| Item | Location | Contents |
|---|---|---|
| Data folder | `KANB_DATA` (`deploy/data` by default) | The database (`postgres/`) and uploaded files (`files/`) |
| Encryption key | `SECRET_KEY` in `deploy/.env` | The key that encrypts stored secrets |

> [!IMPORTANT]
> Without `SECRET_KEY`, a restored server cannot read its SMTP password or webhook secrets, and everyone's two-factor
> sign-in must be reset. Keep a copy of it outside the server.

## Option 1: full copy (short downtime)

Stop Kanb briefly and copy the whole data folder:

```bash
cd kanb/deploy
docker compose stop
tar czf ~/kanb-backup-$(date +%F).tar.gz data .env   # may need sudo: the database files belong to the container
docker compose start
```

## Option 2: online backup

Dump the database while Kanb runs, then copy the files folder with only the file store paused for a few seconds.
Copying the files while the store runs can miss files uploaded shortly before.

```bash
docker compose exec -T db pg_dump -U kanb -Fc kanb > kanb-$(date +%F).dump
docker compose stop s3 && tar czf kanb-files-$(date +%F).tar.gz data/files; docker compose start s3
```

## Restoring

Restore into a fresh installation that uses the same `.env`:

1. Put `data/files` back before anything has started, while the `data` folder is still writable by you.
2. Start only the database and load the dump.
3. Start everything.

```bash
tar xzf kanb-files-2026-01-31.tar.gz
docker compose up -d db --wait
docker compose exec -T db pg_restore -U kanb -d kanb --clean --if-exists < kanb-2026-01-31.dump
docker compose up -d
```

## Verification

`dev/upgrade-test.sh` and `tests/upgrade.py` in the repository check this procedure automatically: data, files, the
stored SMTP password and two-factor sign-in all work after a restore or an upgrade.

To keep a second machine ready to take over during an outage, see [A standby copy](Standby-Copy).
