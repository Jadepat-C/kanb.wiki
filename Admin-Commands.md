These commands run on the server, from the `deploy` folder. They also work when nobody can sign in.

## Commands

| Task | Command |
|---|---|
| Create a super administrator | `docker compose exec app kanban create-admin --username NAME [--display-name "Full Name"] [--locale th]` |
| Set a user's password | `docker compose exec app kanban set-password --username NAME` |
| Turn off a user's two-factor sign-in (for example, after a lost phone) | `docker compose exec app kanban reset-2fa --username NAME` |
| Generate a new random `SECRET_KEY` | `docker compose exec app kanban gen-key` |
| Import files uploaded on a standby server | `docker compose run --rm -v /path/to/folder:/import:ro app import-files /import` (see [A standby copy](Standby-Copy)) |

- `create-admin` and `set-password` prompt for the password, or read it from the `KANBAN_ADMIN_PASSWORD` environment
  variable.
- `set-password` also signs the user out on every device.

## Changing SECRET_KEY

`SECRET_KEY` encrypts the secrets stored in the database. To change it, re-encrypt them with `rekey`:

- Both keys are read from the environment, never from the command line.
- The change is all or nothing: `rekey` stops at the first secret the old key cannot decrypt, without changing
  anything.

Put the new key in `.env`, then run:

```bash
read -rsp 'Current key: ' OLD_SECRET_KEY && export OLD_SECRET_KEY   # not echoed, not kept in the shell history
docker compose stop app
docker compose run --rm -e OLD_SECRET_KEY app rekey --dry-run      # reports what it would change
docker compose run --rm -e OLD_SECRET_KEY app rekey
docker compose up -d
```

> [!IMPORTANT]
> Back up the new key outside the server as soon as the change is complete. See [Backups](Backups).
