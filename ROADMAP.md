# Product roadmap / Roteiro de produto

Status as of **2026-12-11**. Milestones are plans, **not promises of completed implementation**. The project is a **single complete edition**, never Community/Plus/Professional.

| Milestone | Goal | Status |
|---|---|---|
| 0.0.24 | Studio responsiveness, visual identity, light/dark artwork, Fire TV dashboard | Pilot validated |
| 0.0.25 | Custom monochrome HS sidebar icon for Home Assistant | Pilot validated |
| Alexa interaction | Invocation `painel casa` (pt-BR) | Compiled and device-tested by owner |
| 0.0.26 | Initial context-scoped localization, en-US fallback and pt-BR catalog | Installed; owner validated; four regression expectations corrected during build |
| **0.0.27** | **Complete dashboard + Studio localization; Studio-only per-screen language selection; visual preview and persistence; locale-aware states, regional formatting and regression tests** | **Not implemented / pending** |
| 0.0.28 | International Alexa interaction models and invocation validation per locale | Planned |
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
- The four standing development premises are truth, zero added development cost, no skipped essential steps, and separation of projects.
- Optimize engineering time by bundling automated checks, without dropping essential safety verifications.

## Release gates for 0.0.27

1. Preserve the working 0.0.26 source + backup and existing SQLite rows.
2. Persist validated `locale` in **each screen profile**; migrate existing rows non-destructively using a default.
3. Localize Studio controls, messages, navigation labels, APL presentation data and dynamic states consistently.
4. Ensure actual TV/Echo output mirrors the selected Studio language, not an unrelated device's locale.
5. Keep locale selection private to the Studio, with no on-screen end-user selector.
6. Confirm themes, wallpaper, opacity, favorites ordering, remote navigation, authorization and controls unchanged.
7. Run all existing Dockerfile test modules plus specific concurrent-locale and profile migration tests.
8. Install only after backups; validate one pt-BR display and one en-US display without overwriting other profiles.

## Deferred work and scope discipline

There is **no completed 0.0.27 updater** in this repository. Do not mark this milestone complete based on an earlier plan or an illustrative prototype. No public pricing tiers or paid service promises are adopted.

Any Alexa publication, international regional availability, licensing, privacy/legal obligations, hosting scaling or support commitment requires its own verification.
