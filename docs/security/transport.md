# Transport security (TLS)

None of the identity design matters if the badge↔server traffic can be
machine-in-the-middled on hostile event Wi‑Fi. The badge therefore does **its
own certificate pinning** rather than trusting the firmware default.

## The problem

The Tildagon firmware's `requests` builds a TLS context with `CERT_NONE` — i.e.
**no certificate verification**. On a network you don't control, that's
MITM-able: an attacker can present any cert and read/modify the bearer token,
pairing codes, and fight traffic.

## The fix: `secure_net.py`

The badge ships a small verifying HTTPS client that pins the Let's Encrypt root
**ISRG Root X1** with `CERT_REQUIRED`:

```python
# badge: secure_net.py → _context()
c = ssl.SSLContext(ssl.PROTOCOL_TLS_CLIENT)
c.verify_mode = ssl.CERT_REQUIRED
c.load_verify_locations(cadata=_CA_DER)   # bundled ISRG Root X1 (DER)
```
→ `_context()` ([badge][context]) · pinned CA bytes ([badge][ca])

The app imports this in preference to the firmware client, and **only** falls
back to unverified `requests` if the module can't be *imported at all* — never on
a verification failure, so a MITM can't force a downgrade by breaking the
handshake (`app.py` import guard, [badge][import-guard]).

## The clock dependency

TLS validity checks need a real clock, but the badge RTC boots at `2000-01-01`.
So the client lazily syncs time via NTP before its first request:

```python
# badge: secure_net.py → set_time()
for _ in range(NTP_ATTEMPTS):
    try:
        ntptime.settime(); return True
    except Exception:
        pass
insecure_mode = True   # NTP unreachable → can't validate cert dates
```
→ `set_time()` ([badge][settime])

!!! warning "Fail-safe, not fail-open-silently"
    If NTP (UDP/123) is unreachable, the client *cannot* validate certificate
    dates. Rather than hang, it enables an unverified fallback **and tells the
    server** by sending `X-EMFight-TLS: unverified` on every request
    (`request()` ([badge][request])). The server latches this on the device
    (`_latch_tls_signal()` ([server][latch])) and surfaces it to moderators
    (`tls_insecure` shown in the mod user list), who can clear it once the
    network issue is resolved (`clear_tls_insecure()` ([server][clear-tls])).
    The trade-off is explicit: blocking NTP degrades the badge to unverified TLS,
    but it's visible rather than silent.

## Server-side hardening

The server sets strict transport/security headers on every response — HSTS, a
restrictive CSP, `X-Frame-Options: DENY`, `nosniff`, and a strict referrer
policy — in `_register_security_headers()` ([server][headers]). Sessions are
`Secure` + `HttpOnly` + `SameSite=Lax` (`config.py` ([server][config])). In
production the public edge is a Tailscale funnel (see
[Deployment](../operations/deployment.md)).

## Verification (tested 2026-06-05)

Per [`SECURITY_REVIEW.md`][sec-review] finding **P1**, verification was confirmed
on-device: a wrong CA is *rejected*; the correct CA with a synced clock
*verifies*. Prerequisite is that `ntptime.settime()` runs after Wi‑Fi connect,
otherwise every cert reads "not yet valid."

---

*Pinned commits: server [`4141f78`](https://github.com/JonTheNiceGuy/emfight-server/tree/4141f78703f788c016f1be65776d9a6a443c21bc) · badge [`6befde4`](https://github.com/JonTheNiceGuy/tildagon-emfight/tree/6befde44b8e714018f628a63d9837f02c24f3f6d).*

[context]: https://github.com/JonTheNiceGuy/tildagon-emfight/blob/6befde44b8e714018f628a63d9837f02c24f3f6d/secure_net.py#L57-L69
[ca]: https://github.com/JonTheNiceGuy/tildagon-emfight/blob/6befde44b8e714018f628a63d9837f02c24f3f6d/secure_net.py#L17-L46
[settime]: https://github.com/JonTheNiceGuy/tildagon-emfight/blob/6befde44b8e714018f628a63d9837f02c24f3f6d/secure_net.py#L72-L88
[request]: https://github.com/JonTheNiceGuy/tildagon-emfight/blob/6befde44b8e714018f628a63d9837f02c24f3f6d/secure_net.py#L142-L200
[import-guard]: https://github.com/JonTheNiceGuy/tildagon-emfight/blob/6befde44b8e714018f628a63d9837f02c24f3f6d/app.py#L5-L21
[latch]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/utils/auth.py#L16-L25
[clear-tls]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/moderation.py#L313-L327
[headers]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/__init__.py#L55-L79
[config]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/config.py#L26-L48
[sec-review]: https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/SECURITY_REVIEW.md
