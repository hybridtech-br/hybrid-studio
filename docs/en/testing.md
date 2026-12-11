# Testing, build and release verification

## Current source test entrypoints

The v0.0.26 Dockerfile includes:

```bash
python -m services.selftest
python -m services.test_homeassistant
python -m services.test_apl
python -m services.test_discovery
python -m services.test_navigation
python -m services.test_control
```

These commands run in the built image after dependencies are installed. An error in any module must fail the image build; don't bypass or delete tests to conceal failures.

## Known v0.0.26 incident

The first internationalization build failed **four assertions** in `services/selftest.py`: tests 34, 35, 37 and 46 expected Portuguese messages while application responses had switched to English. The assertions were updated against the intended English fallback; the subsequent image build succeeded and the owner reported full pilot functionality.

This was a real integration failure. When adding further languages, update assertions **and** add tests for both en-US and pt-BR instead of merely changing expected strings.

## v0.0.27 pilot evidence and remaining public-release tests

The owner confirmed the Studio translation, a successful profile save at **revision 40**, and the chosen language on **Fire TV Stick 4K** after the final fix. The first 0.0.27 attempts had preview/profile mismatch and then a **HTTP 400 on `POST /studio/save`**; these were corrected in the installed private pilot. See the [validation record](../releases/v0.0.27.md).

The following are **remaining test requirements** before public or multi-home release, not claims that the latest installed build has passed all of them:

- Schema migration does not delete profiles, reorder favorites or lose revision history.
- Save rejects malformed or unsupported locale values.
- Per-display locale is stable after restarts and simultaneous Alexa requests.
- Studio preview matches generated APL for each language, theme and grid.
- Missing catalog keys, plural/number/unit formatting, user-defined names and text wrapping.
- Existing light/switch controls remain authorized, single-execution and confirmed.
- Alexa signature/certificate/time/user/replay validation unchanged.
- Regression for navigation, remote focus, 30-second issue, APL directive size limits and mobile-responsive Studio.
- Build six existing suites plus the new locale-focused tests **as one aggregated build check**.
- Actual device smoke tests only after automated checks pass.

## Deployment caution

A successful unit suite is not identical to physical Alexa hardware certification. Document both separately. Never claim CI/test coverage executed without logs or reproducible evidence.
