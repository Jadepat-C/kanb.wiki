## Health check

`GET /api/health` returns `ok` with status 200 when Kanb and its database are available. Point an uptime monitor at
it.

## Prometheus metrics

Set `METRICS_ADDR` (for example `0.0.0.0:9091`) and add `http://<host>:<port>/metrics` to Prometheus.

> [!WARNING]
> The metrics port is separate by design. Expose it to your monitoring system only, never through the reverse proxy.

| Area | Metrics |
|---|---|
| HTTP | Requests and response times per API route |
| Sign-in | Successful and failed sign-ins |
| Notifications | Notifications sent and failed, per channel (email, chat, browser) |
| Background jobs | Job failures |
| Live updates | Open live-update connections |
| Content | Counts of users, boards, cards and stored files |

## Brute-force protection

A wrong password, two-factor code or setup code is answered with status 401 on these endpoints:

- `POST /api/auth/login`
- `POST /api/auth/login/code`
- `POST /api/auth/setup`

Tools such as fail2ban or CrowdSec can therefore ban the address from your reverse proxy's access log. CrowdSec's
`http-generic-bf` scenario does this without further configuration.

Kanb also limits these attempts itself; see [Security](Security).
