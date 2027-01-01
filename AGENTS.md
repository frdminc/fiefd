# AGENTS.md — frdminc/fiefd

`CLAUDE.md` is a symlink to this file. Human overview: [README.md](README.md).

## Persistent goal and staging (2026-12-10)

Bring `tendcf` + `fiefd` to an owner-consented, daily-usable macOS user-scope configuration state as fast as safety evidence permits, then consolidate repos and expand platforms in stages (sync with [`frdminc/tendcf` `master-implementation-plan-2026-12-10.md`](https://github.com/frdminc/tendcf/blob/master/docs/architecture/master-implementation-plan-2026-12-10.md); archived `frdminc/nix2cf` lives in `tendcf/compiler/` and `plugins/frontends/nix/`):

1. **Wave 1 (`#2`, in progress in parallel with Phases 1–2) alongside standalone `tendcf` Phase 1 (`U0 -> U1 -> U2`):** Start `U0` (non-actuating `verify` / `apply --dry-run` — touches `<state_dir>/lock` and temp staging, so use an isolated scratch `--state-dir` if zero live writes are required — plus non-persisting Step-9 preview before daily-driver `propose`, `#98` site selector authoring/VM prep, restricted `eval.py` -> Job A `release_job_a.py` + Job B `release_pipeline.py` signing, and O1 unprivileged Ruling A/B spike with throwaway keys) and `U1` (standalone disposable-Mac ADE capsule canary: signed dry-run, **VM root-baseline consent apply**, uncommitted pre-activation auto-revert, 5 fault-injection fixtures, non-weakening V1–V4 `verify_patch.py`, pinned `hypothesis` tests, 5-value `doctor` display label, and signed removal) as prototype `Wave 4a` (keeping `#5` open unless amended). Unlock `U2` daily-driver non-root apply under `map §12` only after the full normative `U2` checklist (`Rulings A & B`, `E9` decision, and `N1`–`N6` / `E1`–`E11` / `L1`–`L6` in [`tendcf` master plan §3.1](https://github.com/frdminc/tendcf/blob/master/docs/architecture/master-implementation-plan-2026-12-10.md)) passes review; `v11`-compatible Ed25519 custody preserves `v11` `U2` (`D1` -> Android `v12` -> Darwin `v13+`), whereas a P-256 `sig_alg` schema change requires two-frontier schema review + bump (`v12`) + `§12` amendment (shifting Android/Darwin to `v13+`/`v14+`). In parallel under `#2`, finish `sudo-secretspec` `ci-offload` wiring (done: `#26/#20/#22/#9` plus the `github-ci-run` cutover `#65`/`#64`, 2026-12-14), `aiuse#67` (done 2026-12-14: `#64`/`#66`/`#82`/`#84` merged; `#68` no longer a blocker and still open), Ruling 7 MIT/SIPB split, `frdminc/ci-offload`, Apache-2.0 repo `frdminc/fiefd-schemas` (published 2026-12-12/13: `append-ledger.v1`, `fleet-profile.v1` + `fleet-apply-report.v1`; remaining: consumers vendor + lock, no submodule; secretspec manifest = upstream schema pinned by digest in the registry), `secretspec-sqlite` archive after commit check, and REUSE/SPDX prep before first runtime code (`fiefd` done: root GPL-3.0-or-later `LICENSE` + `LICENSES/` + `REUSE.toml` + CI `reuse lint`; `tendcf` done too, merged before 2026-12-14: `REUSE.toml`, `LICENSES/` and a hash-locked CI `reuse` lint via `tendcf#179`/`#180`/`#198`, verified on GitHub 2026-12-14; its workflows were SHA-pinned by `tendcf#214`, merged 2026-12-15 as `6eaa64e`, after previously pinning `actions/checkout` and `astral-sh/setup-uv` by major tag).
2. **Phase 2 (`tendcf` `G8.1`, Stages 3–8):** Complete Nix module options, Android (`v12` or `v13+` post-Ruling A) + `frdminc/ShizukuPlus`, event-joined log archive, Stage 8 safety score & AGPL-3.0 TUI, and initial B13 CI rehearsal. No `tendcf` import into `fiefd` (settled 2026-12-10: `docs/06` §6 rows 16–17).
3. **Waves 2–3 (`#3`, `#4`) + `Wave 4b` (`#5` closure) + `tendcf` State 2 (`Stages 9–14`):** Freeze new `ade_sched.py` OS backends **immediately** and migrate/retire existing OS backends onto `tendcf` capsules in Phase 3 State 2; populate `manifests/topology.toml` pins (incl. `tendcf`, `djbclark-ade`) + `fiefd-pin/<date>` + sparse profiles, optionally `git filter-repo` only leaf projects later (`fief-paseo-runtime` + the two Paseo plugins; never `tendcf`/`djbclark-ade`), and re-verify the ADE capsule from manifest-pinned sibling repos (`Wave 4b`) to close `#5`. Ship `nix-darwin` Slices 4–5 (`v13+`/`v14+`), `#167` `mise`, Linux/Omarchy (`#153/#164/#166`), and legacy site retirement.
4. **State 3 (`G8.3`) + Wave 5 (`Queued Very Last`):** Enable redacted private-site `adopt`, `tendcf-Eval`, and external-contributor click-through CAA ([`frdminc/djbclark-ade#1191`](https://github.com/frdminc/djbclark-ade/issues/1191)).

Invariants: fail closed (`INCONCLUSIVE` never passes). Keep proposal, release signing, and approval separate. Proposer and release credentials cannot approve synthesized or repaired edits. Under merged Design A, a distinct, revocable, owner-enrolled AI covered-signer key may approve ordinary in-grant changes under Schema `v11` with per-change signer attribution and default-on, device-enforced safeguards. Grant and safeguard governance and `R1`/`R7` changes require direct owner authentication. The full `U2` pilot gates still apply (`docs/06` §6 row 19). Same-UID convergence does not defeat hostile same-UID code. Keep REUSE/SPDX prep separate before first code (`#2`/`#3`).

## What `fiefd` Is

`frdminc/fiefd` (**Freedom Included: Effortless, Flexible Devices**, said "Fief Dee"; expansion and tagline settled 2026-12-18 in `docs/06` §6 row 20, replacing *Freedom Included Electronics Fleet, Declarative* — CLI and PyPI package `fiefd`) is the registry, profiles, site, docs, and fiefd-native code (e.g. the `fiefd` CLI) for our interrelated developer/fleet tooling, agent infrastructure, and host-native configuration management (no VM required; VMs optional) centered on [`tendcf`](https://github.com/frdminc/tendcf) and [`djbclark-ade`](https://github.com/frdminc/djbclark-ade), which stay standalone repos pinned from `manifests/topology.toml` (monorepo direction ruled MODIFY, 2026-12-10).

Wave 0 architecture and rulings are complete. Wave 1 is in progress as of 2026-12-10: prerequisites (`tendcf#168`, `frdminc/aiuse` `5.10.0` PyPI OIDC + tap, and `frdminc/djbclark-ade` transfer) are complete, remaining `#2` extraction and stand-alone `tendcf` Phase 1 (`U0 -> U1 -> U2`) canary prep run in parallel, and no Ring 1 imports have started. Execution trackers are issues [#2](https://github.com/frdminc/fiefd/issues/2)–[#6](https://github.com/frdminc/fiefd/issues/6); the verified current-status matrix and the Omarchy-for-the-fleet product frame are in `README.md`, `docs/05`, and `docs/06` §6.

## Scope & Strict Exclusions

1. **Public only — zero secrets, hostnames, or private overlays:** Never commit credentials, tokens, private SSH/signing keys, local macOS home paths, hostnames, device serials, RFC1918 site inventories, or private session transcripts. Credentials are always named symbolically via `sudo-secretspec`.
2. **Excluded repositories (do NOT merge into `fiefd`):**
   - `stayturgid` and all operator-site / private repositories (`site-*`, private configs, private memory).
   - MIT / SIPB / Athena projects hosted on `forgejo.mit.edu` (and their GitHub mirrors), which remain canonical on MIT Forgejo.

## Planned Three-Ring + Registry Topology

| Layer | Path | Mechanism | Contents |
|---|---|---|---|
| **Ring 1** | `projects/<name>/` | Native monorepo subtrees (`git filter-repo` history preserved), optional/later | Leaf first-party projects only (`paseo-plugin-questions-please`, `paseo-runner`, `android-text-integrated-icons`); never `tendcf`/`djbclark-ade` |
| **Ring 2** | `modules/<name>/` | Independent first-party repos / submodules (`handqa` model) | Standalone tools with external consumers (`frdminc/handqa`, `frdminc/aiuse`, narrowed `frdminc/ci-offload` scripts/Action); permissive wire JSON schemas are separate `frdminc/fiefd-schemas` (Apache-2.0; registry entry, no gitlink) |
| **Registry (Ring 3)** | `manifests/topology.toml` | Declarative registry + protected `fiefd-pin/<date>` tags (no `vendor/` gitlinks) | Standalone first-party repos (`tendcf`, `djbclark-ade` after moving MIT/SIPB-specific skills to MIT Forgejo) and patched third-party forks (`sudo-secretspec`, `ShizukuPlus`, `Obtainium`, `paseo`, `core`, `libntech`, etc.) maintained as sibling checkouts so linked worktrees never trigger Git's `git-worktree` submodule hazards |

### Sparse-Checkout & Worktree Rules

- Contributors and single-project agents use partial cone-mode sparse checkouts:
  `git clone --filter=blob:none --no-checkout --sparse https://github.com/frdminc/fiefd.git` followed by `git sparse-checkout set --cone <paths...>`.
- Enable `git config extensions.worktreeConfig true` when using linked worktrees so `git sparse-checkout set --cone` inside one worktree stays isolated from sibling checkouts (`git sparse-checkout set` manages per-worktree config automatically without non-existent `--worktree`/`--config` flags).
- Do NOT combine linked worktrees with active submodules (`git-worktree` `BUGS` documents incomplete submodule support); keep registry repos (forks, `tendcf`, `djbclark-ade`, schemas) in `manifests/topology.toml` and materialize any Ring 2 submodule only in CI or a dedicated integration checkout with `submodule.active` scoped to the active cone.
- Every `.gitmodules` entry uses canonical HTTPS URLs (`https://github.com/frdminc/<repo>.git`) and base-branch URL allowlist verification in CI.

## Document Map

| Document | Covers |
|---|---|
| [README.md](README.md) | Human overview, architecture diagram, sparse-checkout quick start, and document index |
| [docs/01-vision-and-git-topology.md](docs/01-vision-and-git-topology.md) | Naming (`-d` options & `fief`/`fiefd`), Git composition trade-offs, Ring 1–2 + Ring 3 registry layout, sparse cones |
| [docs/02-project-inventory-and-post-queue-state.md](docs/02-project-inventory-and-post-queue-state.md) | Public repo inventory, strict exclusions, borderline candidates, and post-plan / post-PR / post-issue states |
| [docs/03-deduplication-and-shared-submodules.md](docs/03-deduplication-and-shared-submodules.md) | Cross-repo duplication audit, `handqa` rubric, narrowed `ci-offload`, wire schemas vs submodules, license notes |
| [docs/04-host-native-config-management.md](docs/04-host-native-config-management.md) | Soup-to-nuts host-native config architecture (VMs optional, never required) (`tendcf` compile-time bytes, unprivileged `cf-agent`, State-1 minimal boundary) |
| [docs/05-project-change-recommendations-and-migration.md](docs/05-project-change-recommendations-and-migration.md) | Concrete recommendations for existing repos' plans/specs/issues/PRs + Waves 0–5 migration sequence |
| [docs/06-frontier-consults-and-open-questions.md](docs/06-frontier-consults-and-open-questions.md) | Provenance & synthesis of 4 frontier consults (2026-12-01 Fable/Grok; 2026-12-10 monorepo/schemas) + `/steps` rulings |
| [docs/12-wave1-prerequisites-and-shared-modules.md](docs/12-wave1-prerequisites-and-shared-modules.md) | Wave 1 prerequisite status, shared-module decisions, and archive holds |
| [docs/13-wave2-registry-pins-and-leaf-imports.md](docs/13-wave2-registry-pins-and-leaf-imports.md) | Wave 2 registry-first plan and conditional leaf imports |
| [docs/14-wave3-sparse-profiles-and-ring3-pins.md](docs/14-wave3-sparse-profiles-and-ring3-pins.md) | Wave 3 sparse profiles and Ring 3 pin verification |
| [site/](site/) | Static [fiefd.com](https://fiefd.com) website (plain HTML/CSS, no JS); deployed to GitHub Pages by [`.github/workflows/pages.yml`](.github/workflows/pages.yml) on `site/**` pushes to `main`. DNS for the bare domain and `www` is managed in Cloudflare |

Documents 07–11 are reserved for unpublished draft work; their numbers are intentionally not reused.

## Working Conventions

- **Claimed Worktrees & Atomic Commits:** Develop inside a claimed linked worktree (`git worktree add`), never directly in a shared checkout; never run `git stash` across worktrees.
- **Independent Verification & CI Hygiene:** Keep `.github/workflows/` pinned to 40-hex commit SHAs with least-privilege `permissions:`; verify `CLAUDE.md` symlink integrity, clean relative markdown links, and zero local paths/secrets in CI.
- **License, CAA, & Governance Discipline:** Respect distinct directory licenses (`GPL-3.0-or-later`, `Apache-2.0`, `MIT`) under REUSE `LICENSES/` conventions (root `REUSE.toml` defaults only hub paths (top-level, `.github/`, `docs/`, `site/`) to `GPL-3.0-or-later`; imports and new directories need SPDX headers, a nested `REUSE.toml`, or a deliberate root entry, or CI `reuse lint` fails; sole-authored utility extractions relicensed case-by-case when needed by Apache/MIT forks); keep `collaborators_only` PR gating until Wave 5 ships the external contributor click-through copyright-assignment agreement to **Freedom Included / Daniel Joseph Barnhart Clark**; do not modify sibling repositories without explicit operator authorization.

## Graft Navigation

If `/graft/` is built locally (`graft build`), query it with `graft ask "<query>" --source` (or `--no-refresh` in read-only reviews) before grepping source files. Keep `/graft/` gitignored and `.ignore` tracked.
