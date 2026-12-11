# Product roadmap / Roteiro de produto

Status as of **2026-12-11**. Milestones are plans, **not promises of completed implementation**. The project is a **single complete edition**, never Community/Plus/Professional.

| Milestone | Goal | Status |
|---|---|---|
| 0.0.24 | Studio responsiveness, visual identity, light/dark artwork, Fire TV dashboard | Pilot validated |
| 0.0.25 | Custom monochrome HS sidebar icon for Home Assistant | Pilot validated |
| Alexa interaction | Invocation `painel casa` (pt-BR) | Compiled and device-tested by owner |
| 0.0.26 | Initial context-scoped localization, en-US fallback and pt-BR catalog | Installed; owner validated; four regression expectations corrected during build |
| **0.0.27** | **Studio-only per-screen en-US/pt-BR localization; translated preview and display; persisted language; localized states** | **Private pilot validated on Studio + Fire TV 4K after fixes. Other locales and comprehensive regional formatting remain pending.** |
| **0.0.28** | Visual language expansion: Spanish (es-ES), French (fr-FR), existing en-US/pt-BR; Alexa interaction model drafts | **Pilot validated on Studio, Fire TV 4K and Echo Show 8 for all four display languages. Alexa voice locales not activated; translation polish pending.** |
| Next | Complete remaining category-label translation and validate international Alexa interaction models/voice invocations separately | Planned |
| Later | Safe installation on independent HA environments, onboarding, secrets, compatibility, updates and public deployment review | Planned |
| Later | International volunteer testing, accessibility, documentation in additional languages | Planned |
| Later (deferred) | Customer visual identity, centralized multi-installation management, specialized technical support | Deferred |

## Product rules

- Studio configures; dashboard presents; Alexa interacts.
- Language selectors belong **in Studio**, not on TVs/Echo Shows.
- One screen may use Portuguese while another uses English.
- English (en-US) is the default/fallback; pt-BR must remain usable on the owner's installation.
- Never translate user-entered HA room/device/entity names.
- Locale controls UI text, not Alexa voice recognition: a configured Alexa locale/interaction model is a separate requirement.
- Never change HA entities or devices as a side effect of display translation.
- Do not modify the technical slug `hybrid_ha_painel` merely because the product was renamed HYBRID Studio.

## v0.0.28 status

The owner confirmed all four **visual** languages function on HYBRID Studio, Fire TV Stick 4K and Echo Show 8. Screenshots showed Spanish and French previews still displaying English category terms such as `Lighting` and `Switch`; these are tracked as translation-coverage defects rather than failures of screen-language selection. See [validation report](docs/releases/v0.0.28.md). The Amazon Alexa models outside pt-BR are **not activated or certified**.

## v0.0.27 pilot validation and remaining release gates

1. Preserve the working 0.0.26 source + backup and existing SQLite rows.
2. Persist validated `locale` in **each screen profile**; migrate existing rows non-destructively using a default.
3. Localize Studio controls, messages, navigation labels, APL presentation data and dynamic states consistently.
4. Ensure actual TV/Echo output mirrors the selected Studio language, not an unrelated device's locale.
5. Keep locale selection private to the Studio, with no on-screen end-user selector.
6. Confirm themes, wallpaper, opacity, favorites ordering, remote navigation, authorization and controls unchanged.
7. Maintain all Dockerfile test modules; record evidence for concurrent-locale and profile migration regression testing before public release.
8. The owner confirmed the English display on Fire TV 4K and Studio save revision 40. Cross-device pt-BR/en-US isolation still needs separate release-gate evidence.

## Deferred work and scope discipline

**v0.0.27 is validated in a private installation**, but a verified standalone public installer or consolidated exact final-source snapshot has **not** been published here. See [pilot validation](docs/releases/v0.0.27.md). No public pricing tiers or paid service promises are adopted.

Any Alexa publication, international regional availability, licensing, privacy/legal obligations, hosting scaling or support commitment requires its own verification.
