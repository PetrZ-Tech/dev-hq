# Changelog

## Unreleased — CI and maintenance

- Added cross-platform GitHub Actions CI for Ubuntu and Windows on Python 3.11, 3.12 and 3.13.
- CI compiles Python sources, runs the standard-library `unittest` suite and checks the public release audit.
- Standardized the documented test command on `unittest`; no third-party test runner is required.
- Normalized the configured projects root before path-containment checks, fixing Windows temporary-path resolution in lifecycle tests.

## Unreleased — Public Edition

- Created a clean public distribution with no previous private Git history.
- Replaced machine/account/project-specific state with `.example` templates.
- Added portable `DEV_HQ_PROJECTS_ROOT` configuration with `~/Projects` fallback.
- Made external tool health checks optional.
- Added generic model/resource routing instead of account-specific model names.
- Added `scripts/start-hq.ps1` for local Watchdog startup.
- Added `scripts/public_release_audit.py` for pre-publication secret/privacy checks.
- Added public security guidance and generic Project Sources.

## GitHub packaging

- Reworked the README around the concrete failure modes Dev HQ solves.
- Added an embedded Mermaid architecture diagram and 5-minute Quick Start.
- Added a real cropped Watchdog UI screenshot with browser/personal UI excluded.
- Added a reproducible ChatGPT Plus without Codex demo walkthrough and evidence checklist.
