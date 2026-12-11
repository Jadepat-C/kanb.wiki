This guide sets up Kanb on a server for everyday use. To try Kanb on your own computer instead, see
[Try it on your computer](https://github.com/Jadepat-C/kanb#try-it-on-your-computer) in the README.

## Requirements

| Requirement | Notes |
|---|---|
| Linux server with Docker | Docker Compose v2 (`docker compose`) |
| About 1 GB of free memory | For the application, PostgreSQL and the file store together |
| A domain name | Pointing at the server, for example `kanb.example.com` |
| HTTPS in front of Kanb | A reverse proxy such as Caddy or nginx. Secure sign-in cookies and browser notifications require HTTPS. |

## Installation

### 1. Configure

On the server, run:

```bash
git clone https://github.com/Jadepat-C/kanb.git
cd kanb/deploy
./setup.sh
```

The script asks a few questions. Each has a default that you can accept with Enter:

- the address people will use, for example `https://kanb.example.com`;
- the port, and who may connect to it directly: only this machine (when the reverse proxy runs on the same server),
  your network or VPN, or one specific address such as a Tailscale IP;
- where to store the data, the time zone and the maximum upload size;
- the database password, storage keys, encryption key and setup code. These are generated for you, or you can enter
  your own (enter your previous `SECRET_KEY` when restoring a backup);
- whether to download the published image or build from the checked-out source.

It then writes `deploy/.env` and prints the setup code. Run `./setup.sh` again at any time to change settings;
passwords and keys are kept. `./setup.sh --defaults [URL]` skips the questions. Every setting is described in
[Configuration](Configuration).

### 2. Start Kanb

```bash
docker compose up -d
```

Kanb now listens on `127.0.0.1:8080` and is reachable only from the server itself.

### 3. Add HTTPS

The simplest option is [Caddy](https://caddyserver.com/), which obtains certificates automatically:

```
kanb.example.com {
    reverse_proxy 127.0.0.1:8080
}
```

For nginx, [`deploy/nginx.conf`](https://github.com/Jadepat-C/kanb/blob/master/deploy/nginx.conf) is a complete
example. It also forwards WebSockets, which live updates require, and rate-limits password attempts.

If the reverse proxy runs on another machine, set `KANB_BIND` to an address it can reach, such as a LAN or VPN IP.

### 4. Create the first administrator

Open your address, enter the setup code and choose a username and password. The setup page is available only until
the first account exists, and only with the code. The code is `SETUP_CODE` in `deploy/.env`.

Alternatively, create the administrator on the command line:

```bash
docker compose exec app kanban create-admin --username you
```

### 5. Back up the encryption key

> [!IMPORTANT]
> Copy `SECRET_KEY` from `deploy/.env` to a safe place outside the server now. Without it, a restored server cannot
> read its stored secrets. See [Backups](Backups).

## After the first sign-in

All other settings are made in the app. **Admin** and **Profile** are in the menu under your avatar (top right).

| Area | Where | Notes |
|---|---|---|
| Users | Admin → Users | There is no public sign-up unless `ALLOW_SIGNUP` is enabled. A new user receives a generated password to hand over, or an email invitation once email is set up, and chooses their own password at first sign-in. |
| Email | Admin → Email settings | Any SMTP server works (Gmail with an app password, Microsoft 365 or your provider). Used for invitations, password resets and notifications. |
| Notifications | Admin → Notifications | Turns email, browser and chat notifications on or off for everyone. Each person chooses their own in Profile → Notifications; board owners can add a team channel in Board settings. |
