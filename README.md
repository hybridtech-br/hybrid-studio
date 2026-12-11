# HYBRID Studio

**A Home Assistant visual dashboard and editor for Amazon Alexa devices.**  
**Painel visual e editor para Home Assistant e dispositivos Amazon Alexa.**

> **Project status / Estado:** private installation validated through **v0.0.26**; internationalization and general-purpose distribution are **in development**. This repository currently hosts **documentation**, not a public installable release. Do not mistake this project for an officially certified or publicly available Alexa Skill.

[English documentation](docs/en/README.md) · [Documentação em português](docs/pt-BR/README.md) · [Development roadmap](ROADMAP.md) · [Security](SECURITY.md) · [Changelog](CHANGELOG.md)

## What is HYBRID Studio?

HYBRID Studio is a single-product home dashboard experience integrated with Home Assistant, the Alexa Skill and an administrative Studio. The Studio allows the owner to configure the appearance and favorites for each display; the end-user screen remains simple and uncluttered.

**Current validated baseline:** the owner validated the Studio visual design, the Fire TV dashboard, the bespoke HS sidebar icon, the Alexa invocation **“Alexa, abrir painel casa”**, and reported that v0.0.26 continued working after installation and a build-test correction. **v0.0.27 is not yet released.**

**Design principle:** *Studio configures. Dashboard presents. Alexa interacts.*

## Principles / Premissas

1. **Truth / Verdade:** distinguish implemented, tested, proposed and unknown.
2. **Zero additional development cost / Custo zero:** prioritize free/local components; third-party hosting and distribution costs are not guaranteed to stay zero.
3. **No skipped essential steps / Não pular etapas:** preserve required security, build and compatibility verification; avoid redundant manual tests.
4. **Project isolation / Separação de projetos:** do not mix files, secrets or configurations from unrelated projects.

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

See also [roadmap](ROADMAP.md), [version history](CHANGELOG.md), [security policy](SECURITY.md), [contributing](CONTRIBUTING.md) and [decisions](docs/decisions.md).

## Important cautions

- **No public installer is published here yet.** The known working installation is specific to the pilot deployment.
- No production-ready self-service onboarding, Alexa public certification or tenant isolation has been demonstrated.
- Never commit HA access tokens, Skill IDs paired with private authorizations, Alexa account identifiers, Cloudflare tunnel credentials, `options.json`, database files, or household device details.
- Existing installations must be backed up and validated before a future migration. An app display-name change is **not** permission to change its technical slug, database or configuration automatically.

© HYBRID Tecnologia & Sustentabilidade. License / licença: **not yet defined**; repository visibility does not automatically grant reuse rights.
