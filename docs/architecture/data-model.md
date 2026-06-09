# Data model

The core tables and how they relate. All primary keys are UUID strings (a
post-event TODO notes migrating to native `uuid` columns).

```mermaid
erDiagram
    USER ||--o| DEVICE : "has (1:1)"
    USER ||--o| USERSTATS : "has (1:1)"
    USER ||--o{ OAUTHACCOUNT : "has"
    USER ||--o{ FIGHT : "initiates / opposes"
    USER ||--o{ USERNAMEFLAG : "received"
    DEVICE ||--o{ PAIRINGCODE : "issues"
    USER ||--o{ CLAIMREQUEST : "claimant"

    USER {
        string id PK
        string username UK
        string username_display
        string email UK "nullable"
        string password_hash "nullable"
        int points
        int wins
        int draws
        int losses
        bool is_moderator
        bool shadow_banned
        bool username_under_review
    }
    DEVICE {
        string id PK "HMAC(secret, mac:nonce)"
        string user_id FK "nullable"
        string token_hash "SHA-256 of bearer token"
        string registered_ip "weak Sybil signal"
        bool tls_insecure
    }
    PAIRINGCODE {
        string id PK
        string device_id FK
        string code_hash "SHA-256, unique"
        datetime expires_at "10 min"
        datetime used_at "nullable"
    }
    FIGHT {
        string id PK
        string initiator_id FK
        string opponent_id FK "nullable"
        string fight_token UK
        string display_code "5x A-E"
        enum status
        enum initiator_style
        enum opponent_style
        smallint initiator_roll
        smallint opponent_roll
    }
```

## Key tables

| Table | Model | Notes |
|-------|-------|-------|
| `users` | `User` ([model][user]) | Identity + denormalised totals. `is_soft` is *derived* (no auth method). |
| `devices` | `Device` ([model][device]) | One per badge. `id` is the HMAC; the bearer token is only stored hashed. 1:1 with `users`. |
| `pairing_codes` | `PairingCode` ([model][pc]) | Short-lived, single-use, hashed claim/login codes. |
| `fights` | `Fight` ([model][fight]) | Lifecycle: `PENDING → MATCHED → COMPLETE` (or `CANCELLED`/`EXPIRED`). Rolls/points stored for audit. |
| `user_stats` | `UserStats` | Per-style stats (`mind`/`body`/`stamina`) used in roll resolution. |
| `oauth_accounts` | `OAuthAccount` | `(provider, provider_sub)` unique; how a real identity attaches. |
| `username_flags` | `UsernameFlag` | Community reports; threshold triggers username censoring. |
| `claim_requests` | `ClaimRequest` | In-person account-recovery queue for hash-error cases. |

## Identity-relevant invariants

- **`device.token_hash`** is the credential store — never the plaintext token.
  Blanked (`""`) on revoke/de-register.
- **`device.id`** is an opaque identifier derived server-side; it is safe to log
  and store in clear (it is not a secret).
- **`user.is_soft`** drives leaderboard eligibility and the claim flow; it's
  computed from `oauth_accounts`/`email`/`password_hash`, so "claiming" is just
  "attach one of those (or merge into someone who has)."
- **Denormalised `users.points/wins/...`** are recomputed from the `fights` table
  on every merge (`_recompute_user_totals()`), bounding drift.

## Indexes & integrity (DBA notes)

Per [`SECURITY_REVIEW.md`][sec-review] finding D1: indexes exist on
`devices.token_hash`, fight lookups, and unique `email`/`(provider, sub)`; a
`statement_timeout` of 5s is set in the engine options
([config][config]); fight resolution locks both user rows in sorted ID order to
avoid deadlocks (`resolve_fight()` ([fight-svc][resolve])).

---

*Pinned commit: server [`4141f78`](https://github.com/JonTheNiceGuy/emfight-server/tree/4141f78703f788c016f1be65776d9a6a443c21bc).*

[user]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/models/user.py#L7-L65
[device]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/models/device.py#L5-L25
[pc]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/models/pairing_code.py#L7-L23
[fight]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/models/fight.py#L8-L63
[config]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/config.py#L8-L14
[resolve]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/services/fight_service.py#L68-L124
[sec-review]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/SECURITY_REVIEW.md
