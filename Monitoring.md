- **Health:** `GET /api/health` answers `ok` with status 200 when the app and its database are up: point an uptime
  checker at it.
- **Metrics:** set `METRICS_ADDR` and add `http://<host>:<port>/metrics` to Prometheus. You get requests and response
  times per API route, sign-ins (ok / failed), notifications sent and failed per channel (email, chat, browser),
  background job failures, open live-update connections, and counts of users, boards, cards and stored files.
- **Brute force:** a wrong password, two-factor code or setup code at sign-in is answered with status 401 on
  `POST /api/auth/login`, `/api/auth/login/code` or `/api/auth/setup`, so fail2ban or CrowdSec can ban the address
  from your proxy's access log (CrowdSec's `http-generic-bf` scenario does this out of the box).
