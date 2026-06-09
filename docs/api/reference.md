# HTTP API reference

All endpoints are under `/api/v1`. Auth column:

- **Bearer** — badge token (`Authorization: Bearer <token>`).
- **Session** — logged-in web session cookie (+ `X-CSRFToken` on writes).
- **Fighter** — *either* Bearer or Session (`require_fighter`).
- **Mod** — session belonging to a moderator.
- **Public / optional** — no auth required (richer response when authed).

Rate limits are as decorated in the source. Line links are commit-pinned.

## Device (`/api/v1/device`) — Bearer

| Method | Path | Auth | Limit | Function |
|--------|------|------|-------|----------|
| POST | `/register` | none | 10/h | `register()` ([↗][d-register]) |
| POST | `/pairing-code` | Bearer | 10/h | `pairing_code()` ([↗][d-pairing]) |
| GET | `/stats` | Bearer (paired) | — | `device_stats()` ([↗][d-stats]) |
| DELETE | `/token` | Bearer | — | `revoke_token()` ([↗][d-revoke]) |

## Auth (`/api/v1/auth`)

| Method | Path | Auth | Limit | Function |
|--------|------|------|-------|----------|
| POST | `/register` | none | 5/h | `register()` ([↗][a-register]) |
| POST | `/login` | none | 10/h | `login()` ([↗][a-login]) |
| POST | `/login-device-code` | none | 10/h | `login_device_code()` ([↗][a-devcode]) |
| POST | `/promote` | session | — | `promote_soft_account()` ([↗][a-promote]) |
| POST | `/logout` | — | — | — |
| POST | `/pair-device` | session | 10/h | `pair_device()` ([↗][a-pair]) |
| GET | `/github` | — | — | `github_login()` ([↗][a-gh]) |
| GET | `/github/callback` | — | — | `github_callback()` ([↗][a-ghcb]) |

## Fight (`/api/v1/fight`) — Fighter

| Method | Path | Limit | Function |
|--------|------|-------|----------|
| POST | `/initiate` | 10/h | `initiate()` ([↗][f-init]) |
| POST | `/heartbeat` | — | `heartbeat()` ([↗][f-hb]) |
| POST | `/cancel` | — | `cancel()` ([↗][f-cancel]) |
| POST | `/join` | 20/min per token | `join()` ([↗][f-join]) |
| POST | `/<id>/select-style` | 20/min | `select_style()` ([↗][f-style]) |
| GET | `/<id>/poll` | 60/min | `poll()` ([↗][f-poll]) |

## User (`/api/v1`) — Session

| Method | Path | Limit | Function |
|--------|------|-------|----------|
| GET | `/me` | — | `me()` |
| GET | `/me/fights` | — | `my_fights()` |
| PUT | `/me/username` | 3/day | `change_username()` ([↗][u-uname]) |
| DELETE | `/me/device` | — | `deregister_device()` |
| POST | `/users/<id>/flag-username` | 5/day user, 20/day IP | `flag_username()` ([↗][u-flag]) |
| POST | `/me/oauth/link/github/start` | 10/h | `github_link_start()` ([↗][u-link]) |
| POST | `/me/password/verify-github/start` | 10/h | `password_verify_github_start()` |
| POST | `/me/password` | 5/h | `set_password()` ([↗][u-pw]) |
| POST | `/me/claim` | 5/h | `submit_claim()` ([↗][u-claim]) |

## Scoreboard (`/api/v1`) — optional auth

| Method | Path | Limit | Function |
|--------|------|-------|----------|
| GET | `/scoreboard` | 60/min | `scoreboard()` ([↗][sb]) |

When authenticated, the response adds `my_rank` and a context block (2 above /
self / 1 below). Only **claimed, non-shadow-banned** accounts appear.

## Moderation (`/api/v1/mod`) — Mod

Selected endpoints (full set in `moderation.py`):

| Method | Path | Function |
|--------|------|----------|
| GET | `/users`, `/flags`, `/recent-fights`, `/fight-stats` | listing/inspection |
| POST | `/users/<id>/shadow-ban` | `shadow_ban()` ([↗][m-shadow]) |
| GET | `/sybil-signals` | `sybil_signals()` ([↗][m-sybil]) |
| POST | `/users/<id>/censor`, `/users/<id>/clear` | username moderation |
| GET/POST | `/claim-requests`, `/claim-requests/<id>/approve` | `approve_claim()` ([↗][m-approve]) |
| POST | `/users/<src>/merge-into/<tgt>` | `merge_user_into()` ([↗][m-merge]) |
| POST | `/event-end` | `set_event_end()` ([↗][m-end]) |

## Event-end gate

Once a moderator marks the event ended, new account creation, new fights, and new
claims return `410 event_ended`; login, `/me`, scoreboard, and in-flight fight
completion stay open (`event_gate.py` ([↗][gate])).

---

*Pinned commit: server [`4141f78`](https://github.com/JonTheNiceGuy/emfight-server/tree/4141f78703f788c016f1be65776d9a6a443c21bc).*

[d-register]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/device.py#L39-L84
[d-pairing]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/device.py#L87-L112
[d-stats]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/device.py#L115-L138
[d-revoke]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/device.py#L141-L151
[a-register]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/auth.py#L44-L101
[a-login]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/auth.py#L174-L201
[a-devcode]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/auth.py#L104-L129
[a-promote]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/auth.py#L132-L165
[a-pair]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/auth.py#L245-L293
[a-gh]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/auth.py#L311-L323
[a-ghcb]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/auth.py#L326-L354
[f-init]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/fight.py#L44-L81
[f-hb]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/fight.py#L88-L111
[f-cancel]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/fight.py#L118-L136
[f-join]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/fight.py#L143-L192
[f-style]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/fight.py#L199-L258
[f-poll]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/fight.py#L265-L294
[u-uname]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/user.py#L87-L107
[u-flag]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/user.py#L124-L162
[u-link]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/user.py#L175-L198
[u-pw]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/user.py#L223-L241
[u-claim]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/user.py#L260-L337
[sb]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/scoreboard.py#L43-L81
[m-shadow]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/moderation.py#L296-L310
[m-sybil]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/moderation.py#L336-L384
[m-approve]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/moderation.py#L442-L482
[m-merge]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/moderation.py#L510-L544
[m-end]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/moderation.py#L634-L648
[gate]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/utils/event_gate.py#L17-L32
