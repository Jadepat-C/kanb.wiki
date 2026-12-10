How to run Kanb on your own server. To only try it on your computer, see the [README](https://github.com/Jadepat-C/kanb#try-it-on-your-computer).

Kanb needs a Linux machine with Docker and about 1 GB of free memory, a domain name pointing at it, and something
that serves HTTPS in front of it (a reverse proxy). Browser notifications and secure sign-in cookies need HTTPS.

1. **Configure.** On the server:
   ```bash
   git clone https://github.com/Jadepat-C/kanb.git
   cd kanb/deploy
   ./setup.sh
   ```
   It asks a few questions, each with a default you can accept with Enter:
   - the address people will use (e.g. `https://kanb.example.com`)
   - the port, and who may connect to it directly: only this machine (a reverse proxy here serves HTTPS), your
     network or VPN, or one specific address such as a Tailscale IP
   - where to keep the data, the time zone, and the largest upload
   - the database password, storage keys, encryption key and setup code: generated for you, or type your own
     (paste your old `SECRET_KEY` when restoring a backup)
   - whether to download the published image or build from this checkout

   Then it writes `deploy/.env` and prints the setup code. Run it again any time to change the settings; passwords
   and keys are kept. `./setup.sh --defaults [URL]` skips the questions. Every setting is listed under
   [Configuration](Configuration).
2. **Start it.**
   ```bash
   docker compose up -d
   ```
   The app now listens on `127.0.0.1:8080`, reachable only from the server itself.
3. **Put HTTPS in front.** The simplest is [Caddy](https://caddyserver.com/), which gets certificates by itself:
   ```
   kanb.example.com {
       reverse_proxy 127.0.0.1:8080
   }
   ```
   For nginx, [`deploy/nginx.conf`](https://github.com/Jadepat-C/kanb/blob/master/deploy/nginx.conf) is a complete example. It also passes WebSockets through
   (needed for live updates) and slows down password guessing. If your proxy runs on another machine, set
   `KANB_BIND` to an address it can reach, such as a LAN or VPN IP.
4. **Create your admin.** Open your address, enter the setup code and choose your username and password. The
   setup page only exists until the first account is created, and only works with the code. If you've lost the
   code, it's `SETUP_CODE` in `deploy/.env`. Or create the admin on the command line instead:
   `docker compose exec app kanban create-admin --username you`.
5. **Back up** `SECRET_KEY` from `deploy/.env` now, somewhere other than the server (see [Backups](Backups)).

## After the first sign-in

Everything else is set up in the app. Admin and Profile are in the menu under your avatar (top right).
- **Users:** Admin → Users. There is no public sign-up unless you turn it on with `ALLOW_SIGNUP`. A new user gets a generated password to pass on, or an
  email invitation once email is set up, and chooses their own password at first sign-in.
- **Email:** Admin → Email settings. Any SMTP server works (Gmail with an app password, Microsoft 365, your provider).
  It sends invitations, password resets and notifications.
- **Notifications:** Admin → Notifications turns email, browser and chat notifications on or off for everyone.
  People choose their own in Profile → Notifications; board owners can add a team channel in Board settings.
