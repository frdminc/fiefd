# `frdminc/fiefd` — Freedom Included: Effortless, Flexible Devices

> **Status (Wave 1 + Parallel Fast-Path `tendcf` Phase 1 — Updated 2026-12-24):** Wave 0 architecture and operator rulings are complete; prerequisites `tendcf#168`, `frdminc/aiuse` `5.10.0` PyPI OIDC + tap, and `frdminc/djbclark-ade` transfer are done. Remaining Wave 1 work ([#2](https://github.com/frdminc/fiefd/issues/2)) now runs in parallel with standalone [`tendcf` Phase 1 (`U0 -> U1 -> U2`)](https://github.com/frdminc/tendcf/blob/master/docs/architecture/master-implementation-plan-2026-12-10.md) so the first owner-consented daily-driver Mac user-scope release ships without waiting for Waves 2–3. **Monorepo direction ruled MODIFY (2026-12-10):** `tendcf` and `djbclark-ade` stay standalone, independently writable repos pinned from `manifests/topology.toml` (no `git filter-repo` import; revisit on evidence), and shared wire schemas get their own `frdminc/fiefd-schemas` repo. No Ring 1 imports have started. **Reconciled 2026-12-20 ([#44](https://github.com/frdminc/fiefd/pull/44)):** Design A (owner-delegated AI approvals with default-on, device-enforced safeguards) is implemented in [`tendcf` #248](https://github.com/frdminc/tendcf/pull/248) and [#249](https://github.com/frdminc/tendcf/pull/249), and the full `U2` daily-driver pilot gates still apply ([docs/06](docs/06-frontier-consults-and-open-questions.md) §6 row 19). Track execution in issues [#2](https://github.com/frdminc/fiefd/issues/2)–[#6](https://github.com/frdminc/fiefd/issues/6) and the updated staging in [docs/05](docs/05-project-change-recommendations-and-migration.md) and [docs/06](docs/06-frontier-consults-and-open-questions.md).

Website: [fiefd.com](https://fiefd.com).

`fiefd` (**Freedom Included: Effortless, Flexible Devices**, said "Fief Dee"; tagline "AI that tends all your software on all your devices"; originally *Freedom Included Electronics Fleet, Declarative* — CLI and PyPI package `fiefd`) unifies our interrelated public developer tools, AI agent infrastructure, and declarative device fleet tooling around [`tendcf`](https://github.com/frdminc/tendcf) and [`djbclark-ade`](https://github.com/frdminc/djbclark-ade) — giving hosts container-compose-like modularity, compile-time conflict proofs, and clean rollback **directly on the host OS without virtual machine overhead**, while preserving fast single-project **sparse checkouts** and clean **independent submodules** (on the [`frdminc/handqa`](https://github.com/frdminc/handqa) model).

---

## Product Direction: Omarchy for the Agent Fleet

`fiefd` is a curated **fleet distribution and operations product**, not merely a repository migration. The Omarchy analogy means opinionated defaults, one visible lifecycle, agent-native diagnosis and modification, explicit risk channels, and safe recovery—not installing Arch or a desktop on every host. See [issue #6](https://github.com/frdminc/fiefd/issues/6).

- **fiefd:** desired packages, configuration, profiles, and signed releases.
- **tendcf:** compile/sign/validate/converge, health, and consent.
- **Paseo:** host/agent inventory and operational control.
- **Monorepo hub:** registry, profiles, site, docs, and fiefd-native code (e.g. the `fiefd` CLI); `tendcf` and `djbclark-ade` stay standalone and version-pinned, so the layout is not the product itself.
- **Channels:** stable signed pins, RC canary validation, approved edge development, and live-checkout Developer Link Mode.

The first proof is deliberately small: one ADE symlink/hook capsule on one macOS canary, with signed dry-run, consent apply, read-only doctor, and pre-activation auto-revert ([issue #5](https://github.com/frdminc/fiefd/issues/5)). Post-apply rollback/removal remains a new signed release with tombstones and approval, not simple host snapshot restoration.

---

## Architecture at a Glance

```text
frdminc/fiefd
├── projects/     # Ring 1: Leaf first-party subtrees only (e.g. the Paseo plugins; optional, later; git filter-repo history)
├── modules/      # Ring 2: Minimal independent repos / submodules (handqa, aiuse, narrowed ci-offload)
├── packages/     # Internal Ring 1 shared libraries (fief-paseo-runtime)
└── manifests/    # Registry (topology.toml + protected fiefd-pin/<date> tags): standalone first-party repos
                  #   (tendcf, djbclark-ade, sudo-secretspec, ...) + patched vendor forks + schema pin entry
                  #   + sparse-checkout cone profiles (manifests/profiles/*.toml)
```

`tendcf` and `djbclark-ade` stay standalone repos pinned from `manifests/topology.toml` (monorepo direction ruled **MODIFY**, 2026-12-10; see [docs/06](docs/06-frontier-consults-and-open-questions.md) §6 row 17). Shared wire JSON schemas live in the separate Apache-2.0 repo [`frdminc/fiefd-schemas`](https://github.com/frdminc/fiefd-schemas) (created 2026-12-12; row 18); consumers will vendor them with a lock file.

- **Why keep Ring 3 forks in `manifests/topology.toml` instead of 20+ Git submodules?** Git's own `git-worktree` documentation warns that submodule support in linked worktrees is incomplete, and rebased upstream forks break naive SHA gitlinks. Registry-tracked repos (forks and standalone first-party repos) stay clean sibling clones pinned by non-force-pushed `fiefd-pin/<date>` tags, while Ring 2 reserves submodules strictly for genuine multi-consumer tools (`handqa`, narrowed `ci-offload`).
- **Why host-native convergence (no VM required; VMs optional) (`tendcf` + Fief Capsules)?** Every template and symlink renders **at compile time** into digest-bound bytes inside a signed canonical RFC 8785 Goal File, validated device-side by `tendcf-validate` behind unforgeable owner consent, and converged by one engine (`CFEngine` — root `cf-execd` for system scope, unprivileged `cf-agent` under `~/.cfagent` for user scope).
- **Strict Scope Exclusions:** `stayturgid`, site-specific / private overlays (`site-*`), MIT/SIPB Forgejo projects (`forgejo.mit.edu`), and private repositories stay strictly outside `frdminc/fiefd`.

---

## Sparse Checkout Quick Start (Single Subproject)

Sparse cones apply to the hub's own paths (and any leaf project later imported into `projects/`); `tendcf` and `djbclark-ade` are separate sibling checkouts resolved from `manifests/topology.toml`, not cone paths:

```bash
git clone --filter=blob:none --no-checkout --sparse https://github.com/frdminc/fiefd.git
git -C fiefd sparse-checkout set --cone manifests docs packages/fief-paseo-runtime
git -C fiefd checkout main
```

`manifests/` and `packages/fief-paseo-runtime/` are planned paths that have not been created yet, so today this cone selects only `docs/`.

For linked worktrees, enable `git -C fiefd config extensions.worktreeConfig true` once so each worktree's `git sparse-checkout set --cone ...` remains isolated without touching sibling checkouts.

---

## Documentation Index

| Document | Contents |
|---|---|
| [AGENTS.md](AGENTS.md) ([`CLAUDE.md`](CLAUDE.md)) | Agent entry point, exclusions, topology summary, sparse/worktree rules, and CI hygiene |
| [docs/01-vision-and-git-topology.md](docs/01-vision-and-git-topology.md) | Vision, naming (`-d` options & PyPI/GitHub namespace checks), Git composition trade-offs, sparse-checkout design |
| [docs/02-project-inventory-and-post-queue-state.md](docs/02-project-inventory-and-post-queue-state.md) | Full public repo inventory, exclusions, borderline repos, and post-plan / post-issue / post-PR target states |
| [docs/03-deduplication-and-shared-submodules.md](docs/03-deduplication-and-shared-submodules.md) | Audited duplications vs. false friends, `handqa` extraction rubric, narrowed `ci-offload`, permissive wire schemas |
| [docs/04-host-native-config-management.md](docs/04-host-native-config-management.md) | Soup-to-nuts host-native architecture (Compose-like modules installed directly on the device, far lighter on RAM and disk than Docker Desktop, Podman or Kiri; VMs optional), validator-held privilege, and minimal State-1 capsule scope |
| [docs/05-project-change-recommendations-and-migration.md](docs/05-project-change-recommendations-and-migration.md) | Concrete per-project recommendations (`tendcf`, `djbclark-ade`, `aiuse`, `sudo-secretspec`, Android, `paseo`) & Waves 0–5 |
| [docs/06-frontier-consults-and-open-questions.md](docs/06-frontier-consults-and-open-questions.md) | Provenance & synthesis of 2 non-Gemini frontier consults (Claude Fable 5.2 & Grok 4.7) + 2026-12-10 monorepo/schemas consults (Codex gpt-6.2-astra & Claude Mythos 5.2) + settled `/steps` rulings (`1`–`10`, amended Ruling 1, rows `16`–`18`) |
| [docs/12-wave1-prerequisites-and-shared-modules.md](docs/12-wave1-prerequisites-and-shared-modules.md) | Wave 1 prerequisite status, shared-module decisions, and archive holds |
| [docs/13-wave2-registry-pins-and-leaf-imports.md](docs/13-wave2-registry-pins-and-leaf-imports.md) | Wave 2 registry-first plan and conditional leaf imports |
| [docs/14-wave3-sparse-profiles-and-ring3-pins.md](docs/14-wave3-sparse-profiles-and-ring3-pins.md) | Wave 3 sparse profiles and Ring 3 pin verification |
| [SECURITY.md](SECURITY.md) | Vulnerability reporting (GitHub Private Vulnerability Reporting) and repository trust boundaries |
| [site/](site/) | Static [fiefd.com](https://fiefd.com) website (plain HTML/CSS, no JS); deployed to GitHub Pages by [`.github/workflows/pages.yml`](.github/workflows/pages.yml) on `site/**` pushes to `main`. DNS for the bare domain and `www` is managed in Cloudflare |

Documents 07–11 are reserved for unpublished draft work; their numbers are intentionally not reused.

## Execution Trackers

| Wave / area | Tracking issue |
|---|---|
| Wave 1 prerequisites and shared modules | [#2](https://github.com/frdminc/fiefd/issues/2) |
| Wave 2 optional leaf-project (Paseo plugin) imports + registry pins for `tendcf`/`djbclark-ade` (no `filter-repo` import of either) | [#3](https://github.com/frdminc/fiefd/issues/3) |
| Wave 3 sparse profiles and registry topology/pins (incl. `tendcf`/`djbclark-ade`) | [#4](https://github.com/frdminc/fiefd/issues/4) |
| Wave 4a standalone `tendcf` Phase 1 `U1` canary (plus separately gated `U2`) ahead of Waves 2–3 + Wave 4b re-verification from manifest-pinned sibling repos (`#5` closure) | [#5](https://github.com/frdminc/fiefd/issues/5) |
| Omarchy-for-the-fleet product direction | [#6](https://github.com/frdminc/fiefd/issues/6) |
| Wave 5 contributor copyright assignment | [`frdminc/djbclark-ade#1191`](https://github.com/frdminc/djbclark-ade/issues/1191) |

---

## Licensing

The `fiefd` hub itself (README, `AGENTS.md`, `docs/`, CI) is licensed `GPL-3.0-or-later` (root [`LICENSE`](LICENSE)), copyright 2026 Freedom Included / Daniel Joseph Barnhart Clark, and follows the [REUSE 3.3](https://reuse.software/spec-3.3/) layout: license texts live in [`LICENSES/`](LICENSES), per-path SPDX metadata lives in [`REUSE.toml`](REUSE.toml) (trivial dotfiles are `CC0-1.0`), and CI runs `reuse lint`. The default annotation covers only first-party hub paths (top-level files, `.github/`, `docs/`, `site/`), so new files there inherit `GPL-3.0-or-later`; a file at any other path is not covered and fails `reuse lint` unless it carries its own licensing info (an SPDX header, an adjacent `.license` file, a nested `REUSE.toml`, or a deliberate root entry).

`frdminc/fiefd` is a registry hub pinning components under distinct open-source licenses (`GPL-3.0-or-later` for `tendcf` and `handqa`, `Apache-2.0` for `sudo-secretspec` and `ShizukuPlus`, `MIT` for `aiuse`). Code and packages that land in this repo carry their own licensing info (`LICENSES/` REUSE layout), while standalone repos such as `tendcf` and the `Apache-2.0` wire-schema repo `frdminc/fiefd-schemas` keep their own licenses and will only be pinned here (registry pins land in Wave 3) (sole-authored extracted utilities may be relicensed case-by-case to `Apache-2.0`/`MIT` where Apache/MIT forks require it). External PRs remain gated (`collaborators_only`) until Wave 5 ships a reusable read-only click-through copyright-assignment agreement assigning external contributions to **Freedom Included / Daniel Joseph Barnhart Clark**.
