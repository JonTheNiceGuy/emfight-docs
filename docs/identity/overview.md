# The identity model

This is the heart of EMFight's design and the reason these docs exist: **how do
you put a meaningful username on a leaderboard next to a badge, without letting
anyone impersonate anyone else?**

## Why `machine.unique_id()` is the wrong primitive

On ESP32-class hardware `machine.unique_id()` returns the factory MAC address.
As a *secret* it fails twice over:

| Problem | Consequence |
|---|---|
| **Low entropy** | The Espressif OUI prefix is fixed, so only ~3 of the 6 bytes actually vary. |
| **Publicly observable** | The MAC is broadcast continuously over Wi‑Fi *and* BLE. |

So it isn't really "brute-forceable" — it's *readable*. Anyone standing near a
badge can sniff its MAC off the air. Any scheme where presenting the hardware ID
is treated as proof of "I am this badge / this user" is spoofable **by design**,
and borrowing a second badge makes that obvious immediately.

The fix is not "hash the MAC" or "use a longer ID." The fix is to stop using any
hardware-derived value as the *credential* at all.

## Separate the three things people conflate

EMFight splits one muddled idea — "the badge's ID" — into **three independent
concepts**:

```mermaid
flowchart LR
    MAC["MAC + random nonce<br/>(public input)"] -->|HMAC server_secret| DID["device_id<br/>(stable, unguessable label)"]
    REG["/device/register"] -->|mints| TOK["bearer token<br/>(256-bit secret credential)"]
    DID -.identifies.-> DEV[(Device row)]
    TOK -.authenticates.-> DEV
    DEV -->|points at| USER["User / username<br/>(soft → claimed)"]
    CLAIM["web login + pairing code"] -->|anchors identity to| USER
```

| Concept | What it is | Secret? | Defined in |
|---|---|---|---|
| **device_id** | a stable identifier for one badge | No — but *unguessable* | `derive_device_id()` ([server][derive]) |
| **bearer token** | the credential that authenticates requests | **Yes** — 256-bit CSPRNG | `register()` ([server][srv-register]) |
| **user / username** | the human identity shown on the board | anchored to OAuth / password | claim flow ([server][pair-device]) |

The crucial insight: **the badge proves who it is with the bearer token, and the
human proves who *they* are with a web login. The hardware ID never authenticates
anything.**

### 1. device_id — unguessable, but not a secret

When a badge first registers it sends its MAC plus a locally-generated random
**nonce** (see [registration](registration.md)). The server turns that into a
stable UUID with an HMAC keyed by a server-side secret:

```python
# server: app/utils/hmac_uuid.py
digest = hmac.new(server_secret, f"{mac}:{nonce}", sha256).digest()
return str(uuid.UUID(bytes=digest[:16]))
```
→ `derive_device_id()` ([server][derive])

Because of the `server_secret`, **nobody but the server can compute a badge's
device_id**, even knowing its MAC. The MAC is used purely as an *input*; it is
never a secret and never proves anything on its own. (Honest caveat: the nonce is
client-chosen, so this is not a Sybil defence — see the
[threat model](../security/threat-model.md). It exists so the ID is stable and
opaque, not so it's scarce.)

### 2. bearer token — the actual credential

On the same registration call, the server mints a random token and stores **only
its hash**:

```python
# server: app/api/device.py  → register()
token   = secrets.token_urlsafe(32)   # ~256 bits from a CSPRNG
token_h = hash_token(token)           # SHA-256; only this is persisted
```
→ `register()` ([server][srv-register]), `hash_token()` ([server][hash-token])

The plaintext token is returned to the badge **once** and stored in badge
settings; the database only ever holds `hash_token(token)`. This is the single
most important departure from the `unique_id()` approach:

- The credential is **256 bits of server-side randomness**, unrelated to anything
  the hardware exposes. There is nothing to sniff and nothing feasible to
  brute-force.
- A **database leak reveals no usable credential** — only SHA-256 hashes.
- Every later request authenticates with `Authorization: Bearer <token>`,
  compared in **constant time** (`hmac.compare_digest`) by `require_device()`
  ([server][require-device]).

The badge stores/loads these in MicroPython `settings` and attaches the header
via `_hdrs()` ([badge][badge-hdrs]); credentials are loaded at startup in `run()`
([badge][badge-run]).

### 3. user / username — anchored to a real login

A badge can play the instant it registers, so the server auto-creates a **soft
account** (random username, no auth) and attaches it to the device:

```python
# server: app/api/device.py → _create_soft_user()
name = generate_username()
user = User(username=name.lower(), username_display=name)
```
→ `_create_soft_user()` ([server][soft-user])

A soft account is defined purely by *having no real auth method*:

```python
# server: app/models/user.py → User.is_soft
return (not self.oauth_accounts and self.email is None and self.password_hash is None)
```
→ `User.is_soft` ([server][is-soft])

To get a **trustworthy name** on the board, the player *claims* the badge: the
badge shows a short-lived pairing code, the player logs into the web app (GitHub
OAuth or email+password) and enters the code, and the soft account is folded into
their real account. That whole flow lives in
[Accounts & claiming](accounts-and-claiming.md).

The payoff: *"Is this really so-and-so at the top of the leaderboard?"* is
answered by **GitHub / password auth**, never by a hardware ID — and the
[leaderboard only ranks claimed accounts](../security/threat-model.md#only-claimed-accounts-are-ranked).

## What this buys you (and what it doesn't)

✅ **Stops impersonation.** You can't become another badge/user by knowing or
spoofing a MAC or device ID.

✅ **Survives a DB leak.** Tokens and pairing codes are stored hashed.

✅ **Trustworthy names.** Leaderboard identities are anchored to real logins.

⚠️ **Does *not* stop Sybil** (one person, many throwaway accounts) — that's
handled downstream by ranking only claimed accounts plus moderator tooling. See
the [threat model](../security/threat-model.md).

⚠️ **Physical possession of a badge = that badge's identity** — the token sits in
badge settings in clear. Inherent to hardware without a secure element.

## Apply this to your own badge game

1. **Stop using `unique_id()` as a credential.** Keep it only as a non-secret label.
2. **Issue a random bearer token on first run** (`secrets.token_urlsafe(32)`),
   return it once, store only its hash, compare it in constant time.
3. **HMAC the device identifier with a server secret** if you want the ID itself
   unguessable — but never rely on that for auth.
4. **Anchor real usernames to real auth** (OAuth / email+password); treat the
   badge as a device that gets *claimed*.
5. **Rank only claimed accounts** — this defeats name-spoofing *and* Sybil
   pollution on the board at once.
6. **[Pin TLS on the badge](../security/transport.md)** if this crosses a network
   you don't control.

---

*Pinned commits: server [`4141f78`](https://github.com/JonTheNiceGuy/emfight-server/tree/4141f78703f788c016f1be65776d9a6a443c21bc) · badge [`6befde4`](https://github.com/JonTheNiceGuy/tildagon-emfight/tree/6befde44b8e714018f628a63d9837f02c24f3f6d).*

[derive]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/utils/hmac_uuid.py#L6-L14
[srv-register]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/device.py#L39-L84
[hash-token]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/utils/auth.py#L8-L13
[require-device]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/utils/auth.py#L28-L58
[soft-user]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/device.py#L29-L37
[is-soft]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/models/user.py#L55-L65
[pair-device]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/auth.py#L245-L293
[badge-hdrs]: https://github.com/JonTheNiceGuy/tildagon-emfight/blob/6befde44b8e714018f628a63d9837f02c24f3f6d/app.py#L471-L472
[badge-run]: https://github.com/JonTheNiceGuy/tildagon-emfight/blob/6befde44b8e714018f628a63d9837f02c24f3f6d/app.py#L197-L204
