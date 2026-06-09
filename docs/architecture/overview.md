# Architecture overview

EMFight is two codebases plus supporting infrastructure.

```mermaid
flowchart TB
    subgraph Badge["Badge (tildagon-emfight, MicroPython)"]
        APP["app.py — UI + state machine"]
        SN["secure_net.py — pinned-TLS HTTPS client"]
        QR["qr.py / ble_bump.py — pairing helpers"]
        APP --> SN
    end

    subgraph Edge["Public edge"]
        TS["Tailscale funnel<br/>emfight.taila1639.ts.net"]
    end

    subgraph Server["Server (emfight-server)"]
        FL["Flask app — /api/v1/* + PWA"]
        SCHED["scheduler — expiry sweep"]
    end

    subgraph Data["State"]
        PG[("PostgreSQL 17")]
        VK[("Valkey HA<br/>rate-limit store")]
    end

    PWA["PWA (browser) — login, claim, leaderboard, mod console"]

    SN -->|HTTPS Bearer| TS --> FL
    PWA -->|HTTPS session cookie| TS
    FL --> PG
    FL --> VK
    SCHED --> PG
```

## Server application

A Flask app created by `create_app()` ([__init__.py][init]). Blueprints are
mounted under `/api/v1` ([blueprints][blueprints]):

| Blueprint | Prefix | Auth | Purpose |
|-----------|--------|------|---------|
| `device` | `/api/v1/device` | Bearer only (CSRF-exempt) | register, pairing-code, stats, token |
| `auth` | `/api/v1/auth` | session / pre-auth | login, register, OAuth, pair-device |
| `fight` | `/api/v1/fight` | Bearer **or** session | initiate, join, select-style, poll |
| `user` | `/api/v1` | session | `/me`, username, flags, claims, OAuth linking |
| `scoreboard` | `/api/v1` | optional | public leaderboard |
| `moderation` | `/api/v1/mod` | mod session | mod console endpoints |

The same routes also serve the **PWA** (single-page app under `pwa/`) and a
`/f/<token>` short link that redirects into the web fight-join page
([PWA wiring][pwa]).

### Two auth schemes, one fight API

The fight endpoints accept *either* a badge Bearer token *or* a logged-in web
session, via `require_fighter()` ([auth][require-fighter]). Bearer requests are
CSRF-exempt because they carry their own unforgeable credential; session requests
get Flask-WTF CSRF protection. See [Identity model](../identity/overview.md) and
[Transport](../security/transport.md).

## Badge application

A MicroPython `app.App` subclass driving an async render loop and an explicit
state machine (registration → menu → fight → result, plus pairing, scoreboard,
and BLE bump states). All network calls go through `secure_net.py`
([Transport](../security/transport.md)); QR rendering and BLE discovery are
optional, feature-detected at import.

## Infrastructure

Docker Compose ([deployment](../operations/deployment.md)) runs Postgres, a
3-node Valkey HA cluster (rate-limit store), the Flask app, a background
`scheduler`, a one-shot `migrate` job, and a Tailscale sidecar that provides the
public funnel. The app connects to Postgres as a **least-privilege role**
(`emfight_app`, DML only); migrations run as the owner.

---

*Pinned commit: server [`4141f78`](https://github.com/JonTheNiceGuy/emfight-server/tree/4141f78703f788c016f1be65776d9a6a443c21bc).*

[init]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/__init__.py#L9-L25
[blueprints]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/__init__.py#L82-L104
[pwa]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/__init__.py#L28-L40
[require-fighter]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/utils/auth.py#L72-L108
