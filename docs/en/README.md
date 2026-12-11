# HYBRID Studio — English documentation

HYBRID Studio is a Home Assistant visual dashboard configured centrally in the Studio and displayed through an Amazon Alexa Skill on supported APL-capable devices.

**Documentation baseline:** v0.0.27 privately installed and validated on the Studio and Fire TV 4K in **English (US)**, after save/API fixes. This repository remains documentation-only until a verified distributable installer is published.

## What exists

- Administrative Home Assistant ingress panel branded HYBRID Studio with custom HS sidebar icon.
- Per-display profiles stored in SQLite with theme, background, opacity, favorites, display name, grid and optional temperature sensor.
- APL home/navigation for supported Fire TV / Echo Show devices, physical control of eligible lights/switches, and automatic HA device discovery.
- Alexa custom Skill endpoint with signed-request checks and a private allowed-user list.
- en-US and pt-BR visual language selection **per display** in Studio, with translated preview, saved preference and English fallback; Fire TV 4K confirmed in English.

## What does not yet exist

- Public one-click installation or general distribution.
- Additional UI languages beyond en-US/pt-BR, comprehensive regional settings, full accessibility and cross-device language-regression evidence.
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

Also read [v0.0.27 pilot validation](../releases/v0.0.27.md), [Alexa locale preparation](../../alexa/README.md), [security](../../SECURITY.md), [roadmap](../../ROADMAP.md) and [decisions](../decisions.md).

**Product stance:** one fully featured edition, no Community/Plus/Professional split. Specialized support, white-label branding and multi-site administration are deferred.
