<!-- repo-label: meta-tooling -->
<!-- repo-class: ecosystem-rust-and-supersociety-conformance-auditor -->
<!-- repo-status: scaffold -->
<!-- repo-tier: meta -->
<!-- repo-doctrine-version: avp-2 -->
<!-- repo-target-stack-scope: linux-x86_64 -->

# PlausiDen-Oxidizer

> Audits every PlausiDen repo to prove it's Rust-first, uses the
> supersociety stack, and pulls the absolute-best-of-tomorrow tech
> for every layer it touches. Tells you what to swap, what to harden,
> what's already correct.

If a repo is in the PlausiDen ecosystem and isn't running through
Oxidizer in CI, it isn't really in the ecosystem.

See [`docs/OXIDIZER_VISION.md`](docs/OXIDIZER_VISION.md) for the
full vision.

## Status

`scaffold` — directory exists, vision doc landed 2026-05-14. No
crates yet. Sprint 1 builds the first three checks (`check_rust`,
`check_avp_annotations`, `check_workspace_lints`).

## License

AGPL-3.0-or-later (matches the rest of the PlausiDen ecosystem).
