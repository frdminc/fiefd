# 07 — Backup-First Per-Device Onboarding Specification

> **Status:** Design specification for [`frdminc/fiefd#41`](https://github.com/frdminc/fiefd/issues/41) (2026-12-20). `frdminc/fiefd` currently holds architecture and planning documents only; no runtime `fiefd` CLI or onboarding UI exists yet. **Sections 1–6** define normative requirements and acceptance criteria. **Section 7** records open questions separately from settled requirements.
>
> **Alignment with settled rulings ([`06`](06-frontier-consults-and-open-questions.md) §6):** `fiefd` (**Freedom Included: Effortless, Flexible Devices**) supports host-native configuration by default with virtual machines optional (never claim "no VMs" or "VM-less"; row 21), uses configurable check-in safeguards for ongoing changes under an owner-enrolled AI `covered-signer` design with an owner-only governance floor (row 19), and provides built-in Undo for managed configuration (never "undo anything"; row 20).

---

## 1. Purpose, Scope & Relationship to the `fiefd` / `tendcf` Safety Model

This document specifies **backup-first onboarding**: before `fiefd` performs its first actuating configuration apply on any newly enrolled device, the device owner must either configure a backup for that device, confirm an existing usable backup for that device (with restore-verification guidance), or explicitly continue without a backup after seeing a risk-calibrated warning tied to both the `fiefd` release maturity tier and the device's platform support tier.

### 1.1 Why Device Backup Is Distinct from Built-In Undo / Rollback

Built-in Undo in `fiefd` / `tendcf` protects **managed configuration state**, not the whole device. Users must never be led to assume that `tendcf` rollback replaces device backups:

| Recovery Mechanism | What It Covers | What It Does **Not** Cover |
|---|---|---|
| **`tendcf` pre-activation auto-revert** ([`04`](04-host-native-config-management.md) §4.2) | Single uncommitted activation transaction that fails before read-only `doctor` passes. | Post-activation failures, user files, mutable app databases, or disk/OS failure. |
| **Post-apply signed rollback / `down`** ([`04`](04-host-native-config-management.md) §4.2) | Managed `tendcf` artifacts via a new signed release (with `state: "absent"` tombstones for removals; no backward crossing of `schema_version`). | Unmanaged personal documents, unpushed git repos, browser/mail stores, credential vaults, OS corruption, theft/loss, or unexpected side effects outside declared entries. |
| **Device backup & verified restore (this spec)** | User data, local-only repos, mutable application data, configs, and recovery material stored outside the primary disk/failure domain. | Replacing `tendcf`'s compile-time conflict proofs, signed consent checks, or declarative rollback discipline. |

### 1.2 Owner-Authenticated Governance Floor

Consistent with the owner-only governance floor in [`06`](06-frontier-consults-and-open-questions.md) §6 row 19 and the `ade-approval-window` auto-approval exclusion ([`04`](04-host-native-config-management.md) §4.1; [`05`](05-project-change-recommendations-and-migration.md) §0):

- Completing, confirming, or skipping backup-first onboarding is strictly an **owner-authenticated action**.
- An AI `covered-signer` key, automated wrapper, `--yes` flag, or approval-window helper **MUST NOT** complete Path A, attest Path B, or skip onboarding on the user's behalf.
- Ongoing configuration check-in preferences (row 19) never bypass this per-device first-apply gate.

### 1.3 Non-Goals & Secret Hygiene

- `fiefd` does **not** invent a custom backup storage format, encryption algorithm, or hosted cloud backup service in this spec.
- `fiefd` does **not** collect, store, or transmit backup payloads, file listings, encryption passphrases, recovery keys, or cloud credentials in `frdminc/fiefd`, `tendcf` Goal Files, or onboarding receipts. Credentials remain symbolically managed outside `fief` capsule teardown (e.g., via `sudo-secretspec`; [`04`](04-host-native-config-management.md) §3.1).
- Public documentation and exported receipts never include personal home-directory paths with usernames, hostnames, hardware serials, MAC addresses, or private site inventories ([`../AGENTS.md`](../AGENTS.md)).

---

## 2. Per-Device Enforcement & State Model

### 2.1 Hard Gate Before First Actuating Apply

Backup-first onboarding **MUST** run and reach a terminal satisfied state (§2.3) **before the first actuating configuration apply** (`apply` / live convergence at user scope or system scope) on **every newly enrolled device**, **even if the same owner has already completed backup-first onboarding on another device in the fleet**.

- **Blocked while unsatisfied (`uninitialized`, `in_progress`, or `invalidated`):**
  - First live user-scope apply (including Phase 1 `U2` daily-driver activation; [`04`](04-host-native-config-management.md) §5).
  - First live system-scope apply (`cf-execd` / root scope).
  - First capsule enablement or migration that writes managed files, symlinks, or service units onto the live device.
- **Permitted before completion (non-actuating read-only operations):**
  - Release verification (`verify`) and dry-run previews (`apply --dry-run` using an isolated scratch `--state-dir` when zero live state writes are required, matching [`04`](04-host-native-config-management.md) §5 `U0`).
  - Read-only status inspection (`doctor`, version/tier inspection, and reviewing proposed changes).
  - Backup-setup guidance itself.

*Note on disposable VMs / CI canaries:* This specification does not silently exempt enrolled VMs. Whether ephemeral test VMs (such as Phase 1 `U1` Tart canaries; [`05`](05-project-change-recommendations-and-migration.md) §2) satisfy Path B via a verified VM snapshot or use an explicit separate disposition is tracked in §7 Q1.

### 2.2 Fleet-Level User State vs. Per-Device Onboarding State

Implementation **MUST** separate fleet-level preferences from per-device onboarding completion state so a completion flag can never leak from one device to another:

| Attribute | Fleet-Level User State (`fleet_user_state`) | Per-Device Onboarding State (`device_onboarding_state`) |
|---|---|---|
| **Scope** | Shared across an owner's fleet / account. | Strictly bound to **one** `(device_id, enrollment_id)` pair. |
| **May store** | Preferred backup tool suggestions (non-secret symbolic name), prompt verbosity, general documentation links read, default check-in policy preferences. | Onboarding status, current enrollment epoch, device-binding digest, latest satisfying receipt ID, append-only receipt history for that device. |
| **MUST NOT store** | Any global `backup_onboarding_completed`, `skip_backup_for_all_devices`, or reusable skip receipt. | Secret values, passphrases, backup target credentials, file lists, raw serial numbers, or another device's receipts. |
| **Synced across devices?** | May sync via fleet profile / preferences. | **MUST NOT** sync via dotfiles, `djbclark-ade`, cloud-synced `$HOME`, or `tendcf` Goal Files. Stored strictly in device-local protected state. |

Illustrative conceptual shapes (non-frozen; schema home is tracked in §7 Q2):

```json
{
  "fleet_user_state": {
    "preferred_backup_tools": ["restic", "time-machine"],
    "show_restore_commands": true
  }
}
```

```json
{
  "device_onboarding_state": {
    "schema_version": "backup-onboarding-state/v1",
    "device_id": "dev_01JXYZ8K9M2N3P4Q5R6S7T8U9V",
    "enrollment_id": "enr_01JXYZ9A0B1C2D3E4F5G6H7J8K",
    "device_binding_ref": "sha256:<opaque-device-local-binding-digest>",
    "status": "uninitialized",
    "active_receipt_id": null,
    "receipts": []
  }
}
```

### 2.3 State Machine & Fail-Closed Lifecycle

```mermaid
stateDiagram-v2
    [*] --> uninitialized: New enrollment epoch
    uninitialized --> in_progress: Owner starts onboarding
    in_progress --> uninitialized: Cancel / Escape / EOF / timeout
    in_progress --> satisfied_configured: Path A complete + receipt written
    in_progress --> satisfied_confirmed_existing: Path B complete + receipt written
    in_progress --> satisfied_skipped_after_warning: Explicit skip + receipt written
    satisfied_configured --> invalidated: Wipe / re-enroll / clone / reset / lost target
    satisfied_confirmed_existing --> invalidated: Wipe / re-enroll / clone / reset / lost target
    satisfied_skipped_after_warning --> invalidated: Wipe / re-enroll / clone / reset
    satisfied_skipped_after_warning --> in_progress: Owner revisits setup to add backup
    invalidated --> in_progress: Owner re-runs onboarding
```

| State | First / Next Actuating Apply | `doctor` Indicator | Permitted Transitions |
|---|---|---|---|
| `uninitialized` | **Blocked** (`needs-owner`) | Backup onboarding not completed for this device | `in_progress` |
| `in_progress` | **Blocked** (`needs-owner`) | Backup onboarding in progress | `uninitialized`, `satisfied_configured`, `satisfied_confirmed_existing`, `satisfied_skipped_after_warning` |
| `satisfied_configured` | **Allowed** | Backup configured (shows last verification level/date) | `invalidated`, `in_progress` (voluntary update) |
| `satisfied_confirmed_existing` | **Allowed** | Existing backup confirmed (shows last verification level/date) | `invalidated`, `in_progress` (voluntary update) |
| `satisfied_skipped_after_warning` | **Allowed** | **Persistent warning:** `backup-onboarding: skipped_after_warning` (tier + warning version shown) | `in_progress` (upgrade to Path A/B), `invalidated` |
| `invalidated` | **Blocked** (`needs-owner`) | Backup onboarding invalidated (reason code recorded) | `in_progress` |

**Fail-closed invariant:** If `device_onboarding_state` is missing, unreadable, corrupted, fails schema validation, lacks a matching `active_receipt_id`, or has a mismatched `device_id` / `enrollment_id` / `device_binding_ref`, the validator **MUST** treat the device as `uninitialized` or `invalidated` and **block actuating apply** (consistent with [`../AGENTS.md`](../AGENTS.md) "fail closed").

### 2.4 Re-Enrollment, Wipe, Clone, Migration & Edge Cases

| Scenario | Required Behavior |
|---|---|
| **Second device enrolled by same user** | Fleet preferences may pre-populate tool hints, but the second device gets a fresh `device_id` and `enrollment_id` starting at `uninitialized`. First actuating apply is blocked until completed on the second device. |
| **Clean OS wipe or reinstall** | Local non-synced state is absent and/or a new `enrollment_id` is issued. Treated as a fresh enrollment epoch; prior receipts (if archived centrally or offline) do **not** satisfy the new epoch. |
| **Revoke and re-enroll same hardware** | Re-enrollment **MUST** mint a new `enrollment_id`. Prior receipts remain historical audit entries (never deleted silently) and **do not** carry over to satisfy the new epoch. |
| **Disk clone, VM clone, or machine migration** | Even if `device_onboarding_state` is inadvertently copied onto a new disk or host, the device-binding check (`device_id` + `enrollment_id` + machine-local binding digest; §7 Q4) detects the mismatch, transitions status to `invalidated`, and blocks apply until re-completed for the new device. |
| **Backup destination removed or user resets onboarding** | Explicit user reset transitions state to `invalidated` (actuating apply blocked until re-completed). Loss/unreachability of a previously verified destination detected by read-only `doctor` surfaces a clear warning; whether staleness alone blocks future applies is tracked in §7 Q3. |
| **Receipt write fails (disk full, read-only dir, permission error)** | Fail closed: do **not** advance status to any `satisfied_*` state and do **not** proceed to actuating apply. Surface an actionable error. |
| **Upgrading from `skipped_after_warning` to Path A or Path B** | User revisits onboarding, completes Path A or Path B, and appends a new receipt (`configured` or `confirmed_existing`). Historical skip receipt remains in `receipts[]` for audit continuity; `active_receipt_id` advances to the new receipt and `doctor` clears the persistent skip warning. |

---

## 3. Two Completion Paths & Restore-Verification Guidance

Both completion paths apply to **the specific device being enrolled** and **MUST** present concrete restore-verification guidance before allowing completion. A backup tool reporting exit code `0`, an "enabled" toggle, or a cloud-sync client reporting "up to date" is **not** evidence that important data can be restored.

### 3.1 Path A — Guided Backup Setup for This Device (`configured`)

1. **Identify critical data on this device:** Guide the owner to list what matters outside `fiefd`-managed declarations — documents and project folders, local-only git repositories and unpushed branches, mutable application databases/profiles (browsers, mail, notes, local AI/agent histories), local configuration files, and credential recovery material (kept encrypted off-device).
2. **Choose a backup mechanism suited to the platform** (non-exhaustive examples; `fiefd` does not lock users into one vendor):

   | Platform | Representative Backup Options | Important Caveat to Show the User |
   |---|---|---|
   | **macOS** | Time Machine to a separate encrypted external/network disk; encrypted `restic`, `borg`, or `kopia` to off-device storage. | Local APFS snapshots on the boot disk do not survive SSD failure or theft. Cloud *sync* (e.g., iCloud Drive, Dropbox) propagates deletions and corruption and is not a standalone backup. |
   | **Linux** (Debian/Ubuntu/Fedora/NixOS/Arch/Omarchy) | Encrypted `restic`, `borg`, or `kopia` to off-device storage (optionally paired with Btrfs/ZFS snapshots). | Same-disk Btrfs/ZFS snapshots do not protect against drive failure, loss, or same-UID overwrite if unpinned. |
   | **Windows** *(planned)* | Encrypted `restic`/`kopia`, File History / Windows Backup, plus `wsl --export` for WSL2 environments if used. | Sync folders and restore points do not cover arbitrary WSL2 filesystems or local developer trees without explicit inclusion. |
   | **Android / Termux** *(planned)* | OS-level encrypted backup **plus** `termux-backup` tarball copied *off* the phone and explicit export of app-private data / keys. | Unrooted Android restricts full app-data backups; an archive left only on internal phone storage is lost with the phone. |

3. **Separate failure domain & off-device recovery key:** Confirm at least one backup copy lives off the primary boot disk (external drive, NAS, or remote repository) and that the decryption passphrase / recovery key is stored **independently of this device** (e.g., password manager accessible from another device or printed recovery sheet) — never inside `fiefd` or `tendcf` configs.
4. **Run the initial backup:** Wait for the first backup job to finish. Record tool category/symbolic note only — no credentials or personal paths.
5. **Run the restore-verification check (§3.3):** Walk the owner through listing a snapshot, performing an isolated test restore of representative files, and verifying integrity/checksums.
6. **Persist receipt:** Record `choice: "configured"` with the restore-verification level and outcome (§5.3).

### 3.2 Path B — Confirm Existing Usable Backup for This Device (`confirmed_existing`)

Path B lets owners with an existing backup for **this exact device** avoid redundant setup, without accepting vague assertions ("I back up my other machine" is rejected):

1. **Device match:** Explicitly confirm the backup covers *this* device (`device_id` label shown), not another device in the fleet.
2. **Failure-domain separation:** Confirm whether a copy exists off the primary boot disk (if single-disk only, clearly warn that drive failure/loss is uncovered and offer Path A or explicit Skip).
3. **Scope coverage:** Confirm critical data categories (documents, local repos/unpushed work, mutable app data, configs) are included and not excluded by ignore rules or unhydrated cloud-sync placeholders.
4. **Recency & independent decryption access:** Confirm a recent snapshot exists (date/recency attested) and that if this device stopped booting today, the encryption passphrase / recovery key could be retrieved from *outside* this device.
5. **Restore verification (§3.3):** Complete the restore-verification walkthrough now, or attest to a recent prior restore test and select the verification level performed.

If **any** item fails (for example, no off-device recovery key, backup excludes key directories, or snapshot is missing/stale), Path B **MUST** route the user cleanly to **Path A** (fix/configure backup) or to the **explicit Skip flow** (§4–§5) — never silently record `confirmed_existing`.

### 3.3 Mandatory Restore-Verification Guidance (Both Paths A & B)

Why "job exited `0`" is insufficient (shown concisely in onboarding UX):
- Silent exclusion rules or wrong working directory can produce an empty or incomplete snapshot with exit code `0`.
- Cloud-sync placeholder stubs or broken symlinks can back up metadata instead of actual file bytes.
- Corrupt repository indexes/packs or missing off-device decryption keys only surface when you actually try to restore.
- Restoring directly over live files during a test risks clobbering newer work.

**Three-Step Minimum Restore-Verification Protocol:**

1. **List snapshots and inspect contents:** Verify a snapshot from *this device* with an expected recent timestamp exists and inspect representative directory entries (confirm non-zero sizes and real files, not empty stubs).
2. **Isolated test restore (never overwrite live paths):** Create a fresh empty scratch directory (`<restore-scratch>`, e.g., via `mktemp -d`) and restore a small sample of 1–3 real files spanning important categories (for example, a document/project file, a local config, and a binary or repository file) into `<restore-scratch>`.
3. **Integrity / checksum check & cleanup:** Open the restored files to verify readability and compare checksums against the unchanged live originals (`sha256sum` on Linux/Termux, `shasum -a 256` on macOS, or `cmp`), optionally run the tool's built-in integrity check, and delete `<restore-scratch>` afterward. *(Remember: if restoring from an encrypted repo, verify decryption works using the off-device copy of your passphrase/key when practical.)*

**Tool-agnostic reference patterns** (placeholders only; never copy real secrets into shell history or receipts):

```sh
# Create an isolated scratch directory (POSIX)
SCRATCH="$(mktemp -d)"

# restic (recreates absolute paths beneath --target)
restic snapshots
restic ls <snapshot-id>
restic restore <snapshot-id> --target "$SCRATCH" --include "<sample-abs-path>"
restic check
# Compare "$SCRATCH<sample-abs-path>" against "<sample-abs-path>" with sha256sum / shasum -a 256

# borg (Borg 1.x extracts into the current working directory)
borg list <repo>
borg list <repo>::<archive>
(cd "$SCRATCH" && borg extract <repo>::<archive> "<sample-rel-path>")
borg check --verify-data <repo>
# Compare "$SCRATCH/<sample-rel-path>" against "<live-sample-path>"

# kopia
kopia snapshot list
kopia snapshot verify
kopia snapshot restore "<snapshot-object-id>" "$SCRATCH/sample"
# Compare "$SCRATCH/sample" against "<live-sample-path>"

# macOS Time Machine (restore a copy without overwriting live data)
tmutil latestbackup
# In Finder or via tmutil restore "<backup-item-path>" "$SCRATCH/sample"
shasum -a 256 "$SCRATCH/sample" "<live-sample-path>"

# Android / Termux (inspect and test-extract the off-device archive copy)
tar -tzf "<off-device-termux-backup.tar.gz>" | head
tar -xzf "<off-device-termux-backup.tar.gz>" -C "$SCRATCH" "<sample-rel-path>"
sha256sum "$SCRATCH/<sample-rel-path>" "<live-sample-path>"

# Always clean up the scratch restore directory when done
rm -rf "$SCRATCH"
```

**Restore-verification levels recorded (non-secret metadata only):**

| Level Value | What Was Checked | Accepted as Full Verification? |
|---|---|---|
| `tool_integrity_check_plus_restore` | Snapshot listing + repository/archive integrity check + isolated test restore + checksum/open check. | Yes (recommended minimum for high-risk tiers). |
| `isolated_file_restore_and_checksum` | Snapshot listing + isolated test restore of representative sample + checksum/open check. | Yes (baseline bar for Paths A & B). |
| `full_drill_on_separate_device` | Test restore performed onto a separate device/VM confirming independent decryption key access. | Yes (gold standard; recommended periodically). |
| `snapshot_listed_only` | Only verified that a snapshot appears in the list (no test restore). | **Partial only** — UI explicitly flags restore as *unverified* and recommends running the isolated restore step before relying on it. |
| `not_run` | No verification check performed (e.g., `skipped_after_warning`). | No. |

Receipts record **only** the verification `level`, `outcome`, and `checked_at` timestamp — never filenames, file contents, or repository paths.

---

## 4. Risk-Calibrated Skip Warning Matrix

When an owner chooses to consider skipping backup setup, the warning shown **MUST** be parameterized by **both**:

1. **`fiefd` release maturity tier** (§4.1), and
2. **device platform support tier** (§4.2).

Generic boilerplate warnings ("Skipping backups may cause data loss") are **not sufficient**. The warning must name the concrete testing and recovery gaps that apply to the device's exact combination — and **even at `stable` × `tier-1-tested`, explicit residual risks remain visible**.

### 4.1 Axis 1 — `fiefd` Release Maturity Tiers

Aligned with the staging in [`04`](04-host-native-config-management.md) §5 and [`05`](05-project-change-recommendations-and-migration.md) §2:

| Tier ID | Description / Milestone Alignment | Concrete Release-Level Testing & Recovery Gaps |
|---|---|---|
| `pre-state-1` | Pre-State-1 prototype (`U0`–`U1` canary prep, prior to `G8.1`). | Active architecture churn; transaction/auto-revert boundaries still being hardened; limited fault-injection coverage; no broad daily-driver field history; recovery procedures may be incomplete or untested across upgrades. |
| `early-state-1` | Early State-1 (`U2` early daily-driver unlock and initial `G8.1` Stages 3–8). | First daily-driver apply path; low fleet mileage; edge cases in permissions, symlinks, migrations, and re-enrollment are still being uncovered; cross-host restore/recovery drills are limited. |
| `maturing` | Maturing (State 2, Stages 9–14; multi-OS backends migrated off `ade_sched.py`). | Routine CI fault-injection and rollback tests exist, but major schema/OS upgrades, third-party package changes (`not-yet-migrated` domain; [`04`](04-host-native-config-management.md) §3.1), and less-common capsule interactions retain untested edges. |
| `stable` | Stable / GA (State 3+, `G8.3`; signed releases with sustained multi-platform soak). | Software bugs, unexpected interactions with live user tools/dotfiles, unpinned upstream package scripts (`brew`/`apt`/etc.), same-UID process risks ([`04`](04-host-native-config-management.md) §4.1, §6), hardware/disk failure, and user error remain permanently possible. |

**Release channel ceiling** (mapping [`../README.md`](../README.md) channels conservatively):

| Channel | Maximum Maturity Tier Claimable |
|---|---|
| `dev` (Developer Link Mode; `not-yet-migrated`) | Never above `pre-state-1` |
| `edge` (approved edge development) | Never above `early-state-1` |
| `rc` (release-candidate canary validation) | One tier below the target release (never `stable`) |
| `stable` (signed release pins) | Actual release maturity tier declared in the signed manifest |

### 4.2 Axis 2 — Device Platform Support Tiers

**Tier 1 is earned by evidence, not OS brand.** As of 2026-12-20 ([`04`](04-host-native-config-management.md) §5; [`05`](05-project-change-recommendations-and-migration.md) §2), only macOS arm64 is entering Phase 1 `U1` canary preparation, so no platform is `stable × tier-1-tested` yet.

| Tier ID | Representative Platforms | Concrete Platform-Level Testing & Recovery Gaps |
|---|---|---|
| `tier-1-tested` | Reference macOS arm64 configuration (and later Linux distros that earn Tier 1 via CI canary, upgrade, rollback, and fault-injection drills; §7 Q7). | Highest automated test coverage in `fiefd`, but host-local state, hardware failure, unpinned OS/package updates, and same-UID tools remain outside `tendcf`'s integrity guarantee. |
| `tier-2-secondary` | Less-tested Linux distributions and variants before full CI soak (e.g., Arch / **Omarchy**, NixOS/immutable variants, rolling distros; Linux/Omarchy tracked for Phase 3 State 2 in [`05`](05-project-change-recommendations-and-migration.md) / [`../AGENTS.md`](../AGENTS.md)). | Rolling updates, desktop-environment config coupling (e.g., Omarchy defaults), varying `systemd`/filesystem/package layouts, and fewer automated VM rollback drills increase recovery risk. |
| `tier-3-experimental-desktop` | Experimental or planned desktop environments without regular CI canary coverage (e.g., Windows native, WSL2, Intel macOS, niche BSD/Linux desktops). | Unverified path/ACL/symlink semantics, untested service managers or shell integration, limited or zero automated upgrade/revert testing, and sparse recovery documentation. |
| `tier-3-mobile-constrained` | Mobile / constrained environments (e.g., Android / **Termux** / `ShizukuPlus`). | Unrooted OS sandboxing, scoped storage and aggressive background-process kills, no VM option on unrooted Android (`tendcf` Requirement R3), non-in-place upgrade hazards (e.g., the documented `ShizukuTendCF` `r3670` vs `ShizukuPlus` `r3480` upgrade constraint in [`05`](05-project-change-recommendations-and-migration.md) §0), and harder off-device full-state recovery. |

### 4.3 Combined 4 × 4 Risk Matrix

Severity legend: **`CRITICAL`** (full-screen blocking warning, explicit tier-gap checklist, deliberate friction — §5.2, persistent high-visibility `doctor` warning), **`HIGH`** (prominent blocking warning naming specific gaps, persistent `doctor` warning), **`ELEVATED`** (clear warning naming platform/maturity gaps, persistent `doctor` warning), **`STANDARD`** (concise explicit residual-risk warning, persistent `doctor` warning). **No cell is silent or auto-skipped.**

| Release Maturity \ Platform Tier | `tier-1-tested` | `tier-2-secondary` (e.g., Arch/Omarchy) | `tier-3-experimental-desktop` (e.g., Windows/WSL2) | `tier-3-mobile-constrained` (e.g., Android/Termux) |
|---|---|---|---|---|
| **`pre-state-1`** *(U0–U1 / pre-G8.1)* | **`CRITICAL`** — Pre-release engine with active churn and incomplete fault-injection; even on the primary reference OS, recovery drills are still maturing. Undo does not cover user data. | **`CRITICAL`** — Pre-release engine on a less-tested distro (e.g., Arch/Omarchy rolling updates, unverified unit/config paths); high risk of unrecovered local drift or broken user environment. | **`CRITICAL`** — Pre-release engine on an experimental desktop with no regular CI canary; path/symlink/ACL and rollback behavior are largely unverified. | **`CRITICAL`** — Pre-release engine in a constrained mobile sandbox with no VM fallback (R3), restricted backup APIs, and potential non-in-place app upgrade hazards. |
| **`early-state-1`** *(U2 / early G8.1)* | **`HIGH`** — Early daily-driver release with limited fleet mileage; edge cases in permissions, symlinks, and migration remain. Keep a verified device backup beyond Undo. | **`CRITICAL`** — Early daily-driver engine paired with sparse distro soak testing (e.g., Omarchy/Arch desktop couplings and rolling package drift); recovery steps lightly field-tested. | **`CRITICAL`** — Early release without continuous platform CI; OS-specific failure modes and manual recovery steps are not yet battle-tested. | **`CRITICAL`** — Early mobile support with unrooted storage/process constraints, app-upgrade traps, and incomplete automated recovery verification. |
| **`maturing`** *(State 2 multi-OS beta)* | **`ELEVATED`** — Routine CI tests exist on the reference OS, but schema/major upgrades, third-party package scripts (`not-yet-migrated`), and complex capsules still carry failure risk. | **`HIGH`** — Maturing core, but secondary distros lag Tier 1 in CI canary coverage and rollback drills; rolling OS changes can break assumptions between releases. | **`CRITICAL`** — Maturing core cannot compensate for unverified experimental desktop path/ACL/service semantics and missing rollback CI on this platform. | **`HIGH`** — Maturing core, yet constrained mobile storage, OS kills, and limited full-device snapshot tools make unbacked-up data loss harder to reverse. |
| **`stable`** *(State 3+ / G8.3 GA)* | **`STANDARD`** — Residual risk remains non-zero: software bugs, unpinned package-manager scripts, same-UID process risks, hardware/SSD failure, theft, and user error are not covered by built-in Undo. | **`ELEVATED`** — Residual risks plus narrower field/CI coverage than Tier 1 and greater sensitivity to rolling distro changes (e.g., Arch/Omarchy updates); manual recovery may be required. | **`HIGH`** — Residual risks plus experimental platform status: fewer automated canary/rollback drills and higher likelihood of OS-specific recovery friction. | **`HIGH`** — Residual risks plus constrained mobile recovery: unrooted Android backup limits, scoped-storage boundaries, and no full root snapshot for Termux/app state. |

### 4.4 Tier Computation & Fail-Closed Rules

- **Validator-held classification:** `release_maturity_tier`, `release_channel`, and `platform_support_tier` **MUST** be derived by the device-side validator from the signed release manifest and locally probed OS/environment metadata (matching the validator-held principle in [`04`](04-host-native-config-management.md) §4.1). Neither a proposer, capsule recipe, fleet preference, nor AI agent may downgrade either tier.
- **Unknown tier fails closed:** If either `release_maturity_tier` or `platform_support_tier` is missing, unrecognized, or unverifiable, assign `unknown` and escalate warning severity to **`CRITICAL`**, stating explicitly that support/maturity status could not be verified.
- **Versioned warning text (`warning_version`):** Every rendered skip-warning template carries a stable monotonic identifier (for example, `backup-warning.v1` or `backup-warning.2026-12-20.1`). Material changes to gap descriptions or residual-risk disclosures increment `warning_version` so historical receipts unambiguously identify what the user was shown.

---

## 5. Explicit Skip-Confirmation UX Contract

### 5.1 Mandatory Pre-Decision Information

Before presenting the skip decision controls, the GUI, TUI, or CLI **MUST** display (without truncation):

1. The device's friendly label and opaque `device_id`, explicitly stating that completing onboarding on another device does not satisfy this device.
2. The computed `release_maturity_tier`, `release_channel`, `platform_support_tier`, and resulting `warning_severity` (§4.3).
3. The concrete testing/recovery gaps for that tier cell **plus** the explicit residual-risk statement that built-in Undo does not replace device backups.
4. What happens under each choice — including that skipping leaves a persistent `backup-onboarding: skipped_after_warning` indicator in `doctor` until the owner completes Path A or Path B.
5. The exact `warning_version` identifier shown (visible in footer/details).

### 5.2 Explicit Binary Choice & No-Silent-Default Rules

The owner **MUST** choose explicitly between exactly two actions:

- **`"Return to backup setup"`** — safe action; returns to Path A / Path B selection without applying configuration.
- **`"Continue without backup"`** — explicit risk acceptance; writes a `skipped_after_warning` receipt and unblocks actuating apply for this enrollment epoch.

Hard UX invariants across GUI, TUI, and CLI:

- **Never silently defaulted:** `"Continue without backup"` MUST NOT be pre-selected, bound to bare Enter, triggered by a timeout, or triggered as a fallback on parse failure.
- **Dismissal is NOT consent:** Pressing `Escape`, closing the window/tab, `Ctrl+C`, `EOF` on stdin, or timing out leaves state at `in_progress` (or `uninitialized`) and **blocks actuating apply**.
- **Accessible safe focus:** Where UI toolkits require initial keyboard focus, initial focus lands on `"Return to backup setup"` and screen-reader labels announce the warning severity before the action buttons.
- **No generic bypass flags & non-interactive fail-closed:** CLI flags such as `--yes`, `-y`, `--force`, or environment variables MUST NOT auto-skip onboarding. Non-interactive runs (no TTY / piped stdin) on an unsatisfied device fail closed with a distinct non-zero exit code and a plain-language message directing the owner to complete onboarding interactively.
- **Deliberate friction on `CRITICAL`:** For `CRITICAL` cells (§4.3), the UI requires a second deliberate confirmation step after viewing the gap bullets before enabling `"Continue without backup"` (for example, acknowledging the specific gap summary before confirming; exact mechanism — checkbox/second screen vs. typed phrase — is finalized in §7 Q5).

### 5.3 Non-Secret Onboarding Receipt Contract

Every completed onboarding decision (`configured`, `confirmed_existing`, or `skipped_after_warning`) **MUST** persist an append-only, non-secret JSON receipt in the device-local protected state directory (`0700` dir / `0600` file on POSIX, excluded from dotfile sync and Goal Files; tamper-resistance hardening is tracked in §7 Q8).

**Required receipt fields:**

| Field | Type / Allowed Values | Purpose |
|---|---|---|
| `schema_version` | `"backup-onboarding-receipt/v1"` | Contract version (illustrative until §7 Q2 settles schema home). |
| `receipt_id` | Opaque unique ID (e.g., UUID or `rcpt_...` ULID) | Unique receipt identifier referenced by `active_receipt_id`. |
| `device_id` | Opaque string (e.g., `dev_...`) | Ties receipt to this enrolled device; never a serial, MAC, or hostname. |
| `enrollment_id` | Opaque string (e.g., `enr_...`) | Ties receipt to the current enrollment epoch (invalidated on wipe/re-enroll). |
| `timestamp` | RFC 3339 UTC timestamp | Exact time the owner completed the decision. |
| `choice` | `"configured" \| "confirmed_existing" \| "skipped_after_warning"` | Closed enum of onboarding outcomes. |
| `release_maturity_tier` | `"pre-state-1" \| "early-state-1" \| "maturing" \| "stable" \| "unknown"` | Validator-computed maturity tier at decision time. |
| `release_channel` | `"stable" \| "rc" \| "edge" \| "dev" \| "unknown"` | Validator-computed release channel at decision time. |
| `platform_support_tier` | `"tier-1-tested" \| "tier-2-secondary" \| "tier-3-experimental-desktop" \| "tier-3-mobile-constrained" \| "unknown"` | Validator-computed platform support tier at decision time. |
| `platform_family` | Coarse enum/string (e.g., `"macos"`, `"linux"`, `"windows"`, `"android-termux"`) | Coarse platform class without identifying hardware/host details. |
| `warning_severity` | `"CRITICAL" \| "HIGH" \| "ELEVATED" \| "STANDARD" \| null` | Severity of the skip warning accepted (**required non-null** iff `choice == "skipped_after_warning"`; `null` otherwise). |
| `warning_version` | String or `null` (e.g., `"backup-warning.v1"`) | Exact version of the skip warning accepted (**required non-null** iff `choice == "skipped_after_warning"`; `null` otherwise). |
| `restore_verification` | Object `{ level, outcome, checked_at }` | Non-secret metadata for §3.3 verification (`level` from §3.3 enum; `outcome`: `"passed" \| "user_attested" \| "skipped" \| "not_applicable"`; `checked_at`: RFC 3339 UTC or `null`). |
| `actor` | `"owner"` | Must be `"owner"`; receipts purporting AI/delegated actors are rejected. |
| `prompt_ui_mode` | `"gui" \| "tui" \| "cli"` | Surface used to record the owner's decision. |

**Privacy / Non-Secret Prohibition (MUST NEVER appear in receipts):**
- Backup passphrases, encryption keys, recovery codes, or `sudo-secretspec` secret values.
- Personal home-directory paths containing usernames, cloud bucket URLs, NAS addresses, or SSH hosts.
- Restored filenames, directory listings, file contents, or checksums of private files.
- Raw hardware serial numbers, MAC addresses, IP addresses, or operator hostnames.

### 5.4 Illustrative Receipt Examples

**Path A (`configured`):**

```json
{
  "schema_version": "backup-onboarding-receipt/v1",
  "receipt_id": "rcpt_01JXYZ9F2H3J4K5L6M7N8P9Q0R",
  "device_id": "dev_01JXYZ8K9M2N3P4Q5R6S7T8U9V",
  "enrollment_id": "enr_01JXYZ9A0B1C2D3E4F5G6H7J8K",
  "timestamp": "2026-12-20T05:18:00Z",
  "choice": "configured",
  "release_maturity_tier": "early-state-1",
  "release_channel": "rc",
  "platform_support_tier": "tier-1-tested",
  "platform_family": "macos",
  "warning_severity": null,
  "warning_version": null,
  "restore_verification": {
    "level": "isolated_file_restore_and_checksum",
    "outcome": "passed",
    "checked_at": "2026-12-20T05:16:40Z"
  },
  "actor": "owner",
  "prompt_ui_mode": "cli"
}
```

**Path B (`confirmed_existing`):**

```json
{
  "schema_version": "backup-onboarding-receipt/v1",
  "receipt_id": "rcpt_01JXYZA1B2C3D4E5F6G7H8J9K0",
  "device_id": "dev_01JXYZ8K9M2N3P4Q5R6S7T8U9V",
  "enrollment_id": "enr_01JXYZ9A0B1C2D3E4F5G6H7J8K",
  "timestamp": "2026-12-20T05:18:00Z",
  "choice": "confirmed_existing",
  "release_maturity_tier": "maturing",
  "release_channel": "stable",
  "platform_support_tier": "tier-2-secondary",
  "platform_family": "linux",
  "warning_severity": null,
  "warning_version": null,
  "restore_verification": {
    "level": "tool_integrity_check_plus_restore",
    "outcome": "user_attested",
    "checked_at": "2026-12-18T19:00:00Z"
  },
  "actor": "owner",
  "prompt_ui_mode": "tui"
}
```

**Explicit Skip (`skipped_after_warning`):**

```json
{
  "schema_version": "backup-onboarding-receipt/v1",
  "receipt_id": "rcpt_01JXYZB2C3D4E5F6G7H8J9K0L1",
  "device_id": "dev_01JXYZ8K9M2N3P4Q5R6S7T8U9V",
  "enrollment_id": "enr_01JXYZ9A0B1C2D3E4F5G6H7J8K",
  "timestamp": "2026-12-20T05:18:00Z",
  "choice": "skipped_after_warning",
  "release_maturity_tier": "pre-state-1",
  "release_channel": "edge",
  "platform_support_tier": "tier-2-secondary",
  "platform_family": "linux",
  "warning_severity": "CRITICAL",
  "warning_version": "backup-warning.v1",
  "restore_verification": {
    "level": "not_run",
    "outcome": "skipped",
    "checked_at": null
  },
  "actor": "owner",
  "prompt_ui_mode": "tui"
}
```

---

## 6. Acceptance Test Matrix

Maps every requirement from [`frdminc/fiefd#41`](https://github.com/frdminc/fiefd/issues/41) to concrete verification checks when runtime code is implemented:

| ID | Requirement / Criterion | Test Scenario | Expected Result | Verification Method |
|---|---|---|---|---|
| **AC-01** | Per-device first-apply gate (device 1) | Fresh device (`uninitialized`) runs first actuating user-scope or system-scope `apply`. | Actuating `apply` is blocked with `needs-owner` until onboarding completes; zero managed targets modified. | Integration test |
| **AC-02** | Per-device enforcement across fleet | User completes Path A on Device A; Device B joins same fleet with synced `fleet_user_state`. Run first `apply` on Device B. | Device B starts `uninitialized`; fleet preferences carry over, but Device B `apply` is **blocked** until Device B completes onboarding independently. | Multi-device integration test |
| **AC-03** | Read-only commands allowed pre-onboarding | Run `verify`, `apply --dry-run` (isolated scratch `--state-dir`), and read-only `doctor` on `uninitialized` device. | Commands succeed without triggering live mutations; `doctor` reports onboarding incomplete. | Integration test |
| **AC-04** | Re-enrollment invalidation | Complete onboarding on Device A (`enr_1`), revoke and re-enroll Device A (`enr_2`). Run `apply`. | Prior `enr_1` receipt retained in history but rejected for `enr_2`; `apply` blocked until `enr_2` completes. | Integration test |
| **AC-05** | Wipe / clean reinstall | Delete device-local state directory (simulating clean reinstall) and run `apply`. | Treated as `uninitialized`; `apply` blocked. | Integration / VM drill |
| **AC-06** | Disk clone / migration protection | Copy `device_onboarding_state` + receipts from Device A onto a simulated cloned host with mismatched device binding. | Binding check transitions state to `invalidated`; `apply` blocked. | Fault-injection test |
| **AC-07** | Fail-closed on corrupt / missing / bad-schema state | Inject truncated JSON, missing `active_receipt_id`, unknown `schema_version`, or unwritable receipt dir. | Validator fails closed (`uninitialized`/`invalidated`); no actuating apply executes; actionable error shown. | Fault-injection / unit tests |
| **AC-08** | Path A guided setup + restore check | Walk through Path A, complete backup, execute isolated restore + checksum verification. | `configured` receipt written with `restore_verification.level` and `outcome: "passed"`; `apply` unblocked; `doctor` shows configured status. | End-to-end CLI/TUI/GUI test |
| **AC-09** | Path B per-device confirmation + failing checklist | Attempt Path B with (a) all checks passing + restore check, (b) backup for a *different* device or missing off-device key/stale snapshot. | (a) Writes `confirmed_existing` receipt; (b) rejects `confirmed_existing` and routes to Path A or explicit Skip flow. | Integration + UX test |
| **AC-10** | Restore guidance rejects "exit code `0`" only | Select `snapshot_listed_only` during Path A or Path B. | UI explicitly labels restore *unverified*, displays isolated-restore + checksum guidance, and does not claim full verification. | Unit + manual UX check |
| **AC-11** | Restore guidance safety | Inspect rendered restore instructions for every supported tool (`restic`, `borg`, `kopia`, Time Machine, Android/Termux). | All instructions restore to an isolated scratch directory (never overwriting live paths) and include cleanup + checksum/integrity steps. | Doc/snapshot test + manual review |
| **AC-12** | Full 4 × 4 skip warning matrix | Parameterized test iterating all 16 `(release_maturity_tier, platform_support_tier)` pairs. | Each pair renders exact expected severity (`CRITICAL`/`HIGH`/`ELEVATED`/`STANDARD`) and non-generic gap bullets; `stable × tier-1-tested` still displays explicit residual risks. | Parameterized unit test |
| **AC-13** | Release channel ceiling | Pair `dev`, `edge`, and `rc` channels with a nominal `stable` manifest label. | Validator caps `dev` at `pre-state-1`, `edge` at `early-state-1`, and `rc` below `stable`. | Unit test |
| **AC-14** | Unknown tier fails closed | Omit or pass unrecognized `release_maturity_tier` or `platform_support_tier`. | Escalates to `unknown` / `CRITICAL` warning stating status could not be verified. | Fault-injection test |
| **AC-15** | Validator-held tiers & owner-only actor | Attempt to downgrade tier via proposer/capsule field, auto-skip via `--yes`/`--force`/env var, or sign receipt with AI `covered-signer` key. | All attempts rejected; actuating apply remains blocked. | Security / negative test |
| **AC-16** | Skip UX — dismissal is not consent | Trigger `Escape`, window close, `Ctrl+C`, `EOF`, timeout, and bare `Enter` on skip screen. | None produces `skipped_after_warning`; state stays `in_progress`/`uninitialized` and `apply` stays blocked. | Interactive TUI/CLI/GUI test |
| **AC-17** | Skip UX — explicit binary choice & non-interactive fail-closed | (a) Select `"Return to backup setup"`; (b) select `"Continue without backup"` (with extra confirmation step on `CRITICAL`); (c) run with piped stdin / no TTY. | (a) Returns safely to setup, no receipt, `apply` blocked; (b) writes `skipped_after_warning` receipt with exact `warning_version` and enables persistent `doctor` warning; (c) fails closed with distinct non-zero exit code. | Integration + UX test |
| **AC-18** | Receipt schema & non-secret privacy check | Validate receipts for all 3 choices; inject canary username path, serial number, token, and filename in test harness. | Schema rejects unknown/missing fields and invalid enums; `warning_severity` and `warning_version` are non-null iff `choice == "skipped_after_warning"`; serializer/validator rejects or excludes all canary secret/PII fields. | Schema + negative unit test |
| **AC-19** | Upgrade from skipped to configured | Device in `satisfied_skipped_after_warning` revisits onboarding and finishes Path A. | New `configured` receipt appended; historical skip receipt preserved intact; `active_receipt_id` updates; persistent `doctor` skip warning clears. | Integration test |
| **AC-20** | Accessibility & plain-language review | Keyboard-only navigation + screen-reader pass on skip warning and both completion paths. | Safe focus lands on `"Return to backup setup"`, severity announced before actions, zero jargon-only error codes without plain-English explanation. | Manual accessibility audit |

---

## 7. Open Questions (Non-Normative)

The following items are intentionally left open for operator decision before runtime implementation; they do **not** weaken §§1–6:

1. **Disposable CI / canary VMs (`U1` Tart VMs, ephemeral PR-triage VMs):** Should ephemeral test VMs satisfy Path B via a verified hypervisor-snapshot attestation, or receive a separate owner-signed `ephemeral_disposable` disposition that cannot be enabled on persistent daily-driver hosts?
2. **Receipt schema home & `append-ledger/v1` emission:** Should `backup-onboarding-receipt/v1` remain internal to `fiefd` until a second cross-language consumer exists, or be published in [`frdminc/fiefd-schemas`](https://github.com/frdminc/fiefd-schemas) (`Apache-2.0`; [`03`](03-deduplication-and-shared-submodules.md) §3.3)? Should onboarding decisions also emit hash-chained events into `append-ledger/v1`?
3. **Snapshot freshness threshold & periodic re-verification:** What snapshot age triggers a `doctor` warning or `invalidated` transition (e.g., 24 h vs. 7 d vs. 30 d; laptop vs. phone), and should `doctor` probe backup tool metadata read-only when available or rely purely on owner attestation?
4. **Cross-platform device-binding implementation:** Which non-synced machine-local binding source should detect cloned disks/migrations on macOS, Linux, Windows, and unrooted Android/Termux without storing raw hardware serials or hostnames in receipts (for example, a keyed HMAC over OS machine identity generated at enrollment vs. the root-owned anchor being evaluated in [`06`](06-frontier-consults-and-open-questions.md) §6 row 13 Ruling B)?
5. **Exact `CRITICAL` deliberate-friction control:** On `CRITICAL` skip warnings (§5.2), should the second confirmation step use an explicit acknowledgement checkbox + confirmation button, or a short typed phrase? Evaluate screen-reader and localization ergonomics.
6. **Prompt timing (at enrollment vs. deferred to first apply):** Onboarding **must** finish before first actuating apply (§2.1); whether UX launches the walkthrough immediately during enrollment (with "Finish before first apply") or strictly on first `apply` attempt is a UX preference to confirm.
7. **Platform-tier promotion bar:** What objective evidence promotes a platform from `tier-2-secondary` to `tier-1-tested` (e.g., count of consecutive green VM canary/upgrade/rollback/fault-injection runs, soak period, and required operator sign-off)?
8. **Local receipt tamper resistance on same-UID workstations:** During `U1`–`U2`, are `0600` device-local files sufficient against accidental edits, or should onboarding receipts be anchored under the same Touch ID / root-owned rollback anchor mechanism chosen under [`06`](06-frontier-consults-and-open-questions.md) §6 rows 12–13 (Rulings A & B)?
9. **Multi-user / organization-managed devices:** On machines with IT/MDM-managed backup agents, can an attested administrator profile pre-populate Path B evidence while still asking the device owner to acknowledge restore verification?
10. **Interaction with `doctor`'s 5-value display halt label ([`04`](04-host-native-config-management.md) §3.1):** Confirm that `uninitialized`/`invalidated` blocking first apply surfaces as halt label `needs-owner`, while `skipped_after_warning` is a persistent non-halting indicator alongside the 5-value label (matching how [`06`](06-frontier-consults-and-open-questions.md) §6 row 19 displays disabled safeguards) rather than adding a 6th halt value.

---

## 8. References

- Tracking issue: [`frdminc/fiefd#41`](https://github.com/frdminc/fiefd/issues/41)
- Repository overview & channels: [`README.md`](../README.md)
- Scope, exclusions & invariants: [`AGENTS.md`](../AGENTS.md)
- Wire schemas & `append-ledger/v1`: [`docs/03-deduplication-and-shared-submodules.md`](03-deduplication-and-shared-submodules.md)
- Host-native architecture, validator-held privilege, `U0`–`U2`, rollback vs. auto-revert & `doctor` labels: [`docs/04-host-native-config-management.md`](04-host-native-config-management.md)
- Migration staging, `ShizukuTendCF`/`ShizukuPlus` upgrade constraint & `Wave 4a`/`4b`: [`docs/05-project-change-recommendations-and-migration.md`](05-project-change-recommendations-and-migration.md)
- Settled operator rulings (rows 12–14, 19–21): [`docs/06-frontier-consults-and-open-questions.md`](06-frontier-consults-and-open-questions.md)
