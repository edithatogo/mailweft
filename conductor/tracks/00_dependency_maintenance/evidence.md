# Track 00_dependency_maintenance — reconciled evidence

Canonical acceptance declarations: `../../task-manifest.json`. Current CI must pass before merge.
Earlier checkpoints remain in Git history; initial NOT_STARTED assertions are not current status.

## T00b.01 — in_progress

Canonical configuration was admitted through PR1 at cc1ed954ea688a63cb564a37bdba8b12602ff414 after all three exact-head planning/privacy checks passed on 0f30e004bfdde3d583e699d9e07c8b4d24c3d291; the receiving tree is identical. This follow-up enables detection of the two existing pre-commit repositories with both automerge flags false. All hook pins and application, dependency, workflow and original task bytes are retained.

Artifacts: `renovate.json`, `conductor/tracks/00_dependency_maintenance/spec.md`, `conductor/tracks/00_dependency_maintenance/validation.json`, `scripts/test_conductor_protocol.py`
Verification: `python3 scripts/conductor_doctor.py --sync`; `python3 scripts/conductor_doctor.py --check`; `python3 scripts/validate_scaffold.py`; `python3 -m unittest discover -s scripts -p test_*.py`; `python3 scripts/validate_contract_examples.py`; `renovate-config-validator --strict renovate.json`; `git diff --check`
Evidence: conductor/tracks/00_dependency_maintenance/validation.json; https://github.com/edithatogo/mailweft/actions/runs/49379608263/job/151974353987; https://github.com/edithatogo/mailweft/actions/runs/49946209706/job/153946461839; https://github.com/edithatogo/mailweft/actions/runs/49946209705/job/153946461784; https://api.github.com/repos/edithatogo/repository-standards/git/blobs/bf8b44c0847fa103010daa72654b691537ebd19f
Remaining: Qualify this hook-manager configuration through its own local and fresh native planning/privacy gates; then observe a successful hosted Renovate run with all appropriate extraction, including both hooks. No actual hook update, Rust/Rust4PM/runtime acceptance or release is claimed. Existing dependency-security and quick-xml release holds remain open. Dependabot and PR30/31 remain until separate replacement coverage and individual dispositions are qualified.

## T00b.02 — in_progress

PR34 received the reviewed hook manager at 51aeae3a6d4dd4aed0c812c25bd99de4f034dc57 after all three native checks passed. The post-receiving dashboard observes both hooks, but four bare-SHA checkout occurrences are still absent. This candidate preserves existing Dependabot PR30 checkout 7.0.1 and PR31 harden-runner 2.24.0 through a normal combined receiving history, with verified same-SHA checkout version hints. No application source, crate, lock, hook, scanner or workflow gate changes.

Artifacts: `conductor/tracks/00_dependency_maintenance/spec.md`, `conductor/tracks/00_dependency_maintenance/validation.json`
Verification: `python3 scripts/conductor_doctor.py --sync`; `python3 scripts/conductor_doctor.py --check`; `python3 scripts/validate_scaffold.py`; `python3 -m unittest discover -s scripts -p test_*.py`; `python3 scripts/validate_contract_examples.py`; `renovate-config-validator --strict renovate.json`; `git diff --check`
Evidence: conductor/tracks/00_dependency_maintenance/validation.json; https://github.com/edithatogo/mailweft/pull/30; https://github.com/edithatogo/mailweft/pull/31; https://api.github.com/repos/edithatogo/repository-standards/git/blobs/41fb6a80bb47e725f3fd140f6996fdc8ac2e4197
Remaining: Run the recorded local planning/configuration checks and all fresh native planning/privacy/core/platform gates on the combined source; verify receiving identity and both original proposals individually. Observe all ten automatic Action occurrences plus the explicit manual privacy exception. Dependabot remains configured; existing quick-xml/security-release and application acceptance remain separate.
