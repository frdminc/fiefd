# 05 — Project Change Recommendations & Phased Migration Roadmap

All items below are actionable proposals for each owning repository's plans, specifications, issues, PRs, and code — sequenced so **no live agent work or open PR queue is disrupted** and **no sibling repository is modified without explicit operator approval**.

---

## 0. Current Execution Status (verified 2026-12-07)

Wave 0 is complete and Wave 1 is in progress. No Ring 1 subtree imports have started; this repository currently contains plans and tracking only. Execution is tracked in issues [#2](https://github.com/frdminc/fiefd/issues/2) (Wave 1), [#3](https://github.com/frdminc/fiefd/issues/3) (Wave 2), [#4](https://github.com/frdminc/fiefd/issues/4) (Wave 3), [#5](https://github.com/frdminc/fiefd/issues/5) (Wave 4), and [#6](https://github.com/frdminc/fiefd/issues/6) (product direction).

| Prerequisite | Verified state |
|---|---|
| `tendcf#150` and Schema v11 user-scope milestone | **Done:** PR #150 merged 2026-12-01; #156 closed 2026-12-03 after all six v11 PRs merged. |
| `sudo-secretspec#26/#20/#22/#9` | **Done:** #26/#22 merged; #20/#9 closed. |
| ADE consent self-approval guard | **Done:** `djbclark-ade#1202` excludes fiefd/tendcf consent, CLI, and state paths (P6). |
| `aiuse#64/#66/#67/#68` | **Pending:** #64/#66 are open PRs; #67/#68 are open issues. |
| aiuse + Homebrew tap ownership and releases | **Transferred:** both repos are canonical under frdminc; aiuse#78 and the tap reference update are merged with CI green. PyPI Trusted Publishing still needs owner `frdminc` before the next release. |
| `core` + `libntech` ownership | **Transferred:** both are canonical under frdminc with fork parents and upstream PRs preserved. Consumer update is frdminc/tendcf#168, pending its required cross-model review. |
| Shizuku consolidation | **Pending:** ShizukuTendCF#44 remains open; ShizukuTendCF is not yet archived. |
| `frdminc/ci-offload` and shared schemas | **Pending:** no `ci-offload` repo or `modules/schemas/` publication exists yet. |
| MIT/SIPB extraction | **Pending:** the corrected Ruling 7 site/backend extraction has no completion record; the skill-location correction itself landed in fiefd#1. |
| `tendcf#98` workspace layout | **Pending:** issue remains open. |
| Ring 1 imports | **Not started:** no `projects/` import tree exists. |

The product frame is **Omarchy for the agent fleet**: opinionated profiles, one visible lifecycle, agent-native diagnosis/modification, stable/RC/edge/dev channels, and safe recovery. fiefd owns desired configuration and signed releases; tendcf owns convergence, health, and consent; Paseo owns inventory and operations. This does not require Arch, a desktop, VMs, or containers, and it does not weaken the signed-release rollback rules in `docs/04`. The first implementation proof remains the single ADE capsule canary in issue #5, not a broad dashboard or MDM.

---

## 1. Repository-by-Repository Change Recommendations

### 1.1 `frdminc/tendcf`
- **Prepare Wave 2 Monorepo Import (`projects/tendcf/`, Ruled 2026-12-01, Ruling 1 in `docs/06`):** Under `tendcf` Decision `D46(9d)`, `site.lock` pins a protected branch with required human review and strict descent (`no force-push`, `no bypass`). To import `tendcf` safely into `fiefd/projects/tendcf/` alongside `projects/djbclark-ade/` without weakening `D46(9d)`, enforce a **path-scoped human-review GitHub ruleset** on `projects/tendcf/{schema,tools,policy}` and amend `D46(9d)` + `site.lock` to verify commit + `projects/tendcf` subtree digest before any subtree move.
- **Amend `tendcf` §12 B6 sub 2 for Daily-Driver Apply (Ruled 2026-12-01, Ruling 3 in `docs/06`):** First complete the macOS canary VM dry-run & enforce pass in Wave 4, then amend §12 B6 sub 2 to allow Touch-ID-consented unprivileged `cf-agent` user-scope apply on the daily-driver Mac.
- **Land Open Queue Cleanly In Place First:** `PR #150` (`tools/tendcf_validate.py` Step 9 approval checks) merged 2026-12-01; `#98` workspace layout remains open and must still be verified before any subtree integration.
- **Schema Sequencing (`architecture-DEFINITIVE-v3.md` §9.6–9.8):** `v9` (`launchd` domains) and `v10` (Android `profile` + `agent` id) established the sequence; **`v11+`** user-scope `file` / `symlink` domains (`state: present | absent` tombstones) and **unprivileged `cf-agent` (`~/.cfagent`)** execution have now landed with the closed #156 milestone (`docs/04`).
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
  - Extract MIT/SIPB-specific material actually held in `djbclark-ade` before Wave 2 import (Ruling 7 in `docs/06`; verified by [`djbclark/djbclark-ade` `docs/tendcf-module-readiness.md`](https://github.com/djbclark/djbclark-ade/blob/master/docs/tendcf-module-readiness.md) §4): `sipb-llm-bench` (`sipb-llms/skills/`) and `barnowl` (`site-public-djbclark/skills/`) are **not** in `djbclark-ade/skills/` (only `barnowl`'s move from `site-public-djbclark` is a site-repo follow-up). In `djbclark-ade`, the real pre-Wave-2 separation moves the MITnet paper-access bridge backend + MIT history docs to `forgejo.mit.edu/djbclark/sipb-agent-skills` and extracts the SIPB LLM pool / `forgejo.mit.edu` publish-host values into private site overlays, while keeping generic routers and generic Forgejo/CI skills in `fiefd`.
  - Track the Wave 4 Schema `v11+` user-scope `file`/`symlink` capsule domains, `link-writer` claims, and validator-held skill paths in [`frdminc/tendcf#156`](https://github.com/frdminc/tendcf/issues/156).
- **Wave 5 CAA Tracking:** Track the reusable click-through external contributor Copyright Assignment Agreement (to **Freedom Included / Daniel Joseph Barnhart Clark**) at the very end of the queue in [`djbclark/djbclark-ade#1191`](https://github.com/djbclark/djbclark-ade/issues/1191).
- **Retire Legacy Precursors:** Fold unique patterns from `djbclark/claude-orchestration-skills`, `frdminc/ops-djbclark`, and `frdminc/warpbuild-pilot` into `djbclark-ade` (or historical docs), then archive those three repos.

### 1.3 `frdminc/aiuse` (+ `homebrew-aiuse`)
- **Land Open Work In Place:** Merge `PR #64` (fence Pi/OpenAI cost estimates) and `PR #66` (Gitleaks CI), and resolve open issues `#67` (per-provider metered budgets + fail-closed config) and `#68` (`--available` false-exhaustion fix). Both repos transferred to frdminc with these PRs preserved.
- **Own `models.dev` Pricing + MCP (`#11`):** Implement `models.dev` cached pricing lookup (`djbclark-ade` Queue `#36`) and thin MCP stdio (`#11`) directly in `aiuse`, publishing `aiuse-quota.v1.8` schema contracts.
- **Ring 2 Standalone Submodule Placement (Ruled 2026-12-01, Ruling 4 in `docs/06`):** `aiuse` and `homebrew-aiuse` are now canonical under frdminc and are planned for tracking as `modules/aiuse/` once the Wave 1 shared-module layout lands. aiuse#78 and the tap reference update are merged with CI green. Before the next release, finish the PyPI Trusted Publishing owner change to `frdminc`. This keeps `MIT` source tarballs, PyPI OIDC releases, and Homebrew formulas cleanly isolated from `GPL-3.0-or-later` `tendcf` code inside Ring 1.

### 1.4 `frdminc/sudo-secretspec` & `djbclark/secretspec-sqlite`
- **Land `#20` / `PR #26` First, Then Switch to `ci-offload`:** Merge `sudo-secretspec#26` (runner capacity fallback) and `PR #21`/`#22` in place, then adopt the unified `ci-offload` script/Action (avoiding nested `.gitmodules` inside the upstream fork layout). Do **not** force `packaging/release.py` (`2,209` lines) into a shared Python package with `aiuse`.
- **Archive `djbclark/secretspec-sqlite`:** Confirm all unique commits and issues `#1`–`#2` are tracked under `frdminc/sudo-secretspec`, then archive `secretspec-sqlite`.
- **Align `#14`/`#16` on Wire Schema & Prioritize `#9`:** Implement append-only audit shipping (`#14`/`#16`) natively in Rust against `modules/schemas/append-ledger.v1.schema.json` (no CPython dependency). Prioritize `#9` (`2.3–6.1s` `get` latency) — while noting any future resident socket broker switching auth off `sudo` needs its own security review (`docs/06`). Keep `sudo-secretspec` **strictly outside** `fief` capsule teardown.

### 1.5 Android Stack (`ShizukuPlus`, `ShizukuTendCF`, `Obtainium`, `AutoJs6`, `handqa`)
- **Finish `ShizukuTendCF` Consolidation & Archive:** Merge `PR #44` (`github-ci-run` portability via `ci-offload`), port remaining fixes (`#26`, `#29`, `#30`, `#31`, `#47`) onto `frdminc/ShizukuPlus`, replace hardcoded signer digests with signed/configurable policy conforming to `fleet-profile.v1`, verify `git log` reachability of unique commits on `ShizukuPlus`, and archive `frdminc/ShizukuTendCF`.
- **`Obtainium` & `AutoJs6`:** Align `FleetProfileActivity.kt` / `FLEET_PROFILE.md` onto shared `fleet-profile.v1.schema.json` + conformance fixtures (without introducing a cross-license Gradle submodule dependency that complicates upstream PRs).
- **`frdminc/handqa`:** Retain `handqa` as our flagship `GPL-3.0-or-later` Ring 2 standalone submodule; expose its `ADB_TARGET` / `.adb-serial` + `ro.serialno` `flock` lock cleanly for Android device smoke checks.

### 1.6 `paseo`, Paseo Plugins, & CFEngine Forks
- **Ring 3 Registry Enrollment:** Keep `frdminc/paseo` (`PRs #8–#12`, Build 5 `paseo-nix`), plugin forks (`paseo-plugins-*`, `paseo-baton`, `paseo-session-recovery`, `paseo-transcript-search`), `CodexBar`, `hermes-agent`, `core`, and `libntech` (all transferred to frdminc) as independent sibling forks tracked in `manifests/topology.toml` with `fiefd-pin/<date>` tags.
- **First-Party Paseo Plugins -> Ring 1:** Move `paseo-plugin-questions-please` (`PR #1`) and `paseo-runner` into `projects/`, sharing `packages/fief-paseo-runtime/` (Paseo already installs directly from subdirectories via `git:owner/repo:subdir`).
- **`frdminc/START-HERE-djbclark-frdminc`:** Add `frdminc/fiefd` to `README.md` once published and update archived pointers as each consolidation wave completes.

---

## 2. Phased Zero-Downtime Migration Roadmap (Waves 0–5)

| Wave | Goal | Gate / Exit Criteria |
|---|---|---|
| **Wave 0** *(Done — 2026-12-01)* | Publish `frdminc/fiefd` planning repo (`AGENTS.md`, `CLAUDE.md`, `README.md`, `SECURITY.md`, hardened `lint.yml` with `zizmor`, `docs/01`–`06`), apply `main` ruleset, sync `START-HERE` / `layout.conf`, settle all 10 `/steps` rulings. | Zero empty files; `lint.yml` + `zizmor` green; `ade-repo-preflight` `0 high, 0 medium`; 2 non-Gemini consults synthesized; all 10 operator rulings recorded. |
| **Wave 1** *(In progress — see §0)* | Finish in-flight PRs in existing repos (`tendcf#150`, `sudo-secretspec#26/#20/#22/#9`, `aiuse#64/#66/#67/#68`, `ShizukuTendCF` rebase + `#44`), complete the Ruling 7 MIT/SIPB split (MITnet bridge backend + MIT history docs + `barnowl` from site repo to MIT Forgejo; SIPB pool/`forgejo.mit.edu` host values to site overlay; `sipb-llm-bench` already lives in `sipb-llms`), extract **only narrowed `frdminc/ci-offload`** + publish `modules/schemas/` (`append-ledger.v1`, `fleet-profile.v1`, `secretspec-manifest.v1`), and move `aiuse` -> `frdminc/aiuse` (Ring 2). | `ci-offload` CI green across Mac+Linux; `djbclark-ade`, `sudo-secretspec`, and `ShizukuPlus` consume it cleanly; `ShizukuTendCF` & `secretspec-sqlite` archived ONLY after verifying commit reachability on `ShizukuPlus` / `sudo-secretspec`. |
| **Wave 2** | Ring 1 subtree imports via `git filter-repo --to-subdirectory-filter projects/<name>/` (zero open PRs at each repo's quiesce point) + REUSE `LICENSES/` + case-by-case sole-author utility relicensing. Order: (1) `paseo-plugin-questions-please` + `paseo-runner` + `packages/fief-paseo-runtime/`; (2) `projects/tendcf/` (guarded by path-scoped human-review ruleset on `schema/`, `tools/`, `policy/` + `site.lock` subtree-digest pinning, after `#150` + quiet week); (3) `projects/djbclark-ade/` LAST (after ADE project-key & merge-gate updates). | `git filter-repo` callback rewrites bare `#N` -> `owner/repo#N`; old-to-new commit map committed; aggregator CI green; standalone repos archived or converted to read-only mirrors. |
| **Wave 3** | Populate `manifests/topology.toml` + `fiefd-pin/<date>` tags for Ring 3 forks (pruning dormant forks); enable `fiefd` sparse profiles (`extensions.worktreeConfig`) + base-branch pin-reachability CI verification. | Sparse checkout profiles tested in CI + linked worktrees; zero `gitlink` submodules inside linked worktree workflows. |
| **Wave 4** | Ship Minimal Viable State-1 VM-less Capsule (`djbclark-ade` user-scope `tendcf` Schema `v11+` `file`/`symlink` domains + unprivileged `cf-agent` + `managed-links.tsv`) on macOS canary VM first, then amend `tendcf` §12 B6 sub 2 for Touch-ID-consented user-scope apply on daily-driver Mac, iterating toward State 2/3. | Canary VM completes signed dry-run, Touch-ID/root-baseline consent apply, pre-activation auto-revert drill, and clean tombstone removal before enabling daily-driver Touch-ID-consented user-scope apply. |
| **Wave 5** *(Queued Very Last)* | Build and deploy a reusable read-only click-through Copyright Assignment Agreement across `frdminc/*` and `djbclark/*` assigning copyright in external contributions to **Freedom Included / Daniel Joseph Barnhart Clark** (`djbclark/djbclark-ade#1191`). | `COPYRIGHT-ASSIGNMENT.md` (with reciprocal contributor grant-back + civil-law fallback license), `.github/PULL_REQUEST_TEMPLATE.md` click-through attestation, and zero-`pull_request_target` read-only `caa-check` workflow (replacing archived `contributor-assistant/github-action`; exempting `djbclark` & owned bots) green before relaxing `collaborators_only`. |
