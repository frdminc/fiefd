# 05 — Project Change Recommendations & Phased Migration Roadmap

All items below are actionable proposals for each owning repository's plans, specifications, issues, PRs, and code — sequenced so **no live agent work or open PR queue is disrupted** and **no sibling repository is modified without explicit operator approval**.

---

## 1. Repository-by-Repository Change Recommendations

### 1.1 `frdminc/tendcf`
- **Prepare Wave 2 Monorepo Import (`projects/tendcf/`, Ruled 2026-12-01, Ruling 1 in `docs/06`):** Under `tendcf` Decision `D46(9d)`, `site.lock` pins a protected branch with required human review and strict descent (`no force-push`, `no bypass`). To import `tendcf` safely into `fiefd/projects/tendcf/` alongside `projects/djbclark-ade/` without weakening `D46(9d)`, enforce a **path-scoped human-review GitHub ruleset** on `projects/tendcf/{schema,tools,policy}` and amend `D46(9d)` + `site.lock` to verify commit + `projects/tendcf` subtree digest before any subtree move.
- **Amend `tendcf` §12 B6 sub 2 for Daily-Driver Apply (Ruled 2026-12-01, Ruling 3 in `docs/06`):** First complete the macOS canary VM dry-run & enforce pass in Wave 4, then amend §12 B6 sub 2 to allow Touch-ID-consented unprivileged `cf-agent` user-scope apply on the daily-driver Mac.
- **Land Open Queue Cleanly In Place First:** Merge `PR #150` (`tools/tendcf_validate.py` Step 9 approval checks) and verify `#98` workspace layout lookups before any subtree integration.
- **Schema Sequencing (`architecture-DEFINITIVE-v3.md` §9.6–9.8):** Keep `v9` (`launchd` domains) -> `v10` (Android `profile` + `agent` id) -> reserve **`v11+`** for user-scope `file` / `symlink` domains (`state: present | absent` tombstones) and **unprivileged `cf-agent` (`~/.cfagent`)** execution (`docs/04`).
- **Keep Shipped Baselines Noted Cleanly:** Reference `tendcf#63` (`workflow_permissions_lint.py`, closed) and `tendcf#119` (`audit_log.py`, closed) as shipped baselines; publish the `append-ledger.v1` JSON schema + test vectors permissively (`Apache-2.0`) so external tools (`sudo-secretspec#14/#16`) align without cross-licensing `audit_log.py` (`GPL-3.0-or-later`).

### 1.2 `djbclark/djbclark-ade`
- **Pivot `docs/setup-plan.md` (S1–S4b) & `djbclark/djbclark-ade#1177`:**
  - Freeze new OS scheduler backends in `bin/ade_sched.py` (`4,503` lines) — focus `Queue #35` strictly on Paseo-native schedules, while OS unit convergence shifts to `tendcf` State-1 capsules (`docs/04` §5).
  - Refactor hardcoded relative/home assumptions across `bin/` and `claude/hooks/` behind one `ADE_ROOT` / `module_root` resolver, preparing cleanly for `projects/djbclark-ade/` and capsule generation trees.
  - Explicitly exclude `fiefd`/`tendcf` consent prompts from `bin/ade-approval-window` auto-approvals (`docs/04` §4.1).
  - Track and fix tool edge cases uncovered during Wave 0 in [`djbclark/djbclark-ade#1190`](https://github.com/djbclark/djbclark-ade/issues/1190) (`git-commit-own` unborn `HEAD` skipping `pre-commit` on staged files + `completion-notice --lead-ack` transiently waking idle workers before archive).
- **Decouple `aiuse` Meters & Eliminate Script Drift:**
  - Stop duplicating quota normalization and `models.dev` pricing inside `bin/route_agent.py` (`4,905` lines, `Queue #36`); consume `aiuse --available --json` (or `aiuse` MCP `#11`) as the meter/price authority while keeping routing policy in `route_agent.py`.
  - Replace `scripts/github-ci-run` and `bin/ci-capacity-fallback` with `frdminc/ci-offload` (closing `Queue #76` and advancing `#72` once `sudo-secretspec#26` lands).
  - Unify duplicate `snapshot-binding.mjs` (`ade-window-name` & `ade-claim`) into `packages/fief-paseo-runtime/`.
- **Prerequisite Before Wave 2 Monorepo Import:**
  - Update ADE's "one repository = one project" assumptions across `ade-merge-ready`, `ade_claims`, `bin/ade-worker-run` (three-box window naming), `config/review-bots.toml`, `docs/queue.md`, and the merge-gate GitHub App ruleset (per the `frdminc` org-migration ruleset policy) so a `projects/<name>` monorepo slice routes cleanly without colliding across subprojects!
  - Move MIT/SIPB-specific skills (`sipb-llm-bench`, `barnowl`, MIT-only config) out of `djbclark-ade/skills/` to `forgejo.mit.edu/djbclark/sipb-agent-skills` before Wave 2 import, while keeping generic Forgejo/CI skills in `fiefd` (Ruling 7 in `docs/06`).
- **Wave 5 CAA Tracking:** Track the reusable click-through external contributor Copyright Assignment Agreement (to **Freedom Included / Daniel Joseph Barnhart Clark**) at the very end of the queue in [`djbclark/djbclark-ade#1191`](https://github.com/djbclark/djbclark-ade/issues/1191).
- **Retire Legacy Precursors:** Fold unique patterns from `djbclark/claude-orchestration-skills`, `frdminc/ops-djbclark`, and `frdminc/warpbuild-pilot` into `djbclark-ade` (or historical docs), then archive those three repos.

### 1.3 `djbclark/aiuse` (+ `homebrew-aiuse`)
- **Land In Place Before Move:** Merge `PR #64` (fence Pi/OpenAI cost estimates), `PR #66` (Gitleaks CI), and resolve `#67` (per-provider metered budgets + fail-closed config) and `#68` (`--available` false-exhaustion fix).
- **Own `models.dev` Pricing + MCP (`#11`):** Implement `models.dev` cached pricing lookup (`djbclark-ade` Queue `#36`) and thin MCP stdio (`#11`) directly in `aiuse`, publishing `aiuse-quota.v1.8` schema contracts.
- **Ring 2 Standalone Submodule Placement (Ruled 2026-12-01, Ruling 4 in `docs/06`):** Transfer `djbclark/aiuse` -> `frdminc/aiuse` and `djbclark/homebrew-aiuse` -> `frdminc/homebrew-aiuse`, tracking it in `fiefd` as `modules/aiuse/`. This keeps `MIT` source tarballs, PyPI OIDC releases, and Homebrew formulas cleanly isolated from `GPL-3.0-or-later` `tendcf` code inside Ring 1.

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

## 2. Phased Zero-Downtime Migration Roadmap (Waves 0–5)

| Wave | Goal | Gate / Exit Criteria |
|---|---|---|
| **Wave 0** *(Done — 2026-12-01)* | Publish `frdminc/fiefd` planning repo (`AGENTS.md`, `CLAUDE.md`, `README.md`, `SECURITY.md`, hardened `lint.yml` with `zizmor`, `docs/01`–`06`), apply `main` ruleset, sync `START-HERE` / `layout.conf`, settle all 10 `/steps` rulings. | Zero empty files; `lint.yml` + `zizmor` green; `ade-repo-preflight` `0 high, 0 medium`; 2 non-Gemini consults synthesized; all 10 operator rulings recorded. |
| **Wave 1** | Finish in-flight PRs in existing repos (`tendcf#150`, `sudo-secretspec#26/#20/#22/#9`, `aiuse#64/#66/#67/#68`, `ShizukuTendCF` rebase + `#44`), move MIT/SIPB-specific skills (`sipb-llm-bench`, `barnowl`) to MIT Forgejo, extract **only narrowed `frdminc/ci-offload`** + publish `modules/schemas/` (`append-ledger.v1`, `fleet-profile.v1`, `secretspec-manifest.v1`), and move `aiuse` -> `frdminc/aiuse` (Ring 2). | `ci-offload` CI green across Mac+Linux; `djbclark-ade`, `sudo-secretspec`, and `ShizukuPlus` consume it cleanly; `ShizukuTendCF` & `secretspec-sqlite` archived ONLY after verifying commit reachability on `ShizukuPlus` / `sudo-secretspec`. |
| **Wave 2** | Ring 1 subtree imports via `git filter-repo --to-subdirectory-filter projects/<name>/` (zero open PRs at each repo's quiesce point) + REUSE `LICENSES/` + case-by-case sole-author utility relicensing. Order: (1) `paseo-plugin-questions-please` + `paseo-runner` + `packages/fief-paseo-runtime/`; (2) `projects/tendcf/` (guarded by path-scoped human-review ruleset on `schema/`, `tools/`, `policy/` + `site.lock` subtree-digest pinning, after `#150` + quiet week); (3) `projects/djbclark-ade/` LAST (after ADE project-key & merge-gate updates). | `git filter-repo` callback rewrites bare `#N` -> `owner/repo#N`; old-to-new commit map committed; aggregator CI green; standalone repos archived or converted to read-only mirrors. |
| **Wave 3** | Populate `manifests/topology.toml` + `fiefd-pin/<date>` tags for Ring 3 forks (pruning dormant forks); enable `fiefd` sparse profiles (`extensions.worktreeConfig`) + base-branch pin-reachability CI verification. | Sparse checkout profiles tested in CI + linked worktrees; zero `gitlink` submodules inside linked worktree workflows. |
| **Wave 4** | Ship Minimal Viable State-1 VM-less Capsule (`djbclark-ade` user-scope `tendcf` Schema `v11+` `file`/`symlink` domains + unprivileged `cf-agent` + `managed-links.tsv`) on macOS canary VM first, then amend `tendcf` §12 B6 sub 2 for Touch-ID-consented user-scope apply on daily-driver Mac, iterating toward State 2/3. | Canary VM completes signed dry-run, Touch-ID/root-baseline consent apply, pre-apply auto-revert drill, and clean tombstone removal before enabling daily-driver Touch-ID-consented user-scope apply. |
| **Wave 5** *(Queued Very Last)* | Build and deploy a reusable read-only click-through Copyright Assignment Agreement across `frdminc/*` and `djbclark/*` assigning copyright in external contributions to **Freedom Included / Daniel Joseph Barnhart Clark** (`djbclark/djbclark-ade#1191`). | `COPYRIGHT-ASSIGNMENT.md` (with reciprocal contributor grant-back + civil-law fallback license), `.github/PULL_REQUEST_TEMPLATE.md` click-through attestation, and zero-`pull_request_target` read-only `caa-check` workflow (replacing archived `contributor-assistant/github-action`; exempting `djbclark` & owned bots) green before relaxing `collaborators_only`. |
