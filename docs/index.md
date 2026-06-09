# EMFight

EMFight is a **badge fighting game** for the
[Tildagon](https://tildagon.badge.emfcamp.org/) (an ESP32 badge from
[Electromagnetic Field](https://emfcamp.org)). Two badges start a fight, each
player picks a *style* (mind / body / stamina), the server rolls the outcome
against each player's stats, and points flow onto a shared **leaderboard**.

These docs describe how it's built and — most importantly — **how it ties
usernames to badges securely**.

## Why this site exists

It started as an answer to a question other badge-game authors have asked:

> *"Is there a vaguely secure flow that someone has arrived at for tying
> usernames to badges? I was using `machine.unique_id()` in that process, but
> now that I've borrowed a second badge to test with I realise that's a lot
> more brute-forceable than I first thought."*

Short answer: **yes, and that instinct is correct — don't use `unique_id()` as a
credential.** The [Identity model](identity/overview.md) section explains what to
do instead, with links straight to the implementing functions.

!!! tip "The one-sentence version"
    A badge identifier must never be the credential. Use the hardware ID (or
    MAC) at most as a *non-secret name*; have the server issue a random *bearer
    token* on first contact and authenticate every later request with that
    token; and anchor the *human* username to a real login (OAuth /
    email+password), with the badge being a device that gets *claimed*.

## The pieces

| Component | Repo | Role |
|-----------|------|------|
| **Badge app** | [`tildagon-emfight`](https://github.com/JonTheNiceGuy/tildagon-emfight) | MicroPython app on the badge: UI, fight flow, QR/BLE pairing, verifying HTTPS client |
| **Server** | [`emfight-server`](https://github.com/JonTheNiceGuy/emfight-server) | Flask API + PWA: accounts, fights, leaderboard, moderation |
| **Docs** | this repo | Design / security / flows |

See [Architecture › Overview](architecture/overview.md) for how they connect
(Tailscale, nginx, Postgres, Valkey).

## Where to go next

<div class="grid cards" markdown>

- :material-account-key: **[Identity model](identity/overview.md)** — the three
  primitives (device id, bearer token, user) and why each is shaped the way it is.
- :material-swap-horizontal: **[Process & traffic flows](identity/flows.md)** —
  sequence diagrams for register, authenticated request, claim, device-code login.
- :material-shield-bug: **[Threat model](security/threat-model.md)** — what this
  defends, what it deliberately doesn't, and how Sybil is handled downstream.
- :material-map-search: **[Function reference map](security/reference-map.md)** —
  every cited function → a commit-pinned permalink, in one table.

</div>

## A note on the links

Every "→ `function_name()`" link in these docs points at a **specific commit**
of the source repo, so line numbers stay valid even as `main` moves. The pinned
commits are listed at the bottom of every page and in the
[reference map](security/reference-map.md).
