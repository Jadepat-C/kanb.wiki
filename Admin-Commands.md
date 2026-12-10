Run these on the server from the `deploy` folder. They also work when you can't sign in:

```bash
docker compose exec app kanban create-admin --username NAME [--display-name "Full Name"] [--locale th]
docker compose exec app kanban set-password --username NAME    # also signs them out everywhere
docker compose exec app kanban reset-2fa --username NAME       # lost phone: turns off their two-factor sign-in
docker compose exec app kanban gen-key                          # prints a new random SECRET_KEY
docker compose run --rm -v /path/to/folder:/import:ro app import-files /import   # a standby's uploads, see A standby copy
```

`create-admin` and `set-password` ask for the password, or read it from the `KANBAN_ADMIN_PASSWORD` variable.

To change `SECRET_KEY`, re-encrypt the stored secrets with `rekey`. It reads both keys from the environment, never
from the command line, and changes everything or nothing: it stops at the first secret the old key can't open.
Put the new key in `.env`, then:

```bash
read -rsp 'Current key: ' OLD_SECRET_KEY && export OLD_SECRET_KEY   # typed, not echoed or kept in history
docker compose stop app
docker compose run --rm -e OLD_SECRET_KEY app rekey --dry-run      # only reports what it would change
docker compose run --rm -e OLD_SECRET_KEY app rekey
docker compose up -d
```
