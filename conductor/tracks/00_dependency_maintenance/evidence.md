# Track 00_dependency_maintenance — reconciled evidence

Canonical acceptance declarations: `../../task-manifest.json`. Current CI must pass before merge.
Earlier checkpoints remain in Git history; initial NOT_STARTED assertions are not current status.

## T00b.01 — blocked

Canonical Renovate configuration and its independent maintenance context are prepared. The existing isolated Conductor regression fixture now copies the new declared configuration file; all existing positive and rejection assertions remain unchanged. Source and planning checks are recorded separately from receiving acceptance.

Artifacts: `renovate.json`, `conductor/tracks/00_dependency_maintenance/spec.md`, `conductor/tracks/00_dependency_maintenance/validation.json`, `scripts/test_conductor_protocol.py`
Verification: `python3 scripts/conductor_doctor.py --sync`; `python3 scripts/conductor_doctor.py --check`; `python3 scripts/validate_scaffold.py`; `python3 -m unittest discover -s scripts -p test_*.py`; `python3 scripts/validate_contract_examples.py`; `renovate-config-validator --strict renovate.json`; `git diff --check`
Evidence: conductor/tracks/00_dependency_maintenance/validation.json; https://github.com/edithatogo/mailweft/actions/runs/49379608263/job/151974353987
Remaining: Exact-head hosted gates and required locked Rust/Rust4PM/runtime-output checks are unverified for this continuation. Existing release-security scans and the quick-xml guard fail on main; no dependency, security gate or other task status is changed. Dependabot remains active until separate replacement evidence is qualified.
