# HYBRID Studio — Product Roadmap

**Last updated:** 2026-12-14  
**Production baseline:** v0.0.29 — validated private pilot  
**Development baseline:** v0.0.31 (DEV8.1) — validated in HA-Dev and privately archived  
**Current milestone:** DEV9 — authentication and account linking feasibility; DEV10 blocked

HYBRID Studio is a single complete edition. Milestones describe approved plans and documented evidence, not promises of implementation, hardware certification, or public availability.

## 1. Product principles

- Truth and evidence first; zero additional development cost; no skipped development gates; no mixing of documentation from unrelated projects.
- Studio configures, the dashboard presents, and Alexa interacts.
- Discover and classify supported devices automatically. Ordinary users must not need YAML, technical entity IDs, or manual device-type implementation.
- Keep discovery and read-only visibility separate from control authorization. Deny control by default and provide straightforward graphical permission management.
- Configure display language in Studio, independently for each screen. English (en-US) is the default/fallback; Brazilian Portuguese (pt-BR), Spanish (es-ES), and French (fr-FR) are supported display locales.
- Preserve user-defined Home Assistant room, device, and entity names. Display localization must never modify entities or devices.
- Alexa voice locale and interaction-model availability are separate from display localization.
- Preserve the technical slug `hybrid_ha_painel`, existing profiles, revisions, and user settings through non-destructive upgrades.
- Maintain one complete edition; no Community, Plus, or Professional tiers.

## 2. Milestone overview

| Version / cycle | Scope | Status |
|---|---|---|
| v0.0.24 | Responsive Studio, visual identity, light/dark artwork, Fire TV dashboard | Private pilot validated |
| v0.0.25 | Custom monochrome HS sidebar icon | Private pilot validated |
| v0.0.26 | Context-scoped localization and en-US fallback | Private pilot validated |
| v0.0.27 | Independent en-US/pt-BR screen profiles | Private pilot validated |
| v0.0.28 | es-ES/fr-FR display expansion | Private pilot validated |
| v0.0.29 | Remaining Spanish/French category corrections | Current validated production baseline |
| v0.0.30 / DEV1–DEV6 | Source reconstruction, portability, readiness and architecture support | Historical development stages |
| v0.0.30 / DEV8 | Independent Alexa communication and APL simulator validation | Superseded by DEV8.1 |
| v0.0.31 / DEV8.1 | Control authorization, native CORS, Device Lab and logical compatibility matrix | Development cycle closed; private archive verified |
| DEV9 | Comparative Amazon integration and device identification study | In progress — inventory research completed; authentication and account linking unresolved |
| DEV10 | Implement technically viable and secure DEV9 results | Blocked until DEV9 authentication and account linking are resolved |
| DEV11 or later | Initial opacity of 50% for new profiles | Planned |
| DEV12 or later | Background catalog of up to 22 options | Planned |
| DEV11 or later, scheduling TBD | Extended HA device classification and graphical permissions | Mandatory product requirements; implementation pending |
| Future | Independent onboarding, release review, accessibility and international testing | Planned |
| Deferred | Customer branding, centralized multi-installation management, specialized support | Deferred |

The DEV numbering above is a planning sequence, not a commitment to a release date. Security and operational blockers take precedence over cosmetic improvements. No separate DEV7 evidence is recorded in the preceding roadmap.

## 3. Current development baseline — v0.0.31 DEV8.1

### 3.1 Deployment and security

DEV8.1 was authorized on 2026-12-14 to correct two issues discovered during DEV8: the navigation layer replaced the configured control allowlist with discovered entities, and APL image CORS depended on an external response-header rule.

The verified DEV8 package was used as the source: 60 of 66 original files were preserved byte for byte, six modified, and one validation note added.

- Preserve automatic discovery and read-only favorites.
- Require explicit authorization for eligible light/switch controls; reject empty or invalid allowlists.
- Intersect the persisted allowlist with discovered eligible entities and revalidate authorization before execution. A revocation saved before the next authenticated request must block previously issued actions.
- Provide native CORS only for valid public image responses; do not expand exposed routes or permissions.
- Preserve the original DEV8 package, technical slug, architecture support, 19-screen database and laboratory options.

The initial offline candidate passed 132/134 ordinary tests; two Flask-dependent navigation flows failed because Flask was unavailable and passed separately with a simulated Studio boundary. Python compilation, ZIP integrity and deployment audit passed. These initial limitations were subsequently superseded by the successful Docker build and full test suite on HA-Dev.

The corrective version was deployed only to the isolated amd64 HA-Dev environment, running Home Assistant Core 2026.12.2, after verified backups. The production v0.0.29 installation and Skill remained unchanged.

### 3.2 Validation results

| Validation | Evidence / outcome |
|---|---|
| Docker build and automated suite | 185/185 tests across 10 modules, including Flask and control policy |
| External image resources | 5/5 HTTPS responses: HTTP 200 and `Access-Control-Allow-Origin: *` |
| CORS independence | DEV-only hostname cache purge; external CORS rule disabled; logo and wallpaper rendered in Amazon APL simulator |
| Administrative routes | Not exposed through the DEV public tunnel |
| Screen database | Original 19 screen records preserved during upgrade |
| Device Lab | 8 areas; 48 functional entities and 48 helpers; 96/96 available |
| Device Lab isolation | Pre-existing areas and external entity associations preserved |
| Functional operation | Discovery, favorites, main navigation, state display and selective light/switch control validated |
| Control revocation | Automated test passed; allowlist restored empty; new session displays no controls |
| Old-session manual revocation | Inconclusive because the session expired |
| Logical profile/language matrix | 72/72 combinations; four locales; 18 simulated screen records |
| APL directive generation | 288/288; zero failures; execution time 0.64 seconds |
| Directive size | Maximum 18,797 bytes against internal 20,000-byte limit; 1,203 bytes remaining |
| SQLite persistence | Integrity check passed; 18 profiles and 72 history entries before additional isolation test |
| Screen isolation | Passed in the disposable test database |
| Physical hardware / viewport certification | Pending; not established by the logical matrix |

The Device Lab contains 15 lights, 13 switches and 20 sensors (eight temperature, eight humidity and four power sensors). The matrix ran without network access or a mounted operational volume. It exercises logical grid/theme settings, not actual device resolutions, APL runtimes, hardware emulation, automatic model identification, or rendering across every viewport.

Manual revocation evidence: the last switch-off event occurred at 19:22:06 and Gunicorn initialized at 19:22:33 (UTC-03) on 2026-12-14. The exact time at which revocation was saved is unknown. No post-restart activation was established. Do not treat the old-session manual test as either a proven pass or a proven security failure.

Matrix evidence: `Texto colado(20261214-223724).txt`, final matrix section.

### 3.3 Archive and closure

- Package: `HYBRID_Studio_v0.0.31_DEV8.1.zip`
- Size: 4,193,672 bytes
- SHA-256: `284acb5594965180d932d2a4b29b77d396dfb322f221ced05ec7624dca056a63`
- Privately archived in the owner's HYBRID Studio Google Drive folder on 2026-12-14; size and SHA-256 confirmed against Drive metadata; not shared publicly.
- Development cycle closed within the documented logical and operational validation scope. Hardware/viewport validation and public release remain separate gates. DEV9 may begin as a study.
- Reported additional cost: zero.

## 4. DEV9 research results and upcoming development milestones

### 4.1 DEV9 — Amazon integration and automatic device identification

Owner-approved priority, 2026-12-14. Compare:

| Approach | Research target |
|---|---|
| [Alexa Media Player (HACS)](https://github.com/alandtse/alexa_media_player) | Inventory, device identification and authentication |
| [Alexa Devices (native Home Assistant integration)](https://www.home-assistant.io/integrations/alexa_devices/) | Official HA integration capabilities and device metadata |
| [Login with Amazon (LWA)](https://developer.amazon.com/login-with-amazon) | Official authentication and account-linking mechanisms |

Evaluate multifactor authentication, Echo/Fire TV discovery, device names and models, reliable correlation of inventory identifiers with the Custom Skill deviceId, account linking, API authorization and stability, licensing, privacy, revocation, dependencies, and zero additional cost.

Prefer official mechanisms and reuse existing integrations without giving Studio direct access to passwords or TOTP secrets. Explicitly assess the risks and applicable terms of unofficial APIs. Never infer an exact model solely from display resolution.

**Partial deliverable:** [DEV9 Feasibility Study](DEV9-FEASIBILITY-STUDY.md), 2026-12-14.

- Existing household integrations were inspected through read-only templates. AMP exposed 18 registry records; native Alexa Devices exposed 11. All ten native records with serials matched exactly one AMP record each.
- Native Alexa Devices provided richer model/generation metadata in several cases and is the preferred optional inventory provider; AMP is an optional fallback. LWA remains a separate authentication/onboarding research topic.
- Physical Fire TV Stick 4K DEV opening was confirmed by the owner. Live event correlation and direct Skill deviceId-to-serial association were not established. No automatic exact-model or screen association is claimed.
- Preserve independent Skill screen identity and use APL runtime metadata for presentation. Do not use timing, resolution or model ID alone to bind a screen to inventory.
- No new build, dependency installation or production change was reported. Additional development cost: zero. DEV9 remains open. Owner decision: authentication, login and account linking must be resolved and validated before DEV10; no separate DEV9.1 cycle.

### 4.2 DEV10 — Implement viable DEV9 findings

Only after DEV9 authentication and account linking are resolved and validated, implement technically viable, secure results before cosmetic enhancements, following the 15 proposed acceptance criteria in the [DEV9 Feasibility Study](DEV9-FEASIBILITY-STUDY.md). First verify supported, appropriately authorized programmatic access to registry metadata from Studio. Optional inventory providers must not be required for normal panel operation. Keep inventory identity separate from Skill screen identity; leave unresolved associations unbound. Do not collect Amazon credentials or store voice history.

Friendly Alexa screen names should follow this precedence:

1. User-defined Studio name.
2. Name assigned in the Alexa app, when reliably retrievable.
3. Confirmed device model.
4. Localized provisional name (e.g., Alexa Device 01).

Preserve internal identifiers, profiles, revisions, and custom names. Test collisions, renaming, persistence, non-destructive migration, and all four languages. Do not expand control permissions automatically or change production.

### 4.3 DEV11 or later — Initial opacity

Set the initial opacity of new screen profiles to **50%**, keeping the value adjustable and preserving existing saved values.

Investigate the origin of the owner's reported 70% default and distinguish opacity from transparency consistently in Studio and APL. Test creation, saving, restart, non-destructive migration, and consistency across all four display languages.

### 4.4 DEV12 or later — Background catalog

Preserve both original v0.0.29 HYBRID artworks (light and dark) unchanged. Provide up to 10 world landscapes and up to 10 solid colors, including the existing solid option, for a total of up to 22 choices.

- Independent selection and persistence per screen.
- Final images and colors subject to owner approval.
- Use only assets with verified commercial redistribution rights, zero additional cost, and attribution where required.
- Optimize assets and test contrast, readability, framing, performance, themes, persistence, screen isolation, and regressions on small screens and TVs in all four languages.

**Separate feasibility study:** personal image upload, preferably local and free of paid services. Evaluate preview, framing, reset, file formats, size limits, upload security, isolated storage, authorized HTTPS asset delivery, privacy and viewport support. Personal uploads are not automatically included in the 22-option catalog. Customer-specific corporate branding remains deferred.

### 4.5 Mandatory HA device recognition and graphical permissions

Owner-approved requirement, 2026-12-14. Implementation is scheduled for DEV11 or later; precise ordering remains to be defined without displacing approved opacity and background priorities.

- Automatically discover existing and newly integrated entities and use their registered HA areas.
- Classify devices by domain, `device_class`, `supported_features`, and other available technical metadata; do not infer capabilities from names alone.
- Select appropriate cards, icons, units, and supported controls automatically.
- Handle unknown or unavailable devices safely. Evaluate lights, switches, smart plugs, sensors, climate equipment, fans, covers, cameras, locks, media devices and robotic vacuums. Do not promise support until each category is validated.
- Provide simple graphical permission management without mandatory YAML or technical entity IDs.
- Preserve deny-by-default control policy, separate visibility from authorization, and verify revocation. Never automatically authorize sensitive devices.

These are requirements for the single complete edition, not separate paid tiers.

## 5. Quality backlog and release gates

### 5.1 Observed issues and improvements

| Item | Required follow-up |
|---|---|
| Duplicate sensor names | Remove redundant labels while preserving user-defined names |
| Singular/plural agreement | Correct localized entity counts |
| Active navigation tab | Ensure highlighting follows the selected section |
| Sensors in Devices section | Review intended classification and navigation |
| Studio preview without registered profile | Ensure localization is applied |
| HS sidebar icon | Investigate missing icon in DEV |
| APL directive headroom | Monitor the remaining 1,203-byte margin as functionality grows |
| Simulator performance | Investigate measured latency; do not attribute browser slowdowns to an unverified cause |

### 5.2 Remaining release gates

- Verify actual hardware/viewport compatibility, including display rendering and supported interaction methods. Logical profile records are not hardware certifications.
- Establish independent Home Assistant onboarding, secure secret handling, account linking, update/migration procedures, compatibility and public deployment readiness.
- Verify Alexa publication, voice locales, international regional availability, licensing, privacy/legal requirements, hosting scalability and support obligations separately.
- Preserve themes, backgrounds, opacity, favorites ordering, remote navigation, authorization and controls through localization and updates.
- Maintain Dockerfile test coverage, concurrent-locale isolation and non-destructive profile migration evidence.
- Expand accessibility, international volunteer testing and documentation languages as appropriate.
- Do not repeat approved tests without a change or technical reason. Group related operations and automated verification.

### 5.3 Scope and infrastructure safeguards

Keep the validated production installation and Skill isolated from DEV. Never restore a real household backup into the independent test VM, publish secrets, or redirect the production Skill. Use verified backups and recovery plans before deployment. No roadmap entry alone authorizes changes to production.

The Debian development host is temporary; Windows 11 migration is a separate project. Avoid host-specific development dependencies, preserve backups outside the disk to be formatted, and do not write to the Primary disk without explicit authorization.

Deferred: customer visual identity, centralized multi-installation management and specialized technical support. No paid service or public pricing commitment is adopted.

## 6. Historical development record

Historical statuses below describe the evidence available at each milestone, not the current deployment state. The DEV8.1 results in Section 3 supersede earlier Docker/Flask validation blockers for that candidate.

### 6.1 v0.0.24–v0.0.29 — Private pilot

- **v0.0.24:** Studio responsiveness, visual identity, light/dark artwork and Fire TV dashboard validated.
- **v0.0.25:** Custom monochrome HS sidebar icon validated. The pt-BR invocation `painel casa` was compiled and device-tested by the owner.
- **v0.0.26:** Initial context-scoped localization, en-US fallback and pt-BR catalog installed and owner-validated; four regression expectations corrected during build.
- **v0.0.27:** Studio-only per-screen en-US/pt-BR display localization, translated preview and persisted language validated on Studio and Fire TV 4K after fixes. Owner confirmed English output and Studio save revision 40. Cross-device isolation still required separate evidence at that stage. Preserve v0.0.26 source, backup and SQLite rows. Other locales and comprehensive regional formatting were pending. See [pilot validation](docs/releases/v0.0.27.md). No standalone public installer or consolidated exact final-source snapshot was published there.
- **v0.0.28:** Four visual languages validated on Studio, Fire TV 4K and Echo Show 8. Spanish/French category labels such as Lighting and Switch remained in English at that stage; this was a translation-coverage defect, not a failure of screen-language selection. Alexa voice locales outside pt-BR were not activated or certified at that stage. See [validation report](docs/releases/v0.0.28.md).
- **v0.0.29:** Remaining es-ES/fr-FR categories corrected and owner-validated on Studio, Fire TV 4K and Echo Show 8. Remains the production baseline.

### 6.2 v0.0.30 — Initial development candidate (not deployed at that stage)

Reconstructed privately from archived v0.0.26 source and the v0.0.27–v0.0.29 patch chain, with SHA-256 verification. Eight offline configuration-readiness tests passed. Hardcoded pilot APL asset URLs remained a portability blocker. Flask and Docker availability prevented complete integration/security testing. This was not a production release.

### 6.3 v0.0.30 DEV2 — APL asset origin isolation

Implemented configurable HTTPS APL asset origin and template substitution. Retained the historic hostname only as a compatibility fallback for existing pilot installations. 101 focused offline tests, Python compilation and ZIP integrity passed.

At that stage, Docker/security/navigation tests, Supervisor option merging on upgrade, physical Alexa validation, account linking and independent multi-home deployment were pending. Do not install this historical candidate over production.

### 6.4 v0.0.30 DEV3 — Supervisor option compatibility

Made the APL asset origin genuinely optional (`str?`, absent from default options). Missing/empty values preserve legacy pilot compatibility; invalid nonempty HTTPS origins remain rejected. Read-only readiness diagnostics flag missing origins for independent installations.

103 focused tests, including migration and URL validation, plus compilation and ZIP checks passed. Flask-dependent suites remained pending at that stage. No production files, options, database or Skill changed.

### 6.5 v0.0.30 DEV4 — Portability audit

Added read-only `services.deployment_audit` to verify the optional manifest setting, slug, JSON syntax, placeholder references and local image assets without contacting HA. Three regression tests covered successful and intentionally invalid packaging; nine APL documents and three resources audited.

126/128 discovered tests passed; one error and one failure were associated with missing Flask. Dependency download was unavailable. Compilation and ZIP checks passed. Docker and actual HA/Alexa runtime validation remained pending; the Dockerfile retained the required tests.

### 6.6 v0.0.30 DEV5 — Strict APL asset serving

Used the same image allowlist across HTTP serving, URL generation and deployment audit. Invalid selectors now return 404 rather than a misleading default-logo response.

129/131 offline tests passed; two Flask-dependent navigation tests and the complete selftest/Docker build remained outstanding at that stage. Python compilation, focused suites, ZIP integrity and audit of nine documents/three assets passed. The next gate was an isolated HAOS VM with an unrelated test configuration, Docker/dependency tests, negative HTTP checks and separate physical APL testing where possible.

### 6.7 v0.0.30 DEV6 — Dual architecture support

Confirmed isolated HA-Dev running HAOS 18.4, Core 2026.12.2 and Supervisor 2026.12.2 on amd64. The SSH app did not expose the local source directory; use the Supervisor-supported `local_apps` Samba share for deployment.

Added amd64 without removing aarch64, retaining the Python 3.13 slim base. Added a dual-architecture packaging assertion and test. Compilation, five focused audit tests, audit of nine APL documents/three resources and ZIP integrity passed. Docker, Flask and runtime checks were pending at that historical stage.

### 6.8 v0.0.30 DEV8 — Independent Alexa communication

Authenticated Amazon request returned HTTP 200; screen registration and Hub Landscape Medium APL simulator rendering succeeded after the exclusive DEV CORS rule was applied. Fifteen external checks and four CORS checks passed. The subsequent code audit identified control allowlist replacement and external CORS dependency, leading to DEV8.1. See Section 3 for the corrective release and its validation.

### 6.9 Historical private package archive

All packages below were archived privately in the owner's HYBRID Studio Google Drive folder and checked against Drive SHA-256 metadata. They are historical development candidates, not production installers.

| Package | SHA-256 |
|---|---|
| `HYBRID_Studio_v0.0.30_DEV2.zip` | `33c0ed33cb1fafc5225b610b2bfca6d6e717d38afe9f00f3173317c25549a004` |
| `HYBRID_Studio_v0.0.30_DEV3.zip` | `c3ad4b3a59cd16549f91360eca08a151d6cc0c213e849fbad57f56567e62f220` |
| `HYBRID_Studio_v0.0.30_DEV4.zip` | `835b5917f80501c9001f5abbf1b9b62088d99a573360436ebeaa6df37bc2ddba` |
| `HYBRID_Studio_v0.0.30_DEV5.zip` | `94374a6bf106d7d87b8d70a8ded10c3db1bff295cbaac7c08d5212431880052a` |
| `HYBRID_Studio_v0.0.30_DEV6.zip` | `aadca2df1279d38c44c21195a941fb20a858a20f0ace19366c8eb9200d5792e7` |

The current DEV8.1 archive is recorded in Section 3.3. Previous roadmap revisions remain available in Git history.
