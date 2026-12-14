# HYBRID Studio — DEV9 Feasibility Study

**Date:** 2026-12-14
**Baseline:** v0.0.31 DEV8.1
**Status:** Partial study — inventory research completed; authentication and account linking unresolved. DEV10 blocked.

## 1. Scope and safeguards

Evaluate Alexa Devices, Alexa Media Player (AMP), and Login with Amazon (LWA) for automatic Alexa inventory discovery, naming, model identification and association with Custom Skill screens. Preserve truth, zero additional development cost, sequential development gates and project documentation separation. Read-only templates were executed by the owner in the existing household Home Assistant installation. The owner confirmed the DEV skill opened on the physical Fire TV Stick 4K. No new build, integration installation, credential collection or production configuration change was reported. No host-specific dependency is required by this study.

## 2. Evidence and results

| Metric | Observed result |
|---|---|
| AMP inventory | 18 registry records: 11 media records, one account, five lights and one contact sensor |
| Alexa Devices inventory | 11 records: ten with serial numbers and one account without serial |
| Cross-integration comparison | 10/10 native records with serial matched exactly one AMP record by serial |
| AMP media identifiers | 11/11 had one registry identifier and a non-null serial |
| AMP supported_features | Same value (318399) in all 11 media records; not suitable for identifying physical display capabilities |
| Native voice events | Eight entities; six had historical events, two unknown |
| Physical DEV invocation | Owner confirmed successful opening on Fire TV Stick 4K; not a complete hardware certification |

The household templates were evaluated on December 14, 2026. The following table omits household-specific names, account information, raw serials and voice transcripts.

| Device type | AMP metadata | Native metadata | Count |
|---|---|---|---:|
| Echo | 4th Gen | 4th Gen | 2 |
| Echo Dot | 4th Gen | 4th Gen | 1 |
| Echo Pop | Generation missing | 1st Gen | 1 |
| Echo Show 8 | 2nd Gen | 2nd Gen | 1 |
| Fire TV Stick | Generation missing | 3rd Gen | 1 |
| Fire TV Stick 4K | Generic FIRE_TV code | 2nd Gen | 1 |
| Samsung UHD TV | Amazon manufacturer, TV label | Samsung Electronics, Alexa Voice Search | 1 |
| Speaker Group | Speaker Group | Speaker Group | 1 |
| Stereo group | Stereo/Subwoofer Pair | Stereo Pair | 1 |

AMP also exposed an iOS Alexa application record. Native metadata was richer in several cases, not necessarily authoritative in every field. Identical Echo units shared a model ID; model IDs identify types, not individual units. AMP exposed a brightness entity even for Echo Pop, so entity presence alone is not proof of APL support. A display or TV designation is not proof of Custom Skill compatibility.

### Temporal correlation

At 19:59:00 local time (UTC-03), AMP still reported a last interaction at 12:22:14 on the same day, a displayed age of 7h 36m 46s. Native voice events inspected at 20:02:25 included a corresponding event at 12:22:17.536 local time, roughly 3.3 seconds after the AMP epoch timestamp. The Echo Show 8 and Fire TV 4K native events were dated December 11 local time. The two sources agreed approximately on one historical interaction, but live update latency and successful correlation were not established. The owner subsequently confirmed that DEV opened on Fire TV 4K; no post-invocation event snapshot was supplied. The earlier Echo Show invocation was not confirmed. Do not label this an experimentally proven API failure or success.

## 3. Comparative feasibility

| Approach | Strength | Limitation | Recommendation |
|---|---|---|---|
| Alexa Devices | Native HA integration; richer inventory in the observed installation; voice event entities | Cloud/authentication dependency; no proven Skill ID mapping; underlying API stability and terms risk | Preferred optional inventory provider |
| Alexa Media Player | Existing community integration, inventory and serials | Unofficial Amazon API, HACS dependency in typical installations, stale observed last_called | Optional fallback; not required |
| Login with Amazon | Official OAuth-based user authentication and potential account linking | Public profile scopes do not establish Alexa inventory or Skill-to-serial mapping | Separate onboarding research; not an inventory provider |

No documented public conversion from the Custom Skill deviceId to the physical Amazon serial was established in this study. The Skill identifier is scoped to the Skill; it must not be assumed equal to inventory identifiers. APL runtime interfaces and viewport metadata can guide responsive presentation independently of exact commercial model. Neither resolution nor temporal proximity alone is an identity proof. Specialized enterprise APIs and Smart Home endpoint discovery do not establish a generally available consumer mapping.

## 4. Proposed DEV10 architecture

Use local HA registry metadata via an appropriately authorized supported interface; validate add-on access, available registry fields and permission boundaries before implementing. Do not assume templates imply programmatic access from Studio. Prefer the native provider, optionally fall back to AMP. Normalize metadata with source provenance; merge only unambiguous matching inventory records within the same installation and account context. Exclude account/group records from screen candidates. Treat unknown devices conservatively.

Keep existing hashed Skill screen identifiers as the independent identity for profiles. No automatic inventory-to-screen binding without independently validated evidence. Temporal events may remain a research hypothesis, not an authorization or identity mechanism. If no reliable mapping exists, provide localized provisional names and optional graphical confirmation of a candidate without requiring technical IDs or manual model implementation. Do not claim that confirmation is automatic identification. Preserve custom names, revision history and existing profiles. Name precedence: user-defined name, reliably associated Alexa name, confirmed model, localized provisional name. Use runtime capabilities for presentation; exact-model inference from resolution is prohibited.

## 5. Authentication, privacy, licensing and operational risks

Reuse installed HA integrations; leave Amazon authentication, MFA, token renewal and revocation to those integrations. Do not collect Amazon email, password, TOTP secrets, cookies, tokens or voice transcripts in Studio. Avoid raw serial disclosure; minimize local storage and protect identifiers. No external telemetry or cross-household matching. Provide profile removal and unlinking, handle provider revocation/unavailability gracefully, and keep read-only discovery separate from deny-by-default residential control permissions. Validate permission revocation in DEV10.

HA Core and AMP are Apache-2.0 projects; consuming existing registry metadata is preferred to copying integration code. If code is incorporated later, review applicable license and notice obligations. Open-source licenses do not grant access to Amazon services or authorize all commercial API uses. Native HA integration is not proof of official Amazon API support. Authentication changes, rate limits and cloud outages remain risks; avoid excessive polling. No paid service is required by the observed study, but future certification, independent hosting, regional availability and commercial terms must be assessed before release. No legal clearance is asserted. Review applicable LGPD/GDPR duties, privacy policy and Amazon Skill certification requirements before public distribution.

## 6. Proposed DEV10 acceptance criteria

1. Detect optional native inventory provider through supported HA access.
2. Detect optional AMP fallback without requiring HACS.
3. Normalize name, manufacturer, model and generation with missing-field handling.
4. Deduplicate only reliable inventory matches; reject collisions and ambiguity.
5. Preserve screen identifiers, profiles, revisions and migration integrity.
6. Preserve custom names and renaming behavior.
7. Never bind inventory to a Skill screen on model ID, resolution or timing alone; leave unresolved mappings unbound.
8. Generate unique localized provisional names for new unidentified screens.
9. Adapt presentation to available APL runtime/viewport metadata; test actual supported runtime behavior.
10. Continue operation without Alexa integrations or on provider outage/revocation.
11. Do not collect Amazon credentials or store voice history; verify data minimization and isolation.
12. Preserve deny-by-default controls, explicit authorization and revocation; inventory is not authorization.
13. Cover en-US, pt-BR, es-ES and fr-FR, including fallback names.
14. Group automated tests for missing fields, duplicate devices, collisions, ambiguous mappings, provider failure, persistence, migration, localization and authorization; retain prior regression coverage and directive size limits.
15. Deploy only to HA-Dev after verified backups; preserve production, unrelated VMs and Primary disk. Do not introduce Debian-specific dependencies.

## 7. References and evidence boundaries

- [Home Assistant Alexa Devices documentation](https://www.home-assistant.io/integrations/alexa_devices/)
- [Home Assistant Core source and license](https://github.com/home-assistant/core)
- [Alexa Media Player source and license](https://github.com/alandtse/alexa_media_player)
- [Login with Amazon](https://developer.amazon.com/login-with-amazon)
- [Alexa Custom Skill request and response JSON reference](https://developer.amazon.com/en-US/docs/alexa/custom-skills/request-and-response-json-reference.html)
- [Alexa Skills Kit documentation](https://developer.amazon.com/en-US/docs/alexa/ask-overviews/what-is-the-alexa-skills-kit.html)

Empirical evidence: owner-provided DEV9 template outputs (inventory, device identification, correlation monitor, integration comparison and native voice events) and owner report of successful physical Fire TV 4K DEV invocation. Raw household identifiers and transcripts are intentionally not reproduced. Reference links are starting points for implementation and release review, not a legal certification.

## 8. Conclusion

The inventory portion of DEV9 is complete within the documented scope. DEV9 itself remains open. Automatic inventory discovery is demonstrated; automatic exact physical screen-to-inventory association is not. Once the authentication gate below is resolved, recommend DEV10 implementation of secure optional inventory discovery, independent screen identity, safe fallback naming and runtime-based presentation, subject to its own implementation and test gates. No public release or production upgrade is authorized by this study. Reported additional development cost: zero.

## 9. Mandatory DEV9 authentication gate

Owner correction: login and account linking are part of DEV9, not a separate DEV9.1 or a later release-only task. DEV10 must not begin until this is resolved. Study and validate Amazon Account Linking, the role and limitations of LWA, secure installation enrollment, OAuth authorization and token lifecycle, routing to the correct installation, isolation, revocation, failure handling, and zero additional cost. A proposed Cloudflare architecture is not yet a validated solution. Establish documented end-to-end feasibility and explicit acceptance evidence before closing DEV9. Preserve all completed inventory findings and avoid repeated tests without technical justification.
