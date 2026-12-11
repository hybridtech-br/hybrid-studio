# Alexa and APL

## Pilot behavior

The owner validated the spoken Brazilian Portuguese opening phrase:

> **Alexa, abrir painel casa.**

The Skill invocation name is **`painel casa`** for pt-BR. This was changed in the Amazon developer console and reportedly operated correctly. It is **not** a guarantee of availability in all Alexa regions or for other users.

The Skill's custom intents include overview/dashboard, refresh, rooms, devices and sensors. The APL layout supports TV remote navigation and Echo Show touch input on compatible displays. The dashboard supports control of eligible HA `light` and `switch` entities.

## Authentication flow

`/alexa` receives signed JSON from Alexa. The source validates the certificate URL/chain, cryptographic signature, request timestamp, matching Skill ID, user allowlist and replay protection. It then handles navigation, discovery, screen registration and optional HA control.

Do not call `/alexa` from an unauthenticated browser and expect normal APL content. The app is not an unrestricted HTTP dashboard.

## Language is not just a translation

Alexa voice interaction models are separate from display localization. To launch a Skill in another supported region, the developer must add the locale's invocation name, intents/sample utterances and complete the Amazon-side validation and distribution steps.

**Proposals only**, not approved invocations: English “home dashboard”, Spanish “panel hogar”, French “tableau maison”, etc. Do not present them as functional today.

## Display compatibility

- Pilot owner confirmed Fire TV Stick 4K and Echo Show 8 functionality.
- Another Fire TV HD was in testing scope, but equivalent full validation is not established here.
- Session/navigation behavior is constrained by Alexa's supported APL and device/runtime policies; it should not be advertised as a persistent custom TV application independent of Alexa.
- Public Alexa Skill publication/certification remains future work.

## Privacy and certification

The bilingual [privacy-policy review drafts](../privacy/README.md) document confirmed and unresolved data flows. **Do not use the drafts as approved policy URLs** or submit the Skill for certification until the responsible entity, privacy contact, deletion/retention handling and reviewer access have been confirmed.

## Preparing additional languages

The v0.0.27 Studio language selector is **visual only**. International voice interaction models must be configured, built and tested separately in the Amazon developer console. Drafts, the locale matrix and validation checklist are in [alexa/](../../alexa/README.md). No additional Alexa locale has been compiled or activated by these documents.
