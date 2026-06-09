# Deployment

The server runs as a Docker Compose stack (`docker-compose.yml` ([↗][compose])).

## Services

| Service | Image | Role |
|---------|-------|------|
| `db` | `postgres:17-alpine` | Primary datastore; runs `db-init/` to create the least-priv role on a fresh DB |
| `migrate` | app image | One-shot `flask db upgrade`; everything else waits on it |
| `emfight` | app image | The Flask app; shares the Tailscale netns for its public address |
| `scheduler` | app image | `python -m app.scheduler` — background expiry/maintenance sweep |
| `ts-emfight` | `tailscale/tailscale` | Sidecar providing the public **funnel** edge |
| `valkey-primary` + 2 replicas + 3 sentinels | `valkey:8-alpine` | HA store for distributed, persistent rate-limiting |

## Public edge: Tailscale funnel

The app binds inside the Tailscale container's network namespace
(`network_mode: service:ts-emfight`) and is published via a Tailscale funnel at
`emfight.taila1639.ts.net` (the badge's `DEFAULT_SERVER`). This means there's no
self-managed public TLS terminator to harden — but note the funnel often **masks
the real client IP**, which is why registration-IP is only a *weak* Sybil signal
(see [threat model](../security/threat-model.md#sybil-one-person-many-accounts)).
An nginx template is also present for non-funnel deployments.

## Database privilege separation

Per finding **D4**, the runtime connects as a least-privilege `emfight_app` role
(DML only); migrations connect as the owner:

```yaml
# emfight service
- DATABASE_URL=postgresql://emfight_app:${APP_DB_PASSWORD}@db:5432/${POSTGRES_DB}
# migrate service uses the owner (POSTGRES_USER)
```

On a fresh database the role is created by `db-init/01-least-priv.sh`; for an
existing DB it's run once by hand.

## Rate-limit store

Flask-Limiter talks to the Valkey **sentinels** (`redis+sentinel://…/mymaster`)
so limits are shared across workers and survive restarts/failover. If Valkey is
briefly unreachable it degrades to in-process limiting rather than failing
requests (`RATELIMIT_IN_MEMORY_FALLBACK_ENABLED`, `config.py` ([↗][config])).

## Required configuration

Secrets/config come from `.env` (and `.ts-env` for Tailscale). Key variables
([config.py][config]):

| Var | Purpose |
|-----|---------|
| `SECRET_KEY` | Flask session signing |
| `SERVER_SECRET` | **HMAC key for `derive_device_id()`** — rotating it invalidates all device IDs |
| `DATABASE_URL` | Postgres DSN (app vs owner role) |
| `DOMAIN` | Public hostname (used in pairing URLs, OAuth redirects) |
| `GITHUB_CLIENT_ID/SECRET` | GitHub OAuth |
| `NTFY_URL` | Moderator push notifications |
| `RATELIMIT_STORAGE_URI` | Valkey sentinel URI |
| `LOG_FIGHT_TOKENS` | Off by default; logs join secrets verbatim when set |

!!! warning "`SERVER_SECRET` is load-bearing"
    It keys the HMAC that turns MAC+nonce into `device_id`
    ([identity model](../identity/overview.md)). Keep it stable and secret:
    leaking it lets someone *compute* device IDs from MACs; rotating it changes
    every badge's derived ID (badges would re-register as new devices).

## Build the docs site (this repo)

```bash
python -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
mkdocs serve      # live preview
mkdocs build      # static site → ./site
```

---

*Pinned commit: server [`4141f78`](https://github.com/JonTheNiceGuy/emfight-server/tree/4141f78703f788c016f1be65776d9a6a443c21bc).*

[compose]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/docker-compose.yml
[config]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/config.py#L4-L49
