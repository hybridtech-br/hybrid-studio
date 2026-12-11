# HYBRID Studio — English documentation

HYBRID Studio is a Home Assistant visual dashboard configured centrally in the Studio and displayed through an Amazon Alexa Skill on supported APL-capable devices.

**Documentation baseline:** v0.0.28 privately installed and validated with **four visual languages** on Studio, Fire TV Stick 4K and Echo Show 8, as confirmed by the owner. This repository remains documentation-only until a verified distributable installer is published.

## What exists

- Administrative Home Assistant ingress panel branded HYBRID Studio with custom HS sidebar icon.
- Per-display profiles stored in SQLite with theme, background, opacity, favorites, display name, grid and optional temperature sensor.
- APL home/navigation for supported Fire TV / Echo Show devices, physical control of eligible lights/switches, and automatic HA device discovery.
- Alexa custom Skill endpoint with signed-request checks and a private allowed-user list.
- en-US, pt-BR, es-ES and fr-FR visual language selection **per display** in Studio, with translated preview, saved preference and English fallback; owner confirmed all four on F4K and ES8.

## What does not yet exist

- Public one-click installation or general distribution.
- Further languages beyond en-US/pt-BR/es-ES/fr-FR; translation coverage improvements (Spanish/French `Lighting`/`Switch` still English in screenshots), comprehensive regional settings, full accessibility and public-release testing.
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

Also read [privacy policy review drafts](../privacy/README.md), [v0.0.28 pilot validation](../releases/v0.0.28.md), [v0.0.27 pilot validation](../releases/v0.0.27.md), [Alexa locale preparation](../../alexa/README.md), [security](../../SECURITY.md), [roadmap](../../ROADMAP.md) and [decisions](../decisions.md).

**Product stance:** one fully featured edition, no Community/Plus/Professional split. Specialized support, white-label branding and multi-site administration are deferred.
