# HYBRID Studio — Privacy publication checklist / Checklist de publicação

**Status:** review required before using any privacy-policy URL in the Amazon Alexa Developer Console.

## Available review drafts / Minutas disponíveis

- [Português (Brasil) — minuta de política de privacidade](PRIVACY_POLICY.pt-BR.md)
- [English (US) — privacy policy draft](PRIVACY_POLICY.en-US.md)

These pages are public for **review and version control**. They are **not yet the approved production privacy policy**.

## Source-backed observations / Observações confirmadas no código de referência

Review basis: `hybrid_painel_v026_source.tar.gz` (actual source snapshot used in the project) and the subsequent tested v0.0.27/v0.0.28 pilot behavior reported by the owner.

| Topic | Confirmed in reviewed reference | What still needs validation |
|---|---|---|
| Alexa user ID | Compared with configured allowlist | Whether future onboarding uses account linking / OAuth |
| Device ID | SHA-256 digest saved as SQLite profile key | Responsibilities for personal-data request and deletion |
| Display preferences | SQLite `screens` and `history` | Durable retention, backups and removal |
| HA entity states/names | Read from HA via Supervisor/API; cache in app | Any sensitive room naming or household-derived data |
| Navigation session | In-memory session keyed by authenticated user/device; 15-minute idle / six-hour nominal ceiling | Concurrency, log handling and new deployments |
| Anti-replay request IDs | Temporarily tracked in memory | Operational log persistence |
| Technical application logs | Basic events and failures recorded | Production logging and infrastructure retention |
| Connectivity | Amazon Alexa + private Home Assistant via HTTPS/tunnel | Contractual roles, hosting, transfers, third-party privacy notices |
| Security | Alexa signature, timestamp, skill ID and allowlist controls | Public multi-tenant audit and assessor access |
| Direct personal details | Not mandatory in Studio fields reviewed | Data supplied via HA names/custom entities and vendor telemetry |

**Important:** session/cache expiry is **not equivalent** to database/log/backups retention.

## Required owner/legal review / Pendências de validação

- [ ] Confirm the **formal entity/individual legally responsible** for the pilot and future public product (company trade name is not enough).
- [x] The project owner authorized **contato@hybridtech.com.br** as the official contact for privacy and data-subject requests (2026-12-11). Actual response procedures, security and retention/deletion workflow still need implementation and verification.
- [ ] Identify the applicable **controller/processor relationships**, particularly for third-party homes and separate HA installations.
- [ ] Define a **working deletion and export procedure** for screen profiles, history, backups, relevant local logs and Alexa account data. Verify before promising it.
- [ ] Record retention periods for SQLite profiles/history and any system/network/access logs, including backups.
- [ ] Map subprocessors/vendors and international transfers (Amazon, access gateway/tunnel, user-controlled Home Assistant, other actually used services).
- [ ] Review lawful grounds and regional rights (Brazilian LGPD and other countries where the Skill will be available).
- [ ] Check child audience, advertising, purchasing claims and the export-compliance declaration against actual service capabilities.
- [ ] Compare the final policy against the **exact consolidated running release** before public certification.
- [ ] Publish approved, stable, publicly reachable policy URLs for each Skill locale; use the Alexa Console's **Privacy Policy URL** field after review.
- [ ] Prepare independent test accounts/HA instance, and reviewer instructions; never use credentials to the owner's private residence.

## Privacy contacts and legal resources

- Official privacy contact, approved by the owner: [contato@hybridtech.com.br](mailto:contato@hybridtech.com.br). The mailbox's incident-handling workflow and operational response procedure have not yet been verified.
- [ANPD: rights of data subjects](https://www.gov.br/anpd/pt-br/assuntos/titular-de-dados-1/direito-dos-titulares)
- [ANPD: frequently asked questions, legal basis and rights](https://www.gov.br/anpd/pt-br/acesso-a-informacao/perguntas-frequentes)
- [Amazon: Define Skill Store Details for Publication](https://developer.amazon.com/en-US/docs/alexa/custom-skills/submit-an-alexa-skill-for-certification.html)
- [Amazon: certification requirements for privacy URLs](https://developer.amazon.com/en-US/blogs/alexa/alexa-skills-kit/2023/02/certification-requirements-privacy-urls-feb-2023)

## Release condition

After all blocking questions are settled, replace the draft markers, approve an effective date and controller/contact details, and record a reviewed policy version. Until then **do not submit for Amazon certification** or describe the privacy documents as legally finalized.
