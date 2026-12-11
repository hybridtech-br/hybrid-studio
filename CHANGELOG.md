# Changelog / Histórico

This log distinguishes user-validated pilot milestones from internal code status; it is **not** a claim that historical binary releases are distributed by this repository.

## [Unreleased] — planned 0.0.27

- Full Studio and dashboard internationalization.
- Language configured in Studio **per screen**, not on the user-facing dashboard.
- en-US fallback; current pt-BR users retained; localization of statuses/formatting.
- No changes deployed, tested or released yet.

## [0.0.26] — 2026-12-11 — pilot validated

- Introduced `services/i18n.py` with request-scoped `ContextVar`.
- Introduced English/Portuguese local catalogs; English `en-US` fallback.
- Initial translation of selected navigation and response strings.
- Initial Docker build failed because four existing test assertions expected Portuguese responses. Assertions were corrected **on the running pilot source**, build subsequently succeeded, owner reported app functioning.
- **Limitation:** Studio and dynamic device display strings are not yet fully localized.

## [0.0.25] — 2026-12-11 — pilot validated

- Added custom HS monochrome sidebar icon with frontend icon registration.
- Owner confirmed icon visible and correctly integrated in the Home Assistant sidebar.
- Uses frontend module configuration; future HA version compatibility still requires testing.

## [0.0.24] — 2026-12-11 — pilot validated

- Refined responsive Studio appearance, branded header and transparent logos.
- Owner confirmed Studio and Fire TV 4K appearance.
- Previously reported ~30-second dashboard issue had been confirmed resolved.

## [0.0.23] and earlier — iterative pilot

- UI refinement, light/dark variants, branded backgrounds, favorites, layouts and theme controls.
- Physical light/switch controls and automatic Home Assistant discovery developed/tested during earlier milestones.
- Display/device controls, navigation, sessions and build tests evolved over numerous development iterations.

The technical application name in older code is `HYBRID - HA Painel`; **HYBRID Studio** is the adopted product name. Historical identifiers may remain to preserve installation compatibility.
