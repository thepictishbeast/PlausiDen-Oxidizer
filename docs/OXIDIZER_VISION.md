# PlausiDen-Oxidizer — vision document

> "If PlausiDen-Oxidizer was already built and did everything we
> wanted, what would this doc say?"

This is that doc. **[shipped]** works today. **[in-flight]** is
mid-build. **[queued]** has a task ID. **[concept]** has been
implied or requested and a developer should design it.

---

## 1. What PlausiDen-Oxidizer IS

**Ecosystem-wide Rust-and-supersociety conformance auditor.**
Walks every PlausiDen repo and proves, mechanically:

1. **Everything is Rust** (or there's an explicit, signed
   `SHIP-DECISION` annotation explaining why a non-Rust file
   exists).
2. **The supersociety stack is in use** at every layer that
   matters: memory-safe language, capability boundaries, typed
   contracts, atomic writes, signed audit chains, constant-time
   crypto, no `unwrap`/`expect` in lib code.
3. **The absolute-best-of-tomorrow tech** is being pulled for
   every concern: post-quantum primitives where applicable,
   formally-verified crates where they exist, fuzzed parsers,
   property-tested public surfaces, mutation-tested hot paths,
   reproducible builds.

Output: a typed JSON `ConformanceReport` per repo + an aggregate
`EcosystemReport` across all repos. Findings are severity-laddered
(`info`/`warn`/`strict`/`block`). Strict findings refuse a release
tag. Block findings refuse a merge.

Operationally (when built): a Rust workspace.

| Crate (planned) | Role |
|---|---|
| `oxidizer-core`        | `Check` trait, `Finding`, `Severity`, `RepoCtx`, `EcosystemCtx` (no I/O, pure types) |
| `oxidizer-checks`      | One module per check (rust-purity, avp-annotation density, workspace-lint conformance, dep-vintage, unsafe-block proof, geiger budget, …) |
| `oxidizer-cli`         | Binary entry point: `oxidize <repo>`, `oxidize ecosystem`, `oxidize fix --dry-run` |
| `oxidizer-report`      | JSON + terminal renderers; same shape as Forge's `forge-report` so reports flow downstream |
| `oxidizer-fixers`      | Auto-fix engine for unambiguous findings (rename `unwrap()` to `?` where feasible, add a missing `#[forbid(unsafe_code)]`, …) |
| `oxidizer-watch`       | inotify-driven re-run on save (paired with Loom's edit-serve) |

PlausiDen-Oxidizer is **not**:

- A general Rust linter (clippy + cargo-deny + cargo-geiger
  cover that — Oxidizer wraps and orchestrates them, plus
  enforces PlausiDen-specific doctrine on top)
- A vulnerability scanner (cargo-audit + RustSec advisory DB
  cover that — Oxidizer wraps them)
- A test runner (cargo + cargo-mutants + cargo-fuzz cover that
  — Oxidizer wraps them)
- A code formatter (rustfmt covers that — Oxidizer enforces it
  ran)
- A replacement for any of the above; Oxidizer is the
  orchestrator that makes ecosystem-level conformance visible
  in one report

PlausiDen-Oxidizer's contract: feed it a path to a PlausiDen
repo (or the workspace root above all of them), get back a
typed JSON report listing every divergence from
Rust-first/supersociety/AVP-2 doctrine, severity-laddered with
auto-fix proposals where unambiguous.

## The meta-mission: making AI-built UI reliable

Every PlausiDen tool — Loom, CMS, Forge, Crawler, Annotator,
Oxidizer — exists for one common reason: **AI agents building
GUI / frontend / UX work need a reliability substrate that
humans don't.**

Oxidizer's specific contribution: **mechanically enforcing the
doctrine that protects every other tool.** An AI agent can
edit any of the PlausiDen repos. Without Oxidizer, an agent
might accidentally introduce:

- An `unwrap()` in lib code (panic surface).
- A new dep that uses `unsafe` without a SAFETY annotation.
- A non-Rust file (TS/Python/bash) creeping in.
- A skipped AVP-PASS-N annotation on a substantive change.
- A workspace-lint that got silenced for convenience.
- A dep version stuck on an outdated rev that has a CVE.

Without an enforcing gate, these accumulate. With Oxidizer
running on every commit + every release-tag attempt, the
doctrine becomes mechanically inviolable. The gate is the
substrate that makes agentic development across the ecosystem
safe.

## 2. The supersociety stack PlausiDen-Oxidizer uses

Oxidizer eats its own dogfood — every check it enforces, it
itself passes:

- **Rust everywhere, no `unsafe_code`** (`#![forbid(unsafe_code)]`
  in every crate).
- **No `unwrap`/`expect` in lib code** (workspace-lint
  enforced).
- **Typed `Check` trait** — implementations are ZST + pure
  function over `RepoCtx`. No mutable scratch state, no global
  cache.
- **ADT findings** — `Finding` is an enum with exhaustive
  variants per check class; adding a class is a compile error
  at every match site.
- **Property-based testing** on every check via proptest.
- **Mutation testing target** — `cargo mutants` survival rate
  < 5% on Oxidizer's own checks (otherwise Oxidizer can't
  trust its own output).
- **Reproducible builds** — same inputs → bit-identical report.
  Critical for CI cacheability + cross-machine verification.
- **Signed reports** — every `EcosystemReport` is Ed25519-
  signed; the trust anchor is the project owner's hardware key.
- **Merkle-chained reports** across runs — same construction
  Forge uses.
- **Constant-time secret comparison via `subtle`** in any
  signature-handling path.

## 3. Personas

### 3.1 Mom — non-technical client

Mom never opens Oxidizer directly. What she gets:

- Every Loom / Forge / CMS release she depends on has been
  Oxidizer-verified. She doesn't have to think about whether
  her CMS is using a CVE'd dep — Oxidizer would have blocked
  the release.
- Her support agent can answer "is this safe?" with "Oxidizer
  signed the latest report on 2026-05-14, zero strict findings."
- (Concept) An informational badge on her admin portal —
  "ecosystem health: 99.4% conformant" — links to the latest
  signed report.

### 3.2 The technical client — wants control

What they get today:

- (When built) `oxidize <my-fork>` — points Oxidizer at their
  own fork of any PlausiDen repo, gets the same report the
  upstream repo gets. They can see exactly which PlausiDen
  doctrine their fork has drifted from.
- Severity ladder lets them choose their own gating threshold
  — strict mode for public-deploy paths, warn-mode for
  experimental branches.

What they get next:

- **Per-fork conformance baseline** — they can declare "I
  permanently waive checkN because of constraint X," signed
  with their own key. The waiver becomes part of their fork's
  Oxidizer report alongside upstream's findings.
- **Cross-fork conformance comparison** — see how their fork
  diverges from N other forks of the same upstream.
- **Auto-PR opener** — Oxidizer files a PR against their fork
  with the auto-fixes it would apply.

### 3.3 The developer — contributor or forker

What they get today:

- (When built) `oxidize` in their dev loop, before every
  commit. Same checks CI runs, locally, fast.
- `oxidize fix --dry-run` shows what auto-fix would change;
  `oxidize fix` applies them.

What developers want next:

- **`oxidize watch`** — re-runs on every file save (paired
  with Loom's edit-serve, Forge's phase_edit_loop).
- **`oxidize bisect`** — given a strict finding, bisect the
  git history to find the introducing commit.
- **`oxidize explain <check>`** — full doctrine reference
  for any check, including the AVP-2 pass it derives from
  and the historical incident that motivated it.
- **TLA+ specification** of the check pipeline invariants.
- **Custom-check authoring guide** — implement the `Check`
  trait, register in `lib.rs`, ship.
- **Per-language support beyond Rust** — when (and only when)
  a SHIP-DECISION accepts a non-Rust file in a PlausiDen
  repo, Oxidizer needs language-specific checks for it. v1
  is Rust-only; multi-language is queued.

### 3.4 Claude Code (and other autonomous agents)

What an agent gets today:

- (When built) **`oxidize` is one command, exits 0 / 1 / 2**.
  Suitable for `set -e` orchestration in agent loops.
- **Typed `ConformanceReport` JSON output** — agents can branch
  on `Severity::Strict` per check.
- **Per-check `auto_fix` hint** — agents can read the proposed
  fix before deciding to apply.

What agents want next:

- **MCP server** exposing every Oxidizer capability
  (`run_checks`, `get_report`, `apply_fix`, `bisect`, `explain`,
  `waive_check_signed`).
- **Streaming finding firehose** — agent acts on findings as
  they emit, not after the run completes.
- **Cross-repo conformance graph** — agent sees "Loom is at
  98.2% conformance, CMS at 91.4%, Crawler at 87.0%" and
  prioritises remediation by ecosystem-wide impact.
- **Per-check budget** — agent can declare "spend at most
  10 fixes on this run" and Oxidizer ranks the highest-value
  fixes within budget.
- **Annotator integration** — when a check fires, agent can
  optionally attach an Annotator session showing the offending
  code path (highlighted in a hosted source-viewer).
- **Cost / time budgets** per agent session, surfaced in the
  report.

## 4. Capability map

### 4.1 Rust-purity checks

| Check | Status |
|---|---|
| `check_rust_only` — every source file is `*.rs`, `*.toml`, `*.md`, `*.json`, etc. — no `*.py`/`*.ts`/`*.sh` outside an explicit waiver | queued |
| `check_unwrap_expect_density` — `unwrap`/`expect` in lib code → finding | queued |
| `check_unsafe_block_proof` — every `unsafe` block needs a `// SAFETY:` annotation | queued |
| `check_forbid_unsafe_code` — every crate has `#![forbid(unsafe_code)]` (or a documented exception) | queued |
| `check_workspace_lints` — `[lints]` table inherits workspace lints; no per-crate silencing without justification | queued |
| `check_clippy_pedantic_optional` — clippy::pedantic ran (warn-or-error per repo policy) | queued |
| `check_rustfmt_clean` — rustfmt produces no diff | queued |
| `check_msrv_pinned` — `rust-version` pinned in workspace Cargo.toml | queued |

### 4.2 Supersociety-stack checks

| Check | Status |
|---|---|
| `check_avp_annotations` — every substantive change has an `AVP-PASS-N:` annotation in commit OR file | queued |
| `check_capability_boundary` — every filesystem-write site uses `WriteCapability` (or equivalent typed boundary) | queued |
| `check_atomic_writes` — every persistent write is temp-file + rename | queued |
| `check_constant_time_compare` — every secret compare uses `subtle::ConstantTimeEq` | queued |
| `check_zeroize_secrets` — every secret is wrapped in `Zeroizing` | queued |
| `check_dependency_audit` — `cargo audit` + `cargo deny` clean | queued |
| `check_geiger_budget` — `cargo geiger` `unsafe` count under per-repo budget | queued |
| `check_signed_release_tags` — every release tag is GPG/SSH-signed | queued |
| `check_merkle_chain_continuity` — when a repo emits chained reports, the chain is intact | queued |
| `check_reproducible_build` — bit-identical output across two builds | queued |
| `check_property_test_coverage` — every parser has a proptest with N cases | queued |
| `check_mutation_test_survival` — `cargo mutants` survival < threshold | queued |

### 4.3 "Tech of tomorrow" checks

| Check | Status |
|---|---|
| `check_dep_vintage` — every dep on a recent version (no abandoned crates) | queued |
| `check_post_quantum_ready` — when a crate uses Ed25519 / RSA, flag whether ML-DSA / Dilithium also wired (dual-sign) | concept |
| `check_async_runtime` — uses tokio if async, not a hand-rolled exec | queued |
| `check_http_stack` — uses Axum (Loom-aware) if HTTP, not hand-rolled | concept |
| `check_serde_deny_unknown` — every `#[derive(Deserialize)]` for external input has `deny_unknown_fields` | queued |
| `check_no_openssl` — uses RustCrypto / rustls, not openssl-sys (avoid C-FFI surface) | queued |
| `check_no_unmaintained_crate` — fails on RustSec "unmaintained" advisories | queued |
| `check_msrv_within_n_releases` — MSRV is within N releases of current stable | queued |
| `check_formal_verification_attempt` — for critical-path crates, kani / Miri / TLA+ ran | concept |

### 4.4 Doctrine-conformance checks

| Check | Status |
|---|---|
| `check_inline_annotation_coverage` — `BUG ASSUMPTION` on every public fn | queued |
| `check_ship_decision_coverage` — every accepted residual risk has a `SHIP-DECISION` | queued |
| `check_avp_pass_per_commit` — `AVP-PASS-N` annotation per commit | queued |
| `check_doctor_command_present` — every CLI has a `doctor` subcommand for diagnostics | concept |
| `check_test_to_public_fn_ratio` — ratio ≥ 4 per AVP-2 doctrine | queued |
| `check_no_credentials_in_repo` — no `.env`/`*.key`/credentials committed (extends `forge audit secrets`) | queued |
| `check_iso_8601_dates` — every committed timestamp / log line uses ISO 8601 | queued |
| `check_iso_639_lang_attrs` — every `<html lang>` is ISO 639-1 | queued |
| `check_wcag_contrast` — every theme passes WCAG 2.1 AA in light + dark | queued |
| `check_csp_strict` — every served page has `default-src 'self'`, no `unsafe-inline` | queued |

### 4.5 Auto-fix engine

| Capability | Status |
|---|---|
| `oxidize fix --dry-run` previews fixes | queued |
| `oxidize fix` applies fixes (atomic, reversible) | queued |
| Per-fix risk assessment (safe / review-required / strict-needs-human) | queued |
| Backup before fix (signed snapshot in git) | queued |
| Auto-PR opener for git-backed repos | concept |
| `oxidize undo` — revert a previous auto-fix run | queued |
| Configurable fix budget per run | queued |

### 4.6 Reporting

| Capability | Status |
|---|---|
| Per-repo `ConformanceReport` JSON | queued |
| Aggregate `EcosystemReport` across repos | queued |
| Severity ladder (`info`/`warn`/`strict`/`block`) | queued |
| Markdown report | queued |
| HTML report (interactive, sortable) | concept |
| Streaming firehose (websocket) for agent integration | concept |
| Trend analytics across rolling window (conformance over time) | concept |
| Per-check explanation lookup (`oxidize explain <check>`) | queued |
| Signed reports (Ed25519 + Merkle-chain) | queued |

### 4.7 Sister-tool integration

| Integration | Status |
|---|---|
| Forge `phase_oxidizer_conformance` | concept |
| CMS audit-log entry per release-time conformance check | concept |
| Crawler runtime cross-check (do served pages still pass server-side checks?) | concept |
| Annotator session injection for failing checks (highlight offending source) | concept |
| Loom `loom audit oxidize` subcommand | concept |
| GitHub Actions workflow generator (`oxidize ci-init`) | concept |

### 4.8 Documentation

| Capability | Status |
|---|---|
| README with status | shipped (this commit) |
| `docs/OXIDIZER_VISION.md` (this doc) | shipped (T74) |
| Per-check doctrine reference (every check links to the AVP-2 pass it enforces + the historical incident that motivated it) | concept |
| Custom-check authoring guide | concept |
| ISO standards adoption map | concept (related to Loom T69) |
| Architecture decision records (ADRs) | concept |

## 5. Architecture (when fully built)

```
┌──────────────────── PlausiDen-Oxidizer ────────────────────┐
│                                                              │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  oxidizer-core                                       │  │
│  │  - Check trait                                       │  │
│  │  - Finding / Severity / RepoCtx / EcosystemCtx       │  │
│  │  - No I/O, no global state                           │  │
│  └──────────────────────────────────────────────────────┘  │
│                          ▲                                   │
│                          │                                   │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  oxidizer-checks                                     │  │
│  │  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ │  │
│  │  │ rust_purity  │ │ supersociety │ │ tech_of_     │ │  │
│  │  │              │ │ _stack       │ │ tomorrow     │ │  │
│  │  └──────────────┘ └──────────────┘ └──────────────┘ │  │
│  │  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ │  │
│  │  │ doctrine_    │ │ auto_fixers  │ │ wraps        │ │  │
│  │  │ conformance  │ │              │ │ (cargo-      │ │  │
│  │  │              │ │              │ │  audit/deny/ │ │  │
│  │  │              │ │              │ │  geiger/     │ │  │
│  │  │              │ │              │ │  mutants)    │ │  │
│  │  └──────────────┘ └──────────────┘ └──────────────┘ │  │
│  └──────────────────────────────────────────────────────┘  │
│                          ▲                                   │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  oxidizer-cli                                        │  │
│  │  - oxidize <repo>                                    │  │
│  │  - oxidize ecosystem                                 │  │
│  │  - oxidize fix [--dry-run]                           │  │
│  │  - oxidize watch                                     │  │
│  │  - oxidize explain <check>                           │  │
│  │  - oxidize bisect <check>                            │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  oxidizer-report                                     │  │
│  │  JSON / markdown / HTML / streaming renderers        │  │
│  └──────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────┘
       │                            │                  │
       ▼                            ▼                  ▼
   ConformanceReport            CI gate              Forge phase
   ┌──────────────────┐       ┌──────────────┐   ┌────────────────┐
   │ Per-repo signed  │       │ release-tag  │   │ phase_         │
   │ JSON, ingestible │       │ refused if   │   │ oxidizer_      │
   │ by every other   │       │ strict count │   │ conformance    │
   │ tool             │       │ > 0          │   │                │
   └──────────────────┘       └──────────────┘   └────────────────┘
```

Ecosystem-aggregate view:

```
┌── PlausiDen-Loom ──┐  ┌── PlausiDen-CMS ──┐  ┌── PlausiDen-Forge ──┐
│ ConformanceReport  │  │ ConformanceReport  │  │ ConformanceReport   │
│ • 0 strict         │  │ • 2 strict         │  │ • 0 strict          │
│ • 5 warn           │  │ • 11 warn          │  │ • 3 warn            │
│ • 47 info          │  │ • 23 info          │  │ • 18 info           │
└────────────────────┘  └────────────────────┘  └─────────────────────┘
                              │
                              ▼
                    ┌──────────────────────┐
                    │  EcosystemReport     │
                    │  signed Ed25519      │
                    │  Merkle-chained      │
                    │                      │
                    │  total: N repos      │
                    │  strict: 2 (P0)      │
                    │  warn: 19            │
                    │  info: 88            │
                    │                      │
                    │  conformance %:      │
                    │   97.3%              │
                    └──────────────────────┘
```

## 6. Roadmap from now to "done"

### Sprint 1 — bootstrap

- `oxidizer-core` crate: `Check` trait + `Finding` + `Severity`
- First three checks: `check_rust_only`, `check_avp_annotations`,
  `check_workspace_lints`
- `oxidizer-cli` with `oxidize <repo>` subcommand
- JSON `ConformanceReport` renderer
- Self-conformance test (Oxidizer must pass its own checks)

### Sprint 2 — Rust-purity + supersociety baseline

- All Rust-purity checks (4.1)
- Supersociety-stack baseline checks (4.2 first half)
- Wraps for cargo-audit / cargo-deny / cargo-geiger
- Severity ladder + per-repo policy file (`oxidize.toml`)
- Markdown report renderer

### Sprint 3 — doctrine conformance + auto-fix

- All doctrine-conformance checks (4.4)
- `oxidize fix --dry-run` + `oxidize fix`
- Per-fix risk assessment
- Backup before fix (signed git snapshot)
- `oxidize undo`

### Sprint 4 — sister-tool integration + reporting polish

- Forge `phase_oxidizer_conformance`
- CMS audit-log entry per release-time conformance check
- Loom `loom audit oxidize` subcommand
- HTML report (interactive, sortable)
- Streaming firehose for agent integration
- `oxidize bisect` git-history search
- `oxidize explain <check>` full doctrine lookup

### Sprint 5+ — supersociety horizon

**For Mom (non-technical client):**
- Plain-English ecosystem-health badge on her admin portal
- Auto-issue against the upstream repo when a strict check fires

**For the technical client:**
- Per-fork conformance baseline + signed waivers
- Cross-fork conformance comparison
- Auto-PR opener against their fork

**For the developer:**
- `oxidize watch` (inotify re-run)
- TLA+ specification of the check pipeline
- Custom-check authoring guide + scaffold tool
- Multi-language support (only when SHIP-DECISION'd non-Rust
  files exist)

**For Claude Code (and other autonomous agents):**
- MCP server exposing every capability
- Streaming finding firehose
- Cross-repo conformance graph
- Per-check budget
- Annotator integration (highlight offending source)
- Cost / time budgets per session

**Cross-cutting supersociety:**
- Hardware-attested `oxidize` runs (TPM-backed signing of the
  report)
- Post-quantum-ready signatures (ML-DSA alongside Ed25519,
  dual-signed for forward-secrecy)
- Reproducible-build attestation in transparency log
- Cross-Oxidizer federation — peer Oxidizer instances can
  cross-sign each other's reports for decentralized
  ecosystem-trust verification
- Self-bisect — when Oxidizer's own conformance drops, it
  bisects its OWN history to find the regression

## 7. Future shape — three years out

PlausiDen-Oxidizer becomes the gating substrate the entire
ecosystem can't release without. Every release tag in every
PlausiDen repo carries an Oxidizer signature; CI refuses tags
that don't. Every contributor — human or agent — runs `oxidize`
locally before pushing.

The check catalog grows over time: every novel doctrine an
incident teaches us becomes a typed Check. Every previous
incident has at least one Check that would have caught it. The
catalog is the institutional memory of what the ecosystem
learned the hard way, mechanically enforced.

Mom doesn't know Oxidizer exists, but she benefits from it
because every Loom / Forge / CMS release she depends on has
been Oxidizer-verified. The technical client adds their own
fork to the Oxidizer run and gets the same ecosystem-wide
conformance check on their own divergence. The agent operates
under Oxidizer's gate and CANNOT introduce regressions that
violate doctrine, by construction.

Sister tools stay narrow: Loom is the typed primitives + render,
CMS is the multi-tenant content + audit, Forge is the build
pipeline, Crawler is the runtime audit, Annotator is the
human-review surface, Oxidizer is the meta-conformance gate.
Six sharp tools in the federation. Replaceable individually,
composable via typed JSON contracts, all under one set of
non-negotiable doctrine.

## 8. Acceptance criteria for "done"

PlausiDen-Oxidizer is **done** when:

1. Every PlausiDen repo's CI runs `oxidize` on every PR + every
   release tag attempt, and the CI gate refuses on `strict` or
   `block` findings.
2. The check catalog covers every doctrine in
   `~/.claude/CLAUDE.md` (AVP-2 supersociety) — every passive
   doctrine becomes an active check.
3. Oxidizer passes its own conformance check (eats own dogfood).
4. `cargo mutants` survival rate on Oxidizer is < 5% (otherwise
   it can't trust its own findings).
5. The auto-fix engine can resolve every `info` finding without
   human review, and proposes resolutions for every `warn`.
6. The aggregate `EcosystemReport` is signed by the project
   owner's hardware key and published in a transparency log.
7. A new contributor can fork any PlausiDen repo and have
   `oxidize` working in <60 seconds.
8. An agent operating across the ecosystem can read the
   aggregate report and prioritise remediation by ecosystem-wide
   impact — without scraping any prose.
9. Every check has a property-based test that proves the check
   never panics on arbitrary input, and a documented historical
   incident (or doctrine reference) explaining why it exists.
10. The threat model from `~/.claude/CLAUDE.md` (state-actor
    adversary, full breach, unlimited time) holds against
    Oxidizer itself — adversary cannot suppress findings,
    cannot forge a clean report, cannot inject a malicious
    waiver.

The verdict is always **STILL BROKEN** — shipping is risk
acceptance, not a declaration of correctness. The loop resumes
on the next commit.
