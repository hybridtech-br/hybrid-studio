# Contributing / Como contribuir

HYBRID Studio is currently a documented **private pilot**, not an open-source release. Public repository access is **not** a license to redistribute, fork or deploy its unpublished source. A license and public contribution policy must be decided by the owner before code contributions are accepted.

## Useful contributions now

- Internationalization feedback and natural expressions in native languages.
- Accessibility and readable layout reports for Echo Show / Fire TV.
- HA hardware/device compatibility findings, with anonymized details.
- Documentation typos, terminology corrections and translation proposals.
- Security reports **privately**, never with exploit paths or credentials in public issues.

## Issue template (copy into a new issue)

```text
Area: Studio / APL / Alexa / i18n / documentation
Expected behavior:
Observed behavior:
Device type and firmware (no serials or account IDs):
Home Assistant release:
Locale:
Steps to reproduce:
Relevant redacted logs:
```

## Engineering standards

1. Truth: distinguish source-confirmed behavior from plans.
2. No added development cost: use local/free tools wherever feasible; disclose external costs.
3. Do not skip safety, authentication, migration, compatibility or tests.
4. Keep project documents and credentials separate from other HYBRID projects.
5. Optimize time: group automated checks rather than repeating manual tests.
6. Preserve existing Home Assistant entities, profiles, and the working pilot.
7. Never claim a patch is built or deployed without executable evidence.
8. Prefer focused changes, stable feature behavior and non-destructive migrations.

## Translation contributions

See [English i18n guide](docs/en/i18n.md) or [Portuguese i18n guide](docs/pt-BR/i18n.md). Preserve placeholders and technical IDs; validate punctuation and text length on target screens.

## Release process

Not yet established. Until then, do not treat branches or documents as installable packages.
