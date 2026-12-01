# 03 — Eliminating Duplicate Code & Pragmatic Shared Modules (`handqa` Model)

## 1. Audited Code Duplications (Verified vs. Overstated)

Direct cross-repository file inspection across active checkouts verified which overlaps are genuine copy-paste drift versus "false friends" (similar filenames with unrelated internals):

### Genuine Code & Policy Duplications

1. **`scripts/github-ci-run` & CI Capacity Fallback (4 Divergent Copies):**
   - `ShizukuTendCF/scripts/github-ci-run` (`122` lines, `4,365` bytes; carries open `PR #44` for macOS/Linux `sed`/`timeout` portability);
   - `djbclark-ade/scripts/github-ci-run` (`176` lines, `6,161` bytes; uses `gtr`/`gmktemp`, lacks `$top` script-dir anchoring, tracked for stale `ci/base` ref shadowing in Queue `#76`);
   - `secretspec-sqlite/scripts/github-ci-run` (`178` lines, `6,166` bytes);
   - `sudo-secretspec/scripts/github-ci-run` (`187` lines, `6,608` bytes; `54` diff lines against `djbclark-ade`, anchors `$top` to `BASH_SOURCE[0]/..`, uses portable `tr`/`mktemp` and improved `local_base`/`remote_base` `is-ancestor` checks).
   - Separately, `sudo-secretspec` (`Issue #20` / `PR #26`) and `djbclark-ade` (`bin/ci-capacity-fallback`) solve the exact same GitHub-hosted vs fallback WarpBuild macOS capacity problem independently.

2. **Quota, Pool, & Model-Pricing Logic (`aiuse` vs `djbclark-ade/bin/route_agent.py`):**
   - `djbclark-ade/bin/route_agent.py` (`4,905` lines) duplicates pool normalization, window headroom heuristics, and planned `models.dev` pricing (`Queue #36`) alongside `aiuse` (`src/aiuse/models.py`, `selfdescribe.py`). Routing *policy* (tiers, effort, floors) belongs in `route_agent.py`; *meters, pace, and pricing* belong strictly in `aiuse`.

3. **Identical Paseo Plugin Helper (`snapshot-binding.mjs`):**
   - `djbclark-ade/plugins/ade-window-name/server/snapshot-binding.mjs` and `djbclark-ade/plugins/ade-claim/server/snapshot-binding.mjs` are **byte-identical** (`30` lines, `1,588` bytes).

4. **`secretspec.toml` Manifest Declarations Without a Shared Schema Check:**
   - `djbclark-ade`, `aiuse`, and `sudo-secretspec` all declare `secretspec.toml` manifests without a unified contract schema check.

5. **Android Fleet Profile Envelope (`_meta`) & Host ADB Serial Selection:**
   - `ShizukuTendCF/manager/src/main/assets/fleet_profile_default.json` (`16` lines) and `Obtainium/assets/fleet_profile_default.json` (`20` lines) share the exact `_meta` schema (`name`, `description`, `version`, `clear_existing`) and `APPLY_FLEET_PROFILE` + `result_path` pattern (`AutoJs6` implements a parallel pattern).
   - Host ADB serial selection and single-device mutexing appear in `handqa/handqa/runlock.py` (`142` lines, `ro.serialno` `flock`) + `handqa/handqa/connection.py` (`58` lines), `djbclark-ade/bin/ade_repo_preflight.py` (`--adb-target` + `.adb-serial`), and future `tendcf` device smoke tests.

6. **Service/Timer Scheduling & Workflow Security Linting Overlap:**
   - `djbclark-ade/bin/ade_sched.py` (`4,503` lines) renders `launchd`/`systemd`/`cron` alongside `sudo-secretspec-cli/src/install.rs` and `tendcf`'s service schemas.
   - `tendcf/tools/workflow_permissions_lint.py` (`764` lines, closed `#63` baseline) and `djbclark-ade/bin/ade_repo_preflight.py` (`820` lines) both inspect `.github/workflows/` `permissions:` and secrets/injection safety (using different parsers: strict `yaml.BaseLoader` vs stdlib regex + `gh api`).

### Audited "False Friends" (Do NOT Force Into One Library)

| Files Compared | Why They Must Stay Separate |
|---|---|
| `aiuse/packaging/release.py` (`635` lines) vs `sudo-secretspec/packaging/release.py` (`2,209` lines) vs `ade_fork_release.py` (`644` lines) | Inspected at function level: `aiuse` and `sudo-secretspec` overlap only on `main` and `parse_args`. `sudo-secretspec`'s script is deeply Rust/deb/apt/upstream-lineage/tap-bottle specific; forcing a shared Python library creates coupling without saving code. |
| `aiuse/ledger.py` vs `handqa/ledger.py` | Completely unrelated domains (AI quota attribution vs HITL video-trial pass tracking). |
| `tendcf/tools/overlay.py` (`957` lines) vs `handqa/overlay.py` | Patch queue verifier for two C trees (`tendcf#3`) vs ffmpeg/Android video caption overlay. |
| `tendcf/common.schema.json` vs `sudo-secretspec` IPC schemas | Different document contracts sharing a common filename. |
| `djbclark-ade` small JSONL writers (`permits.jsonl`, `decisions.log`, `claims`) vs `tendcf/tools/audit_log.py` (`3,474` lines) | ADE writers are lightweight local lock-and-rename helpers; `audit_log.py` is a full offline spool + forced-command SSH sink (`tendcf#119`, self-contained with its own inline JCS copy — *not* imported from `tools/projector.py`). |

---

## 2. The `handqa` Qualification Rubric (When to Extract an Independent Submodule)

`frdminc/handqa` (`GPL-3.0-or-later`, consumed by `pkb-rocks/plektra`, `djbclark-ade`, and `tendcf`) sets the exact bar for an **independent `frdminc/*` submodule** vs keeping code in `packages/` or as a **shared wire schema**:

1. **Two or more independent/external consumers exist today** (e.g., `pkb-rocks/plektra` consumes `handqa` without adopting `fiefd`).
2. **Zero operator coupling:** Zero references to personal paths, site repos, or single-operator assumptions.
3. **Clean interface boundary:** Standalone CLI, Action, MCP server, or single-language library with its own test suite.
4. **License compatibility (`GPL-3.0-or-later` vs `Apache-2.0` vs `MIT`):** Never silently fold `GPL-3.0-or-later` code (`handqa`, `tendcf`, `Obtainium`) into an `Apache-2.0` or `MIT` module without an explicit copyright-holder relicensing decision and SPDX headers (`LICENSES/`).
5. **Independent release cadence:** Worth maintaining its own CI, `SECURITY.md`, tags, and submodule SHA updates.

**Ruled Strategy (`2026-12-01`, Rulings 4 & 5 in `docs/06`):** Do **not** spin up five new Python/Gradle repositories before multiple real importers switch. Extract **one** narrowed script/Action repo in Wave 1 (`ci-offload`), keep `handqa` (`GPL-3.0-or-later`) and `frdminc/aiuse` (`MIT`) as Ring 2 standalone submodules, publish **permissive wire JSON schemas** (`Apache-2.0`/`MIT`) where cross-language consumers (Rust, Kotlin, Python) need alignment, relicense sole-authored extracted utility code to `Apache-2.0`/`MIT` case-by-case where Apache/MIT forks need it, and adopt REUSE `LICENSES/` across `fiefd`.

---

## 3. Concrete Deduplication Blueprint

### 3.1 Independent Extraction 1 (Wave 1): `frdminc/ci-offload` *(Narrowed Scope)*
- **What goes in:** Strictly the duplicated CI offload primitives:
  1. One canonical portable `github-ci-run` script (anchoring `$top`, fixing `ci/base` local-vs-remote ref shadowing from `djbclark-ade#76`, portable `tr`/`mktemp`/`sed`/`timeout` from `ShizukuTendCF#44`, explicit `env VAR=val` stripping);
  2. `ci-capacity-fallback` (`sudo-secretspec#20`/`PR #26` + `djbclark-ade` capacity check) as a reusable GitHub Action / standalone shell+stdlib tool.
- **What stays OUT:** Do **not** move `djbclark-ade/bin/gh-pr-wait` (`3,131` lines of ADE-lead Event Streams logic) or rewrite `aiuse`/`sudo-secretspec` `packaging/release.py` scripts into `ci-offload`.
- **Delivery:** Prefer invoking `ci-offload` as a SHA-pinned GitHub Action or copied/synced script inside Ring 3 forks (so `sudo-secretspec` or `ShizukuPlus` never have to introduce nested `.gitmodules` against upstream layout rules), while `fiefd` can track it in `modules/ci-offload/`.
- **License:** `MIT` or `Apache-2.0` (with explicit copyright-holder grant across its shell/Python origins).

### 3.2 Independent Existing Submodule: `frdminc/handqa` (`modules/handqa/`)
- **Status:** Keep `GPL-3.0-or-later`, standalone, and lean.
- **Consolidation Win:** Keep the `ADB_TARGET` / `.adb-serial` / `ro.serialno` `flock` mutex in `handqa` (already the shared Android Python dependency) rather than creating a separate `android-fleet-kit` Python package; other Python device smoke tests can invoke `handqa`'s target resolver or share a 40-line stdlib contract.

### 3.3 Permissive Wire-Format JSON Schemas (`modules/schemas/` or `frdminc/fief-schemas`, `Apache-2.0`)
Instead of creating premature cross-language code submodules (`append-ledger` Python repo, `android-fleet-kit` Gradle/Python monorepo, `fork-steward`, `agent-guardrails`), publish **versioned JSON Schemas + golden test vectors** for the three cross-ecosystem contracts:
1. **`append-ledger.v1.schema.json` + test vectors:** Captures the `v`/`src`/`host`/`boot_id`/`seq`/`ts`/`mono_ms`/`prev`/`type`/`data`/`h` SHA-256 + RFC 8785 JCS wire format from `tendcf/tools/audit_log.py` (`tendcf#119`). Python (`tendcf`) keeps its `python3 -I -S` `audit_log.py` implementation (`GPL-3.0-or-later`), while Rust (`sudo-secretspec#14`/`#16`) implements natively in Rust against the identical verified test vectors — zero CPython runtime dependency inside `sudo-secretspec`!
2. **`fleet-profile.v1.schema.json` + conformance fixtures:** Standardizes `_meta` (`name`, `description`, `version`, `clear_existing`, `profile_user`), `result_path`, and `APPLY_FLEET_PROFILE` outcomes across `ShizukuPlus`, `Obtainium`, `AutoJs6`, and `tendcf-agent` without forcing a Gradle library dependency that complicates upstream PRs.
3. **`secretspec-manifest.v1.schema.json`:** Minimal shared schema check across `djbclark-ade`, `aiuse`, and `sudo-secretspec`.

### 3.4 Tools Kept in `djbclark-ade` / Invoked Cross-Repo (Not Separate Repos Yet)
- **`agent-guardrails` tools (`ade-repo-preflight`, `post-edit-check`, `changelog-fold`, `ade-pr-open`, `adversary-marker`, `tool-index`, `skill-everywhere`):** Remain in `projects/djbclark-ade/` and are invoked across repos (`ade-repo-preflight` can invoke or mirror `tendcf`'s strict `workflow_permissions_lint.py` profile). `skill-everywhere` is tightly tied to ADE skills/Paseo conventions, and `adversary-marker` belongs tightly coupled to the merge gate it protects.
- **`fork-steward` tools (`ade-fork-picks`, `ade_fork_guard.py`, `tendcf/tools/overlay.py`, `upstream-watch`):** Stay in `projects/djbclark-ade/` (`fork-picks`), `tendcf/` (`overlay.py` C-tree patch check), and `upstream-watch` until two external consumers exist.

---

## 4. In-Monorepo Consolidations (`packages/` & `projects/`)

1. **`packages/fief-paseo-runtime/`:** Immediately eliminates the verbatim duplicate `snapshot-binding.mjs` across `ade-window-name` and `ade-claim`, unifying Paseo daemon IPC clients and mock-daemon plugin tests for `paseo-plugin-questions-please` and `paseo-runner`.
2. **Split `aiuse` Meters from `route_agent.py` Policy:** Stop expanding `route_agent.py` (`4,905` lines) with quota/price parsing (`Queue #36`). `aiuse` owns quota normalization, metered budgets (`#67`), and `models.dev` price lookup; `route_agent.py` consumes `aiuse --available --json` (or `aiuse` MCP `#11`) solely to make routing policy decisions.
3. **Freeze Imperative Scheduler Growth (`ade_sched.py`):** Freeze `djbclark-ade/bin/ade_sched.py` (`4,503` lines) against new OS service backends (`launchd`/`systemd`/`cron` generation) — focus `ade_sched.py` strictly on Paseo-native schedules (`Queue #35`) while OS unit convergence shifts to `tendcf` in Wave 4.
4. **Unified Decision Surface:** Converge `djbclark-ade` Queue `#67` central questions, `paseo-plugin-questions-please` (`PR #1`), and `tendcf` Step 9 review documents on one structured decision schema.
