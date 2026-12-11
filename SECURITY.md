# Security policy / Segurança

**Current status: pilot project, not yet audited for public multi-user distribution.**

## Reporting vulnerabilities

Please do **not** disclose credentials, customer device inventories, access tokens or exploitable private installation details in public issues. For confidential findings, contact the repository owner privately through an appropriate channel. A dedicated security contact and SLA have **not** been published.

## Existing security controls (source reviewed at v0.0.26)

- Alexa endpoint verifies HTTPS Amazon certificate URL, certificate chain, cryptographic request signature, timestamp, Skill ID and an explicit allowed-user list.
- Request IDs have replay protection in process memory, with a bounded time window.
- Maximum request body size is enforced.
- Home Assistant REST/WebSocket uses the Supervisor service token locally, without embedding it in client APL documents.
- HA entity discovery filters unsupported/hidden/disabled entities; control is restricted to eligible `light` and `switch` states.
- The Studio is exposed through Home Assistant ingress; the current handler checks an ingress-side source address and uses a per-process POST token.
- Local SQLite profiles store screen identifiers as SHA-256 digests, not raw device IDs.

These are **implementation observations**, not a penetration test or certification.

## Known boundaries requiring review before external distribution

1. Pilot Alexa user allowlist is not multi-tenant account linking. User authentication and per-home authorization must be redesigned for independent deployments.
2. Ingress source-address and in-page token checks should be evaluated against the supported Supervisor ingress security model, reverse proxies, CSRF, XSS and future HA updates.
3. The original Studio HTML uses inline scripts/styles and corresponding CSP exemptions; review before public distribution.
4. There is no published central update channel, signed release protocol, incident response SLA or public security audit.
5. Device controls must not be retried automatically if the outcome is uncertain; otherwise the same action might execute twice.
6. Network access and public DNS/tunnel routing are **installation-specific**, not portable defaults.

## Secrets and sensitive data

Never commit `/data/options.json`, `.env`, tokens, Alexa request payloads, private account or device identifiers, Cloudflare credentials, SSH keys, raw SQLite databases, local HA registries, or production configuration dumps. Mask logs and screenshots before opening issues.

## Backup / restore

Create a verified backup before updates; keep original schema and historical profile rows. For the current private pilot, the technical add-on slug and database path must not be renamed without an explicit backward-compatible migration and rollback procedure.
