# HYBRID Studio — Privacy Policy (draft for review)

**Draft version:** 0.1 — December 11, 2026  
**Status:** **PUBLIC REVIEW DRAFT. Do not submit this document as the final approved policy to the Alexa Skills Store or for certification yet.**  
**Scope:** the current private pilot of HYBRID Studio and its Amazon Alexa custom Skill. Distribution to independent households is not available yet.

## 1. Project owner and contact

HYBRID Studio is a project presented by **HYBRID Tecnologia & Sustentabilidade** under the HYBRID brand.

**Official privacy and data-subject request contact:** [contato@hybridtech.com.br](mailto:contato@hybridtech.com.br), expressly authorized by the project owner on December 11, 2026. The formal legal controller identity and, where required, data-protection officer information remain to be established.

For future self-hosted installations, the roles of the software provider, household operator, hosting provider and Alexa Skill developer must be defined before public distribution.

## 2. What the product does

HYBRID Studio configures a Home Assistant dashboard for devices that support Alexa Presentation Language (APL), such as Fire TV and Echo Show. The editor allows screen-specific favorites, sensor choices, themes, languages and layouts. An Alexa Skill communicates with a Home Assistant application to read authorized entity states and submit eligible control commands.

The current implementation is a **private, installation-specific pilot**, not a publicly available account-linking or multi-home service.

## 3. Data categories used in the pilot

Based on the reviewed v0.0.26 source and the visual feature evolution validated through v0.0.28:

- **Alexa identifiers:** Skill user/account identifier for allowlist authorization, device identifier for screen profile lookup and request identifiers for replay protection.
- **Screen settings:** editable display name, selected Home Assistant entity IDs, favorites, screen grid, theme, background, opacity, temperature sensor, visual locale and configuration revision history.
- **Home Assistant information:** room and device names, entity IDs, light/switch states, sensor readings, availability and other attributes permitted by discovery filters. User-entered names may contain personal information.
- **Operational information:** technical actions, timestamps, error categories and metadata potentially recorded by the application, Home Assistant, access infrastructure or Amazon Alexa.

The reviewed implementation uses a SHA-256 digest of the raw Alexa device ID as a persistent profile key. **A hashed identifier may still be pseudonymous personal data**, and is not automatically anonymous.

The reviewed Studio does not require a full name, phone number, postal address or email address in its editor fields. **That does not mean the system processes no personal data.**

## 4. Purposes of use

This information is used or may be used to:

- identify the correct screen and show its saved dashboard;
- retrieve permitted Home Assistant entity and sensor states;
- run authorized device controls and confirm results;
- enforce Skill access checks and prevent duplicated requests;
- preserve configuration history and troubleshoot failures;
- maintain reliability and security.

**Legal grounds:** the applicable lawful grounds and data-controller roles must be mapped for each processing purpose before public distribution. This draft does not assume all processing relies on consent.

## 5. Storage and retention

In the pilot, screen profiles and revision history are stored in **SQLite on the Home Assistant app's persistent storage** (internal `/data` directory). Device discovery data and Alexa navigation sessions also use temporary application memory.

In the reviewed source, the nominal device-discovery cache lasts roughly **30 seconds**. Navigation sessions may expire after **15 minutes of inactivity**, with a nominal maximum of **six hours**. Request identifiers used to prevent replay are kept temporarily in memory. These periods **are not general personal-data retention commitments**.

Screen profiles, revision history, backups, server logs and external service records may persist for different periods. **A full retention and deletion schedule has not been verified**, including logging retained by Amazon and network providers.

## 6. External services and sharing

Operation involves **Amazon Alexa** and the connected **Home Assistant** installation. The private pilot also uses HTTPS/tunnel infrastructure for the Skill endpoint; deployment routing is installation-specific.

Amazon and other providers may process technical and interaction information under their respective terms and privacy notices. The actual recipients, contracts and any international transfers must be mapped before public launch.

The reviewed application code does not indicate a function for selling data or placing behavioral advertising. **This observation is not an audit of all third-party platforms.**

## 7. Security

The pilot includes Alexa request identity/signature verification, an authorized-user allowlist, replay protection, local Home Assistant API access and controls restricted to eligible entities. Studio administrative access uses Home Assistant ingress.

No safeguard guarantees absolute security. Home Assistant installations, networks, certificates, backups and integrated services also require protection. The current implementation has **not** been security-audited for general multi-user distribution.

## 8. Your rights and requests

Depending on applicable law, individuals may have rights relating to confirmation of processing, access, rectification, sharing information, objections, portability and deletion, subject to legal conditions and exceptions.

**Official contact for information, access and erasure requests:** [contato@hybridtech.com.br](mailto:contato@hybridtech.com.br). Receiving a request does not itself erase data; the handling and deletion procedures still require documentation and verification.

Requests for access or erasure will require appropriate identity verification and documented handling procedures. Disabling the Skill or uninstalling the app **does not by itself guarantee deletion** of databases, backups or logs. There is not yet a publicly documented self-service deletion flow, which must be defined before distribution.

## 9. Children and advertising

HYBRID Studio is not designed specifically for children. The reviewed application does not contain a feature for displaying advertising. Age eligibility and country-specific Alexa compliance must be reassessed before publication.

## 10. Changes to this policy

Material changes will be versioned in the product repository, with appropriate notices when external users exist. The final policy will identify an effective date and confirmed legal owner.

## 11. Approval blockers

This draft requires confirmation of **(a)** legal controller identity and role; **(c)** retention and erasure schedule including logs/backups; **(d)** verified deletion procedure; **(e)** vendors, data flows and any international transfers; **(f)** legal basis by purpose; and **(g)** whether future independent installations differ from the pilot.

**Until these items are resolved, do not label this draft as an approved final privacy policy.**
