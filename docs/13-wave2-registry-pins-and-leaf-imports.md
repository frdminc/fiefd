# 13 — Wave 2: Standalone Registry Pins & Optional Leaf-Project Imports

- **Tracker:** [`frdminc/fiefd#3`](https://github.com/frdminc/fiefd/issues/3) (`Refs #3`)
- **As-of date:** `2026-12-20`
- **Repository baseline:** [`frdminc/fiefd` `main` at `7bb4ef0`](https://github.com/frdminc/fiefd/tree/7bb4ef0801532d38301175e92ff071b593557ff2). Inventory and numbered source references are historical; recheck live policy and readiness before any execution.
- **Status:** Documentation record and live quiesce/readiness inventory. This document does **not** execute any `git filter-repo` import, does **not** create `manifests/topology.toml` (Wave 3, [`#4`](https://github.com/frdminc/fiefd/issues/4)), does **not** edit issue `#3`, and does **not** modify any sibling repository.
- **License:** Covered by [`../REUSE.toml`](../REUSE.toml) (`docs/**` → `GPL-3.0-or-later`, copyright `2026 Freedom Included / Daniel Joseph Barnhart Clark`).
- **Governing authorities:**
  - [`06-frontier-consults-and-open-questions.md`](06-frontier-consults-and-open-questions.md) §5 Ruling 1 (amended `2026-12-10`), §6 rows `16`–`18`, and "Why MODIFY (row 17), in brief"
  - [`05-project-change-recommendations-and-migration.md`](05-project-change-recommendations-and-migration.md) §0, §1.1–1.2, §1.6, and §2 Wave 2
  - [`01-vision-and-git-topology.md`](01-vision-and-git-topology.md) §3–§4, [`02-project-inventory-and-post-queue-state.md`](02-project-inventory-and-post-queue-state.md) §2, and [`../AGENTS.md`](../AGENTS.md)
  - [`frdminc/fiefd#13`](https://github.com/frdminc/fiefd/pull/13) (`0349cd8614de132e8be850f54abb37c39ca2345a`, merged `2026-12-12T22:11:38Z`)
  - [`frdminc/tendcf#193`](https://github.com/frdminc/tendcf/pull/193) (`8e01568c7e204f2f67779c68c2f80b9f8e89ea1c`, merged `2026-12-12T23:04:45Z`), updating `frdminc/tendcf` [`docs/architecture/master-implementation-plan-2026-12-10.md`](https://github.com/frdminc/tendcf/blob/master/docs/architecture/master-implementation-plan-2026-12-10.md) (MODIFY Erratum line `7`, §2 item `6` line `36`, §3 Phase 3 line `153`)
  - [`frdminc/fiefd#3` comment `7660914164`](https://github.com/frdminc/fiefd/issues/3#issuecomment-7660914164) (`2026-12-12T22:12:28Z`)
- **Historical PR observation (not used as evidence here):** [`frdminc/fiefd#44`](https://github.com/frdminc/fiefd/pull/44) was recorded as open in the original December 20 snapshot (clock time not recorded); later verified merged `2026-12-20T16:07:23Z` at `8a9841797e9ca93a3fb371437238e245ead4cc2b`. This inventory relies on its historical `main` baseline, not the PR's claims.

---

## 1. Amended Wave 2 Scope (`2026-12-10` MODIFY Ruling)

Per the operator `/steps` **MODIFY** ruling of `2026-12-10` (recorded in [`fiefd#13`](https://github.com/frdminc/fiefd/pull/13) and mirrored in [`tendcf#193`](https://github.com/frdminc/tendcf/pull/193)):

1. **No subtree import of `tendcf` or `djbclark-ade`:** Neither `frdminc/tendcf` nor `frdminc/djbclark-ade` is imported into `fiefd` via `git filter-repo`. Both remain standalone, independently writable repositories pinned by `manifests/topology.toml` (populated in Wave 3, [`#4`](https://github.com/frdminc/fiefd/issues/4)).
2. **Default Wave 2 outcome is registry pins (not `projects/` imports):** At `main` (`7bb4ef0`), the top-level tree of `frdminc/fiefd` contains `.github`, `.gitignore`, `.ignore`, `AGENTS.md`, `CLAUDE.md`, `LICENSE`, `LICENSES`, `README.md`, `REUSE.toml`, `SECURITY.md`, `docs`, and `site` — no `manifests/`, `bin/`, `projects/`, `modules/`, or `packages/` directory exists yet.
3. **`G8.1` wait gate (`docs/06` §6 row 16) is moot:** Because `projects/tendcf/` is not imported, there is no `G8.1` (`Stages 3–8`) wait gate.
4. **Dropped import-specific mechanisms:** The path-scoped human-review ruleset for `projects/tendcf/{schema,tools,policy}`, the `D46(9d)` amendment / `site.lock` subtree-digest pinning, and the ADE multi-slice monorepo prerequisites (`ade-merge-ready`, `ade_claims`, three-box window routing) are no longer Wave 2 import requirements (`docs/05` §1.1–1.2, `docs/06` §5 Ruling 1 & §6 row 17).
5. **Ruling 7 (`MIT`/`SIPB` split) no longer an ADE-specific import prerequisite:** The inventory and extraction plan merged in [`frdminc/djbclark-ade#1195`](https://github.com/frdminc/djbclark-ade/pull/1195) (`21aaec698d24974db9d9c7067079a4c1c9c426b5`, `2026-12-02T00:34:34Z`; research issue [`#1177`](https://github.com/frdminc/djbclark-ade/issues/1177) closed `2026-12-02T00:34:36Z`). Because `djbclark-ade` is not imported, completing that extraction remains worthwhile on its own merits (`docs/05` §1.2) but no longer separately gates the default Wave 2 registry-pin handoff or Wave 3 registry pins. It remains part of Wave 1 (`docs/05` §2), whose exit is still required before any optional leaf-project import.
6. **Optional leaf-project imports remain possible later:** Only small first-party leaf projects may optionally be imported into `projects/<name>/` (with shared `packages/fief-paseo-runtime/`) after Wave 1 ([`#2`](https://github.com/frdminc/fiefd/issues/2)) exits and **only at that repo's quiesce point (zero open PRs)**, if their tests repeatedly need coordinated changes.
7. **Wave 3 / Wave 4b handoff:** Wave 2 does not block standalone `tendcf` Phase 1 (`U0 -> U1 -> U2`). Wave 3 ([`#4`](https://github.com/frdminc/fiefd/issues/4)) populates `manifests/topology.toml`, protected `fiefd-pin/<date>` tags, upstream `secretspec.schema.json` digest pin, and cone-mode sparse profiles (`extensions.worktreeConfig`). Wave 4b ([`#5`](https://github.com/frdminc/fiefd/issues/5)) re-verifies the ADE capsule canary from manifest-pinned sibling repos rather than imported `projects/` paths. Because repository rulesets protecting `manifests/**` can be bypassed by admins, consumers still verify that each pinned 40-hex commit is reachable on the target repository's protected default branch (`docs/05` §1.1).

### Rationale recorded for MODIFY (`2026-12-10` evidence)

The following five reasons are cited from [`06-frontier-consults-and-open-questions.md`](06-frontier-consults-and-open-questions.md) ("Why MODIFY (row 17), in brief"; **not** re-measured on `2026-12-20`):

1. **Small measured coupling:** Over 60 days, 4 of 435 `tendcf` commits mentioned `djbclark-ade`, and 13 of 2,048 `djbclark-ade` commits mentioned `tendcf`.
2. **Very different merge rates:** Dec 3–9 saw 136 `djbclark-ade` merges vs 4 `tendcf` merges, so a shared default branch and CI gate would couple `tendcf`'s safety-review cadence to ADE's.
3. **Per-repository GitHub trust model:** Gate 1 approved repo/ref, branch protection, required checks, bypass, and workflows are per-repository on GitHub, and path-push rules are private-repo-only, so a path-scoped ruleset cannot replace them.
4. **Agent-instruction budget:** Codex concatenates `AGENTS.md` files under a 32 KiB budget; `fiefd` root plus `tendcf` is about 30.9 KiB, while `djbclark-ade` alone is 58 KB.
5. **Migration and reversal cost:** A `git filter-repo` rewrite would disrupt claims, worker tooling, home paths, and `site.lock` rev mid-`U0 -> U1 -> U2`. Because zero imports existed, reversal cost only doc edits.

---

## 2. Live Quiesce & Readiness Inventory (`2026-12-20`)

All fields below were queried live via `gh` (`gh repo view`, `gh pr list`, `gh api graphql`, and `gh api` REST endpoints) on `2026-12-20` (UTC). All seven repositories are `PUBLIC`, accessible (zero `404` responses), `isArchived: false`, and currently have **`0` `refs/tags/fiefd-pin/*` tags**.

### 2.1 Default Registry-Pin Set (Standalone — Never Imported)

| Repository | Default Branch & Tip SHA (Committed UTC) | Open PRs / Open Issues | Archived | `fiefd-pin/*` Tags / Releases | Default-Branch Protection Observed | License & REUSE Metadata |
|---|---|---|---|---|---|---|
| [`frdminc/tendcf`](https://github.com/frdminc/tendcf) | `master` @ `4c193958272fb994d358e9d45317b3f7f0c8b2d9` (`2026-12-19T20:23:57Z`) | `20` / `13` | `false` | `0` / `0` | Ruleset `master-require-check` (active on `refs/heads/master`: `deletion`, `non_fast_forward`, `required_status_checks`). Classic branch protection: HTTP `404` (`Branch not protected`). | Root `LICENSE`, `LICENSES/`, `REUSE.toml` present. GitHub `licenseInfo`: `GPL-3.0`; `REUSE.toml` defaults first-party paths to `GPL-3.0-or-later` (with scoped `Apache-2.0`, `CC0-1.0`, and `LicenseRef-CFEngine-core-GPL-3.0-only-linking` annotations). |
| [`frdminc/djbclark-ade`](https://github.com/frdminc/djbclark-ade) | `master` @ `520f79d6e00aacaec752373e9daae142c9cd0aec` (`2026-12-20T07:52:44Z`) | `38` / `62` | `false` | `0` / `0` | Ruleset `merge-gate` (active on `~DEFAULT_BRANCH`: `required_status_checks`) **and** classic branch protection on `master` (`allow_deletions: false`, `allow_force_pushes: false`, `enforce_admins: true`). | Root `LICENSE` (`MIT License`, `Copyright (c) 2026 Daniel JB Clark`). No `REUSE.toml` or `LICENSES/` in root tree. |
| [`frdminc/fiefd-schemas`](https://github.com/frdminc/fiefd-schemas) | `main` @ `dbea78eacb999113fabc921dd653c2f770f3bd65` (`2026-12-13T02:21:16Z`) | `0` / `0` | `false` | `0` / `1` (`v0.1.0`, prerelease, `2026-12-13T02:22:28Z`, SHA `dbea78eacb999113fabc921dd653c2f770f3bd65`) | Ruleset `main-require-check` (active on `~DEFAULT_BRANCH`: `deletion`, `non_fast_forward`, `required_status_checks`) and tag ruleset `release-tags-immutable` (active on `refs/tags/v*`: `deletion`, `update`, `non_fast_forward`). Classic branch protection: HTTP `403` (unverified). | Root `LICENSE`, `LICENSES/`, `REUSE.toml` present. GitHub `licenseInfo`: `Apache-2.0`; `REUSE.toml` defaults `**` to `Apache-2.0` (trivial config `CC0-1.0`). |

Notes for Wave 3 (`#4`) pin mechanics:

- For context on `fiefd` itself: `frdminc/fiefd` has active ruleset `main-require-check` on `~DEFAULT_BRANCH` (`deletion`, `non_fast_forward`, `required_status_checks`); classic branch protection returned HTTP `404`.
- `tendcf` (`20` open PRs) and `djbclark-ade` (`38` open PRs) do **not** need quiesce (zero open PRs) for Wave 3 registry pinning; they are pinned by reachable 40-hex commits and `fiefd-pin/<date>` tags on their protected default branches.
- `fiefd-schemas` already has prerelease tag `v0.1.0` protected by `release-tags-immutable`; `v1.0.0` semantics freeze and consumer vendoring (`fiefd-schemas.lock`) remain tracked under Wave 1 (`#2`) / owning repos.
- GitHub's `licenseInfo.spdxId` reports `GPL-3.0` for `frdminc/tendcf` because it does not distinguish `-or-later` from `-only`; `tendcf`'s `REUSE.toml` is authoritative for `GPL-3.0-or-later`.

### 2.2 Optional Leaf-Project Import Candidates & Excluded Candidate

| Repository | Classification | Default Branch & Tip SHA (Committed UTC) | Open PRs / Open Issues | Quiesce (`0` Open PRs)? | Archived | `fiefd-pin/*` Tags / Releases | Rulesets Observed | License, Copyright Line & REUSE Status |
|---|---|---|---|---|---|---|---|---|
| [`frdminc/paseo-plugin-questions-please`](https://github.com/frdminc/paseo-plugin-questions-please) | Optional leaf candidate (all docs agree) | `main` @ `b8011bb2d045af10545addef69e67e010a2622c9` (`2026-12-13T15:53:55Z`) | `1` / `0` | **No** — open PR [`#1`](https://github.com/frdminc/paseo-plugin-questions-please/pull/1) (*"Decisions screen: answer relay ledger questions, see waiting agents"*, non-draft, updated `2026-11-02T20:14:10Z`) | `false` | `0` / `1` (`v0.1.3`, non-prerelease, `2026-10-31T22:29:56Z`) | `[]` (none) | Root `LICENSE`: `MIT License`, `Copyright (c) 2026 Daniel J. B. Clark`. No `REUSE.toml` or `LICENSES/`. GitHub contributors API: `[djbclark: 27]`. |
| [`frdminc/paseo-runner`](https://github.com/frdminc/paseo-runner) | Optional leaf candidate (all docs agree) | `main` @ `d17605b0845145b9538dd120445a1f827c110722` (`2026-11-29T19:27:53Z`) | `0` / `0` | **Yes** (`0` open PRs) | `false` | `0` / `0` | `[]` (none) | Root `LICENSE`: `MIT License`, `Copyright (c) 2026 Daniel J. B. Clark`. No `REUSE.toml` or `LICENSES/`. GitHub contributors API: `[djbclark: 4]`. |
| [`frdminc/android-text-integrated-icons`](https://github.com/frdminc/android-text-integrated-icons) | **Discrepancy** — listed in `AGENTS.md`/`docs/01`/`docs/02`; omitted from `docs/05`/`docs/06` | `main` @ `55cbac79f38c9e72a1b6557c1d9d98b0f2f4c28c` (`2026-11-29T19:27:53Z`) | `0` / `0` | **Yes** (`0` open PRs) | `false` | `0` / `0` | `[]` (none) | Root `LICENSE`: `MIT License`, `Copyright (c) 2026 launcher_icons contributors`. No `REUSE.toml` or `LICENSES/`. GitHub contributors API: `[djbclark: 6]`. |
| [`frdminc/autojs6-typescript`](https://github.com/frdminc/autojs6-typescript) | **Excluded** unless `AutoJs6` is revived (`docs/02`, `2026-12-13`) | `main` @ `da9e2b44364bb2ee1fb5a1bb2cc96d5362c9b0f5` (`2026-11-29T19:27:53Z`) | `0` / `1` | N/A (excluded; `0` open PRs) | `false` | `0` / `0` | `[]` (none) | Root `LICENSE`: `MIT License`, `Copyright (c) 2026 Daniel JB Clark`. No `REUSE.toml` or `LICENSES/`. |

*(Classic branch protection REST endpoint returned HTTP `403` `Resource not accessible by integration` for all four repositories above; see §6.)*

Key observations for the candidate set:

1. **`paseo-plugin-questions-please` is not quiesced and carries external registry history:** Its `AGENTS.md` (updated in tip commit `b8011bb2d045af10545addef69e67e010a2622c9`) notes that open PR `#1` is historical implementation work whose relay-ledger dependency (`frdminc/djbclark-ade#261`) closed without merging, that it conflicts with multi-host PR `#4`, and that it has an open review finding (`discussion_r4447209363`). The same `AGENTS.md` also documents external listings pinning `v0.1.3` (official Paseo plugin registry `djbclark/questions-please` and npm package `paseo-plugin-questions-please`; those external sites were not live-checked from cloud). Any future import must therefore resolve or close PR `#1` first and account for updating external plugin/npm publishing paths if the standalone repo is later archived.
2. **`android-text-integrated-icons` candidate-list discrepancy:** [`../AGENTS.md`](../AGENTS.md) line `33`, [`01-vision-and-git-topology.md`](01-vision-and-git-topology.md) §4 lines `64`–`67`, and [`02-project-inventory-and-post-queue-state.md`](02-project-inventory-and-post-queue-state.md) §2 lines `23`–`26` list `android-text-integrated-icons` under `projects/<name>/`, whereas [`05-project-change-recommendations-and-migration.md`](05-project-change-recommendations-and-migration.md) (§1.6, §2 Wave 2), [`06-frontier-consults-and-open-questions.md`](06-frontier-consults-and-open-questions.md) (§6 row `17`), [`fiefd#3` comment `7660914164`](https://github.com/frdminc/fiefd/issues/3#issuecomment-7660914164), and `tendcf`'s `master-implementation-plan-2026-12-10.md` (MODIFY Erratum line `7`, Phase 3 line `153`) mention only the Paseo plugins (`paseo-plugin-questions-please`, `paseo-runner`) and `packages/fief-paseo-runtime/`. Operator confirmation is needed before any import of `android-text-integrated-icons`. In addition, its `LICENSE` cites `launcher_icons contributors` rather than naming the individual copyright holder (unlike the two Paseo plugins), so provenance must be checked before any relicensing step.
3. **`autojs6-typescript` excluded:** Per [`02-project-inventory-and-post-queue-state.md`](02-project-inventory-and-post-queue-state.md) line `25`, the operator marked `frdminc/autojs6-typescript` inactive on `2026-12-13` — it is kept, not run, and not extracted into `projects/` unless `AutoJs6` is revived.
4. **Fail-closed REUSE gate on `projects/**`:** None of the three leaf candidates has `REUSE.toml` or `LICENSES/`. Because `frdminc/fiefd`'s root [`../REUSE.toml`](../REUSE.toml) matches only `["*", ".github/**", "docs/**", "site/**"]`, any file imported into `projects/<name>/` will fail `reuse lint` until it carries inline SPDX headers, a nested `REUSE.toml`, or a deliberate root `REUSE.toml` entry (preserving `MIT` rather than silently inheriting `GPL-3.0-or-later`).

### 2.3 Conditional Checklist (Only If an Optional Leaf-Project Import Is Chosen)

Default Wave 2 requires **no** import. If the operator later chooses to import a leaf project into `projects/<name>/`:

- Wave 1 ([`#2`](https://github.com/frdminc/fiefd/issues/2)) has exited, and the candidate repo is at its quiesce point (`0` open PRs; resolve `paseo-plugin-questions-please#1` if selected).
- For `android-text-integrated-icons`, explicitly resolve the candidate-list discrepancy (§2.2 note 2) and confirm `LICENSE` copyright provenance first.
- In a disposable clone of the quiesced leaf repo, run `git filter-repo --to-subdirectory-filter projects/<name>/` with a message callback rewriting bare `#N` → `owner/repo#N`.
- Fetch the rewritten history into a dedicated import branch of `fiefd` and merge it with history preserved; commit the old-to-new commit map with the import.
- Add REUSE metadata (`LICENSES/` / SPDX headers / nested `REUSE.toml` or explicit root `REUSE.toml` entry) so `reuse lint` passes without mislabeling `MIT` code as `GPL-3.0-or-later`; handle any sole-author utility relicensing case-by-case.
- Ensure a single always-run aggregator CI check is green (`docs/01` §5.3).
- Before archiving or converting the standalone leaf repo to a read-only mirror, verify on the landed hub default branch that the expected project tree is present under `projects/<name>/` and the mapped rewritten commits are reachable. Archive or convert **only after** those checks and any external Paseo registry / npm release pointer update.

---

## 3. Original `fiefd#3` Requirement → Disposition Mapping

Mapping each clause of [`frdminc/fiefd#3`](https://github.com/frdminc/fiefd/issues/3)'s original `2026-12-07` body (plus `G8.1` row `16` and the MODIFY registry-pin addition):

| # | Original `fiefd#3` Clause (`2026-12-07` Body) | Disposition | Reason & Citations |
|---|---|---|---|
| 1 | *"Execute Ring 1 imports only after Wave 1"* | `deferred` *(optional leaf-only)* | Superseded for `tendcf`/`djbclark-ade` (never imported). Applies only if an optional leaf project is imported (`docs/05` §2 Wave 2; `tendcf` master plan line `153`). |
| 2 | *"and each repo's quiesce point"* | `deferred` *(optional leaf-only)* | Moot for `tendcf`/`djbclark-ade`. Still required for any optional leaf import (`0` open PRs; `fiefd#3` comment `7660914164`). |
| 3 | *"in the ruled order: Paseo plugins/runtime first, tendcf second, djbclark-ade last."* | `superseded` | Steps 2–3 removed (`docs/06` §5 Ruling 1, §6 row `17`; `tendcf` master plan line `153`). Only optional step 1 (leaf Paseo plugins + `packages/fief-paseo-runtime/`) remains. |
| 4 | *"`git filter-repo --to-subdirectory-filter projects/<name>/` with bare `#N` rewritten to `owner/repo#N`."* | `deferred` *(optional leaf-only)* | Dropped for `tendcf`/`djbclark-ade`; retained as the required procedure if any leaf project is imported (`docs/05` §2 Wave 2). |
| 5 | *"Old-to-new commit maps committed."* | `deferred` *(optional leaf-only)* | Required only for an optional leaf import (`docs/05` §2 Wave 2). |
| 6 | *"REUSE `LICENSES/` and case-by-case sole-author utility relicensing."* | `retained` *(hub/`tendcf` done; leaf conditional)* | Hub REUSE prep (`REUSE.toml`, `LICENSES/`, `reuse lint`) and `tendcf` REUSE prep are already merged on `main`/`master`; `fiefd`'s `REUSE.toml` fails closed on `projects/**`, so any leaf import still needs SPDX headers, nested `REUSE.toml`, or a root entry plus case-by-case relicensing (`../AGENTS.md` line `62`). |
| 7 | *"Path-scoped human-review ruleset for `projects/tendcf/{schema,tools,policy}`"* | `superseded` | Dropped: `projects/tendcf/` will not exist, and GitHub path-push rules are private-repo-only (`docs/05` §1.1, `docs/06` §6 row `17` & line `108`, `tendcf` master plan line `7`). |
| 8 | *"and `site.lock` subtree-digest pinning."* | `superseded` | Dropped: `D46(9d)` and `site.lock` stay unchanged for standalone `tendcf` (`docs/05` §1.1, `tendcf` master plan line `7`). |
| 9 | *"ADE project-key, merge-gate, claims, and window-routing support for monorepo slices before the ADE import."* | `superseded` *(optional hardening only)* | No longer an import prerequisite since `djbclark-ade` is not imported (`docs/05` §1.2 lines `50`–`51`). |
| 10 | *"Aggregator CI green;"* | `retained` *(hub CI & any leaf import)* | General `fiefd` path-filtered CI invariant (`docs/01` §5.3) and exit criterion for any optional leaf import (`docs/05` §2 Wave 2). |
| 11 | *"standalone repos become read-only mirrors only after verification."* | `deferred` *(optional leaf-only)* | `tendcf` and `djbclark-ade` remain independently writable; applies only to an imported leaf repo (`docs/05` §2 Wave 2). |
| 12 | *"Depends on the Wave 1 tracker. Do not begin with ADE or tendcf."* | `superseded` *(partial)* | Ordering ban is moot because neither is imported; Wave 1 exit (including Ruling 7) remains required before any optional leaf import. Wave 2's registry-pin handoff feeds Wave 3 (`#4`) without blocking standalone `tendcf` Phase 1 (`docs/05` §2 Waves 1–3). |
| 13 | *(Implicit)* `docs/06` §6 row `16` `G8.1` wait gate for `projects/tendcf/` | `superseded` | Settled **moot** on `2026-12-10` (`docs/06` §6 row `16`; `tendcf` master plan §2 item `6` line `36`). |
| 14 | *(Added by MODIFY)* Registry pins for `tendcf`, `djbclark-ade`, and `frdminc/fiefd-schemas` in `manifests/topology.toml` + `fiefd-pin/<date>` + consumer pin-reachability verification | `retained` *(new default scope; executed in Wave 3 `#4`)* | `docs/05` §2 Waves 2–3; `tendcf` master plan §3 Phase 3 lines `153`–`154`. |

---

## 4. Reopen Trigger for a Full Import

Per [`06-frontier-consults-and-open-questions.md`](06-frontier-consults-and-open-questions.md) §6 row `17` and [`05-project-change-recommendations-and-migration.md`](05-project-change-recommendations-and-migration.md) §2 Wave 2, full-import consideration for `frdminc/tendcf` or `frdminc/djbclark-ade` reopens **only if**:

- After `tendcf` `U2`, **coordinated cross-repo PR pairs exceed ~10% of `tendcf` PRs over a full quarter**.

If that trigger fires, reopening requires a new operator ruling re-checking all five MODIFY factors (§1), the `D46(9d)` / `site.lock` / per-repo GitHub trust-model boundary, the 32 KiB concatenated `AGENTS.md` budget, and ADE's multi-slice monorepo-routing prerequisites before any `git filter-repo` rewrite runs.

---

## 5. Tracker Hygiene Note (`frdminc/fiefd#3` — Not Edited Here)

- **Stale issue title and body:** As of `2026-12-20`, [`frdminc/fiefd#3`](https://github.com/frdminc/fiefd/issues/3) still carries its pre-MODIFY title (*"Wave 2: Ring 1 history-preserving subtree imports"*) and original `2026-12-07` body (unchanged since creation). Only comment [`7660914164`](https://github.com/frdminc/fiefd/issues/3#issuecomment-7660914164) (`2026-12-12T22:12:28Z`, id `IC_kwDOWDWTHs8AAAAByKBF9A`) records the `2026-12-10` MODIFY ruling on the issue.
- **No direct edit performed:** Issue `#3` was intentionally left untouched by this documentation PR. When the operator updates `#3`, recommended title:

  > `Wave 2: standalone registry pins (tendcf, djbclark-ade) and optional leaf-project imports`

  with the body updated to reflect §1 (MODIFY scope, `G8.1` moot, `Ruling 7` no longer an ADE-specific prerequisite), §2 (default registry-pin handoff to `#4` vs conditional leaf-import checklist, resolving the `android-text-integrated-icons` discrepancy), and §4 (reopen trigger).

- **Related minor documentation discrepancies observed (no edits made to `docs/01`–`docs/06`):**
  1. `docs/05` §1.1 line `34` still states *"Follow-up (separate `tendcf` PR, not edited here): the `tendcf` master plan Phase 3 text still mentions the `D46(9d)` amendment..."*, although [`frdminc/tendcf#193`](https://github.com/frdminc/tendcf/pull/193) (`8e01568c7e`, merged `2026-12-12T23:04:45Z`) already added the MODIFY Erratum (line `7`) and marked `(2)–(3)` superseded in Phase 3 (line `153`).
  2. `AGENTS.md` / `docs/01` / `docs/02` vs `docs/05` / `docs/06` disagree on whether `frdminc/android-text-integrated-icons` is an optional leaf candidate (§2.2 note 2).
  3. Wave 3 (`#4`) `manifests/topology.toml` and pin-reachability CI verification do not yet exist on `frdminc/fiefd` `main` (`7bb4ef0`).
  4. `Ruling 7` (`djbclark-ade#1195`) is no longer an ADE-specific import gate but remains part of Wave 1; `#3` should cross-link `#2` as a prerequisite for any optional leaf import without blocking the default registry-pin handoff to Wave 3 on it.

---

## 6. What Could Not Be Verified From Cloud

1. **Classic branch protection on five repositories:** `GET /repos/<owner>/<repo>/branches/<branch>/protection` returned HTTP `403` (`Resource not accessible by integration`) for `frdminc/fiefd-schemas` (`main`), `frdminc/paseo-plugin-questions-please` (`main`), `frdminc/paseo-runner` (`main`), `frdminc/android-text-integrated-icons` (`main`), and `frdminc/autojs6-typescript` (`main`). Repository rulesets were readable on all seven repos (`tendcf`, `djbclark-ade`, `fiefd-schemas`, plus `[]` on the four leaf/excluded repos), and classic branch protection was readable on `djbclark-ade:master` (`200`), `tendcf:master` (`404`), and `fiefd:main` (`404`). Actor-specific bypass configuration is omitted from this public inventory; effective organization policy was not verified.
2. **Historical MODIFY metrics (`2026-12-10`):** The commit counts (`4/435`, `13/2,048`), Dec 3–9 merge counts (`136` vs `4`), and `AGENTS.md` byte counts (`30.9 KiB`, `58 KB`) in §1 are cited from [`06-frontier-consults-and-open-questions.md`](06-frontier-consults-and-open-questions.md) lines `104`–`110`; they were not re-computed on `2026-12-20`.
3. **Copyright provenance beyond GitHub metadata:** The `contributors` API reports only GitHub-linked commit authors on the default branch (e.g., `djbclark` for all three leaf candidates) and cannot prove absence of third-party snippets or earlier non-GitHub authorship (notably `android-text-integrated-icons`'s `Copyright (c) 2026 launcher_icons contributors` line).
4. **Non-GitHub external state:** External npm (`npmjs.com`) and Paseo official plugin registry (`paseo.sh`) listings for `paseo-plugin-questions-please` `v0.1.3`, `forgejo.mit.edu` (`Ruling 7`), and the upstream `secretspec.dev/schema/secretspec.schema.json` URL/digest were not fetched from cloud.
5. **Local/runtime state & sibling CI checks:** Local checkouts, Tart VM runs, daily-driver Mac state, `tendcf` `U0`/`U1`/`U2` readiness, and live `reuse`/`zizmor` runs on sibling repos were not inspected here.
6. **Historical PR `#44` metadata:** the original snapshot recorded an open non-draft PR; subsequent merge is verified as stated above. This record does not independently review or ratify its claims.
