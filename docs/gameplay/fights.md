# The fight lifecycle

A fight is a short, two-player exchange resolved server-side. This page traces it
end to end.

```mermaid
stateDiagram-v2
    [*] --> PENDING: initiate()
    PENDING --> MATCHED: opponent join()
    PENDING --> CANCELLED: cancel() / 5 bad codes
    PENDING --> EXPIRED: 300s / no heartbeat
    MATCHED --> COMPLETE: both select-style → resolve_fight()
    MATCHED --> EXPIRED: 300s
    COMPLETE --> [*]
```

## 1. Initiate

The initiator creates a `PENDING` fight and gets back a `fight_token` (random,
embedded in a QR URL) and a 5-character **display code** of letters A–E (typeable
on the badge's buttons):

```python
# server: app/api/fight.py → initiate()
fight_token  = generate_fight_token()    # secrets.token_urlsafe(8)
display_code = generate_display_code()   # 5× choice("ABCDE"), unique among active
```
→ `initiate()` ([server][initiate]), `code_service` ([server][code-svc]) ·
badge side `_do_initiate()` ([badge][do-initiate])

A fight lives **300 seconds**, kept alive by heartbeats while pending. The badge
shows the QR + code and polls for a match.

## 2. Join

The opponent submits the code (typed, scanned from QR, or discovered over
[BLE bump](bump.md)). `_lookup_fight()` ([server][lookup]) accepts either the
display code or the full token:

```python
# server: app/api/fight.py → join() (abridged)
fight = _lookup_fight(code, opponent.id)         # excludes your own fights
multiplier, next_at = get_penalty(fight.initiator_id, opponent.id)
if multiplier == 0.0:
    return {"error": "no_points_available", "next_fight_at": ...}, 403
fight.opponent_id = opponent.id
fight.status = FightStatus.MATCHED
```
→ `join()` ([server][join]) · badge `_do_join()` ([badge][do-join])

**Brute-force defences:** `/join` is rate-limited 20/min *per device token*
(`_fighter_rl_key()` ([server][rl-key]) — keyed per token, not per IP, so festival
NAT doesn't false-positive), and a display code that fails 5 times auto-cancels
its fight (`_increment_display_failures()` ([server][disp-fail])).

## 3. Select style

Once matched, each player privately picks **mind**, **body**, or **stamina**. The
row is locked (`with_for_update`) so the two selections can't race; the fight
resolves the moment both are in:

```python
# server: app/api/fight.py → select_style()
if fight.initiator_style is not None and fight.opponent_style is not None:
    resolve_fight(fight)
    invalidate_cache()
```
→ `select_style()` ([server][select]) · badge `_do_submit_style()` ([badge][submit])

## 4. Resolution

`resolve_fight()` locks both user rows (sorted ID order, deadlock-safe), reads
each player's chosen-style stat, adds a 1–6 CSPRNG roll, and awards points scaled
by the repeat-penalty multiplier:

```python
# server: app/services/fight_service.py
i_roll = i_stat_val + secrets.randbelow(6) + 1
o_roll = o_stat_val + secrets.randbelow(6) + 1
# win = 10 pts, draw = 5 pts, × penalty multiplier
```
→ `resolve_fight()` ([server][resolve])

Rolls and awarded points are persisted for audit but **never returned** beyond
the outcome/points each player sees (`poll()` ([server][poll]) /
`_result_for()`).

## Anti-farming: the repeat penalty

Points for fighting the *same opponent* fall off fast within an 18-hour window:

```python
PENALTY_MULTIPLIERS = [1.0, 1.0, 0.33, 0.11, 0.03, 0.01, 0.0]
REPEAT_WINDOW_HOURS = 18
```
→ `get_penalty()` ([server][penalty])

After 6 fights in the window the multiplier hits `0.0` and `join()` refuses with
`no_points_available` until the oldest fight ages out. This — together with
[ranking only claimed accounts](../security/threat-model.md#only-claimed-accounts-are-ranked) —
is what makes Sybil farming unrewarding.

---

*Pinned commits: server [`4141f78`](https://github.com/JonTheNiceGuy/emfight-server/tree/4141f78703f788c016f1be65776d9a6a443c21bc) · badge [`6befde4`](https://github.com/JonTheNiceGuy/tildagon-emfight/tree/6befde44b8e714018f628a63d9837f02c24f3f6d).*

[initiate]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/fight.py#L44-L81
[code-svc]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/services/code_service.py#L17-L44
[lookup]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/fight.py#L327-L348
[join]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/fight.py#L143-L192
[rl-key]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/fight.py#L22-L30
[disp-fail]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/fight.py#L351-L360
[select]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/fight.py#L199-L258
[resolve]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/services/fight_service.py#L68-L124
[penalty]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/services/fight_service.py#L47-L65
[poll]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/fight.py#L265-L294
[do-initiate]: https://github.com/JonTheNiceGuy/tildagon-emfight/blob/6befde44b8e714018f628a63d9837f02c24f3f6d/app.py#L520-L556
[do-join]: https://github.com/JonTheNiceGuy/tildagon-emfight/blob/6befde44b8e714018f628a63d9837f02c24f3f6d/app.py#L739-L767
[submit]: https://github.com/JonTheNiceGuy/tildagon-emfight/blob/6befde44b8e714018f628a63d9837f02c24f3f6d/app.py#L769-L800
