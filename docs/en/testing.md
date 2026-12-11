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

## Proposed v0.0.27 coverage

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
