# Evidence bundle checkpoint

This unpublished workspace member keeps the earlier evidence bundle contract
executable. The converter emits observed messages, a receipt and an OCEL log.
The public CLI and the source-observation model remain in `crates/`.

The four converter modules and their MIME and chronology tests came from PR #3.
The library entry point and CLI use the matching version from commit
`520d54595` with the current workspace dependencies. The synthetic schema check
exercises this binary because it produces the evidence bundle that the two
version-one schemas describe.

Run `cargo test --workspace --locked --all-targets` and then
`python3 scripts/check_runtime_schema.py` from the repository root.
