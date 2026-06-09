# BLE "bump" discovery

An experimental convenience: instead of typing a 5-character code or scanning a
QR, two nearby badges can discover each other over Bluetooth Low Energy and start
a fight automatically. It's a *discovery* shortcut only — the actual match still
goes through the normal authenticated `/fight/join`.

## How it works

1. The initiator creates a fight as usual, then advertises its **display code**
   plus a truncated (≤8 char) username over BLE, and scans for peers
   (`_do_bump_init()` ([badge][init])).
2. Each badge sees the others' advertised codes (`_do_bump_loop()`
   ([badge][loop])).
3. **Tie-break:** of any two badges that see each other, the one whose fight code
   sorts *lower* becomes the joiner; the other waits to be joined. This makes the
   pairing deterministic without negotiation.
4. The joiner calls `_do_bump_join()` ([badge][join]) → `POST /fight/join` with
   the peer's code, exactly like a typed code, and cancels its own now-orphaned
   fight.

```mermaid
sequenceDiagram
    participant A as Badge A (code AABCD)
    participant B as Badge B (code BCDEA)
    participant S as Server
    A->>A: initiate() + BLE advertise(code, name)
    B->>B: initiate() + BLE advertise(code, name)
    A-->>B: sees B's code
    B-->>A: sees A's code
    Note over A,B: lower code (AABCD) is the joiner
    A->>S: POST /fight/join {code: BCDEA}
    S-->>A: 200 matched
    A->>S: POST /fight/cancel {own orphan fight}
```

## Security & safety notes

- **No new trust path.** BLE only carries the *display code* (a short-lived join
  secret already shown on screen) and a display name. Authentication and matching
  are still the server's Bearer-token flow — BLE can't forge a match or bypass
  the [identity model](../identity/overview.md).
- **Firmware-gated.** On firmware before v2.0.0-alpha.3, bringing BLE up during
  rendering hard-reboots the badge. The app feature-detects this
  (`_firmware_ble_safe()` ([badge][safe])) and only offers bump on firmware that
  carries the display-freeze fix; otherwise it shows a clear message instead of
  crashing.
- **Radio released on exit.** The run loop has a safety net that tears down BLE
  whenever the bump screens are left by any path.

This feature is optional and feature-detected at import; badges without BLE simply
don't show it.

---

*Pinned commit: badge [`6befde4`](https://github.com/JonTheNiceGuy/tildagon-emfight/tree/6befde44b8e714018f628a63d9837f02c24f3f6d).*

[init]: https://github.com/JonTheNiceGuy/tildagon-emfight/blob/6befde44b8e714018f628a63d9837f02c24f3f6d/app.py#L558-L614
[loop]: https://github.com/JonTheNiceGuy/tildagon-emfight/blob/6befde44b8e714018f628a63d9837f02c24f3f6d/app.py#L616-L645
[join]: https://github.com/JonTheNiceGuy/tildagon-emfight/blob/6befde44b8e714018f628a63d9837f02c24f3f6d/app.py#L647-L688
[safe]: https://github.com/JonTheNiceGuy/tildagon-emfight/blob/6befde44b8e714018f628a63d9837f02c24f3f6d/app.py#L58-L79
