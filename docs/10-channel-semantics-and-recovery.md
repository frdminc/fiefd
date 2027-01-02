# 10 — Channel Semantics, Post-Apply Recovery, & Topology Specimen

- **Scope:** `Refs #4` ([Wave 3: sparse profiles and Ring 3 topology/pins](https://github.com/frdminc/fiefd/issues/4)), `Refs #6` ([Product direction: Omarchy-for-the-fleet lifecycle](https://github.com/frdminc/fiefd/issues/6))
- **Status:** Draft decision & contract record — open design questions are explicitly marked **Open design question** or listed in [§4](#4-unresolved-channel--topology-design-decisions). **Does not ratify unmerged PR [`#44`](https://github.com/frdminc/fiefd/pull/44).**
- **As-of date:** `2026-12-20`
- **Grounding:** Every normative statement below traces to public rules on `frdminc/fiefd` `main`, linked public issues, or linked `frdminc/tendcf` `master` architecture documents. Neither `manifests/topology.toml` nor the `fiefd` CLI exists on `main` yet; no undocumented policy is ratified here.

---

## 1. Channel Behavior Matrix (`stable` / `RC` / `edge` / `dev`)

Per [`README.md`](../README.md), [`#4`](https://github.com/frdminc/fiefd/issues/4), and [`#6`](https://github.com/frdminc/fiefd/issues/6), `fiefd` declares desired packages, configuration, profiles, and signed releases; `tendcf` handles compilation, signing, validation, convergence, health checks, and consent; and Paseo supplies host/agent inventory and operational control. Four risk channels organize rollout from live local iteration to signed fleet pins:

| Dimension | `stable` | `RC` | `edge` | `dev` |
|---|---|---|---|---|
| **Intended audience** | General fleet / daily-use devices expecting opinionated, signed pins ([`#6`](https://github.com/frdminc/fiefd/issues/6): "stable/RC/edge/dev: signed pins"; [`README.md`](../README.md); [`site/index.html`](../site/index.html)). **Exact user cohort/role mapping:** *Open design question.* | Canary/validation hosts testing release candidates ahead of `stable` ([`#6`](https://github.com/frdminc/fiefd/issues/6): "canary validation"; [`README.md`](../README.md); [`site/index.html`](../site/index.html)). **Eligible host classes:** *Open design question.* | Operators and developers tracking latest approved development builds ([`#4`](https://github.com/frdminc/fiefd/issues/4): "latest approved development"; [`#6`](https://github.com/frdminc/fiefd/issues/6): "approved development"; [`README.md`](../README.md)). **Opt-in audience:** *Open design question.* | Contributors and local developers iterating against a live workspace checkout ([`#6`](https://github.com/frdminc/fiefd/issues/6): "live-checkout Developer Link Mode"; [`docs/04`](04-host-native-config-management.md) §3.1 item 3). **Restrictions on shared/multi-user hosts:** *Open design question.* |
| **Provenance** | Signed pins ([`#6`](https://github.com/frdminc/fiefd/issues/6); [`README.md`](../README.md)). Registry pins standalone repos via `manifests/topology.toml` + protected `fiefd-pin/<date>` reachable tags with consumer-verified 40-hex commit reachability ([`docs/01`](01-vision-and-git-topology.md) §4; [`docs/05`](05-project-change-recommendations-and-migration.md) §1.1 & Wave 3). Compiled Goal Files are TUF-signed (`tendcf` `D46(9d)`; [`docs/04`](04-host-native-config-management.md) §4). **Exact mapping from `stable` to release tag/branch (`fiefd-pin/<date>`, `vX.Y.Z`, or TUF target metadata):** *Open design question.* *(Today `manifests/topology.toml` does not exist on `main`, and `frdminc/fiefd-schemas` is pre-`v1.0.0` draft.)* | Release-candidate signed builds/pins ([`site/index.html`](../site/index.html): "release-candidate canaries"; [`#6`](https://github.com/frdminc/fiefd/issues/6)). Underlying `tendcf` pipeline requires Job A → Job B TUF-signed candidate bundles from approved PR trees (`tendcf` `D46(9c–d)`). **Exact `RC` tag scheme and whether `RC` pins live in `manifests/topology.toml` or a separate channel file:** *Open design question.* | Latest approved development commits/builds ([`#4`](https://github.com/frdminc/fiefd/issues/4); [`#6`](https://github.com/frdminc/fiefd/issues/6); [`site/index.html`](../site/index.html): "approved edge builds"). Same underlying `tendcf` rule: `site.lock` / trust root declares allowed `tendcf` repo and protected branch ref (`master` or release-branch set, `tendcf` `D46(9d)`). **Exact `edge` pin cadence and auto-advance vs manual pin bump:** *Open design question.* | Live workspace checkout symlinked directly into user-scope paths via Developer Link Mode ([`docs/04`](04-host-native-config-management.md) §3.1 item 3). Because `git pull` mutates files without a goal diff, provenance is **not** digest-bound to a signed release tree. **Whether `dev` may mix signed `stable` pins for non-dev capsules on the same host:** *Open design question.* |
| **Admission evidence** | Signed release pin + `tendcf-validate` signature and high-water-mark (HWM) check against the protected local baseline ([`docs/04`](04-host-native-config-management.md) §4; `tendcf` §9.8); `tendcf` `D46(9d)` "signed is what was reviewed". **Formal `RC` → `stable` promotion gate (burn-in duration, required fleet count, incident-free window, `doctor` clean count):** *Open design question.* *(For `fiefd-schemas`, v1 semantics freeze only at `v1.0.0`; [`docs/06`](06-frontier-consults-and-open-questions.md) §6 row 18.)* | Canary validation ([`#4`](https://github.com/frdminc/fiefd/issues/4); [`#6`](https://github.com/frdminc/fiefd/issues/6); [`README.md`](../README.md)). Precedent: Wave 4a Tart VM canary (`w1`–`w6` + reboot, [`#5`](https://github.com/frdminc/fiefd/issues/5#issuecomment-7831227503)) and non-weakening `V1`–`V4` checks ([`tendcf` master plan](https://github.com/frdminc/tendcf/blob/master/docs/architecture/master-implementation-plan-2026-12-10.md) §3.1 `L5`). **Exact required canary matrix per release (`macOS`, `Linux`, `Android`, physical vs VM) and `edge` → `RC` promotion rule:** *Open design question.* | Approved development ([`#4`](https://github.com/frdminc/fiefd/issues/4); [`#6`](https://github.com/frdminc/fiefd/issues/6)) — merged PRs on protected branches with required CI and review (`tendcf` Gate 1 / `D46(9d)`; `djbclark-ade` PR + adversarial review check noted on [`site/index.html`](../site/index.html)). **Whether `edge` requires a Tart VM pass before publishing to opted-in hosts, and whether `edge` accepts `fiefd-schemas` pre-`v1.0.0` drafts:** *Open design question.* | Explicit dev override (`coverage = "not-yet-migrated"`) labeled in every owner briefing ([`docs/04`](04-host-native-config-management.md) §3.1 item 3). Note: `tendcf` `U2` pilot rule `E2` refuses mutable live-checkout targets ([`tendcf` master plan](https://github.com/frdminc/tendcf/blob/master/docs/architecture/master-implementation-plan-2026-12-10.md) §3.1 `E2`). **Exact admission gate for enabling Developer Link Mode on a real workstation (vs VM):** *Open design question.* |
| **Developer Link Mode** | **Prohibited** by contract intent for enforcing mode (`coverage = "comprehensive"` requires compile-time rendered, digest-bound bytes; [`docs/04`](04-host-native-config-management.md) §3.1 item 3). **Never allowed for system-scope services.** **Explicit validator-enforced flag rejecting `dev_path` when channel is `stable`:** *Open design question* *(not yet defined as a channel field in the Goal File schema).* | **Prohibited** for system-scope services ([`docs/04`](04-host-native-config-management.md) §3.1 item 3); conflicts with canary byte-binding validation ([`#4`](https://github.com/frdminc/fiefd/issues/4); [`#6`](https://github.com/frdminc/fiefd/issues/6)). **Whether a single capsule may carry a `dev_path` override on an `RC` host:** *Open design question.* | **Never allowed for system-scope services** ([`docs/04`](04-host-native-config-management.md) §3.1 item 3). Every briefing must visibly label `not-yet-migrated` if used. **Whether `edge` allows user-scope Developer Link Mode at all or reserves it strictly for `dev`:** *Open design question.* | **Enabled (defining feature):** explicit dev override pointing user-scope symlinks at a live checkout ([`docs/04`](04-host-native-config-management.md) §3.1 item 3; [`#6`](https://github.com/frdminc/fiefd/issues/6)). Every briefing visibly labels the domain **`not-yet-migrated`**. **Never allowed for system-scope services.** Reconciliation with `E2` on `U2` hosts: *Open design question.* |
| **Recovery** | Uniform rule across signed channels: (1) **Pre-activation auto-revert** *only* inside a single uncommitted activation transaction before `doctor` passes and HWM advances ([`docs/04`](04-host-native-config-management.md) §4.2; `tendcf` `N5`). (2) **Post-apply rollback / teardown:** backward moves across `schema_version` are forbidden (`D46(9d)` roll-forward only); host snapshot restoration is forbidden ([`#6`](https://github.com/frdminc/fiefd/issues/6)). Undoing or removing requires a **new signed release** with **`state: "absent"` tombstones** and approval ([`tendcf` `architecture-DEFINITIVE-v3.md` §9.8](https://github.com/frdminc/tendcf/blob/master/docs/architecture/architecture-DEFINITIVE-v3.md#98-privileged-regions-removals-fetched-content); [`docs/04`](04-host-native-config-management.md) §4.2). | Same `tendcf` §9.8 / [`docs/04`](04-host-native-config-management.md) §4.2 / `D46(9d)` rules: uncommitted pre-activation auto-revert only; post-apply undo/removal requires a new signed tombstone release (no HWM rewind, no snapshot restore). **Whether failing `RC` automatically pauses `RC` → `stable` promotion and how fast an emergency hotfix pin advances:** *Open design question.* | Same `tendcf` §9.8 / [`docs/04`](04-host-native-config-management.md) §4.2 / `D46(9d)` rules apply to signed `edge` applies. **Whether an `edge` host can switch back to `stable` within the same `schema_version` (a privileged backward pin move per `D46(9d)`) or must roll forward only:** *Open design question.* | Unlinked/dirty checkout edits are **outside** digest-bound rollback (`git` checkout/revert manages the live directory; `tendcf` `doctor` reports drift on managed links without adopting it, `L1`). Signed removal of the `dev_path` entry itself still uses a signed release (`state: "absent"` or replacing with enforcing bytes). **Exact exit ceremony from `dev` back to `stable`:** *Open design question.* |
| **Consent & safeguards** | Public direction ([`docs/06`](06-frontier-consults-and-open-questions.md) §6 row 19, `2026-12-18`): the user decides everything, including an optional owner-enrolled AI `covered-signer` key (`Design A`, `tendcf` `E4`) with device-pinned default-on `SafeguardPolicy` halting destructive / `E9` / trust-boundary / blast-radius changes; governance and `R1`/`R7` always require owner authentication. *(Note: `U2a` currently authorizes strict per-change mode only until delegated host traces pass review.)* **Per-channel default (strict vs delegated on `stable`):** *Open design question.* | Same [`docs/06`](06-frontier-consults-and-open-questions.md) §6 row 19 / `tendcf` `E4` rules apply. **Whether `RC` forces stricter per-change owner review or mirrors `stable`:** *Open design question.* | Same [`docs/06`](06-frontier-consults-and-open-questions.md) §6 row 19 / `tendcf` `E4` rules apply. **Whether `edge` permits wider AI-delegated applies by default (given higher churn):** *Open design question.* | Same validator-held `E9` / `R1` / `R7` rules apply to signed capsule entries ([`docs/04`](04-host-native-config-management.md) §4.1); however, live files mutated by `git pull` bypass a goal diff ([`docs/04`](04-host-native-config-management.md) §3.1 item 3). **UX warning / re-consent cadence for `dev` hosts:** *Open design question.* |

### Common Cross-Channel Constraints

- **Virtual machines optional** ([`docs/06`](06-frontier-consults-and-open-questions.md) §6 row 21): host-native modules are the default on every channel; VMs may be supported optionally without being required (except `tendcf` Requirement R3, which forbids VMs on unrooted Android).
- **Package coverage honesty** ([`docs/04`](04-host-native-config-management.md) §3.1 item 5): until packages are cryptographically digest-pinned under DC-11, package domains (`brew`, `apt`, etc.) remain `not-yet-migrated` across all channels.
- **Standalone pinned core repos** ([`docs/06`](06-frontier-consults-and-open-questions.md) §6 row 17): `tendcf` and `djbclark-ade` remain standalone, independently writable repos pinned from `manifests/topology.toml` rather than imported into `projects/`.
- **Early-phase scope guardrail** ([`#6`](https://github.com/frdminc/fiefd/issues/6)): no MDM, plugin store, or broad dashboard ships before the State-1 canary.

---

## 2. Worked Post-Apply Recovery Example

**Scenario:** A user-scope ADE capsule release `rel2` — modifying a helper under `~/.local/bin/` and a symlink under `~/.claude/hooks/`, both on the validator-held `E9` privileged floor `HOME_PRIVILEGED_RELPATHS_FOLDED` (`tendcf` `tools/v11_contract.py:112-153`, with `.claude/hooks` at `:116` and `.local/bin` at `:126`, which places them in the `R1` carve-out; `PILOT_CAPSULE_SURFACE_RELPATHS_FOLDED = (".claude/hooks", ".claude/skills")` at `tools/v11_contract.py:1761` is solely the narrow pilot-allowlist surface exemption in `_pilot_floor_hit` / `_pilot_glob_floor_hit` at `:1770-1797` allowing entries strictly below those two directories to be allowlisted while they remain `E9`-privileged and `R1`-carved-out) — has **already been approved, applied, passed `doctor`, and committed** (`HWM = 2`, `approval_seq = 3`). Afterward, the operator decides to remove that capsule cleanly.

*(Grounded in [`tendcf` `architecture-DEFINITIVE-v3.md` §9.8](https://github.com/frdminc/tendcf/blob/master/docs/architecture/architecture-DEFINITIVE-v3.md#98-privileged-regions-removals-fetched-content), [`docs/04`](04-host-native-config-management.md) §4.2, [`tendcf` master plan](https://github.com/frdminc/tendcf/blob/master/docs/architecture/master-implementation-plan-2026-12-10.md) §3, and the Wave 4a Tart VM pattern demonstrated in `w3`/`w5`/`w6` of [`fiefd#5` run `20261218T052229Z-dabd`](https://github.com/frdminc/fiefd/issues/5#issuecomment-7831227503).)*

### Why Pre-Activation Auto-Revert Closes After Commit

Pre-activation auto-revert is permitted **only** inside a single uncommitted activation transaction *before* `doctor` passes and the baseline advances (for example, Wave 4a step `w3`'s interruption at the HWM-commit boundary with `rc 73`, which left `rel1` + `HWM = 1` intact, halted `doctor`/`apply-user` on `pending_actuation_unreconciled`, and cleared via `reconcile -> aborted` with the old approval unreplayable). Once `rel2` passes `doctor` and commits at `HWM = 2`, the pre-activation auto-revert window is closed.

### Forbidden Post-Apply Actions

- Rewinding the TUF high-water mark (`HWM 2 → 1`) or replaying `rel1`'s previous approval record (rejected by `stale_approval_seq` / `unknown_or_consumed_nonce`).
- Restoring a host APFS or filesystem snapshot to roll back `state_dir` or the capsule ([`#6`](https://github.com/frdminc/fiefd/issues/6); also trips `store_missing_rollback` / stale-witness checks under `N4`).
- Rolling backward across a `schema_version` bump (`tendcf` `D46(9d)` roll-forward only).
- **Bare entry deletion** in the Goal File: removing an entry without a tombstone compiles as *"stops being managed; the thing REMAINS"*, **not** deletion from disk ([`tendcf` §9.8](https://github.com/frdminc/tendcf/blob/master/docs/architecture/architecture-DEFINITIVE-v3.md#98-privileged-regions-removals-fetched-content)).

### Legal Roll-Forward Path: Signed `state: "absent"` Tombstone Release (`rel3`)

1. **Author & compile `rel3` (monotonic version):** Retain the managed entries in the Goal File as a replace hunk transitioning `state: "present"` → `state: "absent"` ([`tendcf` §9.8](https://github.com/frdminc/tendcf/blob/master/docs/architecture/architecture-DEFINITIVE-v3.md#98-privileged-regions-removals-fetched-content)). `tendcf compile` emits a canonical RFC 8785 Goal File whose negative promises derive from the **file**, not the diff — remaining idempotent, crash-safe, and safe under stale catch-up.
2. **Sign `rel3`:** Job B / the release signer signs `rel3` at a monotonically higher release version (`HWM 2 → 3`).
3. **Validate & display complete briefing:** `tendcf-validate` verifies the release signature, HWM, and `pilot_allowlist`, and renders a **non-truncated** briefing bound to `briefing_sha256` explicitly distinguishing *"will be removed"* (`state: "absent"`) from *"stops being managed; remains"*.
4. **Obtain `R1` owner consent (`approval_seq = 4`):** Because both `.local/bin` and `.claude/hooks/*` fall inside the validator-held `HOME_PRIVILEGED_RELPATHS_FOLDED` `R1` carve-out (`tendcf` `tools/v11_contract.py:112-153`), `tools/approval_enforce.py` enforces the `R1` carve-out (`check_standing_carve_out` → `v11_contract.is_v11_r1_carved_out`) independently of and **ahead of** `SafeguardPolicy` evaluation (`v11_contract.evaluate_safeguards`, invoked from `tools/tendcf_validate.py`, including inside the canonical `pre_commit_gate`). Even in Design A delegated mode, this removal **always requires direct owner consent** (Touch ID once `N3` lands; ephemeral host key in Wave 4a VM step `w5`).
5. **Apply & verify:** `tendcf-validate` stages and re-verifies bytes; `apply-user` removes the helper and both managed links while leaving unmanaged neighbor files byte-identical; `managed-links.tsv` drops to `0` active rows; the tombstone remains in the Goal File so future drift or stale catch-up keeps absence enforced.
6. **Health & reboot persistence:** Read-only `doctor` returns `rc=0`, `halt_status=None` (`HWM = 3`), and the removed state plus untouched neighbors persist across reboot (as observed in Wave 4a step `w6`).

---

## 3. Fictional `manifests/topology.toml` Specimen

> **Fictional specimen — NOT a live `frdminc/fiefd` manifest.** No `manifests/topology.toml`, pins, or tags exist on `main` yet. All hostnames use RFC 2606 `.invalid` domains and placeholder 40-hex commit SHAs (`1111…`, `2222…`, `3333…`) so the specimen cannot resolve to live repositories or be mistaken for active pins. Production manifests use canonical HTTPS URLs (`https://github.com/frdminc/<repo>.git`) per [`AGENTS.md`](../AGENTS.md).

```toml
# Fictional specimen — NOT a live frdminc/fiefd manifest.
# Illustrates the three registry entry classes described in docs/01 §4 and docs/06 §6 rows 17–18.
# URLs use RFC 2606 .invalid hostnames so they cannot resolve to live repositories.
schema_version = 1

[[repos]]
id = "example-control"
class = "standalone_first_party"
source_url = "https://example.invalid/example-org/example-control.git"
checkout_dir = "../example-control"
license = "GPL-3.0-or-later"
base_branch = "main"
pin_ref = "refs/tags/fiefd-pin/2026-01-15"
pin_commit = "1111111111111111111111111111111111111111"
pin_policy = "protected_tag"
channel = "stable"
no_gitlink = true

[[repos]]
id = "example-vendor-fork"
class = "patched_fork"
source_url = "https://example.invalid/example-org/example-vendor-fork.git"
upstream_url = "https://example.invalid/upstream-example/vendor-tool.git"
checkout_dir = "../example-vendor-fork"
license = "Apache-2.0"
base_branch = "vendor-main"
fork_policy = "rebased_patch_stack"
pin_ref = "refs/tags/fiefd-pin/2026-01-15"
pin_commit = "2222222222222222222222222222222222222222"
pin_policy = "protected_tag"
channel = "rc"
no_gitlink = true

[[repos]]
id = "example-schemas"
class = "wire_schema_source"
source_url = "https://example.invalid/example-org/example-schemas.git"
checkout_dir = "../example-schemas"
license = "Apache-2.0"
base_branch = "main"
pin_ref = "refs/tags/v1.0.0"
pin_commit = "3333333333333333333333333333333333333333"
pin_policy = "semver_protected_tag"
channel = "stable"
consumption = "vendored_lock"
lock_file = "example-schemas.lock"
schema_id_prefix = "https://example.invalid/schemas/"
remote_retrieval = "disabled"
no_gitlink = true
```

*Syntax check:* This exact block parses cleanly as TOML 1.0 using Python 3.12 stdlib `tomllib`, with three unique `id` and `checkout_dir` entries, lowercase 40-hex `pin_commit` values, HTTPS URLs, and `no_gitlink = true`.

### 3.1 `source` Field Notes

- **`id`:** Stable unique identifier for cross-referencing from CLI tooling, CI checks, and sparse profiles.
- **`class`:** Distinguishes the three Git-backed registry roles:
  - `standalone_first_party`: independently writable first-party sibling repos (`tendcf`, `djbclark-ade` pattern; ruled `MODIFY` in [`docs/06`](06-frontier-consults-and-open-questions.md) §6 row 17).
  - `patched_fork`: Ring 3 third-party forks rebased against upstream (`sudo-secretspec`, `ShizukuPlus`, `paseo`, `core`, `libntech` pattern; [`docs/01`](01-vision-and-git-topology.md) §4).
  - `wire_schema_source`: Apache-2.0 wire-schema source repo (`frdminc/fiefd-schemas` pattern; [`docs/06`](06-frontier-consults-and-open-questions.md) §6 row 18).
- **`source_url`:** Canonical HTTPS clone URL (matching the [`AGENTS.md`](../AGENTS.md) rule requiring canonical `https://` URLs and base-branch URL allowlist verification).
- **`upstream_url`:** Required on `patched_fork` entries to document the upstream origin from which patches are rebased.
- **`checkout_dir`:** Sibling checkout path relative to the `fiefd` hub (never under `vendor/` as a gitlink).
- **`no_gitlink`:** Explicitly `true` for all registry entries so linked worktrees never trigger Git's `git-worktree` submodule hazards ([`docs/01`](01-vision-and-git-topology.md) §4).

### 3.2 `pin` Field Notes

- **`base_branch`:** Non-force-pushed base branch against which `git merge-base --is-ancestor PIN BASE` reachability checks run in CI.
- **`pin_ref`:**
  - `refs/tags/fiefd-pin/<date>` for standalone first-party repos and patched forks ([`docs/01`](01-vision-and-git-topology.md) §4).
  - `refs/tags/vX.Y.Z` protected SemVer tag for `wire_schema_source` ([`docs/06`](06-frontier-consults-and-open-questions.md) §6 row 18).
- **`pin_commit`:** Exact 40-hex lowercase commit SHA. Because GitHub tag rulesets are admin-bypassable and release `SHA256SUMS` files are unsigned ([`docs/06`](06-frontier-consults-and-open-questions.md) §6 row 18), consumers and CI trust the pinned 40-hex SHA (plus per-file SHA-256 in consumer lock files for schemas), not a movable ref alone.
- **`pin_policy`:** Declares the expected tag-protection class (`protected_tag` vs `semver_protected_tag`).

### 3.3 `provenance` Field Notes

- **`license`:** SPDX expression recording the repo's license boundary (`GPL-3.0-or-later`, `Apache-2.0`, `MIT`, etc.) so cross-repo code and schema reuse respects REUSE/SPDX isolation ([`AGENTS.md`](../AGENTS.md); [`docs/06`](06-frontier-consults-and-open-questions.md) §6 row 18).
- **`fork_policy`:** On `patched_fork` entries, records how patches track upstream (e.g., `rebased_patch_stack`), explaining why naive gitlinks break after force-pushes or rebases ([`docs/01`](01-vision-and-git-topology.md) §4).
- **`consumption`, `lock_file`, `schema_id_prefix`, `remote_retrieval`:** On `wire_schema_source` entries, encodes the [`docs/06`](06-frontier-consults-and-open-questions.md) §6 row 18 rule: consumers vendor schema files plus a lock file (`tag`, 40-hex commit, per-file SHA-256), treat `$id` as a non-retrieval identifier, and disable remote retrieval so unresolved `$id`/`$ref` fails closed.
- **Non-Git HTTPS artifacts:** [`docs/01`](01-vision-and-git-topology.md) §4 and [`docs/06`](06-frontier-consults-and-open-questions.md) §6 row 18 also require recording an unversioned upstream HTTPS schema (the `secretspec` JSON schema) as a vendored copy pinned by SHA-256 digest rather than a Git commit. That requires a distinct artifact entry format (see [§4 item 15](#4-unresolved-channel--topology-design-decisions)).

### 3.4 `channel` Field Notes

The specimen uses lowercase channel strings (`stable`, `rc`, `edge`, `dev`); prose headers elsewhere in this document use `RC` for display consistency with [`#4`](https://github.com/frdminc/fiefd/issues/4) and [`#6`](https://github.com/frdminc/fiefd/issues/6). Exact schema-enforced casing and representation are open design choices ([§4 item 1](#4-unresolved-channel--topology-design-decisions)).

| Specimen value | Meaning per public plan | Pin / source expectation |
|---|---|---|
| `stable` | Production / default fleet pin | Signed/protected `fiefd-pin/<date>` (or SemVer `vX.Y.Z` for schemas) reachable on the non-force-pushed base branch |
| `rc` | Canary validation candidate | Protected candidate pin undergoing pre-promotion canary validation (e.g., Wave 4a/4b) |
| `edge` | Latest approved development | Approved commit/tag ahead of `RC`/`stable` (still pinned and auditable, not arbitrary unreviewed `HEAD`) |
| `dev` | Developer Link Mode | Local live sibling checkout override on disk; must not be committed as a production or release pin |

### 3.5 `REUSE.toml` Coverage Note for Future `manifests/`

Root [`REUSE.toml`](../REUSE.toml) covers only `path = ["*", ".github/**", "docs/**", "site/**"]` (where `*` does not cross `/`). Consequently, when Wave 3 introduces `manifests/topology.toml` or `manifests/profiles/*.toml`, CI `reuse lint` will **fail closed** until the new files carry SPDX headers, a nested `manifests/REUSE.toml`, or an explicit root `REUSE.toml` entry — ensuring new top-level directories never silently inherit `GPL-3.0-or-later`.

---

## 4. Unresolved Channel & Topology Design Decisions

These combined, deduplicated decisions remain open for operator ruling before finalizing channel behavior or authoring the real `manifests/topology.toml`:

1. **Channel schema, registry representation, & casing:** Where the selected channel (`stable`/`RC`/`edge`/`dev`, and lowercase vs uppercase canonicalization) is stored — per-host in `tendcf` private site config, per-profile in `manifests/profiles/*.toml`, or in `manifests/topology.toml` (single `channel` field per repo vs per-channel pin maps vs separate channel overlay manifests) — whether `fiefd` CLI flags override it, and where local `dev` overrides live (e.g., XDG config or gitignored file) so tracked `topology.toml` never drifts.
2. **Tag/ref mapping per channel:** Exact naming convention mapping `stable`, `RC`, and `edge` onto `fiefd-pin/<date>`, `vX.Y.Z`, or TUF target metadata.
3. **Promotion gates (`edge` → `RC` → `stable`):** Burn-in duration, minimum canary host count and OS matrix (`macOS`, `Linux`, `Android`), whether VM-only canaries suffice or physical hosts are required, and who signs promotions.
4. **Channel switching & same-`schema_version` downgrade policy:** Under `D46(9d)`, backward moves across `schema_version` are forbidden while backward moves *within* one `schema_version` are privileged — define UX and ceremony rules for moving `edge` → `stable` or `RC` → `stable` (and how to handle the gap until `stable` catches up to a newer `schema_version`).
5. **Emergency hotfix / halt-promotion path:** Whether an `RC` failure automatically freezes `stable` promotion and how security fixes fast-track through `RC`.
6. **Per-channel `dev_path` / Developer Link Mode enforcement:** Whether `tendcf-validate` / `fiefd` enforces a hard technical block on Developer Link Mode in `stable`, `RC`, and `edge` (not just briefing labels), and reconciling `dev` live-checkout overrides with `tendcf` `U2` pilot rule `E2` (which refuses mutable live-checkout targets).
7. **Mixed-channel hosts:** Whether a single host may run `stable` for core capsules (`tendcf`, read-only external `sudo-secretspec` `requires`) while running `dev` or `edge` for one user-scope leaf capsule.
8. **Per-channel consent defaults ([`docs/06`](06-frontier-consults-and-open-questions.md) §6 row 19):** Whether `stable`, `RC`, `edge`, and `dev` share identical default-on `SafeguardPolicy` categories or differ (e.g., strict owner-per-change default on `stable` vs delegated on `edge`), and what `doctor` displays when categories are opted out.
9. **Draft schema exposure (`frdminc/fiefd-schemas`):** Whether `edge`/`RC` may consume pre-`v1.0.0` draft schemas while `stable` requires `v1.0.0+`.
10. **First-time backup guidance ([`#41`](https://github.com/frdminc/fiefd/issues/41)):** How channel enrollment interacts with pre-configuration backup onboarding on a newly enrolled device (`#41` is open).
11. **Tombstone GC policy:** [`tendcf` §9.8](https://github.com/frdminc/tendcf/blob/master/docs/architecture/architecture-DEFINITIVE-v3.md#98-privileged-regions-removals-fetched-content) treats tombstone garbage collection as a policy note rather than a v1 feature — define when old `state: "absent"` tombstones may safely be dropped on `stable` without silently reviving removed items or losing absence enforcement.
12. **Public `fiefd` CLI UX & Omarchy parity:** Concrete commands (`fiefd channel`, `fiefd doctor`, `fiefd rollback`, `fiefd down`) and how `fiefd` surfaces `tendcf`'s 5-value `doctor` halt enum.
13. **TOML structure & schema validation:** `[[repos]]` array of tables vs `[repos.<id>]` keyed tables; flat keys vs nested `[repos.source]` / `[repos.pin]` sub-tables; integer vs SemVer `schema_version`; and whether CI validates `manifests/topology.toml` against a JSON Schema.
14. **Cryptographic signing of `fiefd-pin/<date>` tags:** Because tag rulesets are admin-bypassable and `SHA256SUMS` files are unsigned ([`docs/06`](06-frontier-consults-and-open-questions.md) §6 row 18), specify the tag/commit signature mechanism (SSH `allowed_signers`, Sigstore/cosign, or GPG), required signer identity, and offline CI verification.
15. **Non-Git HTTPS artifact representation:** How to encode unversioned upstream artifacts pinned by SHA-256 digest (e.g., `secretspec.schema.json`) — a separate `[[artifacts]]` table vs a tagged entry in a unified array — plus refresh workflow cadence.
16. **Sibling checkout path convention:** Whether `checkout_dir` is relative to `fiefd` (`../<repo>`), resolved via workspace-root configuration or an environment variable, or derived from `id` — and how collision checks handle case-insensitive filesystems (macOS APFS).
17. **`fiefd-pin/<date>` naming, dormant-fork pruning, & retention:** Date format (UTC `YYYY-MM-DD` vs timestamp), same-day tie-breaker (`YYYY-MM-DD.2` vs `-HHMM`), explicit dormant-fork classification criteria required by [`#4`](https://github.com/frdminc/fiefd/issues/4), and when old `fiefd-pin/*` tags may be retired (never while referenced by an active release or canary).
18. **Base-branch reachability target & CI history depth:** Which ref is authoritative per fork (`main` vs `vendor-main` vs default branch), how CI fetches `origin` without `fetch-depth: 1` breaking ancestry proofs, and how force-pushed branches interact with non-force-pushed pin refs.
19. **URL allowlist authority:** Where the CI URL allowlist lives (`CODEOWNERS`-protected standalone file vs embedded in a workflow) and whether entries must match exact repo URLs or an owner prefix.
20. **Sparse-profile coupling:** Schema of `manifests/profiles/*.toml` and whether profiles reference `topology.toml` entry `id`s (for sibling checkouts) alongside hub cone paths (`docs/`, `site/`, `packages/fief-paseo-runtime/`).
21. **`REUSE.toml` strategy for `manifests/`:** Whether `manifests/` uses inline SPDX headers, a nested `manifests/REUSE.toml`, or an explicit entry in root [`REUSE.toml`](../REUSE.toml) (see [§3.5](#35-reusetoml-coverage-note-for-future-manifests)).
