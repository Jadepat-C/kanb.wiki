A second server can keep people working while the main server is down. It runs from a recent copy of the database;
files do not need to be copied.

## Setting up the standby

Restore a database dump on the standby as described in [Backups](Backups), then start Kanb with the following
settings.

| Setting | Purpose |
|---|---|
| Its own `SECRET_KEY` | The standby never holds the main server's key. Re-encrypt the copy's secrets for it first: `OLD_SECRET_KEY=<main key> SECRET_KEY=<standby key> kanban rekey`. Two-factor sign-in, email and push notifications keep working. |
| `STANDBY_DATA_AS_OF` | When the dump was taken. Every page, including sign-in, then shows that this is a backup server with data as of that time. Attachments and profile pictures report "unavailable" immediately instead of waiting for a file store, so the standby needs no file store. |
| `STANDBY_FILES_DIR` (optional) | A folder on the standby, writable by the application user (UID 65532 in the image), so people can upload while it stands in. New files are stored there as plain files; no S3 service is needed. Files from before the copy report `file_on_main_server` until you switch back. `STANDBY_FILES_MAX_GB` (default 2) limits the space they use. |
| The same application version | The database schema must match the main server's. |

## Switching back to the main server

> [!WARNING]
> Changes made on the standby are real. Anything changed on the main server after the standby's dump was taken is
> replaced, so keep the main server's own database dump from just before.

1. Stop the standby and dump its database.
2. Re-encrypt the dump for the main key, on the copy:
   `OLD_SECRET_KEY=<standby key> SECRET_KEY=<main key> kanban rekey`.
3. Restore it on the main server before the main server accepts visitors again.

Files deleted on the standby remain in the main file store.

### Uploads made on the standby

With `STANDBY_FILES_DIR`, copy the standby's uploads into the main file store before the main server accepts visitors
again. Copy the folder to the main server, then run `kanban import-files` with the main server's settings:

```bash
docker compose run --rm -v <folder>:/import:ro app import-files /import
```

Add `--dry-run` to see what it would do. Every stored file has a unique name, so nothing clashes with existing
files. The command copies only Kanb's own file names and never replaces an existing file; a file with the same name
but a different size is reported and stops the import. It is safe to run more than once.
