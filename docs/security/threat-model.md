# Threat model & accepted risks

EMFight is a *game* run at a festival with many infosec attendees. The posture is
deliberately pragmatic: some friction is removed on purpose, but the app should
be well-formed and the trade-offs explicit. This page summarises what's defended,
what's accepted, and why.

The authoritative, dated review lives in the server repo at
[`SECURITY_REVIEW.md`][sec-review] (AppSec / Python / DBA / game-integrity
lenses). This page is the narrative version.

## What's defended

| Threat | Defence | Where |
|--------|---------|-------|
| **Impersonating another badge/user** | Auth is a 256-bit bearer token, never a hardware ID | [Identity model](../identity/overview.md) |
| **Credential theft from a DB leak** | Tokens & pairing codes stored as SHA-256 | `hash_token()` ([server][hash-token]) |
| **Guessing a device's identity** | `device_id` = HMAC(server_secret, …) | `derive_device_id()` ([server][derive]) |
| **Timing oracle on token check** | `hmac.compare_digest` | `verify_token()` ([server][verify]) |
| **MITM on hostile Wi‑Fi** | Badge pins ISRG Root X1, `CERT_REQUIRED`, no silent downgrade | [Transport](transport.md) |
| **Brute-forcing 5-char display codes** | Per-token rate limit + 5-failure auto-cancel | `join()` ([server][join]), `_increment_display_failures()` ([server][disp-fail]) |
| **CSRF on web session** | Flask-WTF tokens; `Lax` cookies; Bearer endpoints exempt (carry own auth) | `config.py` ([server][config]), `__init__.py` ([server][init]) |
| **Leaderboard farming via throwaway accounts** | Only *claimed* accounts ranked; shadow-ban; Sybil signals | see below |

## Sybil (one person, many accounts)

This is the festival's favourite target and the model's main *accepted* exposure.
Because the registration nonce is client-chosen, **anyone can mint unlimited soft
accounts** and farm fights between them. EMFight does not try to prevent account
creation; it neutralises the *payoff* downstream:

### Only claimed accounts are ranked

The ranking query excludes any account with no real auth method (mirrors
`User.is_soft`) and any shadow-banned account:

```sql
-- server: app/services/ranking_service.py  (_RANKING_SQL, abridged)
WHERE NOT COALESCE(u.shadow_banned, FALSE)
  AND (u.email IS NOT NULL
       OR u.password_hash IS NOT NULL
       OR EXISTS (SELECT 1 FROM oauth_accounts oa WHERE oa.user_id = u.id))
```
→ `_RANKING_SQL` ([server][ranking])

**This is the single most important leaderboard decision:** the board shows
*claimed human identities*, not *badges*. A Sybil swarm of soft accounts simply
never appears, and each real identity is anchored to GitHub/email.

### Diminishing returns on repeat fights

Even between two accounts, repeat fights pay rapidly less — the penalty
multiplier drops to zero after enough fights in an 18-hour window, so grinding the
same pair is pointless:

```python
# server: app/services/fight_service.py
PENALTY_MULTIPLIERS = [1.0, 1.0, 0.33, 0.11, 0.03, 0.01, 0.0]
REPEAT_WINDOW_HOURS = 18
```
→ `get_penalty()` ([server][penalty])

### Moderator tooling

- **Shadow-ban** — keeps the account playable but drops it from the board
  (`shadow_ban()` ([server][shadow-ban])).
- **Sybil signals** — registration-IP clusters (weak; funnel masks it) plus the
  stronger IP-independent **mutual-fight-pair** detection
  (`sybil_signals()` ([server][sybil])).

## Accepted risks (won't-fix, by decision)

These are documented as accepted in [`SECURITY_REVIEW.md`][sec-review]:

| ID | Risk | Why accepted |
|----|------|--------------|
| **A4 / D3** | The on-screen pairing code is briefly a login credential (shoulder-surf) | Game; hashed at rest, 10-min expiry, blocked once claimed |
| **P2** | Bearer token sits in plaintext in badge `settings` (physical access) | Inherent to a device with no secure element; it's a soft-account credential |
| **A3** | Login-CSRF on device-code login | `Lax` cookies; low impact |
| **A6** | Scoreboard exposes `user_id` UUIDs to authed callers | Needed for the flag-user feature |
| **D5** | End-of-event wipe is a hard delete behind a single mod + `confirm:WIPE` | Rely on backups rather than two-person control |

## Out of scope / inherent limits

- **Physical possession of a badge = that badge's identity.** Anyone holding the
  hardware can read the token from settings. No software fix without a secure
  element.
- **TLS depends on NTP.** The badge needs a real clock to validate cert dates; if
  NTP (UDP/123) is blocked it falls back to unverified TLS and *signals it to the
  server* (`X-EMFight-TLS: unverified`) so mods can see it — see
  [Transport](transport.md).
- **Denormalised totals can drift** from the `fights` table (D2); reconciled by
  recompute on merge (`_recompute_user_totals()` ([server][recompute])).

## Overall posture

No "stop the event" issues. Consistent authz scoping (no IDOR), all-ORM
parameterised queries, bcrypt + CSPRNG, well-formed security headers, careful
auth/merge flows. The realistic residual exposure is **game-integrity (Sybil)**
and **badge MITM on hostile Wi‑Fi**, both handled as above.

---

*Pinned commits: server [`4141f78`](https://github.com/JonTheNiceGuy/emfight-server/tree/4141f78703f788c016f1be65776d9a6a443c21bc) · badge [`6befde4`](https://github.com/JonTheNiceGuy/tildagon-emfight/tree/6befde44b8e714018f628a63d9837f02c24f3f6d).*

[sec-review]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/SECURITY_REVIEW.md
[hash-token]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/utils/auth.py#L8-L13
[derive]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/utils/hmac_uuid.py#L6-L14
[verify]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/utils/auth.py#L12-L13
[join]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/fight.py#L143-L192
[disp-fail]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/fight.py#L351-L360
[config]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/config.py#L26-L48
[init]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/__init__.py#L82-L104
[ranking]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/services/ranking_service.py#L24-L63
[penalty]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/services/fight_service.py#L47-L65
[shadow-ban]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/moderation.py#L296-L310
[sybil]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/moderation.py#L336-L384
[recompute]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/services/transfer_service.py#L152-L181
