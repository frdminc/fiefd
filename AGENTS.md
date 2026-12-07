# AGENTS.md — frdminc/fiefd

`CLAUDE.md` is a symlink to this file. Human overview: [README.md](README.md).

## What `fiefd` Is

`frdminc/fiefd` (**Freedom Included Electronics Fleet, Declarative** — CLI and PyPI package `fiefd`) is the consolidation hub, architecture plan, and future unified home for our interrelated developer/fleet tooling, agent infrastructure, and VM-less host-native configuration management centered on [`tendcf`](https://github.com/frdminc/tendcf) and [`djbclark-ade`](https://github.com/djbclark/djbclark-ade).

Wave 0 architecture and rulings are complete. Wave 1 is in progress as of 2026-12-06: prerequisites and shared-module extraction are being completed before any code moves. No Ring 1 subtree imports have started. Execution trackers are issues [#2](https://github.com/frdminc/fiefd/issues/2)–[#6](https://github.com/frdminc/fiefd/issues/6); the verified current-status matrix and the Omarchy-for-the-fleet product frame are in `README.md` and `docs/05`.

## Scope & Strict Exclusions

1. **Public only — zero secrets, hostnames, or private overlays:** Never commit credentials, tokens, private SSH/signing keys, local macOS home paths, hostnames, device serials, RFC1918 site inventories, or private session transcripts. Credentials are always named symbolically via `sudo-secretspec`.
2. **Excluded repositories (do NOT merge into `fiefd`):**
   - `stayturgid` and all operator-site / private repositories (`site-*`, private configs, private memory).
   - MIT / SIPB / Athena projects hosted on `forgejo.mit.edu` (and their GitHub mirrors), which remain canonical on MIT Forgejo.

## Planned Three-Ring + Registry Topology

| Layer | Path | Mechanism | Contents |
|---|---|---|---|
| **Ring 1** | `projects/<name>/` | Native monorepo subtrees (`git filter-repo` history preserved) | Tightly coupled first-party projects (`tendcf` with path-scoped rulesets + `site.lock` subtree pinning, `djbclark-ade` after moving MIT/SIPB-specific skills to MIT Forgejo, `paseo-plugin-questions-please`, `paseo-runner`, `autojs6-typescript`, `android-text-integrated-icons`) |
| **Ring 2** | `modules/<name>/` | Independent first-party repos / submodules (`handqa` model) | Standalone tools with external consumers (`frdminc/handqa`, `frdminc/aiuse`, narrowed `frdminc/ci-offload` scripts/Action) and permissive wire-format JSON schema repositories |
| **Ring 3** | `manifests/topology.toml` | Declarative registry + protected `fiefd-pin/<date>` tags (no `vendor/` gitlinks) | Patched third-party forks (`sudo-secretspec`, `ShizukuPlus`, `Obtainium`, `AutoJs6`, `paseo`, `CodexBar`, `cfengine-core`, `libntech`, etc.) maintained as sibling checkouts so linked worktrees never trigger Git's `git-worktree` submodule hazards |

### Sparse-Checkout & Worktree Rules

- Contributors and single-project agents use partial cone-mode sparse checkouts:
  `git clone --filter=blob:none --no-checkout --sparse https://github.com/frdminc/fiefd.git` followed by `git sparse-checkout set --cone <paths...>`.
- Enable `git config extensions.worktreeConfig true` when using linked worktrees so `git sparse-checkout set --cone` inside one worktree stays isolated from sibling checkouts (`git sparse-checkout set` manages per-worktree config automatically without non-existent `--worktree`/`--config` flags).
- Do NOT combine linked worktrees with active submodules (`git-worktree` `BUGS` documents incomplete submodule support); keep Ring 3 forks in `manifests/topology.toml` and materialize any Ring 2 submodule only in CI or a dedicated integration checkout with `submodule.active` scoped to the active cone.
- Every `.gitmodules` entry uses canonical HTTPS URLs (`https://github.com/frdminc/<repo>.git`) and base-branch URL allowlist verification in CI.

## Document Map

| Document | Covers |
|---|---|
| [README.md](README.md) | Human overview, architecture diagram, sparse-checkout quick start, and document index |
| [docs/01-vision-and-git-topology.md](docs/01-vision-and-git-topology.md) | Naming (`-d` options & `fief`/`fiefd`), Git composition trade-offs, Ring 1–2 + Ring 3 registry layout, sparse cones |
| [docs/02-project-inventory-and-post-queue-state.md](docs/02-project-inventory-and-post-queue-state.md) | Public repo inventory, strict exclusions, borderline candidates, and post-plan / post-PR / post-issue states |
| [docs/03-deduplication-and-shared-submodules.md](docs/03-deduplication-and-shared-submodules.md) | Cross-repo duplication audit, `handqa` rubric, narrowed `ci-offload`, wire schemas vs submodules, license notes |
| [docs/04-vmless-config-management.md](docs/04-vmless-config-management.md) | Soup-to-nuts VM-less config architecture (`tendcf` compile-time bytes, unprivileged `cf-agent`, State-1 minimal boundary) |
| [docs/05-project-change-recommendations-and-migration.md](docs/05-project-change-recommendations-and-migration.md) | Concrete recommendations for existing repos' plans/specs/issues/PRs + Waves 0–4 migration sequence |
| [docs/06-frontier-consults-and-open-questions.md](docs/06-frontier-consults-and-open-questions.md) | Provenance & synthesis of 2 non-Gemini frontier consults (Claude Fable 5.2 & Grok 4.7) + `/steps` scope decisions |

## Working Conventions

- **Claimed Worktrees & Atomic Commits:** Develop inside a claimed linked worktree (`git worktree add`), never directly in a shared checkout; never run `git stash` across worktrees.
- **Independent Verification & CI Hygiene:** Keep `.github/workflows/` pinned to 40-hex commit SHAs with least-privilege `permissions:`; verify `CLAUDE.md` symlink integrity, clean relative markdown links, and zero local paths/secrets in CI.
- **License, CAA, & Governance Discipline:** Respect distinct directory licenses (`GPL-3.0-or-later`, `Apache-2.0`, `MIT`) under REUSE `LICENSES/` conventions (sole-authored utility extractions relicensed case-by-case when needed by Apache/MIT forks); keep `collaborators_only` PR gating until Wave 5 ships the external contributor click-through Copyright Assignment Agreement to **Freedom Included / Daniel Joseph Barnhart Clark**; do not modify sibling repositories without explicit operator authorization.

## Graft Navigation

If `/graft/` is built locally (`graft build`), query it with `graft ask "<query>" --source` (or `--no-refresh` in read-only reviews) before grepping source files. Keep `/graft/` gitignored and `.ignore` tracked.
