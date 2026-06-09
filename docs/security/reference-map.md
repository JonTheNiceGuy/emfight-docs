# Function reference map

Every function these docs cite, in one table, as a commit-pinned permalink. If
you re-pin the [source commits](#pinned-commits), re-check the line ranges here.

## Badge — `tildagon-emfight` @ `6befde4`

| Function | File | Link |
|----------|------|------|
| `run()` (load creds, main loop) | `app.py` | [L197-204](https://github.com/JonTheNiceGuy/tildagon-emfight/blob/6befde44b8e714018f628a63d9837f02c24f3f6d/app.py#L197-L204) |
| `_get_mac()` | `app.py` | [L484-487](https://github.com/JonTheNiceGuy/tildagon-emfight/blob/6befde44b8e714018f628a63d9837f02c24f3f6d/app.py#L484-L487) |
| `_nonce()` | `app.py` | [L489-492](https://github.com/JonTheNiceGuy/tildagon-emfight/blob/6befde44b8e714018f628a63d9837f02c24f3f6d/app.py#L489-L492) |
| `_hdrs()` (Bearer header) | `app.py` | [L471-472](https://github.com/JonTheNiceGuy/tildagon-emfight/blob/6befde44b8e714018f628a63d9837f02c24f3f6d/app.py#L471-L472) |
| `_clear_credentials()` | `app.py` | [L474-482](https://github.com/JonTheNiceGuy/tildagon-emfight/blob/6befde44b8e714018f628a63d9837f02c24f3f6d/app.py#L474-L482) |
| `_do_register()` | `app.py` | [L494-518](https://github.com/JonTheNiceGuy/tildagon-emfight/blob/6befde44b8e714018f628a63d9837f02c24f3f6d/app.py#L494-L518) |
| `_do_initiate()` | `app.py` | [L520-556](https://github.com/JonTheNiceGuy/tildagon-emfight/blob/6befde44b8e714018f628a63d9837f02c24f3f6d/app.py#L520-L556) |
| `_do_join()` | `app.py` | [L739-767](https://github.com/JonTheNiceGuy/tildagon-emfight/blob/6befde44b8e714018f628a63d9837f02c24f3f6d/app.py#L739-L767) |
| `_do_submit_style()` | `app.py` | [L769-800](https://github.com/JonTheNiceGuy/tildagon-emfight/blob/6befde44b8e714018f628a63d9837f02c24f3f6d/app.py#L769-L800) |
| `_do_load_stats()` | `app.py` | [L833-869](https://github.com/JonTheNiceGuy/tildagon-emfight/blob/6befde44b8e714018f628a63d9837f02c24f3f6d/app.py#L833-L869) |
| `_do_pair_check()` | `app.py` | [L896-929](https://github.com/JonTheNiceGuy/tildagon-emfight/blob/6befde44b8e714018f628a63d9837f02c24f3f6d/app.py#L896-L929) |
| `_do_pairing_fetch()` | `app.py` | [L931-968](https://github.com/JonTheNiceGuy/tildagon-emfight/blob/6befde44b8e714018f628a63d9837f02c24f3f6d/app.py#L931-L968) |
| `_do_bump_init()` | `app.py` | [L558-614](https://github.com/JonTheNiceGuy/tildagon-emfight/blob/6befde44b8e714018f628a63d9837f02c24f3f6d/app.py#L558-L614) |
| `_do_bump_loop()` | `app.py` | [L616-645](https://github.com/JonTheNiceGuy/tildagon-emfight/blob/6befde44b8e714018f628a63d9837f02c24f3f6d/app.py#L616-L645) |
| TLS verifying client `request()` | `secure_net.py` | [L142-200](https://github.com/JonTheNiceGuy/tildagon-emfight/blob/6befde44b8e714018f628a63d9837f02c24f3f6d/secure_net.py#L142-L200) |
| `_context()` (pinned CA) | `secure_net.py` | [L57-69](https://github.com/JonTheNiceGuy/tildagon-emfight/blob/6befde44b8e714018f628a63d9837f02c24f3f6d/secure_net.py#L57-L69) |
| `set_time()` (NTP / fallback) | `secure_net.py` | [L72-88](https://github.com/JonTheNiceGuy/tildagon-emfight/blob/6befde44b8e714018f628a63d9837f02c24f3f6d/secure_net.py#L72-L88) |
| Bundled ISRG Root X1 | `secure_net.py` | [L17-46](https://github.com/JonTheNiceGuy/tildagon-emfight/blob/6befde44b8e714018f628a63d9837f02c24f3f6d/secure_net.py#L17-L46) |

## Server — `emfight-server` @ `4141f78`

### Identity & auth

| Function | File | Link |
|----------|------|------|
| `derive_device_id()` | `app/utils/hmac_uuid.py` | [L6-14](https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/utils/hmac_uuid.py#L6-L14) |
| `hash_token()` / `verify_token()` | `app/utils/auth.py` | [L8-13](https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/utils/auth.py#L8-L13) |
| `_latch_tls_signal()` | `app/utils/auth.py` | [L16-25](https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/utils/auth.py#L16-L25) |
| `require_device()` | `app/utils/auth.py` | [L28-58](https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/utils/auth.py#L28-L58) |
| `require_paired_device()` | `app/utils/auth.py` | [L61-69](https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/utils/auth.py#L61-L69) |
| `require_fighter()` | `app/utils/auth.py` | [L72-108](https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/utils/auth.py#L72-L108) |
| `require_moderator()` | `app/utils/auth.py` | [L111-121](https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/utils/auth.py#L111-L121) |
| `register()` (device) | `app/api/device.py` | [L39-84](https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/device.py#L39-L84) |
| `_create_soft_user()` | `app/api/device.py` | [L29-37](https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/device.py#L29-L37) |
| `pairing_code()` | `app/api/device.py` | [L87-112](https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/device.py#L87-L112) |
| `device_stats()` | `app/api/device.py` | [L115-138](https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/device.py#L115-L138) |
| `revoke_token()` | `app/api/device.py` | [L141-151](https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/device.py#L141-L151) |
| `pair_device()` | `app/api/auth.py` | [L245-293](https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/auth.py#L245-L293) |
| `login_device_code()` | `app/api/auth.py` | [L104-129](https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/auth.py#L104-L129) |
| `promote_soft_account()` | `app/api/auth.py` | [L132-165](https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/auth.py#L132-L165) |
| `register()` (web password) | `app/api/auth.py` | [L44-101](https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/auth.py#L44-L101) |
| `login()` | `app/api/auth.py` | [L174-201](https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/auth.py#L174-L201) |
| `_login_or_create()` (OAuth) | `app/api/auth.py` | [L417-483](https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/auth.py#L417-L483) |
| `_attach_oauth_to_user()` | `app/api/auth.py` | [L490-526](https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/auth.py#L490-L526) |

### Fights & ranking

| Function | File | Link |
|----------|------|------|
| `initiate()` | `app/api/fight.py` | [L44-81](https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/fight.py#L44-L81) |
| `join()` | `app/api/fight.py` | [L143-192](https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/fight.py#L143-L192) |
| `select_style()` | `app/api/fight.py` | [L199-258](https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/fight.py#L199-L258) |
| `poll()` | `app/api/fight.py` | [L265-294](https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/fight.py#L265-L294) |
| `_lookup_fight()` | `app/api/fight.py` | [L327-348](https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/fight.py#L327-L348) |
| `_fighter_rl_key()` | `app/api/fight.py` | [L22-30](https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/fight.py#L22-L30) |
| `resolve_fight()` | `app/services/fight_service.py` | [L68-124](https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/services/fight_service.py#L68-L124) |
| `get_penalty()` | `app/services/fight_service.py` | [L47-65](https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/services/fight_service.py#L47-L65) |
| `_RANKING_SQL` / `get_ranked()` | `app/services/ranking_service.py` | [L24-63](https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/services/ranking_service.py#L24-L63) |
| `generate_*_code/token` | `app/services/code_service.py` | [L17-44](https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/services/code_service.py#L17-L44) |
| `scoreboard()` | `app/api/scoreboard.py` | [L43-81](https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/scoreboard.py#L43-L81) |

### Accounts, merge, moderation

| Function | File | Link |
|----------|------|------|
| `merge_accounts()` | `app/services/transfer_service.py` | [L64-88](https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/services/transfer_service.py#L64-L88) |
| `recover_account()` | `app/services/transfer_service.py` | [L42-61](https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/services/transfer_service.py#L42-L61) |
| `_move_history_and_delete()` | `app/services/transfer_service.py` | [L95-149](https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/services/transfer_service.py#L95-L149) |
| `submit_claim()` | `app/api/user.py` | [L260-337](https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/user.py#L260-L337) |
| `flag_username()` | `app/api/user.py` | [L124-162](https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/user.py#L124-L162) |
| `shadow_ban()` | `app/api/moderation.py` | [L296-310](https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/moderation.py#L296-L310) |
| `sybil_signals()` | `app/api/moderation.py` | [L336-384](https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/moderation.py#L336-L384) |
| `approve_claim()` | `app/api/moderation.py` | [L442-482](https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/moderation.py#L442-L482) |
| `merge_user_into()` | `app/api/moderation.py` | [L510-544](https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/api/moderation.py#L510-L544) |

### Models & app wiring

| Item | File | Link |
|----------|------|------|
| `Device` model | `app/models/device.py` | [L5-25](https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/models/device.py#L5-L25) |
| `PairingCode` model | `app/models/pairing_code.py` | [L7-23](https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/models/pairing_code.py#L7-L23) |
| `User.is_soft` | `app/models/user.py` | [L55-65](https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/models/user.py#L55-L65) |
| `Fight` model + statuses | `app/models/fight.py` | [L8-63](https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/models/fight.py#L8-L63) |
| `create_app()` / blueprints | `app/__init__.py` | [L9-104](https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/__init__.py#L9-L104) |
| Config / cookies / CSRF | `app/config.py` | [L4-49](https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/config.py#L4-L49) |
| Event gate | `app/utils/event_gate.py` | [L17-32](https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/app/utils/event_gate.py#L17-L32) |
| Security review | `SECURITY_REVIEW.md` | [file](https://github.com/JonTheNiceGuy/emfight-server/blob/4141f78703f788c016f1be65776d9a6a443c21bc/SECURITY_REVIEW.md) |

## Pinned commits

- **Server** — `JonTheNiceGuy/emfight-server` @ [`4141f78`](https://github.com/JonTheNiceGuy/emfight-server/tree/4141f78703f788c016f1be65776d9a6a443c21bc)
- **Badge** — `JonTheNiceGuy/tildagon-emfight` @ [`6befde4`](https://github.com/JonTheNiceGuy/tildagon-emfight/tree/6befde44b8e714018f628a63d9837f02c24f3f6d)
