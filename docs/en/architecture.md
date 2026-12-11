# Architecture (v0.0.27 pilot)

```text
Echo Show / Fire TV -- Alexa custom Skill --> HTTPS /alexa
                                               |
                                       Python app (Flask/Gunicorn)
                                         /                 \
                          APL rendering /                   \ Studio via HA ingress
                                      /                       \
                           REST + WebSocket                 SQLite /data
                                 |
                        Home Assistant Core
```

## Runtime and source map

| File / directory | Responsibility |
|---|---|
| `app.py` | Flask endpoints, Alexa request authentication orchestration, app version, HA discovery |
| `config.yaml` | HA app manifest, ingress, permissions and options |
| `Dockerfile` | Python 3.13 image, dependencies and bundled build-time test suites |
| `services/studio.py` | Studio HTML/JS, SQLite profiles/history, ingress routes, save validation |
| `services/i18n.py` | Request-scoped locale ContextVar, en-US fallback, translation lookup |
| `services/locales/*.json` | Initial en-US/pt-BR catalogs |
| `services/alexa_*py` | Alexa certificate/signature/timestamp/security/authorization/navigation |
| `services/ha_*py` | HA WebSocket registries, discovery, permissions, cache and physical controls |
| `services/apl_*.py`, `apl/` | APL directives, layouts, themes and brand assets |
| `services/test_*.py`, `services/selftest.py` | Build regression tests |

## Key boundaries

- The APL surface is **readable and interactive**, but does not provide a back-end editor. Studio owns configuration.
- Device registration uses a SHA-256 digest of an Alexa device ID as SQLite key; avoid printing/account-leaking raw device IDs.
- Studio writes are revision-checked; `history` keeps previous profiles. Do not destroy the database to change defaults.
- Alexa controls are limited to eligible light/switch entities, with discovery and state confirmation safeguards. No blanket write permission across HA domains.
- The Alexa Skill uses a configurable, private user allowlist in pilot mode, **not** public per-home account linking.
- Session tokens keep navigation specific to a user/device and expire; this does not imply indefinite Alexa screen retention guarantees.
- APL requests must authenticate; display configuration lookup should be device-specific and validated.
- The pilot brand asset URL/domain is specific to the owner's installation; a general installer must not hardcode it.
- `hybrid_ha_painel` is a compatibility identifier still present in the 0.0.26 source.

## Persistent data

`/data/hybrid_studio.sqlite3` holds `screens(id, name, profile, revision)` and `history(id, revision, profile)`. The profile JSON includes `items`, `cols`, `rows`, `theme`, `temperature`, `background`, `opacity` and the **per-screen `locale`** introduced in v0.0.27. Values for themes and backgrounds remain stable internal enums even when editor labels are translated. The owner validated persistence after a save-fix patch.

See [security](../../SECURITY.md).
