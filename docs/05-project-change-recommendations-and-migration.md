# 05 — Project Change Recommendations & Phased Migration Roadmap

All items below are actionable proposals for each owning repository's plans, specifications, issues, PRs, and code — sequenced so **no live agent work or open PR queue is disrupted** and **no sibling repository is modified without explicit operator approval**.

---

## 1. Repository-by-Repository Change Recommendations

### 1.1 `frdminc/tendcf`
- **Hold Monorepo Import Pending Explicit Operator Ruling (`docs/06` Decision 1):** Under `tendcf` Decision `D46(9d)`, `site.lock` pins a protected branch with required human review and strict descent (`no force-push`, `no bypass`). Importing `tendcf` straight into a high-velocity agent repo (`djbclark-ade`) merges two write-authority models unless protected by path-scoped rulesets on `projects/tendcf/{schema,tools,policy}` and commit+subtree-digest pinning. Either keep `frdminc/tendcf` external through State 1 (recommended) or adopt those rulesets + amend `D46(9d)` first.
- **Land Open Queue Cleanly In Place First:** Merge `PR #150` (`tools/tendcf_validate.py` Step 9 approval checks) and verify `#98` workspace layout lookups before any subtree/module integration.
- **Schema Sequencing (`architecture-DEFINITIVE-v3.md` §9.6–9.8):** Keep `v9` (`launchd` domains) -> `v10` (Android `profile` + `agent` id) -> reserve **`v11+`** for user-scope `file` / `symlink` domains (`state: present | absent` tombstones) and **unprivileged `cf-agent` (`~/.cfagent`)** execution (`docs/04`).
- **Keep Shipped Baselines Noted Cleanly:** Reference `tendcf#63` (`workflow_permissions_lint.py`, closed) and `tendcf#119` (`audit_log.py`, closed) as shipped baselines; publish the `append-ledger.v1` JSON schema + test vectors permissively (`Apache-2.0`) so external tools (`sudo-secretspec#14/#16`) align without cross-licensing `audit_log.py` (`GPL-3.0-or-later`).

### 1.2 `djbclark/djbclark-ade`
- **Pivot `docs/setup-plan.md` (S1–S4b) & `djbclark/djbclark-ade#1177`:**
  - Freeze new OS scheduler backends in `bin/ade_sched.py` (`4,503` lines) — focus `Queue #35` strictly on Paseo-native schedules, while OS unit convergence shifts to `tendcf` State-1 capsules (`docs/04` §5).
  - Refactor hardcoded relative/home assumptions across `bin/` and `claude/hooks/` behind one `ADE_ROOT` / `module_root` resolver, preparing cleanly for `projects/djbclark-ade/` and capsule generation trees.
  - Explicitly exclude `fief`/`tendcf` consent prompts from `bin/ade-approval-window` auto-approvals (`docs/04` §4.1).
- **Decouple `aiuse` Meters & Eliminate Script Drift:**
  - Stop duplicating quota normalization and `models.dev` pricing inside `bin/route_agent.py` (`4,905` lines, `Queue #36`); consume `aiuse --available --json` (or `aiuse` MCP `#11`) as the meter/price authority while keeping routing policy in `route_agent.py`.
  - Replace `scripts/github-ci-run` and `bin/ci-capacity-fallback` with `frdminc/ci-offload` (closing `Queue #76` and advancing `#72` once `sudo-secretspec#26` lands).
  - Unify duplicate `snapshot-binding.mjs` (`ade-window-name` & `ade-claim`) into `packages/fief-paseo-runtime/`.
- **Prerequisite Before Wave 2 Monorepo Import:**
  - Update ADE's "one repository = one project" assumptions across `ade-merge-ready`, `ade_claims`, `bin/ade-worker-run` (three-box window naming), `config/review-bots.toml`, `docs/queue.md`, and the merge-gate GitHub App ruleset (per the `frdminc` org-migration ruleset policy) so a `projects/<name>` monorepo slice routes cleanly without colliding across subprojects!
  - Resolve `Decision 7` (`docs/06`) regarding MIT/SIPB-specific skills currently living inside `djbclark-ade/skills/` (`forgejo`, `forgejo-ci`, `hyades-docker`, `sipb-llm-bench`, `barnowl`).
- **Retire Legacy Precursors:** Fold unique patterns from `djbclark/claude-orchestration-skills`, `frdminc/ops-djbclark`, and `frdminc/warpbuild-pilot` into `djbclark-ade` (or historical docs), then archive those three repos.

### 1.3 `djbclark/aiuse` (+ `homebrew-aiuse`)
- **Land In Place Before Move:** Merge `PR #64` (fence Pi/OpenAI cost estimates), `PR #66` (Gitleaks CI), and resolve `#67` (per-provider metered budgets + fail-closed config) and `#68` (`--available` false-exhaustion fix).
- **Own `models.dev` Pricing + MCP (`#11`):** Implement `models.dev` cached pricing lookup (`djbclark-ade` Queue `#36`) and thin MCP stdio (`#11`) directly in `aiuse`, publishing `aiuse-quota.v1.8` schema contracts.
- **Packaging & Placement (`Decision 4` in `docs/06`):** Transfer `djbclark/aiuse` -> `frdminc/aiuse` and `djbclark/homebrew-aiuse` -> `frdminc/homebrew-aiuse`. Either keep `frdminc/aiuse` in Ring 2 (recommended by strict rubric due to MIT license + PyPI/Homebrew external consumers) OR, if imported into Ring 1, cut releases via scoped `aiuse-v*` tags + PyPI OIDC Trusted Publishing and point `homebrew-aiuse` at the **PyPI sdist** (never a monorepo GitHub tarball containing GPL `tendcf`).

### 1.4 `frdminc/sudo-secretspec` & `djbclark/secretspec-sqlite`
- **Land `#20` / `PR #26` First, Then Switch to `ci-offload`:** Merge `sudo-secretspec#26` (runner capacity fallback) and `PR #21`/`#22` in place, then adopt the unified `ci-offload` script/Action (avoiding nested `.gitmodules` inside the upstream fork layout). Do **not** force `packaging/release.py` (`2,209` lines) into a shared Python package with `aiuse`.
- **Archive `djbclark/secretspec-sqlite`:** Confirm all unique commits and issues `#1`–`#2` are tracked under `frdminc/sudo-secretspec`, then archive `secretspec-sqlite`.
- **Align `#14`/`#16` on Wire Schema & Prioritize `#9`:** Implement append-only audit shipping (`#14`/`#16`) natively in Rust against `modules/schemas/append-ledger.v1.schema.json` (no CPython dependency). Prioritize `#9` (`2.3–6.1s` `get` latency) — while noting any future resident socket broker switching auth off `sudo` needs its own security review (`docs/06`). Keep `sudo-secretspec` **strictly outside** `fief` capsule teardown.

### 1.5 Android Stack (`ShizukuPlus`, `ShizukuTendCF`, `Obtainium`, `AutoJs6`, `handqa`)
- **Finish `ShizukuTendCF` Consolidation & Archive:** Merge `PR #44` (`github-ci-run` portability via `ci-offload`), port remaining fixes (`#26`, `#29`, `#30`, `#31`, `#47`) onto `frdminc/ShizukuPlus`, replace hardcoded signer digests with signed/configurable policy conforming to `fleet-profile.v1`, verify `git log` reachability of unique commits on `ShizukuPlus`, and archive `frdminc/ShizukuTendCF`.
- **`Obtainium` & `AutoJs6`:** Align `FleetProfileActivity.kt` / `FLEET_PROFILE.md` onto shared `fleet-profile.v1.schema.json` + conformance fixtures (without introducing a cross-license Gradle submodule dependency that complicates upstream PRs).
- **`frdminc/handqa`:** Retain `handqa` as our flagship `GPL-3.0-or-later` Ring 2 standalone submodule; expose its `ADB_TARGET` / `.adb-serial` + `ro.serialno` `flock` lock cleanly for Android device smoke checks.

### 1.6 `paseo`, Paseo Plugins, & CFEngine Forks
- **Ring 3 Registry Enrollment:** Keep `frdminc/paseo` (`PRs #8–#12`, Build 5 `paseo-nix`), plugin forks (`paseo-plugins-*`, `paseo-baton`, `paseo-session-recovery`, `paseo-transcript-search`), `CodexBar`, `hermes-agent` (transfer to `frdminc/hermes-agent`), `cfengine-core` (transfer `djbclark/core` -> `frdminc/cfengine-core`), and `libntech` (transfer `djbclark/libntech` -> `frdminc/libntech`) as independent sibling forks tracked in `manifests/topology.toml` with `fiefd-pin/<date>` tags.
- **First-Party Paseo Plugins -> Ring 1:** Move `paseo-plugin-questions-please` (`PR #1`) and `paseo-runner` into `projects/`, sharing `packages/fief-paseo-runtime/` (Paseo already installs directly from subdirectories via `git:owner/repo:subdir`).
- **`frdminc/START-HERE-djbclark-frdminc`:** Add `frdminc/fiefd` to `README.md` once published and update archived pointers as each consolidation wave completes.

---

## 2. Phased Zero-Downtime Migration Roadmap (Waves 0–4)

| Wave | Goal | Gate / Exit Criteria |
|---|---|---|
| **Wave 0** *(Current)* | Publish `frdminc/fiefd` planning repo (`AGENTS.md`, `CLAUDE.md`, `README.md`, `SECURITY.md`, hardened `lint.yml`, `docs/01`–`06`). | Zero empty files; `lint.yml` green; `ade-repo-preflight` high/medium findings resolved; 2 non-Gemini consults synthesized; operator walks `/steps` on `docs/06` decisions. |
| **Wave 1** | Finish in-flight PRs in existing repos (`tendcf#150`, `sudo-secretspec#26/#20/#22/#9`, `aiuse#64/#66/#67/#68`, `ShizukuTendCF` rebase + `#44`), THEN extract **only narrowed `frdminc/ci-offload`** + publish `modules/schemas/` (`append-ledger.v1`, `fleet-profile.v1`, `secretspec-manifest.v1`). | `ci-offload` CI green across Mac+Linux; `djbclark-ade`, `sudo-secretspec`, and `ShizukuPlus` consume it cleanly; `ShizukuTendCF` & `secretspec-sqlite` archived ONLY after verifying commit reachability on `ShizukuPlus` / `sudo-secretspec`. |
| **Wave 2** | Ring 1 subtree imports via `git filter-repo --to-subdirectory-filter projects/<name>/` (zero open PRs at each repo's quiesce point). Order: (1) `paseo-plugin-questions-please` + `paseo-runner` + `packages/fief-paseo-runtime/`; (2) `tendcf/` (if ruled in per Decision 1 after `#150` + quiet week); (3) `aiuse/` (if Ring 1 per Decision 4, after tap/PyPI transition); (4) `djbclark-ade/` LAST (after ADE project-key & merge-gate updates). | `git filter-repo` callback rewrites bare `#N` -> `owner/repo#N`; old-to-new commit map committed; aggregator CI green; standalone repos archived or converted to read-only mirrors. |
| **Wave 3** | Populate `manifests/topology.toml` + `fiefd-pin/<date>` tags for Ring 3 forks (pruning dormant forks); enable `bin/fief` sparse profiles (`extensions.worktreeConfig`) + base-branch pin-reachability CI verification. | Sparse checkout profiles tested in CI + linked worktrees; zero `gitlink` submodules inside linked worktree workflows. |
| **Wave 4** | Ship Minimal Viable State-1 VM-less Capsule (`djbclark-ade` user-scope dry-run on macOS canary VM first: `tendcf` Schema `v11+` `file`/`symlink` domains + unprivileged `cf-agent` + `managed-links.tsv`), then iterate toward State 2/3. | Canary VM completes signed dry-run, Touch-ID/root-baseline consent apply, pre-apply auto-revert drill, and clean tombstone removal before any daily-driver rollout ruling. |
