# Moderation

Moderator endpoints live under `/api/v1/mod` and require a moderator session
(`require_moderator()` ([↗][require-mod])). They back the PWA's mod console. Every
action is logged with the acting moderator's username.

## Anti-farming

| Action | Effect | Function |
|--------|--------|----------|
| **Shadow-ban** | Account keeps playing (no visible change to them) but is dropped from the leaderboard and ranking cache | `shadow_ban()` ([↗][shadow]) |
| **Sybil signals** | Read-only report: registration-IP clusters (weak — funnel masks IP) + mutual-fight-pairs in 24h (the stronger, IP-independent signal) | `sybil_signals()` ([↗][sybil]) |

These are *signals and reversible controls*, not automated bans — a human
decides. Combined with [claimed-only ranking](../security/threat-model.md#only-claimed-accounts-are-ranked)
and the [repeat-fight penalty](../gameplay/fights.md#anti-farming-the-repeat-penalty),
they make farming both hard to profit from and easy to spot.

## Username moderation

Community members flag offensive usernames (`flag_username()` ([↗][flag]),
rate-limited per user and per IP). At a threshold the display name is
auto-censored to first+last character and put "under review." Moderators can
`censor` or `clear` flags; a username change by the owner clears flags and review
state.

## Account claims & recovery

When a password hash becomes unreadable, login flags the account and notifies
mods. The owner creates a new account and submits the locked account's email
(`submit_claim()` ([↗][claim])); failed/abusive attempts increment a counter and
can block further submissions (mod-clearable). A moderator verifies ownership
**in person**, then:

- **Approve a claim** → `recover_account()` replaces the locked account's
  credentials with the claimant's and absorbs history
  (`approve_claim()` ([↗][approve])).
- **Direct merge** of two legitimate accounts (e.g. someone who signed up with
  both email and GitHub) → `merge_user_into()` ([↗][merge]); refuses to silently
  demote a moderator without `force`.

Both paths run through `transfer_service` ([↗][transfer]), which moves
OAuth/fights/flags/device, drops now-self fights, recomputes totals, and deletes
the source row.

## Operational state

| Action | Effect | Function |
|--------|--------|----------|
| **Overloaded** | Surfaces an "mods are busy" hint and queue positions to claimants | `set_overloaded()` |
| **TLS-insecure clear** | Resets a badge's latched unverified-TLS flag once its network/NTP is fixed | `clear_tls_insecure()` ([↗][cleartls]) |
| **Event end** | Behind `confirm:WIPE`; gates new accounts/fights/claims while leaving read paths open | `set_event_end()` ([↗][end]) |

!!! note "End-of-event wipe (accepted risk D5)"
    The end-of-event data wipe is a hard delete behind a single moderator plus a
    `confirm: "WIPE"` body. Two-person control was considered and declined;
    recovery relies on backups. See [threat model](../security/threat-model.md#accepted-risks-wont-fix-by-decision).

## Notifications

Moderator alerts (new claims, hash errors, TLS-insecure transitions) are pushed
best-effort via [ntfy](https://ntfy.sh) (`NTFY_URL`); delivery failures are
retried rather than dropped, so a transient outage doesn't lose an alert.

---

*Pinned commit: server [`4141f78`](https://github.com/JonTheNiceGuy/emfight-server/tree/4141f78703f788c016f1be65776d9a6a443c21bc).*

[require-mod]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/utils/auth.py#L111-L121
[shadow]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/moderation.py#L296-L310
[sybil]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/moderation.py#L336-L384
[flag]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/user.py#L124-L162
[claim]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/user.py#L260-L337
[approve]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/moderation.py#L442-L482
[merge]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/moderation.py#L510-L544
[transfer]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/services/transfer_service.py#L95-L149
[cleartls]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/moderation.py#L313-L327
[end]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/moderation.py#L634-L648
