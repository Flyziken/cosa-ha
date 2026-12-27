# AGENTS.md - cosa-ha

Cosa V2: an unofficial, read-only-by-default Home Assistant custom integration for Cosa
thermostats (cloud API). Domain `cosa_v2`; can coexist with the existing Cosa integration.
Not for safety-critical heating. Apache-2.0.

## Setup and test

Python >= 3.13.2, < 3.15 (Home Assistant test pin needs < 3.14). Uses `uv` (`uv.lock`).

```bash
uv sync --group ha-test
uv run --group ha-test pytest -q             # tests/ (testpaths in pyproject.toml)
uv run --group ha-test --group replay pytest replay_tests -q
```

CI (`.github/workflows/ci.yml`) instead pip-installs `homeassistant`, `pytest` and
`iot-fixturekit==0.1.0a9` and runs `python -m pytest -q`, `python -m pytest replay_tests -q`
and `python -m unittest discover -s scenario_tests`. These commands were read from the repo,
not run for this file (they install Home Assistant).

## Layout

- `custom_components/cosa_v2/` - the integration: `api.py` (cloud client),
  `coordinator.py`, `climate.py`, `sensor.py`, `config_flow.py`, `control_*.py`,
  `preview_service.py`, `window_guard.py`, `manifest.json`, `strings.json`, `translations/`.
- `tests/` - pytest suite with synthetic `fixtures/` and `fixture_sources/`.
- `replay_tests/` - VCR replay tests and `REPLAY_CONTRACT.md`.
- `scenario_tests/` - FixtureKit scenario preview tests.

## Conventions

- Test with synthetic inputs only; fixtures are generated with IoT FixtureKit.
- Never commit real account data, tokens, diagnostics, `.storage/` or `secrets.yaml`
  (all git-ignored). Write/control features stay opt-in; default is read-only.
- Keep `manifest.json`, `strings.json` and `translations/` in sync when adding options.

## Hard rules

- Never commit secrets, tokens, credentials or `.env` files.
- Never push to `main`; never force-push; never merge your own PR.
- Work on a branch named `card/<id>` and open the pull request as a **draft**.
- Do not delete or rewrite history; keep changes scoped to the card.
