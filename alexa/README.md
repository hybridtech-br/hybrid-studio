# Alexa internationalization / Internacionalização Alexa

**Status: planning and draft interaction models only.** The existing validated Portuguese invocation is `painel casa` (“Alexa, abrir painel casa”). The Studio **v0.0.28** locale selector already controls **en-US, pt-BR, es-ES and fr-FR visual dashboard languages**, but does **not** change a device's spoken Alexa language.

**Estado: planejamento e modelos de voz em rascunho.** O comando pt-BR validado é “Alexa, abrir painel casa”. O Studio v0.0.28 permite quatro idiomas **visuais** na tela, não o reconhecimento de voz da Alexa.

## Draft model files / Arquivos em preparação

| File | Locale | Draft invocation name | State |
|---|---|---|---|
| [en-US.draft.json](interaction-models/en-US.draft.json) | en-US | `home dashboard` | Draft — not built/tested in Amazon console |
| [es-ES.draft.json](interaction-models/es-ES.draft.json) | es-ES | `panel hogar` | Draft — native-speaker review and Amazon validation pending |
| [fr-FR.draft.json](interaction-models/fr-FR.draft.json) | fr-FR | `tableau maison` | Draft — native-speaker review and Amazon validation pending |

The JSON drafts reuse the **10 intent names** from the historical Portuguese interaction model: `ShowDashboardIntent`, `RefreshDashboardIntent`, `ShowRoomsIntent`, `ShowDevicesIntent`, `ShowSensorsIntent`, `ShowCamerasIntent`, `AMAZON.CancelIntent`, `AMAZON.HelpIntent`, `AMAZON.StopIntent`, `AMAZON.NavigateHomeIntent`.

**Caution:** retaining an intent name does not prove the backend implements every action on every device. Camera display, in particular, must not be advertised as a working feature without independent verification. No live Skill, locale or endpoint was changed when these drafts were committed.

## Supported Alexa custom Skill locale candidates

The Amazon Skill manifest reference lists these locale codes (verify support for the actual use case in the Developer Console before enabling):

| Family | Locale codes | Implementation priority |
|---|---|---|
| English | `en-US`, `en-GB`, `en-CA`, `en-AU`, `en-IN` | First international pilot |
| Portuguese | `pt-BR` | Existing Brazilian pilot |
| Spanish | `es-ES`, `es-MX`, `es-US` | After English |
| French | `fr-FR`, `fr-CA` | After English |
| German | `de-DE` | Later |
| Italian | `it-IT` | Later |
| Dutch | `nl-NL` | Later |
| Japanese | `ja-JP` | Later |
| Hindi | `hi-IN` | Later |
| Arabic | `ar-SA` | Later |

Regional variants might need different expressions or cloned models. **A supported locale does not guarantee certification or a unique, acceptable invocation name.**

## Procedure to enable an additional locale (not yet executed)

1. Confirm Alexa locale availability for the intended device/market.
2. Review the invocation phrase with local speakers; check whether it conflicts with native Alexa commands and meets Amazon's naming rules.
3. Duplicate the current **production** interaction model or import a **reviewed draft** in a separate locale; preserve the existing pt-BR model and working `painel casa` invocation.
4. Align custom intents, sample utterances and any backend responses with the locale; verify the server uses `request.locale` only for voice response policy and **the saved Studio screen profile** for visual APL presentation.
5. Confirm HTTPS Alexa endpoint, secure request validation, account authorization, region configuration and any store details for that locale. Do not share private tokens/IDs in GitHub.
6. Build and evaluate the locale's interaction model in Amazon Developer Console. Correct naming/utterance warnings before any real device tests.
7. Test launch, navigation, APL and authorization on real devices with a matching Alexa language. Repeat no more tests than necessary, but retain security regressions.
8. Record device/locale results, accessibility issues and any failures. Only then mark that locale validated; public distribution requires independent certification/review.

## Why the files are drafts

Alexa's invocation names and utterances are locale-sensitive, and the custom skill's backend must handle the selected locale. These JSON files have been structurally checked, but **have not been built, certified or activated** with Amazon. Do not import them into the existing production pt-BR model as a replacement.

## Official references / Fontes oficiais

- [Develop Skills in Multiple Languages](https://developer.amazon.com/en-US/docs/alexa/custom-skills/develop-skills-in-multiple-languages.html)
- [Choose the Invocation Name](https://developer.amazon.com/en-US/docs/alexa/custom-skills/choose-the-invocation-name-for-a-custom-skill.html)
- [Interaction Model Schema](https://developer.amazon.com/en-US/docs/alexa/smapi/interaction-model-schema.html)
- [Create the Interaction Model](https://developer.amazon.com/en-US/docs/alexa/custom-skills/create-the-interaction-model-for-your-skill.html)
- [Skill Manifest Schema — supported locales](https://developer.amazon.com/en-US/docs/alexa/smapi/skill-manifest.html)
