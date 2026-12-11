# HYBRID Studio — English documentation

HYBRID Studio is a Home Assistant visual dashboard configured centrally in the Studio and displayed through an Amazon Alexa Skill on supported APL-capable devices.

**Documentation baseline:** v0.0.26 privately installed and validated. The full international Studio/editor work planned for 0.0.27 is **not yet released**. This repository is documentation-only until a verified public installer becomes available.

## What exists

- Administrative Home Assistant ingress panel branded HYBRID Studio with custom HS sidebar icon.
- Per-display profiles stored in SQLite with theme, background, opacity, favorites, display name, grid and optional temperature sensor.
- APL home/navigation for supported Fire TV / Echo Show devices, physical control of eligible lights/switches, and automatic HA device discovery.
- Alexa custom Skill endpoint with signed-request checks and a private allowed-user list.
- Initial en-US/pt-BR translation architecture; en-US fallback.

## What does not yet exist

- Public one-click installation or general distribution.
- Fully localized Studio, per-display saved language, or translated dynamic entities.
- Verified international Alexa locale/Skill certification.
- General multi-tenant user accounts, public release support or paid service offering.

## Reading order

1. [Architecture](architecture.md)
2. [Setup & configuration](setup.md)
3. [Studio guide](studio.md)
4. [Alexa & APL](alexa.md)
5. [Internationalization](i18n.md)
6. [Testing & release gates](testing.md)
7. [Troubleshooting](troubleshooting.md)

Also read [security](../../SECURITY.md), [roadmap](../../ROADMAP.md) and [decisions](../decisions.md).

**Product stance:** one fully featured edition, no Community/Plus/Professional split. Specialized support, white-label branding and multi-site administration are deferred.
