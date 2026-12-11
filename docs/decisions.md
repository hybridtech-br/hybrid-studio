# Architectural decision record / Decisões

## D-001 — Product name: HYBRID Studio

**Accepted 2026-12-11.** Adopt **HYBRID Studio** as product name instead of **HYBRID HA Painel**. Existing technical slug (`hybrid_ha_painel`), SQLite DB and app identifiers remain unchanged until explicitly migrated and tested.

## D-002 — One complete edition

**Accepted.** No Community, Plus or Professional editions. No artificial feature limitations. Customer-specific branding, centralized multi-installation management and specialized technical support are **deferred**, not present or promised as part of the current pilot.

## D-003 — Studio owns configuration

**Accepted.** Language, per-screen layout, theme, background, favorites and related preferences belong in Studio. The final screen has no language picker. The preview should match the actual device.

## D-004 — English fallback, local catalogs

**Accepted.** en-US is the system fallback. pt-BR is supported and should continue in existing Portuguese installations. Locale selection shall be per-screen for display after 0.0.27; Alexa locale and invocation are configured independently.

## D-005 — Alexa invocation in Brazil

**Validated 2026-12-11.** Invocation name `painel casa`; spoken `Alexa, abrir painel casa`. Owner reported functioning on devices. Other-language names are **unapproved proposals** and require Amazon validation.

## D-006 — Safety, continuity and independent environments

**Accepted.** Avoid destructive installation changes. Existing Home Assistant entities/data and profiles are protected. Do not embed residence-specific domains, user IDs, tokens, IP addresses or credentials in distributable code. Current Alexa allowlist/endpoint is a pilot, not general user onboarding.

## D-007 — Four development premises

**Accepted.** Truth first, zero additional development cost, no skipped essential steps, independent project documents. Efficiency means fewer redundant steps, **not** weaker validation.
