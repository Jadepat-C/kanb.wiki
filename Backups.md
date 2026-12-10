Everything lives in two places: the `KANB_DATA` folder and `SECRET_KEY` in `deploy/.env`.
Without `SECRET_KEY`, a restored server can't read its SMTP password or webhook secrets, and everyone's
two-factor sign-in has to be reset.

The simplest backup is to stop Kanb briefly and copy the whole data folder:

```bash
cd kanb/deploy
docker compose stop
tar czf ~/kanb-backup-$(date +%F).tar.gz data .env      # sudo may be needed: the database files belong to the container
docker compose start
```

To back up while Kanb keeps running, dump the database, then copy the files folder with only the file store
paused for those few seconds (copied while it runs, files uploaded shortly before can be missing from the copy):

```bash
docker compose exec -T db pg_dump -U kanb -Fc kanb > kanb-$(date +%F).dump
docker compose stop s3 && tar czf kanb-files-$(date +%F).tar.gz data/files; docker compose start s3
```

To restore into a fresh install (same `.env`): put `data/files` back first (before anything has started, so the
`data` folder is still yours to write to), start only the database, load the dump, then start everything:

```bash
tar xzf kanb-files-2026-01-31.tar.gz
docker compose up -d db --wait
docker compose exec -T db pg_restore -U kanb -d kanb --clean --if-exists < kanb-2026-01-31.dump
docker compose up -d
```

`dev/upgrade-test.sh` and `tests/upgrade.py` in this repository check the same thing automatically: data, files,
the stored SMTP password and two-factor sign-in all work after a restore or an upgrade.

To keep a second machine ready to stand in while your server is down, see [A standby copy](Standby-Copy).
