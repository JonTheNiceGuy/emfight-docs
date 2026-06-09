# Accounts & claiming

Registration ([previous page](registration.md)) gives every badge a **soft
account** so it can play instantly. This page covers how a soft account becomes a
*real*, named, leaderboard-eligible account — the bit that actually anchors a
username to a human.

## Soft vs claimed

A **soft account** is one with no real authentication method at all:

```python
# server: app/models/user.py → User.is_soft
return (not self.oauth_accounts and self.email is None and self.password_hash is None)
```
→ `User.is_soft` ([server][is-soft])

The badge home screen reads this flag from `/device/stats` and shows a "Guest —
register to get ranked" hint while soft, plus gentle nudges after a few fights
(`_should_nudge()` on the badge). Crucially, **soft accounts are not ranked** on
the public leaderboard (see
[threat model](../security/threat-model.md#only-claimed-accounts-are-ranked)) —
so a soft account is "play now, but you're not on the board until you claim."

## The pairing code

To claim, the badge asks the server for a short-lived pairing code and shows it
(plus a QR to the web claim page):

```python
# server: app/api/device.py → pairing_code()  (rate-limited 10/hour)
code = generate_pairing_code()                # 8 chars, A-Z0-9, CSPRNG
pc = PairingCode(device_id=device.id, code_hash=hash_token(code),
                 expires_at=utcnow() + timedelta(minutes=10))
```
→ `pairing_code()` ([server][pairing-code]) · `generate_pairing_code()`
([server][gen-pairing]) · `PairingCode` model ([server][pc-model])

Properties that matter:

- **Short-lived** — 10-minute expiry (`PairingCode.is_valid`).
- **Single-use** — `used_at` is stamped on consumption.
- **Stored hashed** — only `hash_token(code)` is persisted; the plaintext is
  returned to the badge once, for display.
- **One outstanding code per device** — issuing a new one invalidates the
  previous unused one.

On the badge, `_do_pairing_fetch()` ([badge][pairing-fetch]) requests the code
and renders the QR; while it's on screen `_do_pair_check()` ([badge][pair-check])
polls `/device/stats` and returns to the home screen the moment `is_soft` flips
to `false` (i.e. the web claim completed).

## Two ways the code is used

The same pairing code drives two distinct web-side actions:

### 1. Claim from an existing/real account → merge

The normal "put my name on it" path. The player is logged into a real account
(via GitHub or email+password) and submits the code:

```python
# server: app/api/auth.py → pair_device()
# ... validates code, locks the Device row ...
if soft_user is not None:
    merge_accounts(source=soft_user, target=current_user)   # fold soft → real
    invalidate_cache()
else:
    device.user_id = current_user.id
pc.used_at = utcnow()
```
→ `pair_device()` ([server][pair-device]) · `merge_accounts()` ([server][merge])

`merge_accounts()` moves the soft account's fights/flags/device across,
recomputes the target's totals from the surviving fight set, and deletes the soft
user. A device already claimed by a *real* account can't be re-paired this way
(`409 device_already_paired`).

### 2. Log in *as* the badge's soft account → device-code login

A convenience so a player can claim without first having an account: entering the
badge's code on the web logs you in **as that soft account**, after which you can
attach an email+password or GitHub:

```python
# server: app/api/auth.py → login_device_code()
if not device.user.is_soft:
    return jsonify({"error": "device_already_claimed"}), 409   # blocked post-claim
pc.used_at = utcnow()
login_user(device.user)
```
→ `login_device_code()` ([server][device-code])

!!! warning "The code is briefly a login credential"
    While a badge is unclaimed, its on-screen pairing code can log someone in as
    the soft account — shoulder-surfable. It is mitigated by being hashed at
    rest, expiring in 10 minutes, and being **refused once the account is
    claimed** (`is_soft` false). Tracked as an accepted risk (A4/D3) in the
    [threat model](../security/threat-model.md).

Once logged in as a soft account, `promote_soft_account()` ([server][promote])
sets an email+password (no extra verification — there's no existing credential to
protect), turning it into a full account.

## Attaching real auth

- **Email + password** — `auth/register` ([server][web-register]) for new
  accounts; `promote_soft_account()` to upgrade a soft one.
- **GitHub OAuth** — `_login_or_create()` ([server][login-or-create]) handles
  fresh login/signup and *refuses* a signup whose verified email already belongs
  to someone (so you don't silently end up with a duplicate). Linking GitHub onto
  a password account is sudo-gated (`github_link_start()` ([server][link-start])),
  and adding a password to a GitHub-only account requires an OAuth re-verification
  round-trip (`set_password()` ([server][set-password])).

## When it goes wrong: claims & recovery

If a password hash becomes unreadable, login surfaces a recovery message and the
account is flagged for moderators. The owner makes a fresh account and submits the
locked account's email via `submit_claim()` ([server][submit-claim]); a moderator
verifies ownership in person and approves, which runs `recover_account()`
([server][recover]) to move the credentials across. Throwaway/abuse attempts are
throttled (`claim_attempts` / `claim_blocked`). Full detail in
[Operations › Moderation](../operations/moderation.md#account-claims--recovery).

---

*Pinned commits: server [`4141f78`](https://github.com/JonTheNiceGuy/emfight-server/tree/4141f78703f788c016f1be65776d9a6a443c21bc) · badge [`6befde4`](https://github.com/JonTheNiceGuy/tildagon-emfight/tree/6befde44b8e714018f628a63d9837f02c24f3f6d).*

[is-soft]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/models/user.py#L55-L65
[pairing-code]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/device.py#L87-L112
[gen-pairing]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/services/code_service.py#L43-L44
[pc-model]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/models/pairing_code.py#L7-L23
[pair-device]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/auth.py#L245-L293
[merge]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/services/transfer_service.py#L64-L88
[device-code]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/auth.py#L104-L129
[promote]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/auth.py#L132-L165
[web-register]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/auth.py#L44-L101
[login-or-create]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/auth.py#L417-L483
[link-start]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/user.py#L175-L198
[set-password]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/user.py#L223-L241
[submit-claim]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/user.py#L260-L337
[recover]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/services/transfer_service.py#L42-L61
[pairing-fetch]: https://github.com/JonTheNiceGuy/tildagon-emfight/blob/6befde44b8e714018f628a63d9837f02c24f3f6d/app.py#L931-L968
[pair-check]: https://github.com/JonTheNiceGuy/tildagon-emfight/blob/6befde44b8e714018f628a63d9837f02c24f3f6d/app.py#L896-L929
