# Device registration

The first time the badge app talks to the server it **registers** — exchanging a
MAC + nonce for a `device_id` and a bearer token. After that, the hardware ID is
never sent again; the token does all the talking.

## On the badge

At startup the app loads any saved credentials from MicroPython `settings`:

```python
# badge: app.py → run()
self.device_id = settings.get(_S_DEVICE_ID)
self.token     = settings.get(_S_TOKEN)
```
→ `run()` ([badge][badge-run])

If there's no token, the user lands on a setup choice ("just play" or "register a
web account"), which kicks off registration. The request body is built from:

```python
# badge: app.py
def _get_mac(self):
    wlan = network.WLAN(network.STA_IF); wlan.active(True)
    return ubinascii.hexlify(wlan.config("mac")).decode()

def _nonce(self):
    if _HAS_URANDOM:
        return ubinascii.hexlify(_os.urandom(16)).decode()
    return "{:032x}".format(utime.ticks_ms())   # fallback only
```
→ `_get_mac()` ([badge][get-mac]) · `_nonce()` ([badge][nonce])

!!! note "The nonce is a randomiser, not a secret"
    The nonce exists so the server-side `device_id` is opaque and stable, and so
    a badge can re-register cleanly. It is *not* a scarcity control — see
    [Sybil in the threat model](../security/threat-model.md#sybil-one-person-many-accounts).
    `os.urandom` is strongly preferred; the `ticks_ms()` fallback only triggers
    on firmware without it.

The register call and credential persistence:

```python
# badge: app.py → _do_register()
r = requests.post(f"{self.server}/api/v1/device/register",
                  json={"mac": self._get_mac(), "nonce": self._nonce()})
if r.status_code == 201:
    d = r.json()
    self.device_id = d["device_id"]
    self.token     = d["token"]
    settings.set(_S_DEVICE_ID, self.device_id)
    settings.set(_S_TOKEN, self.token)
    settings.save()
```
→ `_do_register()` ([badge][do-register])

## On the server

`POST /api/v1/device/register` ([server][srv-register], rate-limited 10/hour):

1. **Derive the device_id** deterministically from `HMAC(server_secret, mac:nonce)`
   — `derive_device_id()` ([server][derive]).
2. **Refuse to clobber a real account.** If the device already exists and is
   claimed by a non-soft user, return `409 device_already_paired`; the user must
   de-register from the website first. A soft (unclaimed) account is fine to
   re-register over.
3. **Mint a fresh bearer token** (`secrets.token_urlsafe(32)`), store only its
   SHA-256 hash, and capture the source IP (weak Sybil signal only —
   `_client_ip()` ([server][client-ip])).
4. **Attach a soft account** if the device doesn't already have one
   (`_create_soft_user()` ([server][soft-user])).
5. Return `device_id`, `token`, and the soft account's `username`.

```python
# server: app/api/device.py → register() (abridged)
device_id = derive_device_id(mac, nonce, current_app.config["SERVER_SECRET"])
existing  = db.session.get(Device, device_id)
if existing and existing.user is not None and not existing.user.is_soft:
    return jsonify({"error": "device_already_paired"}), 409
token   = secrets.token_urlsafe(32)
token_h = hash_token(token)
...
return jsonify({"device_id": device_id, "token": token,
                "username": user.username_display}), 201
```

## Re-registration and recovery

- **After a server wipe / lost device row:** if the badge's stored token stops
  authenticating, `_do_load_stats()` sees a `401`, calls `_clear_credentials()`
  ([badge][clear-creds]), and re-registers from scratch.
- **Re-registering an existing soft device** rotates the token but keeps the
  device and its soft account (so the player doesn't lose in-progress stats).
- **Token revocation** is available server-side via `DELETE /device/token`
  (`revoke_token()` ([server][revoke])) and from the website via
  `DELETE /me/device` — both null the `user_id` and blank the `token_hash`,
  keeping the device row for audit.

See the [registration sequence diagram](flows.md#first-run-registration).

---

*Pinned commits: server [`4141f78`](https://github.com/JonTheNiceGuy/emfight-server/tree/4141f78703f788c016f1be65776d9a6a443c21bc) · badge [`6befde4`](https://github.com/JonTheNiceGuy/tildagon-emfight/tree/6befde44b8e714018f628a63d9837f02c24f3f6d).*

[badge-run]: https://github.com/JonTheNiceGuy/tildagon-emfight/blob/6befde44b8e714018f628a63d9837f02c24f3f6d/app.py#L197-L204
[get-mac]: https://github.com/JonTheNiceGuy/tildagon-emfight/blob/6befde44b8e714018f628a63d9837f02c24f3f6d/app.py#L484-L487
[nonce]: https://github.com/JonTheNiceGuy/tildagon-emfight/blob/6befde44b8e714018f628a63d9837f02c24f3f6d/app.py#L489-L492
[do-register]: https://github.com/JonTheNiceGuy/tildagon-emfight/blob/6befde44b8e714018f628a63d9837f02c24f3f6d/app.py#L494-L518
[clear-creds]: https://github.com/JonTheNiceGuy/tildagon-emfight/blob/6befde44b8e714018f628a63d9837f02c24f3f6d/app.py#L474-L482
[srv-register]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/device.py#L39-L84
[derive]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/utils/hmac_uuid.py#L6-L14
[client-ip]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/device.py#L19-L26
[soft-user]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/device.py#L29-L37
[revoke]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/device.py#L141-L151
