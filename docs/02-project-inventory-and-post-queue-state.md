# 02 — Public Repository Inventory & Post-Plan / Post-Queue Target State

## 1. Scope & Boundary Rules

This inventory classifies active **public** `frdminc/*`, `djbclark/*`, and related ecosystem repositories against `START-HERE-djbclark-frdminc`, `gh repo list`, and local workspaces as of 2026-12-01.

**Hard Exclusions (Out of `frdminc/fiefd` Scope):**
1. **`stayturgid` and all operator-site repositories:** `djbclark/stayturgid` (deprecated in favor of `tendcf`) and all site overlays / private companion repositories (`site-*`) stay outside `fiefd` because they hold machine-specific inventories, host layouts, or private operator state.
2. **MIT / SIPB / Athena projects:** Repositories canonical on `forgejo.mit.edu` (and their GitHub mirrors `nix-globalprotect`, `ci-image-plektra`) remain on MIT Forgejo.
3. **Private repositories & unpatched historical third-party copies:** All private repositories (private applications, private configs/notes) and archived/unmodified historical copies remain strictly outside public `frdminc/fiefd`.

---

## 2. Repository Classification Table

### Ring 1 — Native Monorepo Subtrees (`projects/<name>/`) and Standalone Registry-Pinned First-Party Repos

Leaf first-party projects we originated that may benefit from atomic refactoring (optional, later). **Amended 2026-12-10 (MODIFY, `docs/06` §6 row 17):** `tendcf` and `djbclark-ade` are **not** imported; they stay standalone, independently writable repos pinned from `manifests/topology.toml`.

| Target Path in `fiefd` | Current Repo(s) | License | Role & Notes |
|---|---|---|---|
| *Standalone, registry-pinned (MODIFY 2026-12-10; was `projects/djbclark-ade/`)* | `frdminc/djbclark-ade` (canonical after org transfer; absorbs `djbclark/claude-orchestration-skills`, `frdminc/ops-djbclark`; archives `frdminc/warpbuild-pilot`) | Verify / SPDX | Agent orchestration, routing (`route_agent.py`), Paseo plugins, hooks, and skills (MIT/SIPB material actually in `djbclark-ade` — MITnet paper-access bridge, SIPB pool/Forgejo host site values, and MIT history docs — moves to `forgejo.mit.edu/djbclark/sipb-agent-skills` or private site overlays per Ruling 7, while generic Forgejo/CI skills remain; `sipb-llm-bench` and `barnowl` already live outside `djbclark-ade`). Evolves toward a `tendcf` capsule (`frdminc/djbclark-ade#1177`, [`docs/tendcf-module-readiness.md`](https://github.com/frdminc/djbclark-ade/blob/master/docs/tendcf-module-readiness.md)). |
| `projects/paseo-plugin-questions-please/` | `frdminc/paseo-plugin-questions-please` | Verify / SPDX | Paseo plugin surfacing agent questions/decisions; shares `packages/fief-paseo-runtime/`. |
| `projects/paseo-runner/` | `frdminc/paseo-runner` | Verify / SPDX | Paseo script-pack button plugin (`docs/DESIGN.md`); shares `packages/fief-paseo-runtime/`. |
| `projects/autojs6-typescript/` | `frdminc/autojs6-typescript` | Inactive (kept, not run) | TypeScript + Rhino starter paired with `AutoJs6`; not extracted into `projects/` unless `AutoJs6` is revived (operator, 2026-12-13). |
| `projects/android-text-integrated-icons/` | `frdminc/android-text-integrated-icons` | Verify / SPDX | Android launcher icon generator CLI for fleet UI polish. |
| *Standalone, registry-pinned (MODIFY 2026-12-10; was ruled `projects/tendcf/` Wave 2 import, 2026-12-01)* | `frdminc/tendcf` (already folded archived `frdminc/nix2cf`) | `GPL-3.0-or-later` *(root `LICENSE`, `LICENSES/`, `REUSE.toml` and CI `reuse` lint present; corrected 2026-12-14, previously listed as needed)* | Core compiler, Schema `v11` live (`D1` / `Ruling A` -> `v12+`/`v13+` next), CFEngine policy, `tendcf-validate`, `tendcf-agent`. Originally ruled for Wave 2 import into `projects/tendcf/` (Ruling 1 in `docs/06`); amended 2026-12-10: no import, version-pinned in `manifests/topology.toml`, with `tendcf`'s own per-repository trust model (Gate 1 approved repo/ref + branch protection) left intact. Revisit on evidence (`docs/06` §6 rows 16–17). |

*(Note on `tendcf`'s public-site pattern: `frdminc/tendcf#98` defines `tendcf-private-<site>` + optional `tendcf-public-<site>`. Generic reusable example site templates live in `tendcf/examples/site/`, whereas any specific operator's live public/private site repos remain external.)*

### Ring 2 — Minimal Independent Modules (`modules/`) and the Separate Schemas Repo

Only tools with genuine independent/external consumers; cross-language wire contracts live in a separate repo (below):

| Path / Repo | License | Origin & Consumers |
|---|---|---|
| `modules/handqa/` (`frdminc/handqa`) | **`GPL-3.0-or-later`** | Guided Android HITL QA harness (CLI, MCP, `overlay-app`). Existing standalone submodule consumed by `pkb-rocks/plektra`, `djbclark-ade`, and `tendcf`. Retains Python ADB target/`flock` helper (`handqa/runlock.py`). |
| `modules/aiuse/` (`djbclark/aiuse` -> `frdminc/aiuse`, Ruled Ring 2 2026-12-01) | **`MIT`** | Quota aggregation, pace/burn forecasting, and pool ranking CLI/MCP server (`aiuse-quota.v1.8`). Moved to `frdminc/aiuse` (+ `frdminc/homebrew-aiuse`) as a standalone Ring 2 submodule for clean MIT tarball, PyPI, and Homebrew isolation (Ruling 4 in `docs/06`). |
| `modules/ci-offload/` (`frdminc/ci-offload`, Wave 1 extraction) | `Apache-2.0` *(operator ruling, 2026-12-13)* | Shared CI offload tools: portable `github-ci-run` + the full `ci-capacity-fallback` engine and policy (`sudo-secretspec#26` / `djbclark-ade#76`). Repo created 2026-12-13; no consumer switched yet. |
| `frdminc/fiefd-schemas` *(created 2026-12-12, Wave 1; separate public repo, registry entry only, no `modules/` gitlink; ruled 2026-12-10)* | `Apache-2.0` | Pure JSON Schemas + conformance vectors, initially two contracts (`append-ledger/v1`; `fleet-profile/v1` with its companion `fleet-apply-report/v1`), to be consumed across Python (`tendcf`), Rust (`sudo-secretspec`), and Kotlin (`ShizukuPlus`), each of which will vendor the files plus a `fiefd-schemas.lock` (none has yet), without code coupling or GPL contamination. The `secretspec-manifest.v1` schema was dropped: upstream's `https://secretspec.dev/schema/secretspec.schema.json` will be pinned by digest in the registry (Wave 3) instead. |

*(Standby Ring 1 repos kept standalone unless needed: `frdminc/bot-briefs` and `frdminc/upstream-watch` remain independent repos until they actually share build/runtime code with `djbclark-ade`.)*

### Ring 3 — Patched Third-Party Forks (`manifests/topology.toml`, Sibling Checkouts)

Maintained in `manifests/topology.toml` (with upstream remotes, `fiefd-pin/<date>` tags, and license tracking) rather than gitlink submodules:
- **Core Fleet & Security Forks (`7`):** `frdminc/sudo-secretspec` (`Apache-2.0`, absorbing `djbclark/secretspec-sqlite`), `frdminc/ShizukuPlus` (`Apache-2.0`, absorbing `frdminc/ShizukuTendCF`; `Shizuku-API` archived), `frdminc/Obtainium` (`GPL-3.0`), `frdminc/core`, `frdminc/libntech`, `frdminc/termux-packages`, `frdminc/bcfg3`. *(Inactive, kept but not run: `frdminc/AutoJs6`, dropped by the operator 2026-12-13; last fork commit 2026-07-22; not pinned in `manifests/topology.toml` unless revived.)*
- **Agent Harness & Plugin Forks (`8`):** `frdminc/paseo`, `frdminc/paseo-plugins-omercnet`, `frdminc/paseo-plugins-gpambrozio`, `frdminc/paseo-baton`, `frdminc/paseo-session-recovery`, `frdminc/paseo-transcript-search`, `frdminc/better-paseo`, `frdminc/hermes-agent`. *(Fork used only for upstream PRs: `frdminc/CodexBar`, 0 commits ahead / 246 behind `steipete/CodexBar` as of 2026-12-13. We never run the fork; it exists only to submit PRs upstream, per the CodexBar lead and the operator, 2026-12-13. It is not pinned in `manifests/topology.toml` unless it carries patches. CodexBar itself (upstream `steipete/CodexBar`) is a required runtime dependency: `aiuse` reads usage for many vendors through it.)*
- **Utility / Tooling Forks (`19`):** `frdminc/Graft`, `frdminc/rtk`, `frdminc/plocate-macos`, `frdminc/bottom`, `frdminc/cline`, `frdminc/litellm`, `frdminc/litellm-docs`, `frdminc/firecrawl`, `frdminc/crush`, `frdminc/orca`, `frdminc/coding_agent_account_manager`, `frdminc/openusage`, `frdminc/ralph-tui`, `frdminc/refined-antigravity-acp`, `frdminc/bb`, `frdminc/tgcli`, `frdminc/claude-code-mods`, `frdminc/KIRA`, `frdminc/pi-goal`. *(Forks whose patches merged upstream or that are dormant should be pruned from `manifests/topology.toml` during Wave 3.)*

### Consolidate-Then-Archive & Borderline Candidates

- **Consolidate & Archive (After verifying git commit reachability on the survivor):**
  - `djbclark/secretspec-sqlite` -> fold issues `#1`–`#2` into `frdminc/sudo-secretspec`, then archive.
  - `frdminc/ShizukuTendCF` -> finish porting delta + resolving `#26`/`#29`/`#30`/`#31`/`#47` onto `frdminc/ShizukuPlus`, then archive. (2026-12-14: preparation staged, archive step on HOLD; see docs/05.)
  - `djbclark/claude-orchestration-skills`, `frdminc/ops-djbclark`, `frdminc/warpbuild-pilot` -> fold any unique docs/skills into `djbclark-ade`, then archive.
  - `frdminc/paseo-plugin-dann-workspace-accent` -> already disabled per `START-HERE`; leave archived/excluded.
- **Borderline / Excluded Repos (Ruled Excluded, 2026-12-01, Ruling 6 in `docs/06`):**
  - Hardware & standalone apps: `djbclark/PalmChord`, `frdminc/ssmaxx-pub`, `frdminc/wristchess-phone`, `frdminc/wristchess-unihertz-titan-2-elite-mod`, `frdminc/physiboard`, `djbclark/plektra-djbclark` + `frdminc/plektra-test-evidence` (upstream is `pkb-rocks/plektra`, which already consumes `frdminc/handqa`), `djbclark/superbrain`, `frdminc/VESTI`, `djbclark/Thaw`, `frdminc/right-folder`, `djbclark/wastebin`, `frdminc/api-anything`, `frdminc/RevengeQuickSwitcher`, and legacy retired Herdr repos (`herdr*`, `paseo4herdr`, `collie`).

---

## 3. Post-Implementation-Plan & Post-Queue Target State Analysis

Designing `fiefd` around today's snapshot alone would recreate overlap as projects ship their active queues:

### 3.1 `frdminc/tendcf`
- **Active Plans & Queues (verified 2026-12-10):** [`master-implementation-plan-2026-12-10.md`](https://github.com/frdminc/tendcf/blob/master/docs/architecture/master-implementation-plan-2026-12-10.md) Phases 0–4 and `docs/architecture/architecture-DEFINITIVE-v3.md` Stages 0–16 (`§12` 2026-12-03 erratum); **Schema `v11` shipped** (`artifact-tree`, `file`, `symlink`, `link-writer`; `PRs #150`, `#161`, `#163`, `#168`, `#173`, `#174`–`#177` merged; tracking issue `#156` closed `2026-12-03`); under `D1` (`#156`) + `Ruling A`, Stage 6 Android moves to `v12` (if `v11` Ed25519 custody holds) or `v13+` (if `Ruling A` adds P-256 `sig_alg` at `v12`), with `nix-darwin` Slice 4 taking the following bump (`v13+`/`v14+`). Open pre-existing queue (excluding `#178` & `fiefd#8`, after `#173` merged): `4` open PRs (`#165`, `#170`, `#171`, `#172`), `17` open issues (`#1`, `#2`, `#3`, `#71`, `#72`, `#93`, `#98`, `#110`, `#111`, `#137`, `#151` in triage, `#153`, `#154`, `#164`, `#166`, `#167`, `#169`). *(Notes: `#63` workflow permissions lint and `#119` audit log are already **closed/shipped** baselines; standalone `frdminc/nix2cf` is archived at `cb3cb238` / predecessor `572b0b70` and folded into `tendcf/compiler/` + `plugins/frontends/nix/`.)*
- **Post-Queue Target State:** `tendcf compile` evaluates Nix modules (`D49` Nix-first) + YAML fixtures against `site.lock`, producing signed RFC 8785 Goal Files; pure-stdlib (`python3 -I -S`) `tendcf-validate` verifies signatures, diffs against approved baseline, presents non-truncated plain-language review (`CLI` / AGPL-3.0 `TUI` / Android `tendcf-agent`), projects `host_specific.json` to CFEngine, and ships event-joined `audit_log.py` JSONL spools over forced-command SSH (`D18`) into rebuildable per-device + fleet SQLite indexes.
- **Consolidation Impact:** `tendcf` IS the convergence engine for `fief` capsules (Schema `v11` already supplies `file`/`symlink`/`link-writer` domains and unprivileged `cf-agent` user scope; Phase 1 `U0 -> U1 -> U2` ships the standalone daily-driver Mac path ahead of Waves 2–3; `tendcf` is not imported into `fiefd`, only registry-pinned).

### 3.2 `frdminc/djbclark-ade`
- **Active Plans & Queues:** `docs/setup-plan.md` (S1–S9); `docs/queue.md` Carried `#32` (one-step install/update), `#33` (Pi routing), `#35` (`ade-sched` Paseo schedule admission), `#36` (`models.dev` pricing), `#65`–`#73` (net resume, reviewer monitor, central non-blocking questions + A2UI, quota freshness, 3-box enforcement, auto re-handoff, Code Mode, no hard CI timeouts, pool pin verify), `#76` (`github-ci-run` / `bg`), `#82`, `#85`, `#92`, `#103`/`#104`, `#108`, `#116`, `#128`, `#130`, `#134`, `#135`; open `PRs #1178`, `#290`; open issues `#1177` (merge as `tendcf` module), `#1179`, `#1182`, `#1183`, `#1185`.
- **Post-Queue Target State:** `djbclark-ade` sheds imperative installer/OS-scheduler plumbing (`ade-install`, `ade-update`, non-Paseo `ade_sched.py` backends) onto `tendcf` capsules, pulls quota/pricing cleanly from `aiuse`, offloads CI scripts via `modules/ci-offload`, and focuses strictly on **agent routing (`route_agent.py` — currently `4,905` lines), hooks, skills, and Paseo plugins**.

### 3.3 `frdminc/aiuse`
- **Active Plans & Queues:** `docs/next-options.md` (`#10` announce, `#11` thin MCP stdio, `#13`–`#16`), open `PR #64` (fence Pi/OpenAI cost estimates from cash authority) and `PR #66` (Gitleaks CI), draft `PR #32`, issues `#67` (per-provider metered budgets + fail-closed unknown `[budgets.*]`), `#68` (`--available` false-exhaustion fix), `#35`/`#36`.
- **Post-Queue Target State:** Single authoritative quota, metered budget, and `models.dev` pricing CLI/MCP service (`schema 1.8+`), eliminating parallel normalization/pace/pricing code in `djbclark-ade` (`route_agent.py` calls `aiuse --available --json` instead of re-implementing quota math).

### 3.4 `frdminc/sudo-secretspec` (+ `secretspec-sqlite`)
- **Active Plans & Queues:** `0.21.1-sudo.12+`; `PRs #21` (Linux packaging), `#22` (fork security/CI pins), and `#26` (macOS runner capacity fallback, closing `#20`) are merged and get-latency issue `#9` is closed; remaining open work covers `ci-offload` consumer adoption, `djbclark/secretspec-sqlite` archive check, and open issues `#2`, `#3`, `#10`, `#11`, `#14`/`#16` (append-only audit shipping/tip pin), and `#15` (upstream SQLite provider).
- **Post-Queue Target State:** Low-latency secret mediation (`#9` closed; any future resident socket broker switching auth off `sudo` requires separate security review), cross-platform macOS/Debian/NixOS secret mediation, encrypted backups, and append-only audit shipping matching the shared `append-ledger` wire schema. Remains **explicitly installed/managed outside `fief` capsule teardown** (`ADE` Order 12 & `sudo-secretspec` privilege boundary).

### 3.5 Android Stack (`ShizukuPlus`, `ShizukuTendCF`, `Obtainium`, `handqa`; `AutoJs6` inactive)
- **Active Plans & Queues:** `ShizukuTendCF` rebase completion (issues `#26`, `#29`, `#30`, `#31`, `#47`); `Obtainium` headless `FleetProfileActivity.kt` / `FLEET_PROFILE.md`; `handqa` (`0.4.1+`) HITL overlay + MCP harness.
- **Post-Queue Target State:** `ShizukuTendCF` merges cleanly into `ShizukuPlus` (with configurable/signed signer policy instead of hardcoded digests) and is archived; `ShizukuPlus`, `Obtainium`, and `tendcf-agent` align on one shared `fleet-profile.v1` JSON schema while `handqa` owns the shared Python ADB lock/target helper.

### 3.6 `paseo` & Paseo Plugins + CFEngine Forks (the `frdminc/CodexBar` fork is used only for upstream PRs; CodexBar itself is a required dependency)
- **Active Plans & Queues:** `frdminc/paseo` `PRs #8`–`#12` (Gitleaks, sidebar sync, workspace pin CLI, title locking) & Build 5 `paseo-nix`; `paseo-plugin-questions-please` `PR #1` (Decisions screen); `frdminc/core` `PRs #100–#103` & issues `#85`/`#88`/`#90`; `frdminc/libntech` `PRs #13–#15` & issues `#8`/`#10`/`#16`.
- **Post-Queue Target State:** `paseo` plugins (`questions-please`, `paseo-runner`, `ade-*`) converge on shared Paseo runtime helpers (`packages/fief-paseo-runtime/` for imported leaf plugins) + unified Queue `#67` Decisions UX; `core` and `libntech` are canonical under `frdminc/` with minimal tracked patch overlays.
