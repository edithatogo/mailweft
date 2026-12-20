# Foundation, legal/source gates and Rust workspace — executable task plan

Generated from the canonical task manifest; edit that manifest, then run `python3 scripts/conductor_doctor.py --sync`.
A partial task is not unimplemented and not complete. Evidence and remaining acceptance work are explicit.

- [x] Task: **T00.01 — Inventory dependency licences and record SPDX + exact pinned candidate versions**

  - Lane: `core`; dependencies: none.
  - Requirements: R10, R12, R13, R15.
  - Allowed paths: `docs/DEPENDENCIES.md`, `docs/dependency-inventory.json`.
  - Action: Acceptance recorded. Do not repeat implementation; protect it with the listed regressions.
  - Acceptance: Validate upstream source licences; no unlicensed code copied. Run targeted `cargo test` and `cargo fmt --check` once Cargo exists; until then verify document syntax and mark runtime checks BLOCKED.
  - Verification: `cargo test --locked --workspace --all-targets --no-fail-fast; cargo fmt --all -- --check; python3 scripts/conductor_doctor.py --check`.
  - Evidence: `conductor/tracks/00_foundation/evidence.md`.
  - Implemented: Resolved direct dependencies and declared SPDX/source licence file hashes inventoried from locked Cargo metadata.
  - Remaining: Transitive vulnerabilities and wider candidate evaluation are separate tasks.

- [ ] Task: **T00.02 — Verify CMU, EDRM and Berti raw/reference rights and write acquisition policy**

  - Lane: `corpus`; dependencies: T00.01.
  - Requirements: R10, R12, R13, R15.
  - Allowed paths: `docs/DATASETS.md`.
  - Action: Write or modify the named capability; first create a narrowly scoped synthetic test or document assertion, then implement the minimal change.
  - Acceptance: Separate rights status and permitted uses, no download. Run targeted `cargo test` and `cargo fmt --check` once Cargo exists; until then verify document syntax and mark runtime checks BLOCKED.
  - Verification: `Run targeted cargo test + cargo fmt when rust workspace and toolchain exist; for docs only run scripts/validate_scaffold.py; missing prerequisites => blocked`.
  - Evidence: `conductor/tracks/00_foundation/evidence.md`.

- [x] Task: **T00.03 — Record repository boundaries and source asset exclusions**

  - Lane: `core`; dependencies: T00.01.
  - Requirements: R10, R12, R13, R15.
  - Allowed paths: `.gitignore`, `AGENTS.md`.
  - Action: Acceptance recorded. Do not repeat implementation; protect it with the listed regressions.
  - Acceptance: No real-data files trackable by default. Run targeted `cargo test` and `cargo fmt --check` once Cargo exists; until then verify document syntax and mark runtime checks BLOCKED.
  - Verification: `cargo test --locked --workspace --all-targets --no-fail-fast; cargo fmt --all -- --check; python3 scripts/conductor_doctor.py --check`.
  - Evidence: `conductor/tracks/00_foundation/evidence.md`.
  - Implemented: Source/capture/FOI boundaries and private-data exclusions are recorded; representative ignore rules are checked.
  - Remaining: Ignore rules are not a data-loss prevention classifier; deliberately staged material still needs review.

- [x] Task: **T00.04 — Maintain the minimal mailweft-core and CLI Rust workspace**

  - Lane: `core`; dependencies: T00.01, T00.03.
  - Requirements: R10, R12, R13, R15.
  - Allowed paths: `Cargo.toml`, `crates/*`, `crates/mailweft-cli/Cargo.toml`, `crates/mailweft-core/Cargo.toml`.
  - Action: Acceptance recorded. Do not repeat implementation; protect it with the listed regressions.
  - Acceptance: Locked cargo metadata and workspace tests pass for the two existing generic Rust packages; no duplicate proposed crate.
  - Verification: `cargo test --locked --workspace --all-targets --no-fail-fast; cargo fmt --all -- --check; python3 scripts/conductor_doctor.py --check`.
  - Evidence: `conductor/tracks/00_foundation/evidence.md`.
  - Implemented: The two-package Rust workspace exists and builds; no duplicate proposed crate is required.
  - Remaining: Keep the existing mailweft-core/CLI names; do not recreate the original email-ocel scaffold.

- [x] Task: **T00.05 — Add rust-toolchain pin and deterministic dependency lock**

  - Lane: `core`; dependencies: T00.04.
  - Requirements: R10, R12, R13, R15.
  - Allowed paths: `Cargo.lock`, `rust-toolchain.toml`.
  - Action: Acceptance recorded. Do not repeat implementation; protect it with the listed regressions.
  - Acceptance: Locked build reproducible on chosen toolchain. Run targeted `cargo test` and `cargo fmt --check` once Cargo exists; until then verify document syntax and mark runtime checks BLOCKED.
  - Verification: `cargo test --locked --workspace --all-targets --no-fail-fast; cargo fmt --all -- --check; python3 scripts/conductor_doctor.py --check`.
  - Evidence: `conductor/tracks/00_foundation/evidence.md`.
  - Implemented: Tested Rust 1.99.1 toolchain and dependency resolution are pinned.
  - Remaining: Future upgrades require an explicit qualification change.

- [~] Task: **T00.06 — Add CI synthetic lint/test/contract and dependency security scans**

  - Lane: `core`; dependencies: T00.05.
  - Requirements: R10, R12, R13, R15, R11.
  - Allowed paths: `.github/workflows/ci.yml`, `.github/workflows/planning-checks.yml`, `.github/workflows/rust-core.yml`, `.github/workflows/fuzz.yml`, `fuzz/**`, `crates/mailweft-core/tests/fuzz_regressions.rs`, `crates/mailweft-core/tests/support/fuzz_contract.rs`.
  - Action: Resume from the recorded implementation; implement only remaining acceptance, with a failing regression first.
  - Acceptance: CI requires no real mailbox/corpus data. Run targeted `cargo test` and `cargo fmt --check` once Cargo exists; until then verify document syntax and mark runtime checks BLOCKED.
  - Verification: `cargo test --locked --workspace --all-targets --no-fail-fast; cargo fmt --all -- --check; python3 scripts/conductor_doctor.py --check`.
  - Evidence: `conductor/tracks/00_foundation/evidence.md`.
  - Implemented: Read-only synthetic Rust, contracts, planning and Conductor checks run in CI. User-approved synthetic boundary fuzzing adds shared native invariants, an isolated pinned libFuzzer target, and bounded PR/weekly execution.
  - Remaining: Dedicated dependency advisory/security scanning, hosted CI on the final fuzz commit and wider resource/release qualification remain open.

- [x] Task: **T00.07 — Verify Conductor submodule and project context integrity**

  - Lane: `core`; dependencies: T00.04, T00.05.
  - Requirements: R10, R12, R13, R15.
  - Allowed paths: `GEMINI.md`, `docs/CONDUCTOR-SETUP.md`, `scripts/check_conductor.sh`, `scripts/conductor_doctor.py`.
  - Action: Acceptance recorded. Do not repeat implementation; protect it with the listed regressions.
  - Acceptance: Conductor doctor validates real pinned checkout, command TOMLs, all track artifacts and synchronized status; no user-host installation claim.
  - Verification: `cargo test --locked --workspace --all-targets --no-fail-fast; cargo fmt --all -- --check; python3 scripts/conductor_doctor.py --check`.
  - Evidence: `conductor/tracks/00_foundation/evidence.md`.
  - Implemented: Pinned gitlink, actual checkout, upstream command manifests and generated project/track context are checked.
  - Remaining: Host extension registration on the user computer is explicitly unverified, not a repository prerequisite.

- [~] Task: **T00.08 — Adopt the immutable read-only merge-conflict observer**

  - Lane: `core`; dependencies: T00.07.
  - Requirements: R10, R12, R15, R47.
  - Allowed paths: `.github/workflows/merge-conflict-reconcile.yml`, `conductor/tracks/00_foundation/merge-conflict-detector-adoption-20261202.md`, `conductor/task-manifest.json`, `conductor/index.md`, `conductor/setup_state.json`, `conductor/tracks/00_foundation/metadata.json`, `conductor/tracks/00_foundation/plan.md`, `conductor/tracks/00_foundation/evidence.md`, `docs/EXECUTION-ORDER.md`.
  - Action: Integrate the scoped observer and this task registration through the existing shared-manifest owners. Preserve all other task rows and statuses; do not close T00.06 or broaden its workflow scope. Run the exact immutable-source and native gates, then record current evidence before acceptance.
  - Acceptance: Only the P8 reviewed source-only caller is added; explicit read-only permissions, no caller-code checkout or inherited secrets, bounded shared timeout and self-event guard are verified. Generated Conductor context agrees with the manifest. Existing locked Rust, independent import, actual-output schema, formatting, Clippy and exact-head hosted gates must pass before acceptance; absence is BLOCKED, never passed.
  - Verification: `python3 scripts/validate_scaffold.py; python3 scripts/conductor_doctor.py --check; python3 -m unittest discover -s scripts -p "test_conductor_*.py"; actionlint .github/workflows/merge-conflict-reconcile.yml; zizmor --offline --persona pedantic --format plain .github/workflows/merge-conflict-reconcile.yml; cargo test --locked --workspace --all-targets --no-fail-fast; cargo fmt --all -- --check; cargo clippy --locked --workspace --all-targets --all-features -- -D warnings`.
  - Evidence: `conductor/tracks/00_foundation/evidence.md`.
  - Implemented: Prepared the additive immutable observer and exact T00.08 registration in a separate proposal worktree. This is a shared change for the existing canonical-manifest integration owners; no existing task was reclassified.
  - Remaining: Not accepted: reconcile this shared registration with PR26/draft PR3; Rust 1.99.1 and Cargo are unavailable locally, so the unchanged locked Rust/import/actual-output/format/Clippy gates and final exact-head hosted checks remain unverified. Observe receiving-branch execution before claiming deployment. No source rights, mailbox, model or FOI integration authority is added.
