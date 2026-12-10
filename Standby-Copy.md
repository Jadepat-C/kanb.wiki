To keep people working while your server is down, a second machine can stand in with a recent copy of the database
(no files need copying). Restore a dump there as above, but start the app with:

- **its own `SECRET_KEY`.** Re-encrypt the copy's secrets for it first, so the standby never holds your main key:
  `OLD_SECRET_KEY=<main key> SECRET_KEY=<standby key> kanban rekey`. Two-factor sign-in, email and push keep working.
- **`STANDBY_DATA_AS_OF`** set to when the dump was taken. Every page, including sign-in, then says it's a backup
  server with data as of that time. Attachments and profile pictures answer "unavailable" straight away instead of
  waiting for a file store, so the standby needs no file store at all.
- **optionally `STANDBY_FILES_DIR`**, a folder on the standby (writable by the app's user, 65532 in the image), so
  people can upload while it stands in. New attachments and pictures are kept there as plain files, no S3 server
  needed; files from before the copy answer `file_on_main_server` until you switch back. `STANDBY_FILES_MAX_GB`
  (default 2) keeps uploads from filling the standby's disk.
- **the same app version** as the main server, so the database matches.

Changes made on the standby are real. To switch back, stop the standby, dump its database, re-encrypt it for the main
key (`OLD_SECRET_KEY=<standby key> SECRET_KEY=<main key> kanban rekey`, on the copy), and restore it on the main
server before it takes visitors again. Anything changed on the main server after the standby's dump was taken is
replaced, so keep the main server's own database dump from just before. Files deleted on the standby stay in the main
file store.

With `STANDBY_FILES_DIR`, also copy the standby's uploads into the main file store before the main server takes
visitors again: copy the folder over, then on the main server run `kanban import-files <folder>` (with the main
server's settings, e.g. `docker compose run --rm -v <folder>:/import:ro app import-files /import`; add `--dry-run`
to see what it would do). Every stored file has a unique name, so nothing clashes with what's already there. It only
copies Kanb's own file names, never replaces a file that already exists (a same-name file of another size is
reported and makes it fail), and is safe to run again.
