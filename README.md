# EMFight Docs

Design, security model, and traffic-flow documentation for
**[EMFight](https://github.com/JonTheNiceGuy/tildagon-emfight)** — a Tildagon
(ESP32) badge fighting game built for
[Electromagnetic Field](https://emfcamp.org), and its
[leaderboard server](https://github.com/JonTheNiceGuy/emfight-server).

This is a documentation-only repository. It describes the design of two other
repos and links to specific function blocks in them, **pinned to the commits
they were reviewed at** so the line numbers don't drift.

## What's here

- **Identity & accounts** — how usernames are tied to badges *without* using the
  hardware ID as a credential. This is the centrepiece; it answers the common
  badge-game question *"is there a vaguely secure flow for tying usernames to
  badges? `machine.unique_id()` turned out to be more brute-forceable than I
  thought."*
- **Security** — threat model, accepted risks, transport security, and a
  one-stop function reference map.
- **Architecture, gameplay, API, operations** — the rest of how EMFight fits
  together.

## Read it as a site

```bash
python -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
mkdocs serve     # http://127.0.0.1:8000
```

Or just read the Markdown under [`docs/`](docs/) on GitHub — start with
[`docs/index.md`](docs/index.md).

## Pinned commits

| Repo | Commit |
|------|--------|
| [`emfight-server`](https://github.com/JonTheNiceGuy/emfight-server) | [`4141f78`](https://github.com/JonTheNiceGuy/emfight-server/tree/4141f78703f788c016f1be65776d9a6a443c21bc) |
| [`tildagon-emfight`](https://github.com/JonTheNiceGuy/tildagon-emfight) | [`6befde4`](https://github.com/JonTheNiceGuy/tildagon-emfight/tree/6befde44b8e714018f628a63d9837f02c24f3f6d) |

If you change those repos, re-pin the commits and re-check the line ranges in
[`docs/security/reference-map.md`](docs/security/reference-map.md).

## Licence

[The Unlicense](LICENSE) — public domain, matching the EMFight repos.
