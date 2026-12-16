# swopnonirman-uptime

External uptime monitor for [swopnonirman.com](https://swopnonirman.com) and
[nri.swopnonirman.com](https://nri.swopnonirman.com), running as a GitHub Actions cron.

## What it does

Every 5 minutes it checks:

| Endpoint | Why |
|---|---|
| `https://swopnonirman.com/` | Marketing site renders (ISR cache + Traefik + Next) |
| `https://swopnonirman.com/api/health` | App + Postgres DB health (`{"status":"ok","db":"ok"}`) |
| `https://nri.swopnonirman.com/login` | Portal host routing + TLS cert |

State (up/down + details) is kept in the Actions cache so alerts fire only on
**edges**: one email when the site goes down, one when it recovers — no spam.

Alerts are delivered by email via the [Resend API](https://resend.com) using the
`RESEND_API_KEY` repository secret (from `care@mail.swopnonirman.com`).

## Manual test

Actions → *uptime-ping* → **Run workflow** → tick `force_alert` to send a test
alert email immediately.