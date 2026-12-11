# Troubleshooting — pilot

## Alexa launch fails

- Check the Skill is built for the correct Alexa account and locale.
- Verify the currently validated Portuguese invocation is **“Alexa, abrir painel casa”**.
- Inspect the app/Supervisor logs for authentication rejection type, **without sharing certificates, tokens or user IDs**.
- Ensure the private HTTPS `/alexa` endpoint is reachable and routes only to the intended app.
- Do not weaken Skill ID or request-signature verification to make a simulator request pass.

## App image fails to build

- Read the first **specific** failing test and Docker build stage in Supervisor logs.
- v0.0.26 historically failed four language expectation assertions; changing application messages requires updating tests and adding multilingual coverage.
- Do not reinstall HA, delete SQLite data or skip build tests to address an assertion failure.

## Studio absent from sidebar

- Confirm the HA app is started and ingress enabled; admin panel visibility is restricted.
- The custom icon may depend on a frontend module URL; confirm the static JS is accessible and the browser has refreshed.
- Distinguish icon rendering from app availability: an icon problem is not evidence of API failure.

## Screen not listed in Studio

- Open the Alexa Skill on that display to trigger screen registration.
- Refresh Studio. Registration requires Alexa request/device context and APL support.
- Do not manually invent raw Alexa device IDs in public files.

## Cards or values unavailable

- Check entity availability, HA permissions, allowed domains and excluded entities.
- In the current app, read-only sensor states and light/switch controls have different eligibility.
- Studio favorites are presentation settings, not device enrollment or authorization overrides.

## Screen language is not reflected on TV

- Check that you selected the intended device's screen in Studio and pressed **Save** after changing **Screen language**.
- A translated preview alone does not confirm persistence. Look for a successful **Configuration saved. Revision ...** message.
- A `Save failed: 400` seen on an early v0.0.27 patch was caused by translated theme/background labels replacing internal stored enum values. Apply the **validated final save fix**, preserving existing SQLite data. Do not edit DB enum values manually.
- Confirm the TV opens or refreshes the same registered screen profile; a different device may have a separate locale.

## Change not showing on TV

- Check Studio save status/revision and selected display profile.
- Relaunch/refresh the Skill using supported navigation; APL/device caching can delay updates.
- Do not overwrite all screen profiles or clear the DB as a shortcut.
