# Changelog / Histórico

This log distinguishes user-validated pilot milestones from internal code status; it is **not** a claim that historical binary releases are distributed by this repository.

## [Unreleased] — Alexa internationalization and distribution

- Prepare additional Amazon Alexa interaction models and verify each locale's invocation name and utterances.
- No non-pt-BR Alexa interaction model has been activated or certified.
- Independent installation, reproducible release artifacts and multi-home onboarding remain pending.

## [0.0.29] — 2026-12-11 — private pilot: Studio, Fire TV and Echo Show validated

- Corrected category rendering based on the technical entity domain instead of already-translated caption text.
- Owner supplied four screenshots confirming categories and states in Studio: Portuguese (`Iluminação`, `Interruptor`, `Desligado`), English (`Lighting`, `Switch`, `Off`), Spanish (`Iluminación`, `Interruptor`, `Apagado`) and French (`Éclairage`, `Interrupteur`, `Éteint`).
- The owner subsequently confirmed “Funcionando em tudo,” validating operation on HYBRID Studio, Fire TV Stick 4K and Echo Show 8 for this private build. The screenshots alone show unsaved locale changes; device validation is based on the owner's explicit report.
- This remains a private pilot; international Alexa voice models and public installable distribution are not yet enabled. See [v0.0.29 validation](docs/releases/v0.0.29.md).

## [0.0.28] — 2026-12-11 — private pilot validated

- Added Spanish (Spain, `es-ES`) and French (France, `fr-FR`) to the existing English (US) and Portuguese (Brazil) visual language selection in Studio.
- Maintained selection per screen in Studio and applied translated presentation through the existing APL display mechanism.
- Preserved the localized save flow and SQLite revision history (screenshots show Spanish revision 45 and French revision 46 saves).
- Owner confirmed all four display languages work in HYBRID Studio, Fire TV Stick 4K and Echo Show 8. This is **private hardware validation** and does not mean Amazon multi-locale voice models were activated.
- **Known visual translation gaps:** some card categories remain in English (`Lighting`, `Switch`) in Spanish/French screenshots. Pending translation polish.
- Prepared unactivated draft interaction models for en-US/es-ES/fr-FR; the production Brazilian invocation remains `painel casa`.
- The repository is still documentation-only; no consolidated public installer or exact final deployed source snapshot is published. See [v0.0.28 validation](docs/releases/v0.0.28.md).

## [0.0.27] — 2026-12-11 — private pilot validated

- Added **Studio-only language selection per display**, with en-US and pt-BR choices and English fallback.
- Localized Studio controls, favorite-card categories, common device states and APL presentation strings; kept HA-authored entity and room names unchanged.
- Kept screen-specific language in SQLite profile data and synchronized preview with final Fire TV display.
- Initial v0.0.27 had an independent Studio-language selection that did not update the selected TV screen as intended; corrected to one per-screen selection.
- Next, the Studio save endpoint returned HTTP 400 because translated theme option labels changed internal values. Corrected by keeping stored values stable while translating only their labels.
- Owner confirmed successful save (screenshot: **revision 40**) and English-language Fire TV 4K after the final patch. **Echo Show regression and full public compatibility are not established by that confirmation.**
- **Distribution:** pilot patch chain was applied locally; no consolidated audited public installer/source snapshot is published in this repository. See [validation report](docs/releases/v0.0.27.md).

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
