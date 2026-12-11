# Setup & configuration — existing pilot only (v0.0.27)

**Not a public installation guide.** No verified turnkey installer for other homes has been released. The notes below describe the **existing source** for a technically competent maintainer and must not be used to claim public support.

## Requirements observed

- Home Assistant OS with add-on/app support; pilot uses Raspberry Pi 5 (aarch64).
- Alexa account and custom Alexa Skill configured separately in the Amazon Developer Console.
- Compatible APL display (the owner tested Fire TV Stick 4K and Echo Show 8).
- Reachable HTTPS endpoint `/alexa` for signed Alexa requests; in pilot this uses a private Cloudflare Tunnel configuration.
- The running HA app receives a Supervisor API token; do not commit or reveal it.
- Python app dependencies listed in `requirements.txt`; runtime built from `python:3.13-slim`.

## Existing app manifest (source v0.0.26)

- Technical slug `hybrid_ha_painel`, version `0.0.27` in the validated pilot, `aarch64`.
- Ingress enabled on port 8099, admin panel title HYBRID Studio.
- `homeassistant_api: true`, `host_network: false`, `full_access: false`.
- `log_level`: debug/info/warning/error; avoid verbose debug in regular operation.
- `alexa_skill_id`: configured Skill identifier.
- `alexa_allowed_users`: **pilot-only** allowed Alexa user IDs, not a general onboarding flow.
- `ha_discovery_mode`: automatic/manual.
- `ha_excluded_entities`: entities never exposed.
- `ha_allowed_entities`: manual-mode selection.
- `ha_control_allowed_entities`: legacy config entry; automatic discovery/control eligibility is based on current code, do not assume this legacy list is authoritative.

## Existing pilot operation

1. Back up app source, `/data` profile database and options **privately**.
2. Preserve the installed slug and the working configuration; use an exact compatible updater, not a blind copy from docs.
3. The Dockerfile runs six Python test modules during an image build, failing closed on assertion errors.
4. Verify app start and Home Assistant sidebar ingress.
5. Open the Skill on each target Alexa display to register its screen. Refresh Studio to see the screen.
6. Configure the display, including **Screen language** (English US or Portuguese BR), preview and **Save**; reopen/refresh the device view for changes. The owner confirmed the saved language on F4K after the save 400 fix.
7. Confirm Alexa authentication and APL input only through normal supported device tests.

The sidebar HS icon is an optional custom frontend module and requires corresponding HA `frontend.extra_module_url` setup. A regular Home Assistant upgrade may require compatibility review.

## Not yet supported

Public installation on arbitrary networks, automatic skill account linking, independently hosted tunnels for others, published release artifacts and general multi-home management.

**Never paste credentials or personal Alexa identifiers into public GitHub issues.**
