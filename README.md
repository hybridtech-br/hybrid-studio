# HYBRID Studio

**A Home Assistant visual dashboard and editor for Amazon Alexa devices.**  
**Painel visual e editor para Home Assistant e dispositivos Amazon Alexa.**

> **Project status / Estado:** private installation validated through **v0.0.28** on Studio, Fire TV Stick 4K and Echo Show 8 across four visual languages (owner-confirmed); **v0.0.29 category-translation fixes are now verified in Studio screenshots for all four languages**, with device-level regression for v0.0.29 still pending. Other Alexa speech locales and public distribution remain in development. This repository currently hosts **documentation**, not a public installable release. Do not mistake this project for an officially certified or publicly available Alexa Skill.

[English documentation](docs/en/README.md) · [Documentação em português](docs/pt-BR/README.md) · [Privacy policy drafts / Minutas de privacidade](docs/privacy/README.md) · [Development roadmap](ROADMAP.md) · [Alexa localization preparation](alexa/README.md) · [Security](SECURITY.md) · [Changelog](CHANGELOG.md)

## What is HYBRID Studio?

HYBRID Studio is a single-product home dashboard experience integrated with Home Assistant, the Alexa Skill and an administrative Studio. The Studio allows the owner to configure the appearance and favorites for each display; the end-user screen remains simple and uncluttered.

**Current validated baseline:** the owner validated the Studio visual design, the Fire TV dashboard, the bespoke HS sidebar icon, the Alexa invocation **“Alexa, abrir painel casa”**, and confirmed the **v0.0.28** visual-language selection and save across four languages on Studio, Fire TV 4K and Echo Show 8. The Spanish/French category labels were subsequently corrected and confirmed in **v0.0.29 Studio screenshots**; v0.0.29 physical-screen save/refresh remains to be verified. **This is a private pilot validation, not a public release.**

**Product workflow:** *Studio configures. Dashboard presents. Alexa interacts.*


**One complete edition.** No Community/Plus/Professional tiers. Customer white-label branding, centralized multi-installation management and specialized technical support are deferred goals.

## Current architecture

```text
Alexa device -> Alexa custom Skill -> HTTPS endpoint /alexa
                                    |
                              Home Assistant app
                       ┌────────────┴────────────┐
                   APL dashboard            Studio (HA ingress)
                       |                         |
            HA REST / WebSocket             SQLite screen profiles
```

The current implementation is a Python Home Assistant app (historical technical slug `hybrid_ha_painel`) with a Flask/Gunicorn server, APL layouts, Home Assistant API discovery and an administrative Studio. The technical slug and legacy display strings may still show the old name until a separately tested migration.

## Documents

| Subject | English | Português |
|---|---|---|
| Overview | [EN](docs/en/README.md) | [PT-BR](docs/pt-BR/README.md) |
| Architecture | [EN](docs/en/architecture.md) | [PT-BR](docs/pt-BR/architecture.md) |
| Configuration & setup | [EN](docs/en/setup.md) | [PT-BR](docs/pt-BR/setup.md) |
| Studio guide | [EN](docs/en/studio.md) | [PT-BR](docs/pt-BR/studio.md) |
| Alexa and devices | [EN](docs/en/alexa.md) | [PT-BR](docs/pt-BR/alexa.md) |
| Internationalization | [EN](docs/en/i18n.md) | [PT-BR](docs/pt-BR/i18n.md) |
| Testing | [EN](docs/en/testing.md) | [PT-BR](docs/pt-BR/testing.md) |
| Troubleshooting | [EN](docs/en/troubleshooting.md) | [PT-BR](docs/pt-BR/troubleshooting.md) |

See also [roadmap](ROADMAP.md), [version history](CHANGELOG.md), [v0.0.29 Studio validation](docs/releases/v0.0.29.md), [v0.0.28 pilot validation](docs/releases/v0.0.28.md), [v0.0.27 pilot validation](docs/releases/v0.0.27.md), [Alexa locale preparation](alexa/README.md), [security policy](SECURITY.md), [contributing](CONTRIBUTING.md) and [decisions](docs/decisions.md).

## Important cautions

- **No public installer is published here yet.** The known working installation is specific to the pilot deployment.
- No production-ready self-service onboarding, Alexa public certification or tenant isolation has been demonstrated.
- Never commit HA access tokens, Skill IDs paired with private authorizations, Alexa account identifiers, Cloudflare tunnel credentials, `options.json`, database files, or household device details.
- Existing installations must be backed up and validated before a future migration. An app display-name change is **not** permission to change its technical slug, database or configuration automatically.

© HYBRID Tecnologia & Sustentabilidade. License / licença: **not yet defined**; repository visibility does not automatically grant reuse rights.
