# 01 — Vision, Naming, & Hybrid Git Topology (`frdminc/fiefd`)

## 1. Executive Vision & Why Consolidate Now

Across our public `frdminc/*` and personal-account repositories, ~15 active first-party projects and ~25 patched third-party forks have evolved in parallel. While each repository moved rapidly with AI-assisted development, four structural friction points emerged:

1. **Multi-version code drift:** Identical operational primitives have been copied and patched independently across repositories — most visibly four divergent copies of `scripts/github-ci-run` (`122` to `187` lines across `ShizukuTendCF`, `djbclark-ade`, `secretspec-sqlite`, and `sudo-secretspec`), duplicate `snapshot-binding.mjs` files (`30` lines, `1,588` bytes) inside `djbclark-ade/plugins/`, overlapping Android `FleetProfileActivity.kt` / `FleetProfileApplier.kt` / `_meta` profile schemas across `ShizukuTendCF`, `Obtainium`, and `AutoJs6`, parallel workflow security linters (`tendcf/tools/workflow_permissions_lint.py` at `764` lines and `djbclark-ade/bin/ade_repo_preflight.py` at `820` lines), and unshared `secretspec.toml` schema checks.
2. **Coordinated multi-repo tag friction (`tendcf#2`):** Splitting tightly coupled tools across separate repositories forced brittle multi-repo pin ceremonies and stale contract assumptions (`djbclark-ade` tracking `aiuse` JSON contracts, `route_agent.py` normalizing `aiuse` pool math, `tendcf` and `djbclark-ade` duplicating path/audit conventions). Notably, `frdminc/tendcf` already solved its first split-repo pain by folding `frdminc/nix2cf` into `tendcf/compiler/` under Decision D46 (`PR #45`, 2026-11-13). *(2026-12-10 MODIFY: measured `tendcf`/`djbclark-ade` coupling turned out small, so they stay separate registry-pinned repos; see `docs/06` §6 row 17.)*
3. **Disconnected agent orchestration (`djbclark-ade`) vs. device convergence (`tendcf`):** Today `djbclark-ade` manages agent TUIs, MCP wiring, skills, hooks, and scheduled jobs imperatively via Python scripts (`bin/ade-install`, `bin/ade-update`, `bin/ade_sched.py`, `bin/skill-everywhere`), while `tendcf` (`docs/architecture/architecture-DEFINITIVE-v3.md`) builds a declarative, signed, see-and-refuse convergence engine over CFEngine that needs no VM. Moving toward declarative `tendcf`-compiled modules (`djbclark/djbclark-ade#1177`) gives users "Docker/Compose configs without virtual machine overhead."
4. **Contributor & agent checkout ergonomics:** A naive monolithic merge of 30+ repos (including multi-hundred-MB Android/Rust/TypeScript upstream forks like `paseo`, `ShizukuPlus`, `Obtainium`, `AutoJs6`, `cfengine/core`, `termux-packages`, and `litellm`) would create an unwieldy multi-gigabyte clone. Contributors and single-slice AI agents MUST be able to run lightweight, partial, cone-mode sparse checkouts for a single project and its dependencies.

---

## 2. Naming: `fiefd` — *Freedom Included: Effortless, Flexible Devices*

> **Superseded expansion (2026-12-18):** the public expansion is now **Freedom Included: Effortless, Flexible Devices** (said "Fief Dee"), with the tagline **"AI that tends all your software on all your devices."** "Declarative" was too technical for the intended audiences. The name `fiefd`, the CLI and the PyPI package are unchanged. The 2026-12-01 evaluation below is kept as history; see [06 §6 row 20](06-frontier-consults-and-open-questions.md).

The repository, CLI command, and PyPI package are ruled (`2026-12-01`) as **`fiefd`**, expanding **`frdminc/fiefd`** as **Freedom Included Electronics Fleet, Declarative** (preserving the `frdminc` — *Freedom Included* — identity across macOS, Linux, and unrooted Android hardware).

Seven candidate meanings for **`-d`** were evaluated in [06-frontier-consults-and-open-questions.md](06-frontier-consults-and-open-questions.md), alongside a namespace check: **`fief-dev/fief`** (`717★`) already exists on GitHub and **`fief` is taken on PyPI**, whereas **`fiefd`** is free on PyPI.

| Candidate Expansion | Semantics | Evaluation & Ruling |
|---|---|---|
| **Declarative** (`... Fleet, Declarative`) | Emphasizes declarative module/goal-file convergence (`fiefd`). | **Ruled Adopted (2026-12-01).** CLI and PyPI package both named `fiefd`; matches `tendcf` + `djbclark-ade` modules without implying a non-existent resident daemon off Android (`tendcf` D45). |
| **Distribution** (`... Fleet Distribution`) | Frames `fiefd` as a curated software and configuration distribution. | Fits the monorepo + host-native capsules well, though slightly ambitious at Wave 0. |
| **Daemon** (`... Fleet Daemon` / Unix `-d`) | Classic Unix `-d` convention echoing `cf-execd` / `systemd`. | Familiar to sysadmins, but tensions `tendcf` D45 ("no daemon besides CFEngine off Android"). |
| **Deployment** (`... Fleet Deployment`) | Focuses on signed release & convergence rollout. | Narrow for standalone developer CLI tools (`aiuse`, `handqa`). |
| **Domain** (`... Fleet Domain`) | Matches administrative & trust domains (Bcfg2/CFEngine/Kerberos style). | Accurate technically, less self-explanatory for newcomers. |
| **Devices** (`... Fleet Devices`) | Highlights heterogeneous Mac/Linux/Android endpoints. | Slightly redundant beside *Fleet*. |
| **Directory** (`... Fleet Directory`) | Frames `fiefd` as the structured catalog/source tree. | Accurate for Wave 0, understated for runtime tooling. |

---

## 3. Evaluation of Git Multi-Project Composition Mechanisms

Six multi-project Git strategies were evaluated against four constraints: **C1** (fast sparse single-project checkout), **C2** (clean upstream fork rebase + GitHub PR parent graph), **C3** (standalone consumers such as `pkb-rocks/plektra` consuming `frdminc/handqa`), and **C4** (atomic cross-project refactoring + strict license isolation across `GPL-3.0-or-later`, `Apache-2.0`, and `MIT`).

| Mechanism | Sparse Checkout (C1) | Upstream Fork Rebase/PRs (C2) | Standalone Consumers (C3) | Atomic Cross-Project PRs (C4) | Verdict |
|---|---|---|---|---|---|
| **1. Pure Monorepo (`git filter-repo`)** | Excellent (`--filter=blob:none` + `--sparse --cone`) | **Breaks.** Rewriting fork history breaks `git rebase upstream/main` & GitHub fork graphs; massive bloat. | Poor without Josh or split release packaging. | Best possible (subject to governance & license rules). | **Use only for Ring 1 leaf projects** (e.g. the Paseo plugins). **Amended 2026-12-10 (MODIFY):** rejected for `tendcf` and `djbclark-ade`, which stay standalone and registry-pinned ([06](06-frontier-consults-and-open-questions.md) §6 rows 16–17). |
| **2. Superproject Git Submodules Everywhere** | Fragile in linked worktrees (`git-worktree` `BUGS` explicitly warns multiple superproject checkouts + submodules are incomplete/not recommended). | Good if forks never rewrite; breaks if forks force-push pinned SHAs. | Excellent. | **Poor** (N+1 bump commits; the exact tag-train pain of `tendcf#2`). | **Use ONLY sparingly in Ring 2** for true external-consumer modules; **reject for Ring 3**. |
| **3. `git subtree` / `git-subrepo`** | Same as monorepo on read. | Fragile for multi-branch upstream fork rebases; noisy synthetic commits / `.gitrepo` state. | Slow splits on deep histories. | Good. | **Reject** (`git filter-repo` once for Ring 1 instead). |
| **4. Declarative Manifest Registry (`manifests/topology.toml`)** | Zero unwanted downloads; siblings cloned only when needed. | **Best possible.** Forks stay normal sibling clones with full history for rebase & PRs. | Preserves standalone `frdminc/<fork>` URLs natively. | No cross-repo atomicity (unneeded for independent forks). | **Adopted for Ring 3 (`vendor`) and for standalone first-party repos such as `tendcf` and `djbclark-ade`** (`manifests/topology.toml` + protected tags). |
| **5. Josh (`josh-project/josh`, active `r26.08.28`)** | Best virtual repo projection (`git clone host/fiefd.git:/projects/aiuse.git`). | Does not solve external fork rebases. | Solves full-history clone of a subdirectory if needed, but `josh-proxy` requires a hosted server (`josh-filter` creates duplicate mirror commits). | Preserves monorepo atomic PRs. | **Defer / Optional.** Prefer scoped tags + PyPI sdist first; add `josh` only if someone needs a standalone history-bearing Ring 1 clone. |

---

## 4. Recommended Architecture: Two Code Rings + Manifest Registry (Amended 2026-12-10: MODIFY)

Following our frontier consults (`docs/06`), we simplify the topology to **avoid submodule sprawl inside linked worktrees** (`git-worktree` `BUGS` warning) and **avoid creating premature multi-repo overhead**. The 2026-12-10 MODIFY ruling (`docs/06` §6 row 17) keeps `tendcf` and `djbclark-ade` as standalone, independently writable repos pinned from `manifests/topology.toml` instead of importing them as Ring 1 subtrees; shared wire schemas live in a separate `frdminc/fiefd-schemas` repo (row 18):

```text
frdminc/fiefd (Wave 1 execution repo -> Ring 1 hub; REUSE/SPDX LICENSES/)
├── AGENTS.md, CLAUDE.md -> AGENTS.md, README.md, SECURITY.md
├── bin/
│   └── fiefd                     # Stdlib sparse-profile & workspace helper (Wave 1+)
├── manifests/
│   ├── topology.toml             # Registry: standalone first-party repos, fork URLs, upstreams, licenses, protected pin refs
│   └── profiles/                 # Named cone-mode sparse-checkout profiles
│       ├── minimal.toml
│       ├── ade.toml
│       └── android.toml
│
├── projects/                     # RING 1: Leaf first-party subtrees only (optional, later; git filter-repo history)
│   ├── paseo-plugin-questions-please/
│   ├── paseo-runner/
│   └── android-text-integrated-icons/
│
├── modules/                      # RING 2: Minimal independent first-party repos / submodules (handqa precedent)
│   ├── handqa/                   # -> https://github.com/frdminc/handqa.git (existing GPL-3.0-or-later; consumed by pkb-rocks/plektra)
│   ├── aiuse/                    # -> https://github.com/frdminc/aiuse.git (Ruled Ring 2: clean MIT PyPI + homebrew-aiuse isolation)
│   └── ci-offload/               # -> https://github.com/frdminc/ci-offload.git (Wave 1: narrowed github-ci-run + capacity fallback Action/CLI)
│
└── packages/                     # In-monorepo shared libraries (Ring 1 consumers only)
    └── fief-paseo-runtime/       # Shared snapshot-binding.mjs, Paseo daemon client wrappers, test fixtures

# REGISTRY (NO gitlinks inside fiefd), standalone first-party repos kept as sibling checkouts, version-pinned
#   (MODIFY 2026-12-10; no filter-repo import):
#   -> tendcf (compiler, schemas, CFEngine policy, tendcf-validate; keeps its own per-repo trust model),
#      djbclark-ade (agent routing, Paseo plugins, hooks, skills; MIT/SIPB-specific skills moved to MIT Forgejo),
#      frdminc/fiefd-schemas (Apache-2.0 wire JSON schemas + vectors: append-ledger/v1, fleet-profile/v1,
#      fleet-apply-report/v1; consumers will vendor the files + a fiefd-schemas.lock, no submodule; created 2026-12-12).
#   The upstream secretspec schema (https://secretspec.dev/schema/secretspec.schema.json) is vendored with its SHA-256 recorded here; validation uses only the vendored copy.
# RING 3: Patched third-party forks also stay in manifests/topology.toml
#   -> sudo-secretspec, ShizukuPlus (absorbs ShizukuTendCF), Obtainium, paseo,
#      paseo-plugins-{omercnet,gpambrozio}, paseo-{baton,session-recovery,transcript-search},
#      core, libntech, termux-packages, bcfg3, Graft, rtk, plocate-macos,
#      bottom, hermes-agent, cline, litellm, firecrawl, etc. (as sibling checkouts on disk).
```

### Why the Registry (Ring 3 and Standalone Repos) Uses `manifests/topology.toml` Instead of Git Submodules
1. **Worktree Safety (`git-worktree` `BUGS`):** Every AI agent here writes inside a linked worktree (`git worktree add`). Git's own `git-worktree` documentation warns explicitly: *"Multiple checkout in general is still experimental, and the support for submodules is incomplete. It is NOT recommended to make multiple checkouts of a superproject."* Linked worktrees containing submodules also cannot be moved and require `--force` removal.
2. **Force-Pushed Fork Hygiene:** Forks we rebase against upstream (`sudo-secretspec`, `paseo`, `ShizukuPlus`, `core`) rewrite branch tips. A naive gitlink pin breaks on GC after force-push, and `shallow = true` prevents local rebases/cherry-picks. Instead, `manifests/topology.toml` pins **`fiefd-pin/<date>` reachable tags** on non-force-pushed refs, verified against a base-branch URL allowlist in CI (`CODEOWNERS` protected), while keeping forks as full sibling checkouts on disk.
3. **Submodule Sprawl Guard:** Ring 2 only keeps repositories that genuinely have **multiple independent or external consumers** (`frdminc/handqa`, plus narrowed `frdminc/ci-offload` delivered primarily as a reusable Action / CLI rather than forcing nested submodules into third-party forks).

---

## 5. First-Class Sparse Checkout & Packaging Design

### 5.1 Single-Project Sparse Clone (Exact Verified `git 2.56.1` Commands)
A contributor or CI runner checking out only the registry, docs, and `packages/fief-paseo-runtime` (`tendcf` and `djbclark-ade` are separate sibling checkouts resolved from `manifests/topology.toml`, not cone paths):
```bash
git clone --filter=blob:none --no-checkout --sparse https://github.com/frdminc/fiefd.git
git -C fiefd sparse-checkout set --cone manifests docs packages/fief-paseo-runtime
git -C fiefd checkout main
```
Key rules derived from `git-sparse-checkout(1)` (`INTERNALS — SUBMODULES`) and `git 2.56.1`:
- **Never pass `--recurse-submodules` at clone time on a sparse checkout** (Git's sparse-checkout machinery never initializes or deinitializes submodules automatically based on cone patterns).
- When `modules/` submodules ARE needed inside an integration clone or CI job, scope `submodule.active` explicitly before `git submodule update --init`:
  ```bash
  git -C fiefd config --unset-all submodule.active || true
  git -C fiefd config --add submodule.active modules/handqa
  git -C fiefd submodule update --init
  ```
- **Per-Worktree Sparse Cones:** Enable `git -C fiefd config extensions.worktreeConfig true` once. Then inside each linked worktree, run `git -C <worktree-path> sparse-checkout set --cone <slice-paths...>`. (`git sparse-checkout set` writes directly to that worktree's isolated `$GIT_DIR/worktrees/<name>/info/sparse-checkout` without needing any non-existent `--worktree` or `--config` flag.)
- Note: Lazy blob fetches in `--filter=blob:none` clones fail if offline or without cached GitHub credentials; CI and offline environments should omit `--filter=blob:none` or pre-fetch active cones.

### 5.2 Standalone Package Distribution (`aiuse`, Paseo Plugins) Without License Leakage
- **`aiuse` (PyPI + Homebrew, Ruled Ring 2 — 2026-12-01):** Moving `djbclark/aiuse` -> `frdminc/aiuse` (and `djbclark/homebrew-aiuse` -> `frdminc/homebrew-aiuse`) as a Ring 2 standalone repo/submodule preserves pure `MIT` source tarballs, PyPI OIDC Trusted Publishing, and Homebrew distribution cleanly without ever mixing `GPL-3.0-or-later` `tendcf` code into `MIT` `aiuse` releases.
- **Paseo Plugins (`paseo-plugin-questions-please`, `paseo-runner`):** Paseo natively installs plugins from monorepo subdirectories (`paseo plugin install git:owner/repo:subdir`, `paseo/docs/plugins.md`).

### 5.3 CI Path-Filtering & Graft Interaction
- **Aggregator Check Pattern:** Path-filtered GitHub Actions jobs paired with required branch-protection status checks get stuck in `Pending` when skipped. `fiefd` MUST use a single always-run **aggregator job** (plus `adversary-marker` gate) that collects path-filtered sub-jobs cleanly.
- **Graft Indexing:** `graft` indexing inside a sparse worktree has not yet been benchmarked for automatic cone isolation and should be verified empirically before relying on it inside partial clones.
