# 12 — Wave 1 Consolidation Prerequisites & Shared-Module Status

- **Tracking issue:** [`frdminc/fiefd#2`](https://github.com/frdminc/fiefd/issues/2) (`Refs #2`) — *Wave 1: finish consolidation prerequisites and shared-module extraction* (`OPEN`; body last updated `2026-12-07`, latest comment `2026-12-13`)
- **Historical snapshot:** `2026-12-20` UTC. Repository, branch, PR, issue, release and workflow observations below are dated evidence, not a current readiness assertion. A limited public-source reconciliation on `2027-01-01` corrects specific review findings and subsequent receipts; other observations were not re-audited.
- **Licensing:** Covered by [`../REUSE.toml`](../REUSE.toml) (`docs/**` → `GPL-3.0-or-later`, copyright `2026 Freedom Included / Daniel Joseph Barnhart Clark`), matching `docs/01`–`docs/06`
- **Scope & non-ratification note:** Read-only reconciliation and design/inventory record. No sibling repository, issue, or PR was modified. The original snapshot observed [`#44`](https://github.com/frdminc/fiefd/pull/44) open on `2026-12-19`; it subsequently merged `2026-12-20T16:07:23Z` at `8a9841797e9ca93a3fb371437238e245ead4cc2b`. Wave 2/3 records [`#51`](https://github.com/frdminc/fiefd/pull/51) and [`#52`](https://github.com/frdminc/fiefd/pull/52) are also merged as of `2027-01-01`. [`#35`](https://github.com/frdminc/fiefd/pull/35) and `#45`–`#49` remain open and are not ratified here. Numbering retains separate reserved draft slots. Per the `2026-12-10` `MODIFY` ruling ([`06-frontier-consults-and-open-questions.md`](06-frontier-consults-and-open-questions.md) §6 row 17; [`fiefd#13`](https://github.com/frdminc/fiefd/pull/13) / [`tendcf#193`](https://github.com/frdminc/tendcf/pull/193)), `tendcf` and `djbclark-ade` remain standalone, registry-pinned repositories; Wave 1 runs in parallel with standalone `tendcf` Phase 1 (`U0 -> U1 -> U2`) and does not gate it.

Verified branch HEADs (`2026-12-20`; default branches except the explicitly identified consolidation branch):

| Repository | Branch | HEAD SHA | Notes |
| --- | --- | --- | --- |
| `frdminc/fiefd` | `main` | `7bb4ef0801532d38301175e92ff071b593557ff2` | `Lint` run [`50516658709`](https://github.com/frdminc/fiefd/actions/runs/50516658709) `success` (`2026-12-19`) |
| `frdminc/tendcf` | `master` | `4c193958272fb994d358e9d45317b3f7f0c8b2d9` | `Check` [`50535503328`](https://github.com/frdminc/tendcf/actions/runs/50535503328), `Linux` [`50535502671`](https://github.com/frdminc/tendcf/actions/runs/50535502671), `Gitleaks` [`50535502806`](https://github.com/frdminc/tendcf/actions/runs/50535502806) all `success` |
| `frdminc/djbclark-ade` | `master` | `fa50ea8dd8f3b89f2b9b476459e0ce0db0915d0a` | `pushedAt` `2026-12-20T07:35:19Z` |
| `frdminc/sudo-secretspec` | `sudo-main` | `a13d2efe22a2b255f69d1642fa40add87f33cc35` | Latest release `v0.21.1-sudo.17` (`2026-12-13`) |
| `frdminc/aiuse` | `main` | *(release-tracked)* | Latest release [`v5.11.4`](https://github.com/frdminc/aiuse/releases/tag/v5.11.4) (`2026-12-19T20:41:59Z`); `pushedAt` `2026-12-20T07:32:01Z` |
| `frdminc/ci-offload` | `main` | `0f568d508e53eb19bf778dfead4c58939b42d638` | `CI` run [`49337923010`](https://github.com/frdminc/ci-offload/actions/runs/49337923010) `success` (`2026-12-14`); zero releases |
| `frdminc/fiefd-schemas` | `main` | `dbea78eacb999113fabc921dd653c2f770f3bd65` | Pre-release [`v0.1.0`](https://github.com/frdminc/fiefd-schemas/releases/tag/v0.1.0) (`draft: false, prerelease: true`); `CI` run [`49055894690`](https://github.com/frdminc/fiefd-schemas/actions/runs/49055894690) (`main`) and [`49055978470`](https://github.com/frdminc/fiefd-schemas/actions/runs/49055978470) (`v0.1.0`) both `success` |
| `frdminc/ShizukuTendCF` | `master` | `e7b444ec6b8dcb6bc5d04a8db429e6f266ed5646` | `archived: false`; `pushedAt` `2026-12-16T14:33:59Z` |
| `frdminc/ShizukuPlus` | `fleet` (consolidation branch; repository default `master`) | `bc0eabe2654ec45a14b7e6ab89a446c16c8f4fcb` | `archived: false`; `archive/shizukutendcf-master-20261214` at `e7b444ec6b` |
| `djbclark/secretspec-sqlite` | `main` | `b3b9fe7ae9e80a5ca08925d54dd9276996ab7f19` | `archived: false`; `sqlite-provider` branch at `02aec7fe6c` |

---

## 1. Wave 1 Exit-Criteria Status Matrix

Status key:
- **Done** — Verified directly on GitHub (`MERGED` PR, `CLOSED` completed issue, `success` run, published release, or live repository state) as of `2026-12-20`.
- **Partial** — Core artifact or first consumer landed, while remaining consumers, sub-steps, release tags, or public verification evidence stay open.
- **Pending** — Not yet started, unmerged, or awaiting follow-up implementation/freeze with no external hold.
- **Blocked** — Explicitly held behind a recorded external dependency, upstream PR, or operator/lead gate; preparation may be staged, but closure/archive/transfer must not run yet.

| # | Wave 1 Criterion / Item | Status | Primary GitHub Evidence & Notes (`2026-12-20`) |
| --- | --- | --- | --- |
| 1 | `tendcf#150` Step 9 approval enforcement | **Done** | [`tendcf#150`](https://github.com/frdminc/tendcf/pull/150) merged `2026-12-01T21:48:39Z` (`2072008b60`) into `master`. |
| 2 | Schema v11 user-scope milestone (`tendcf#156`, `#161`, `#163`) | **Done** | [`tendcf#161`](https://github.com/frdminc/tendcf/pull/161) merged `2026-12-03` (`6d3efc673d`); [`#163`](https://github.com/frdminc/tendcf/pull/163) merged `2026-12-03` (`5f6ac3dd3a`); [`#156`](https://github.com/frdminc/tendcf/issues/156) closed `COMPLETED` `2026-12-03T19:57:43Z`. |
| 3 | `sudo-secretspec` prerequisites (`#21`, `#22`, `#26`, `#20`, `#9`) | **Done** | [`#22`](https://github.com/frdminc/sudo-secretspec/pull/22) (`5f7c4ecb34`), [`#21`](https://github.com/frdminc/sudo-secretspec/pull/21) (`8975f0c37d`), [`#26`](https://github.com/frdminc/sudo-secretspec/pull/26) (`4cdccf8f17`) merged `2026-12-01`/`02`; [`#20`](https://github.com/frdminc/sudo-secretspec/issues/20) and [`#9`](https://github.com/frdminc/sudo-secretspec/issues/9) closed `COMPLETED` `2026-12-04`. Latest release [`v0.21.1-sudo.17`](https://github.com/frdminc/sudo-secretspec/releases/tag/v0.21.1-sudo.17) (`2026-12-13`). |
| 4 | ADE P6 consent self-approval exclusion & ADE recent Wave 1-adjacent merges | **Done** | [`djbclark-ade#1202`](https://github.com/frdminc/djbclark-ade/pull/1202) merged `2026-12-02` (`a6b19b460a`); hardened by [`#1619`](https://github.com/frdminc/djbclark-ade/pull/1619) (`67d507dfb6`, `2026-12-18`). Separately, controller/parallel-dev merges [`#1651`](https://github.com/frdminc/djbclark-ade/pull/1651) (`84ea27f77f`, `bin/ade-transfer`, `2026-12-20T07:13:01Z`) and [`#1653`](https://github.com/frdminc/djbclark-ade/pull/1653) (`ef8dc014b2`, `bin/ade-hotfiles` & `files:`/`shared:` claim overlap, `2026-12-20T07:14:32Z`) are live on `master`. |
| 5 | `aiuse` + `homebrew-aiuse` canonical ownership, PyPI OIDC & tap releases | **Done** | Both public under `frdminc` (`archived: false`); [`aiuse#78`](https://github.com/frdminc/aiuse/pull/78) merged `2026-12-07` (`17fbfe8f26`); `v5.10.0` `publish` run [`48199378096`](https://github.com/frdminc/aiuse/actions/runs/48199378096) `success` (`2026-12-09`); latest release [`v5.11.4`](https://github.com/frdminc/aiuse/releases/tag/v5.11.4) (`2026-12-19T20:41:59Z`); [`homebrew-aiuse` `Formula/aiuse.rb`](https://github.com/frdminc/homebrew-aiuse/blob/main/Formula/aiuse.rb) on `main` targets `v5.11.4`. *(Note: `homebrew-aiuse` GitHub Releases tab stops at `v3.7.2` from `2026-10-19`; the tap formula itself is current.)* PyPI web-UI Trusted Publisher settings are unverified from cloud (§5). |
| 6 | `aiuse#64`, `#66`, `#67` (`#82`, `#84`) | **Done** | [`#66`](https://github.com/frdminc/aiuse/pull/66) (`e885c75729`), [`#64`](https://github.com/frdminc/aiuse/pull/64) (`a54cc4b7e2`), and [`#82`](https://github.com/frdminc/aiuse/pull/82) (`6d8bf4020b`) merged `2026-12-13`; [`#84`](https://github.com/frdminc/aiuse/pull/84) merged `2026-12-14` (`8e82329bd9`); [`#67`](https://github.com/frdminc/aiuse/issues/67) closed `COMPLETED` `2026-12-14T17:20:47Z`. |
| 7 | `aiuse#68` (false pool exhaustion in `--available`) | **Pending** | [`aiuse#68`](https://github.com/frdminc/aiuse/issues/68) remains `OPEN` on `2026-12-20`. Reported as non-blocking by the `aiuse` lead (recovery labeling shipped in `5.8.0`; structured reset-credit guidance is separate follow-up work). |
| 8 | `core` & `libntech` org transfers + `tendcf` consumer updates | **Done** | [`frdminc/core`](https://github.com/frdminc/core) and [`frdminc/libntech`](https://github.com/frdminc/libntech) public (`archived: false`); [`tendcf#168`](https://github.com/frdminc/tendcf/pull/168) (`8d7647f261`), [`#170`](https://github.com/frdminc/tendcf/pull/170) (`7a1a951f52`), and [`#215`](https://github.com/frdminc/tendcf/pull/215) (`e78587bdac`, re-pinning `core` `2026-12-16`) merged. |
| 9 | `ci-image-plektra`, `nix-globalprotect`, `superbrain`, `djbclark-ade` org transfers | **Partial** | All four repos are public and unarchived under `frdminc`: [`ci-image-plektra`](https://github.com/frdminc/ci-image-plektra), [`nix-globalprotect`](https://github.com/frdminc/nix-globalprotect) (`build-and-cache` runs `49655737393`–[`50462987333`](https://github.com/frdminc/nix-globalprotect/actions/runs/50462987333) `success`; earlier [`48398483156`](https://github.com/frdminc/nix-globalprotect/actions/runs/48398483156) concluded `failure` — §4), [`superbrain`](https://github.com/frdminc/superbrain) ([`#13`](https://github.com/frdminc/superbrain/pull/13) `f1122e816b`; [`START-HERE#4`](https://github.com/frdminc/START-HERE-djbclark-frdminc/pull/4) `88fbacd968`), and [`djbclark-ade`](https://github.com/frdminc/djbclark-ade). Marked **Partial** because post-transfer items (`ci-image-plektra` Forgejo mirror/GHCR Actions Write; `djbclark-ade` `ade-merge-gate` App install & C8c/C8e smoke PRs) lack public verification records (§5). |
| 10 | Org-move cohort remaining repo: `site-dann` | **Blocked** | `frdminc/site-dann` returns not found on GitHub API while [`djbclark/site-dann`](https://github.com/djbclark/site-dann) remains public and unarchived (`2026-12-20`). Last noted in [`fiefd#2` comment `7569086416`](https://github.com/frdminc/fiefd/issues/2#issuecomment-7569086416) (`2026-12-09`) as held pending a safe pause path for `deploy-dann`. |
| 11 | REUSE/SPDX prep (`fiefd`, `tendcf`) & `tendcf` SHA-pinned workflows | **Done** | [`fiefd#10`](https://github.com/frdminc/fiefd/pull/10) (`a8a370c`), [`fiefd#11`](https://github.com/frdminc/fiefd/pull/11) (`fe31590`), `Lint` [`50516658709`](https://github.com/frdminc/fiefd/actions/runs/50516658709) `success`. [`tendcf#179`](https://github.com/frdminc/tendcf/pull/179) (`4275a3aff3`), [`#180`](https://github.com/frdminc/tendcf/pull/180) (`dfdd6bdafe`), `REUSE.toml` + 5 files in `LICENSES/` verified on `master`; [`tendcf#214`](https://github.com/frdminc/tendcf/pull/214) (`6eaa64eb5c`, `2026-12-15`) SHA-pinned workflows. *(Note: `tendcf#198` is `append-ledger/v1` vendoring, not REUSE prep — §4.)* |
| 12 | Monorepo direction ruling (`MODIFY`) & `tendcf` erratum | **Done** | `fiefd#13` (`0349cd8`) and [`tendcf#193`](https://github.com/frdminc/tendcf/pull/193) (`8e01568c7e`, `2026-12-12`) merged; `tendcf` and `djbclark-ade` remain standalone, registry-pinned. |
| 13 | `frdminc/ci-offload` creation, CI, release tag, & consumer cutovers | **Partial** | Repo created `2026-12-13` (`Apache-2.0`, REUSE-compliant, wider scope including full `ci-capacity-fallback`; PRs [`#1`](https://github.com/frdminc/ci-offload/pull/1), [`#3`](https://github.com/frdminc/ci-offload/pull/3), [`#4`](https://github.com/frdminc/ci-offload/pull/4), [`#5`](https://github.com/frdminc/ci-offload/pull/5) merged; `CI` [`49337923010`](https://github.com/frdminc/ci-offload/actions/runs/49337923010) `success`). **Open gaps:** zero GitHub releases (`[]`); `sudo-secretspec` merged a **patched copy** ([`#65`](https://github.com/frdminc/sudo-secretspec/pull/65) `6543e582ef`, [`#64`](https://github.com/frdminc/sudo-secretspec/pull/64) `2d962c64be`; open [`#67`](https://github.com/frdminc/sudo-secretspec/issues/67)/[`#68`](https://github.com/frdminc/sudo-secretspec/issues/68)); `djbclark-ade` still carries its divergent copy (though fork-CI offload PRs [`#1710`](https://github.com/frdminc/djbclark-ade/pull/1710) and [`#1725`](https://github.com/frdminc/djbclark-ade/pull/1725) merged `2026-12-20`); `ShizukuPlus` keeps its existing publisher for cutover. |
| 14 | `frdminc/fiefd-schemas` creation, draft schemas, & pre-release `v0.1.0` | **Done** | Public `Apache-2.0` repo; [`#1`](https://github.com/frdminc/fiefd-schemas/pull/1) (`1aefa1ee22`, `append-ledger/v1`, **59** golden vectors) and [`#2`](https://github.com/frdminc/fiefd-schemas/pull/2) (`dbea78eacb`, `fleet-profile/v1` 42 + `fleet-apply-report/v1` 21 = 63 vectors; **122** total) merged. Published **non-draft pre-release** [`v0.1.0`](https://github.com/frdminc/fiefd-schemas/releases/tag/v0.1.0) (`draft: false, prerelease: true`, tag `3cfffcdfd8` → `dbea78eacb`, `SHA256SUMS`, tag `CI` [`49055978470`](https://github.com/frdminc/fiefd-schemas/actions/runs/49055978470) `success`). `secretspec-manifest.v1` dropped (§2.1). |
| 15 | `fiefd-schemas` `v1.0.0` freeze | **Pending** | Semantics stay draft until the operator freezes `v1.0.0`; no `v1.0.0` tag or release exists on `2026-12-20`. |
| 16 | `fiefd-schemas` consumer adoption (`tendcf`, `sudo-secretspec`, `ShizukuPlus`) | **Partial** | **Adopted:** [`tendcf#198`](https://github.com/frdminc/tendcf/pull/198) merged `2026-12-13T03:57:15Z` (`010fcf0dd4`), vendoring `append-ledger/v1` + `LICENSE` (62 entries in `schema/fiefd-schemas.lock` pinned to `v0.1.0` / `dbea78eacb...`) with `tests/schema/test_fiefd_schemas_append_ledger.py`. **Not adopted:** neither `frdminc/sudo-secretspec` (`sudo-main`) nor `frdminc/ShizukuPlus` (`fleet`) has `fiefd-schemas.lock` (`HTTP 404`); [`sudo-secretspec#14`](https://github.com/frdminc/sudo-secretspec/issues/14), [`#15`](https://github.com/frdminc/sudo-secretspec/issues/15), and [`#16`](https://github.com/frdminc/sudo-secretspec/issues/16) remain `OPEN`. |
| 17 | `ShizukuTendCF` → `ShizukuPlus` consolidation prep & archive | **Blocked** | **Prep Done:** [`ShizukuTendCF#55`](https://github.com/frdminc/ShizukuTendCF/pull/55) (`e7b444ec6b`), `archive/shizukutendcf-master-20261214` at `e7b444ec6b`, issues transferred to [`ShizukuPlus#13`](https://github.com/frdminc/ShizukuPlus/issues/13)–[`#19`](https://github.com/frdminc/ShizukuPlus/issues/19), [`ShizukuPlus#20`](https://github.com/frdminc/ShizukuPlus/pull/20) merged `2026-12-15` (`bc0eabe265`). **Archive Blocked:** `archived: false`; held on `r3670` → `r3480` upgrade path, release verification, hardening, device acceptance, `fleet-profile/v1` conformance, open `ShizukuPlus#13`–`#19`, and upstream [`thejaustin/ShizukuPlus#722`](https://github.com/thejaustin/ShizukuPlus/pull/722) (`OPEN`, `MERGEABLE`, `BLOCKED`). See §3.1. |
| 18 | `djbclark/secretspec-sqlite` design port & archive | **Blocked** | **Port Done:** [`sudo-secretspec#66`](https://github.com/frdminc/sudo-secretspec/pull/66) (`12dcfff396`, `2026-12-14`) added `docs/design/sqlite-history-prior-art.md` preserving `58d6f8c7`. **Archive Blocked:** `archived: false`; held pending open upstream [`cachix/secretspec#487`](https://github.com/cachix/secretspec/pull/487) (head `djbclark/secretspec-sqlite:sqlite-provider` at `02aec7fe6c`), plus re-audit of `main` `b3b9fe7ae9` (`2026-12-16` upstream v0.22.0+ merge). See §3.2. |
| 19 | Ruling 7 MIT/SIPB extraction (plan vs implementation) | **Pending** | Inventory/plan shipped in [`djbclark-ade#1195`](https://github.com/frdminc/djbclark-ade/pull/1195) (`21aaec698d`); [`#1177`](https://github.com/frdminc/djbclark-ade/issues/1177) closed `2026-12-02`. No dedicated implementation issue/PR found in `frdminc/djbclark-ade` for moving the MITnet bridge backend and extracting SIPB routing/Forgejo host settings to site overlays. *(No longer a separate ADE-specific import or registry-pin gate after `MODIFY`; remains part of Wave 1, whose exit is required before any optional leaf-project import, together with that repository's quiescence. See [Wave 2 record](13-wave2-registry-pins-and-leaf-imports.md).)* |
| 20 | `frdminc/tendcf#98` multi-site workspace layout | **Pending** | [`tendcf#98`](https://github.com/frdminc/tendcf/issues/98) (*Multi-site workspace layout*) remains `OPEN` on `2026-12-20`. |
| 21 | Phase 0 `tendcf` cross-ref PRs/issues (`#170`–`#173`, `#165`, `#169`, `#151`) | **Done** | `#173` (`c00a5ac165`), `#170` (`7a1a951f52`), `#172` (`b1afd1fb94`), `#171` (`6f21769830`) merged; `#165` closed unmerged (`2026-12-12`); `#169` closed `COMPLETED` (`2026-12-11`); `#151` closed `COMPLETED` (`2026-12-13`). |

---

## 2. Shared-Module & Wire-Schema Inventory

### 2.1 Overview

| Shared Asset | Canonical Home & License | Published Ref / Tag | Artifacts / `$id` | Vectors (valid + invalid) | Adoption State (`2026-12-20`) |
| --- | --- | --- | --- | --- | --- |
| **`ci-offload`** | [`frdminc/ci-offload`](https://github.com/frdminc/ci-offload) (`Apache-2.0`, REUSE) | `main` `0f568d508e` (**no release tag**) | `scripts/github-ci-run` (blob `10e0a86c32`), `bin/ci-capacity-fallback`, `bin/ci_capacity_fallback.py` | `tests/test_github_ci_run.py` + fallback engine tests | `sudo-secretspec` holds a **patched copy** (`#65`/`#64`); `djbclark-ade` unmigrated; `ShizukuPlus` keeps existing publisher |
| **`append-ledger/v1`** | [`frdminc/fiefd-schemas`](https://github.com/frdminc/fiefd-schemas) (`Apache-2.0`, REUSE) | `v0.1.0` (`3cfffcdfd8` → `dbea78eacb`, pre-release) | `https://fiefd.com/schemas/append-ledger/v1/schema.json` (non-retrieval `$id`), 61 files (`+ LICENSE` = 62) | **59** (`6` valid + `53` invalid) | **Adopted:** `tendcf#198` (62-file lock). **Open:** `sudo-secretspec` (`#14`/`#16`) |
| **`fleet-profile/v1`** | [`frdminc/fiefd-schemas`](https://github.com/frdminc/fiefd-schemas) (`Apache-2.0`, REUSE) | `v0.1.0` (`dbea78eacb`, pre-release) | `https://fiefd.com/schemas/fleet-profile/v1/schema.json` (generic `_meta` + `#shizuku`) | **42** (`7` valid + `35` invalid) | **Not adopted:** `ShizukuPlus` (`fleet`) and `Obtainium` have no `fiefd-schemas.lock` |
| **`fleet-apply-report/v1`** | [`frdminc/fiefd-schemas`](https://github.com/frdminc/fiefd-schemas) (`Apache-2.0`, REUSE) | `v0.1.0` (`dbea78eacb`, pre-release) | `https://fiefd.com/schemas/fleet-apply-report/v1/schema.json` (`last-apply.json`, 10 required fields) | **21** (`7` valid + `14` invalid) | **Not adopted:** `ShizukuPlus` (`fleet`) has no `fiefd-schemas.lock` |
| **`secretspec-manifest/v1`** | **Dropped** (`2026-12-10`, [`docs/06`](06-frontier-consults-and-open-questions.md) §6 row 18) | N/A (`HTTP 404` in `fiefd-schemas@v0.1.0`) | Replaced by vendored upstream `https://secretspec.dev/schema/secretspec.schema.json` + SHA-256 pin | N/A | Deferred to Wave 3 `manifests/topology.toml` digest pin |

Total `fiefd-schemas@v0.1.0` tree: **142** blobs including **122** golden JSON vectors (`59 + 42 + 21`). `v1` semantics remain draft until the first `v1.0.0` tag. Consumers vendor files plus a `fiefd-schemas.lock` (40-hex commit + per-file SHA-256) with remote `$id` retrieval disabled — no submodules and no package dependencies.

### 2.2 `ci-offload` & `scripts/github-ci-run` Consumer Parity

Snapshot comparison (blob SHAs re-verified on GitHub `2026-12-20`; behavioral analysis carried from read-only source inspection of `ci-offload@0f568d5`, `sudo-secretspec@a13d2ef`, and `djbclark-ade@d23f785` — note `djbclark-ade`'s `scripts/github-ci-run` blob SHA is unchanged at `fa50ea8d`):

| Dimension | `frdminc/ci-offload` (`main`, blob `10e0a86c32`, 222 lines) | `frdminc/sudo-secretspec` (`sudo-main`, blob `65a4be7f30`, 238 lines) | `frdminc/djbclark-ade` (`master`, blob `174663c166`, 176 lines) | Impact / Parity Gap |
| --- | --- | --- | --- | --- |
| **Upstream traceability** | Plain comment (stale note claiming every other workflow is removed) | SPDX `Apache-2.0` header pinning `0f568d5` + modification note | Plain comment (same stale note); no SPDX header | `sudo-secretspec` carries a **patched copy**, not a pure vendor |
| **`$top` anchoring** | Anchored to script dir (`BASH_SOURCE[0]/..`); exit `2` outside git work tree | Identical | Anchored to caller `cwd` (`git rev-parse --show-toplevel`) | Cross-directory invocation targets different repos |
| **`ci/base` ref policy** | `GITHUB_CI_BASE_POLICY` (`keep-local-if-ahead` default; `prefer-remote`; invalid → exit `2`) | Identical | Ignores policy; always prefers remote `ci/base` even when local is ahead or diverged | **Breaking delta** when local `ci/base` is ahead/diverged |
| **Behind-remote notice & commit pin** | Silent when behind; pins `base_ref` via `rev-parse --verify ^{commit}` | Identical | Emits stderr notice when behind; **no** commit pin | Stderr contract delta + concurrent-fetch race hazard in ADE |
| **GNU tools & macOS** | Unprefixed `tr`/`mktemp`/`grep`/`tar`/`sed -E` (portable BRE slug) | Requires `gsed`/`ggrep` on Darwin (exit `2` if missing); unprefixed elsewhere | Unconditionally requires `gtr`/`gsed`/`gmktemp`/`ggrep`/`gtar` + GNU `\+` | ADE breaks on Linux without `g*`; `sudo-secretspec` requires Homebrew GNU tools on macOS |
| **`timeout` / `gtimeout`** | Checks `command -v` only; degrades to unbounded run with stderr warning | Probes `1 true`; **exits `2`** if absent or broken | Bare `timeout`; late exit `127` **after** creating overlay commit | Major exit-code & failure-mode divergence |
| **PyYAML / `uv` bootstrap** | Falls back to `uv run --quiet --no-project --with pyyaml python3` | Identical | Plain `python3` only (deletes all non-CI workflows if PyYAML missing) | Workflow preservation delta |
| **`gh run watch` flags** | Default `gh` polling interval (no `--interval`) | Identical | Adds `--interval 60` | Watch latency / API rate-limit delta |

Parity notes:
- **Upstream decision needed before unification:** Decide in `frdminc/ci-offload` whether to (a) probe `timeout 1 true` and optionally hard-fail or flag-gate missing `timeout`, (b) add an optional `GITHUB_CI_WATCH_INTERVAL` env var for `--interval 60`, (c) cut a tagged release (`v0.1.0`), and (d) add offline fixture tests covering the 3×7 `ci/base` policy matrix, Darwin/Linux `uname` stubs, cross-dir invocation, broken-`timeout` fallback, and `would_fire_on_ci_run` edge cases (`branches-ignore`, YAML 1.1 `on:` boolean key, `tags`-only).
- **`sudo-secretspec` cutover caveat:** PRs `#65` and `#64` merged on `2026-12-14` using a local macOS verification run after GitHub's hosted `xcode-27` pool cancelled with zero steps (`docs/05` §0). Residual issues [`#67`](https://github.com/frdminc/sudo-secretspec/issues/67) and [`#68`](https://github.com/frdminc/sudo-secretspec/issues/68) remain `OPEN`.
- **`ShizukuPlus`:** Out of cutover scope; retains its own publisher until `ci-offload` supports trusted workflow selection, immutable run refs, and its status reporting (`docs/05` §0).
- **`djbclark-ade`:** Merged fork-CI offload PRs [`#1710`](https://github.com/frdminc/djbclark-ade/pull/1710) and [`#1725`](https://github.com/frdminc/djbclark-ade/pull/1725) on `2026-12-20`; public receipts confirm [`#1712`](https://github.com/frdminc/djbclark-ade/pull/1712) merged `2026-12-20T07:55:53Z` at `2f8f95ff9df28189a0f872a0bddc8a72e636cc12`, and [`#1720`](https://github.com/frdminc/djbclark-ade/pull/1720) closed without merge. The `scripts/github-ci-run` blob `174663c166` is a historical observation, not a current tip assertion.

### 2.3 `append-ledger/v1` Consumer Parity (`tendcf` & `sudo-secretspec`)

- **`frdminc/tendcf` (Reference Implementation + Vendored Lock — Done):** `tools/audit_log.py` (`GPL-3.0-or-later`) remains the Python reference implementation. [`tendcf#198`](https://github.com/frdminc/tendcf/pull/198) (`010fcf0dd4`) vendored `append-ledger/v1` plus Apache-2.0 `LICENSE` under `schema/vendor/fiefd-schemas/` with `schema/fiefd-schemas.lock` (62 locked file entries: `tag: "v0.1.0"`, `commit: "dbea78eacb999113fabc921dd653c2f770f3bd65"`, `schema_id: "https://fiefd.com/schemas/append-ledger/v1/schema.json"`) and `tests/schema/test_fiefd_schemas_append_ledger.py`.
- **`frdminc/sudo-secretspec` (Not Yet Adopted — Open):** Zero `fiefd-schemas` references exist on `sudo-main` (`a13d2efe22`). Because both `sudo-secretspec` and `fiefd-schemas` are `Apache-2.0`, vendoring into `tests/fixtures/fiefd-schemas/` (with a shared root path or `Cargo.toml.orig` packaging guard) avoids any GPL cross-licensing and needs no CPython dependency.
- **Two incompatible existing audit subsystems in `sudo-secretspec`** (carried from read-only inventory at `a13d2efe22`):
  1. `secretspec/src/audit.rs` — fail-open, size-capped (`1 MiB`) local JSONL logger; 0-based session `seq`, **no** hash chain, **no** `src`/`host`/`boot_id`/`mono_ms`/`prev`/`h`/JCS, keeps raw `reason` and `keys` array (`14` unit tests).
  2. `sudo-secretspec-cli/src/audit.rs` — fail-closed SQLite hash-chained ledger (`broker-audit.sqlite3`); hashes raw 64-hex `"{previous_hash}\n{canonical}"` using `BTreeMap` UTF-8 key order (not RFC 8785 UTF-16 code-unit order), includes `null` fields and `names` array, compares digests with `!=` (non-constant-time), stores `reason_sha256` (`47` unit tests + `19` integration tests in `sudo-secretspec-cli/tests/audit.rs`).
- **Critical spec tension (`#16` vs `append-ledger/v1`):** `append-ledger/v1`'s `FORBIDDEN_DATA_KEYS` (`README.md:44`, `tools/check_vectors.py:212-219`, verified live on `v0.1.0`) forbids `reason` and `reason_text` (plus `token`, `password`, `message`, etc., ASCII case-insensitively at any depth inside `data`). Meanwhile, [`sudo-secretspec#16`](https://github.com/frdminc/sudo-secretspec/issues/16) (`2026-11-28` decision) specifies keeping raw `reason` by default with opt-in hash/drop. **Resolve before implementing Track B shipping** (either ship `reason_sha256`, carry an encrypted opaque ciphertext under a non-forbidden key, or amend `append-ledger/v1` before `v1.0.0` freeze).
- **Separate Track A vs Track B:** Track A (test-only offline Rust verifier covering all 59 vectors across `parse`, `schema`, `contract`, `hash`, `chain` layers using `jsonschema = "0.48.5"` already in `secretspec/Cargo.toml`, plus strict JSON token lexer, RFC 8785 JCS serializer, NFC check, and constant-time digest compare) is independent of Track B (durable spool, SSH append-only shipper, `#14` broker tip-pinning/wrapper envelope, constant-time compare hardening in `sudo-secretspec-cli/src/audit.rs`).

### 2.4 `fleet-profile/v1` & `fleet-apply-report/v1` Consumer Parity (`ShizukuPlus` & `Obtainium`)

- **`frdminc/ShizukuPlus` (`fleet` @ `bc0eabe265` — Not Yet Adopted):** No `fiefd-schemas.lock` or pinned vectors exist (`manager/src/test/resources/` absent). Note also that `fiefd-schemas@v0.1.0` READMEs still reference older branch `feat/tendcf-integration-20261129` (`33bd852`) instead of `fleet` (`bc0eabe265`).
- **Known & newly inventoried gaps against `v0.1.0` (42 profile + 21 report vectors; carried from read-only source inventory at `bc0eabe265`):**
  - **P1 — Lossy UTF-8 & lenient `org.json` parsing:** `String(bytes, Charsets.UTF_8)` replaces invalid UTF-8 (`0xFF`) with `U+FFFD` instead of rejecting; `JSONObject(json)` accepts non-strict forms, keeps last duplicate key, lacks nesting depth cap `16`, and lacks parse-layer plain-integer token rejection.
  - **P1 — Unsanitized `fleet-apply-report/v1` text & size bounds:** `FleetApplyReport.toJson` does not enforce control-char stripping (C0/DEL), code-point bounds (`errors`: ≤256 × ≤512 cp; `message`: ≤1024 cp; `app_version`: 1–128 printable ASCII), or total `65536`-byte cap.
  - **P1 — Over-permissive `tcp_port` & ASCII-only validation:** `value.trim().toIntOrNull()` accepts leading/trailing whitespace (`" 5555"`), trailing newlines (`"12345\n"`), `+`, and leading zeros; Kotlin [`String.lowercase()`](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.text/lowercase.html) uses invariant-locale Unicode mapping, not the JVM default locale; if the field requires ASCII-only case normalization, validate ASCII input separately before folding.
  - **P2 — Direct `applyJson` missing `64 KiB` cap** and **missing vendored JVM vector suite** (Robolectric SDK 35 via `:manager:testShizukuplusDebugUnitTest`; requires initializing the `api/` submodule, `thejaustin/ShizukuPlus-API`, and adding a JSON Schema 2020-12 JVM validator or reference checker).
  - **P3 — Polish / verify:** Document whether `FleetProfileActivity.onCreate` returning without writing `last-apply.json` when `FleetAccess` is disabled is intentional; verify `clear_existing` side effects for `tcp_mode`/`auto_disable_usb_debugging` and `skipped` count on reset errors (`0` vs `1`); clean up stale KDoc in `FleetApplyReport.kt`; update `fiefd-schemas` README branch citation.
- **`Obtainium`:** Planned to add its own app profile under `fleet-profile/v1` later using the same vendor-plus-lock pattern (no cross-license Gradle submodule).

---

## 3. Archive Readiness Criteria (Commit-Reachability Gate)

> **Hard rule (from [`fiefd#2`](https://github.com/frdminc/fiefd/issues/2) and [`docs/05`](05-project-change-recommendations-and-migration.md)):** Neither `frdminc/ShizukuTendCF` nor `djbclark/secretspec-sqlite` may be archived until every unique commit on its final default branch (and any unmerged review branch to retain) is **proven reachable** from its successor repository — or explicitly triaged and ported/recorded — and every active hold gate clears.

### 3.1 `frdminc/ShizukuTendCF` → `frdminc/ShizukuPlus` (`Blocked`)

| Gate | Status (`2026-12-20`) | Evidence / Action Required |
| --- | --- | --- |
| Repository archived? | `false` | Must stay unarchived until all hold gates clear. |
| README pointer PR | **Done** | [`ShizukuTendCF#55`](https://github.com/frdminc/ShizukuTendCF/pull/55) merged `2026-12-14` (`e7b444ec6b`, current `master` tip). |
| Commit reachability on successor | **Done (frozen at `e7b444ec6b`)** | `frdminc/ShizukuPlus` branch `archive/shizukutendcf-master-20261214` points at exact SHA `e7b444ec6b8dcb6bc5d04a8db429e6f266ed5646`. Comparing `fleet...archive/shizukutendcf-master-20261214` shows `diverged`, `ahead_by: 212`, `behind_by: 24` (`merge_base: 3ba8a3f063`). Re-check `ShizukuTendCF` `master` tip immediately before archiving to ensure zero new pushes. |
| Issue transfers & open PRs | **Staged** | Open issues on `ShizukuTendCF`: `[]`. Transferred discussions [`ShizukuPlus#13`](https://github.com/frdminc/ShizukuPlus/issues/13)–[`#19`](https://github.com/frdminc/ShizukuPlus/issues/19) are all `OPEN`. Only open PR on `ShizukuTendCF` is [`#44`](https://github.com/frdminc/ShizukuTendCF/pull/44) (dropped from archival checklist `2026-12-13`; portability credited in `ci-offload`). |
| `ShizukuPlus#20` carryover | **Done** | Squash-merged into `fleet` `2026-12-15` (`bc0eabe265`). |
| Upstream PR [`thejaustin/ShizukuPlus#722`](https://github.com/thejaustin/ShizukuPlus/pull/722) | **Open (HOLD)** | `OPEN`, `mergeable: MERGEABLE`, `mergeStateStatus: BLOCKED` (`updatedAt: 2026-12-15T20:59:42Z`). |
| Remaining operational hold gates | **Unverified / Open (HOLD)** | `r3670` → `r3480` in-place upgrade path (newer compatible release verification), remaining fleet hardening, live device acceptance, `fleet-profile/v1` conformance (no pinned lock yet), and `ShizukuPlus#13`–`#19` disposition. |

### 3.2 `djbclark/secretspec-sqlite` → `frdminc/sudo-secretspec` (`Blocked`)

| Gate | Status (`2026-12-20`) | Evidence / Action Required |
| --- | --- | --- |
| Repository archived? | `false` | Must stay unarchived while upstream PR `#487` uses it as head repo. |
| Live upstream PR hold | **Open (HOLD)** | [`cachix/secretspec#487`](https://github.com/cachix/secretspec/pull/487) (`OPEN`, base `main`) points at `djbclark/secretspec-sqlite:sqlite-provider` (`02aec7fe6c`). Archiving makes the fork read-only and blocks upstream review pushes. |
| Design-doc port (`58d6f8c7`) | **Done** | [`sudo-secretspec#66`](https://github.com/frdminc/sudo-secretspec/pull/66) (`12dcfff396`, `2026-12-14`) merged `docs/design/sqlite-history-prior-art.md` (`4,168` bytes, blob `b05cafe895`). |
| Open issues carryover | **Staged** | `secretspec-sqlite` issues [`#1`](https://github.com/djbclark/secretspec-sqlite/issues/1) and [`#2`](https://github.com/djbclark/secretspec-sqlite/issues/2) remain `OPEN` (carried to open [`sudo-secretspec#15`](https://github.com/frdminc/sudo-secretspec/issues/15) and [`#16`](https://github.com/frdminc/sudo-secretspec/issues/16)). Zero open PRs on `secretspec-sqlite`. |
| Commit-reachability audit vs final `main` | **Needs Re-Check Before Archive** | The `2026-12-14` audit in `docs/05` compared `secretspec-sqlite@758579ad` against `sudo-secretspec@824604a09` (19 commits ahead / 844 behind; 5 patch-ID equivalents, 12 `Drop`, 1 upstream in `#487`, 1 ported via `#66`). On `2026-12-16T15:11:43Z`, `secretspec-sqlite` `main` advanced to **`b3b9fe7ae9e80a5ca08925d54dd9276996ab7f19`** (merging `upstream/main` `cachix/secretspec` `v0.22.0+`). Right before archiving, re-run the commit-reachability check against both final `main` (`b3b9fe7ae9` or newer) and `sqlite-provider` (`02aec7fe6c`). |

### 3.3 Pre-Archive Commit-Reachability Procedure (Required Gate)

Before setting `archived=true` on either repository, run from a local bare mirror or full clone with both remotes fetched (zero unpushed work):

```sh
# 1. Confirm source default branch tip matches the last audited SHA
git ls-remote <source-url> refs/heads/<default-branch>

# 2. Confirm exact ancestor reachability of the source tip inside the successor's archive ref
git fetch <successor-url> refs/heads/<archive-ref>
git merge-base --is-ancestor <source-tip-sha> FETCH_HEAD

# 3. For diverged branches, list every commit not reachable from successor main/archive ref
#    and confirm each has a recorded disposition (patch-ID match, upstream PR, port PR, or Drop)
git log --oneline <successor-ref>..<source-tip-sha>
```

---

## 4. Discrepancies Found Against Existing Docs & Issue Comments

Historical discrepancies are tracked here; some surrounding documents have since changed. This review adds documentation and index links, not policy changes, issue edits or runtime actions:

| Location | Stale / Inaccurate Claim | Verified Reality (`2026-12-20`) |
| --- | --- | --- |
| `AGENTS.md` / `docs/05` | Cites `tendcf#198` alongside `#179`/`#180` as REUSE lint prep | [`tendcf#198`](https://github.com/frdminc/tendcf/pull/198) (`010fcf0dd4`) is `append-ledger/v1` vendoring (`schema/fiefd-schemas.lock` + test, touching `REUSE.toml` only for vendored Apache-2.0 files). REUSE prep was `#179`/`#180`. |
| `docs/03`, `docs/05`, `site/index.html` | Claims no consumer has adopted `fiefd-schemas` | False for `tendcf` since `2026-12-13` (`tendcf#198`). Still true for `sudo-secretspec` and `ShizukuPlus`. |
| `docs/05` | Names `thedjchi/Shizuku#722` ("open, now conflicting") | Actual PR is [`thejaustin/ShizukuPlus#722`](https://github.com/thejaustin/ShizukuPlus/pull/722). Historical observation: open, mergeable but blocked. Public metadata on `2027-01-01` shows it remains open with merge conflicts; HOLD remains. |
| `docs/05` | `secretspec-sqlite` audit tip `758579ad` | `main` moved to `b3b9fe7ae9` (`2026-12-16`, upstream `v0.22.0+` merge). |
| `fiefd#2` body (`2026-12-07`) | Requires `secretspec-manifest.v1` and "narrowed `ci-offload`" | `secretspec-manifest.v1` dropped `2026-12-10` (upstream schema digest pin in Wave 3); `ci-offload` widened `2026-12-13`. |
| `fiefd#2` comment `7661699919` (`2026-12-12`) | Says `fiefd-schemas#1` added `46` golden vectors | Actual `v0.1.0` tree has **59** `append-ledger/v1` vectors (`6` valid + `53` invalid), **122** total across all three schemas. |
| `fiefd#2` comment `7664401720` (`2026-12-13`) | Calls `v0.1.0` a "Draft pre-release" | GitHub API reports `draft: false, prerelease: true` (published pre-release). |
| `fiefd#2` comment `7564965190` (`2026-12-09`) | Calls `nix-globalprotect` run `48398483156` a successful Pages publish | Workflow was `build-and-cache` and concluded **`failure`**; later runs `49655737393`–`50462987333` concluded **`success`**. |
| `fiefd-schemas@v0.1.0` READMEs | Cite `ShizukuPlus` `feat/tendcf-integration-20261129` (`33bd852`) | Active consolidation branch is `fleet` (`bc0eabe265`). |
| Prior Wave 1 snapshot (2026-12-19) | `aiuse` `v5.11.3`, `tendcf` `59aa374e` (queued CI), `djbclark-ade` `d23f7852` | Superseded `2026-12-20`: `aiuse` `v5.11.4` (+ formula), `tendcf` `4c193958` (all 3 checks `success`), `djbclark-ade` `fa50ea8d` (`#1651`, `#1653`, `#1710`, `#1725` merged). |
| `frdminc/fiefd#44` | Open PR reconciling Design A / U2 pilot status | Historical observation was open on `2026-12-19`; subsequently merged `2026-12-20T16:07:23Z` (`8a9841797e9ca93a3fb371437238e245ead4cc2b`). This does not itself prove runtime U2 gates passed. |

---

## 5. What Could Not Be Verified from Cloud

The following cannot be established from public GitHub API metadata and read-only cloud inspection alone:

1. **PyPI Trusted Publisher settings:** OIDC workflow trust configuration, environment rules, and maintainer access inside PyPI for `aiuse` (only the green GitHub Actions `publish` run `48199378096` and released tags through `v5.11.4` are publicly visible).
2. **Repository transfer readiness:** The public `djbclark/site-dann` repository is unarchived; the public [Wave 1 transfer hold record](https://github.com/frdminc/fiefd/issues/2#issuecomment-7569086416) is historical evidence only. Runtime readiness and any nonpublic configuration were not inspected.
3. **Org-transfer post-steps:** The public [transfer discussion](https://github.com/frdminc/fiefd/issues/2#issuecomment-7564533191) and [post-transfer checklist](https://github.com/frdminc/fiefd/issues/2#issuecomment-7569086416) identify further verification needs; current privileged settings and administration-only metadata were not inspected.
4. **Local & cross-platform build/test execution (UNRUN in this docs PR):**
   - `sudo-secretspec` `cargo test` baselines (`secretspec` `audit::tests`/`config_schemas`, `sudo-secretspec-cli` `audit::tests`/`audit`) and macOS runner reproducibility of `#67`/`#68`.
   - `ShizukuPlus` `api/` submodule initialization (`thejaustin/ShizukuPlus-API`), Gradle builds, Robolectric SDK 35 tests, and exact Android ART vs Robolectric `org.json.JSONObject` leniency behavior across parse vectors `001`–`010`.
   - Live `ci-offload` macOS + Linux runner matrix and `sudo-secretspec` `gsed`/`ggrep` behavior on stock macOS without Homebrew GNU tools.
   - `tendcf` `tests/schema/test_fiefd_schemas_append_ledger.py` execution locally (only the `master` CI `Check`/`Linux`/`Gitleaks` green conclusions were observed).
5. **Live device, signing, and runtime behaviors:** Physical Android API `≤29` vs `30+` report paths, `am start` + `T0` device-clock freshness enforcement, `r3670` → `r3480` upgrade/downgrade behavior, `clear_existing` runtime side effects for `tcp_mode`/`auto_disable_usb_debugging`/`legacy_pairing`/`update_mode`, and signing-key custody.
6. **External deploy-host reader & `secretspec-sqlite` per-commit re-audit:** Out-of-repo deploy-host `last-apply.json` freshness reader, and the full commit-by-commit patch-ID audit of `djbclark/secretspec-sqlite` `main` after the `2026-12-16` upstream `v0.22.0+` merge (`b3b9fe7ae9` vs earlier `758579ad`).
7. **Historical audit limits:** The lead-reported archive gates and individual commit dispositions summarized in public [`docs/05`](05-project-change-recommendations-and-migration.md) were not independently re-executed end-to-end. No archive, transfer, or migration is authorized.

---

## 6. References

- [`frdminc/fiefd#2`](https://github.com/frdminc/fiefd/issues/2) — Wave 1 tracking issue
- [`03-deduplication-and-shared-submodules.md`](03-deduplication-and-shared-submodules.md) — duplication audit, `handqa` rubric, `ci-offload` & `fiefd-schemas` blueprints
- [`04-host-native-config-management.md`](04-host-native-config-management.md) — host-native config management (VMs optional)
- [`05-project-change-recommendations-and-migration.md`](05-project-change-recommendations-and-migration.md) — Wave 0–5 roadmap & repo recommendations
- [`06-frontier-consults-and-open-questions.md`](06-frontier-consults-and-open-questions.md) — operator rulings (`MODIFY`, `fiefd-schemas`, consent, tagline, optional VMs)
- [`../REUSE.toml`](../REUSE.toml) — hub licensing metadata (`GPL-3.0-or-later` on `docs/**`)
- [`../.github/workflows/lint.yml`](../.github/workflows/lint.yml) — repo-hygiene, `reuse lint`, and `zizmor` CI checks
