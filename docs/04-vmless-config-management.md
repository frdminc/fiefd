# 04 — Soup-to-Nuts VM-Less Host-Native Configuration Management ("Docker Without Virtual Machines")

## 1. The Goal & Mental Model (`djbclark/djbclark-ade#1177`)

> *"I eventually want to merge `djbclark-ade` with `tendcf`, having it be a `tendcf` 'module' — the idea is sort of like docker configs/microvm configs/podman configs but instead of an entire virtual environment the user gets the stuff on-system but without the overhead of VMs."* — `djbclark` (2026-12-01, [`djbclark/djbclark-ade#1177`](https://github.com/djbclark/djbclark-ade/issues/1177))

Containers (Docker/Podman) and microVMs (Tart/libkrun/QEMU) give developers declarative composition, conflict avoidance, and clean teardown at the cost of hypervisor/container RAM overhead and host impedance mismatch (`launchd`, desktop accessibility overlays, Touch ID prompts, hardware ADB sessions, and Termux on unrooted Android phones where `tendcf` Requirement R3 explicitly bans VMs and fat containers).

Our objective is a **host-native configuration management system** compiled by `tendcf` that gives capability modules (`djbclark-ade`, `aiuse`, `paseo`, `hermes`, `handqa`) Docker-Compose-like composability **directly on the host OS** — without breaking `tendcf`'s see-and-refuse safety invariants (`D43`, `D44`, `§9`):
- **All evaluation & template rendering happens at compile time** (`tendcf` D46(4)); the device places **verified, digest-bound bytes** rather than running a second device-side interpreter.
- **One convergence engine (`CFEngine`)** covers both system scope (root `cf-execd`) and user scope (unprivileged `cf-agent` under `~/.cfagent`), preserving unified promises, extra-entry detection, and rollback semantics.
- **Privilege is strictly validator-held** (`tendcf` §9.8), protected by unforgeable human consent (Touch ID / root-owned baseline).
- **Scoped incrementally** from a minimal State-1 user-scope dry-run prototype up to full multi-OS convergence.

---

## 2. Prior-Art Synthesis & What `fiefd` Adopts

| Prior Art System | Strengths | Gaps Alone | Role in `fiefd` / `tendcf` |
|---|---|---|---|
| **Docker Compose / OCI** | Declarative capability units ("services + secret env names + claims + health + `down`"). | Virtualizes kernel/OS; incompatible with host `launchd`, desktop GUIs, Termux. | Conceptual **Capsule Recipe UX** compiled into `tendcf` Site Model options. |
| **NixOS / `nix-darwin` / Home Manager** | Typed module options (`mkOption`/`mkIf`), compile-time conflicts, atomic symlink generations. | Requires Nix on target devices (`tendcf` R5 forbids requiring Nix on bare metal/Android; `/nix/store` breaks FHS). | Authoring **Nix-first options (`D49` / `B7`)** compiled at build time; passthrough where NixOS/`nix-darwin` already runs. |
| **Devbox / Flox / `devenv` / `mise`** | Host-native per-project toolchains without containers (`mise` already chosen in `tendcf` D10). | Manage runtimes only — cannot manage system daemons, Android, or signed device consent. | **`mise` / `brew` / `apt` / Termux package consumers** invoked within honest coverage bounds. |
| **GNU Guix (`guix home`)** | Unifies system and user home services in one declarative specification. | Heavy Guile/daemon dependency; weak macOS & unrooted Android support. | Model for unifying system + user home domains under one Goal File schema. |
| **`systemd-sysext` / `confext` / OSTree** | Atomic layered trees and unbrickable rollback generations. | Linux-only, read-only root semantics; unsuitable for macOS/Termux/live configs. | Strict separation between verified read-only generation artifacts and mutable app state. |
| **Chezmoi / GNU Stow / Yadm** | Clean `$HOME` symlink & dotfile management. | No cross-module conflict proofs, daemon ordering, or cryptographic consent. | Explicit symlink ownership ledger (`managed-links.tsv`), superseded by `tendcf` convergence. |
| **`ElevenZen/drift`** *(recent idea source)* | Concept of staged `render/ -> install/` isolation, daemon-safe `copy` (`stop -> copy -> start`), and bidirectional `adopt` for live edits. | Early unverified project; its unconsented `adopt`/`rollback` violates `tendcf` §9 if copied blindly. | Conceptual inspiration for staged generations & `stop -> switch -> start`; bidirectional drift flows **strictly** through signed `compile -> validate` consent (§4.3). |
| **Bcfg2 / Bcfg3 + CFEngine 3 + Flux2 GitOps** | `buildfile` offline compilation, **extra-entry** drift detection, **Promise Theory** autonomous convergence, GitOps pull. | Raw `.cf` lacks cross-module typed schemas and owner diff UI. | **`tendcf` Core Foundation:** Site Model -> signed canonical RFC 8785 Goal File -> `tendcf-validate` -> CFEngine. |

---

## 3. Capsule Specification & Trust Rules (`tendcf` Compile-Time Recipes)

Rather than introducing a competing fourth authoring parser (`fief.module.toml`) against `tendcf` Decision **D49** ("Real Nix first, YAML beneath"), a Fief Capsule is authored as a **Nix module or YAML Site Model recipe** under an existing `tendcf` frontend (`plugins/frontends/{nix,yaml}`), pinned and scanned under `D46(9b)`.

### 3.1 Logical Capsule Capabilities (Authoring View -> Compiled Goal Entries)

1. **`requires` (Dependencies & External Brokers):**
   - Declares required sibling capsules AND external system capabilities (`sudo-secretspec >= 0.21.1-sudo.12` as a **read-only version-checked `requires` token**, **NEVER** a capsule whose install/uninstall/`up`/`down` `fiefd` drives — respecting `ADE` Order 12 and `sudo-secretspec`'s own privilege-separation contract).
2. **`claims` (Compile-Time Uniqueness Proofs):**
   - Extends `tendcf` §4.1–4.2 (`ports`, `paths`, `unit-writers`, `provides`/`requires`) to **user-space symlink paths and unit prefixes**: if two capsules both declare `~/.local/bin/my-tool` or `org.example.ade-agent`, **`tendcf compile` aborts with exact conflicting source locations**.
3. **`files` / `symlinks` (Two Explicit Modes — Never Silent Name-Binding):**
   - **Enforcing Mode (`coverage = "comprehensive"`):** Compiler renders *every* template (`settings.json` JSON merge, wrapper scripts, launchd/systemd unit payloads) **at compile time** into concrete `file` entries with exact path, mode, and **SHA-256 content digest** inside the signed Goal File. No runtime `{{ module_root }}` interpolation, glob expansion (`skills/*`), or JSON key-merging runs on the device (`tendcf` D43/D46(4)).
   - **Developer Link Mode (`coverage = "not-yet-migrated"`):** Explicit dev override pointing symlinks at a live workspace checkout for rapid local iteration. **Never allowed for system-scope services**, and every briefing visibly labels the domain `not-yet-migrated` because `git pull` mutates files without a goal diff.
4. **`services` (`unit.launchd.domain` / `systemd --user` / `runit`) & Read-Only `doctor`:**
   - Uses existing `tendcf` service schemas (`v9` already includes `user-gui` / `user-background` launchd domains; `pre_action.command` remains tightly narrowed, not arbitrary freeform `argv`).
   - `doctor` is strictly **read-only status observation** (and must not shell out repeatedly to slow per-key secret fetches while `sudo-secretspec#9` multi-second invocation latency remains open).
5. **Package Coverage Honesty (`[tools]`):**
   - Until packages are cryptographically digest-pinned under DC-11, the package domain is declared **`not-yet-migrated`** (compiler reports requested names without claiming binary bit-integrity over `brew`/`apt` maintainers).

---

## 4. The Four-Stage Signed Convergence Pipeline (Compliant with `tendcf` §9)

Corrected pipeline order ensuring **no unverified bytes touch disk and approved == applied**:

```text
  Nix / YAML Capsule Recipes  +  private site overlay (inventory, trust policy, secret NAMES only)
                    │
                    ▼   [Stage 1: Compile & Render Offline]  (tendcf compile)
      Static conflict proof: ports, paths, unit-writers, file/symlink destinations
      All templates, globs & merges resolved at compile time -> concrete byte digests
      Emits canonical RFC 8785 per-host Goal File (Schema v11+ for file/symlink domains)
                    │
                    ▼   [Stage 2: Sign & Publish Release]
      Signed manifest + Goal File (TUF-subset / SSH signature + monotonic version)
                    │
                    ▼   [Stage 3: Validate & See-and-Refuse Consent]  (tendcf-validate)
      Verifies release signature + high-water mark against protected local baseline
      Derives privilege class strictly from VALIDATOR-HELD path/domain rules (never proposer!)
      Enforces dry-run OR obtains unforgeable owner consent (Touch ID / root-owned record)
      Projects approved bytes into host_specific.json
                    │
                    ▼   [Stage 4: Stage Verified Bytes, Re-Verify, & Converge]
      Stage verified bytes into generation dir (CoW clone/reflink OR copy — NEVER hardlink!)
      Re-verify tree digest immediately before atomic activation
      Converge via single engine: root cf-execd (system) OR unprivileged cf-agent ~/.cfagent (user)
      Auto-revert ONLY if activation fails BEFORE doctor passes; mark applied only when healthy
```

### 4.1 Validator-Held Privilege & Unforgeable User-Scope Consent
In `tendcf` §9.8, **privilege is validator-held, never proposer-set**. A `scope: user` field cannot downgrade consent requirements because on a developer workstation, user-space files control agent permissions, binaries on `PATH`, and credentials:
- **Mandatory Privileged User-Scope Paths (validator-held list):**
  `~/.claude/settings.json` (hooks & permission allowlists), `~/.claude/hooks/`, `~/.local/bin/` (PATH shims), shell rc files (`~/.zshrc`, `~/.bashrc`, `~/.profile`), `~/.ssh/`, git config (`~/.gitconfig`, `~/.config/git/`), `~/Library/LaunchAgents/`, `~/.config/systemd/user/`, capsule secret-name declarations, and the `fiefd`/`tendcf` baseline & generation state directory itself!
- **Unforgeable Consent Boundary:** If an AI agent can both edit the capsule repo and approve or overwrite `~/.local/state/fiefd/` as the same UID, approval is meaningless self-approval. User-scope enforcement MUST gate privileged/activation transitions behind an out-of-band check an ordinary user-UID agent cannot forge (e.g., Touch ID via `sudo-ask` or a root-owned baseline & approval ledger, with `ade-approval-window` explicitly prohibited from auto-approving `fief`/`tendcf` consent cards!).
- **What User Scope Never Gives:** *User-scope convergence provides zero integrity guarantee against another malicious or buggy process already running as the same local OS user UID* (unlike a root-owned system boundary or OS sandbox).
- **Daily-Driver Workstation Posture (Ruled 2026-12-01, Ruling 3 in `docs/06`):** First validate the minimal State-1 dry-run & enforced user-scope capsule on a macOS canary VM; immediately after the canary VM passes, amend `tendcf` §12 B6 sub 2 to permit Touch-ID-consented unprivileged `cf-agent` user-scope apply on the daily-driver Mac.

### 4.2 Consented `adopt`, `rollback`, & `down` (Closing Unconsented Mutation Holes)
1. **No Unconsented `fiefd adopt`:** Live interactive tools (GUI settings, `~/.codex/config.toml`) mutate files on disk. Owned keys are restored and logged (`extra_entry`); unowned keys are reported (never silently clobbered). `fiefd adopt` may ONLY generate a redacted, secret-scanned diff patch into private site storage — **refusing privileged paths by default and never auto-committing to a public repo** — which then must traverse the normal `compile -> sign -> validate` review path. Any domain tolerating live adoptable drift stays explicitly `not-yet-migrated`.
2. **Pre-Activation Auto-Revert vs. Signed Rollback / `down`:**
   - *Mid-activation auto-revert:* Permitted ONLY inside a single uncommitted activation transaction *before* `doctor` passes and the baseline advances.
   - *Post-apply rollback (`fiefd rollback`) & Teardown (`fiefd disable` / `fiefd down`):* Moving backward across a `schema_version` bump is forbidden (`D46(9d)` roll-forward only). Returning to an older configuration or removing a capsule MUST ship as a **new signed release** using **`state: "absent"` tombstones** (`tendcf` §9.8) with its own approval record!
   - *Generation Copy Rule:* Generation trees use digest-addressed IDs (`sha256` of rendered tree), re-verified immediately before flip, using APFS `clonefile` / Linux reflink or full copy fallback — **never hardlinks** (shared inodes violate generation immutability).

---

## 5. Minimal Viable State-1 Capsule Scope (Anti-Overbuilding Cut)

Attempting to land Schema `v11+`, unprivileged `cf-agent`, multi-OS adapters, `adopt`, and OS sandboxing in one giant step would stall `tendcf` State 1. We stage execution strictly:

1. **State 1 Minimal Capsule Cut (First Deliverable — Mac Canary VM, Dry-Run First):**
   - **Scope:** Exactly ONE user-scope capsule (`djbclark-ade` symlink/hook links) on macOS arm64 only (explicitly refuse non-darwin in Stage 1 rather than faking universal platform maps).
   - **Capabilities:** Symlink destination collision detection in compiler + digest-verified staging directory + `managed-links.tsv` ownership ledger + read-only `doctor`.
   - **Deferred to State 2:** Replacing `djbclark-ade/bin/ade_sched.py` (`4,503` lines) OS scheduler backends, Linux `systemd --user` & Android Termux/runit adapters, and `owned-keys` JSON template merging.
   - **Deferred to State 3:** Redacted private-site `fiefd adopt` workflow, multi-host capsule inventory, and Linux `Landlock` / `seccomp` capsule wrappers.
   - **Schema Sequencing:** `tendcf` `v9` is current (`launchd` domains), `v10` is reserved for Android `profile` + `agent` id, so capsule `file`/`symlink` user-scope entries target **Schema `v11+`** with full §9.9 two-frontier-review validation before validator code ships.

---

## 6. VM-Less Security & Isolation Boundaries (Honest Summary)

| Isolation Axis | Container / VM Mechanism | VM-Less `fiefd` + `tendcf` Mechanism | Honest Residual Gap |
|---|---|---|---|
| **Secrets** | `.env` / mounted inside container. | `sudo-secretspec` external broker (`sudo-secretspec run --reason ...` + fail-closed audit). | Child process still receives secret in env; broker currently authenticates calling UID via `sudoers`. |
| **Filesystem Writes** | OverlayFS rootfs. | macOS `sandbox-exec` / agent `denyRead`; Linux `systemd` `ProtectSystem=strict` + `Landlock`/`seccomp`; Android UID + `--user N`. | Interactive same-UID tools share user home permissions unless wrapped in OS sandbox. |
| **Supply Chain** | Signed OCI digests. | Signed Goal Files (`tendcf` §9), `fiefd-pin/<date>` reachable tags, 40-hex pinned Actions, `zizmor`. | Unpinned `brew`/`apt` packages run maintainer scripts (`not-yet-migrated`). |
| **Ephemeral Runs** | Throwaway container/VM rootfs. | `tart` / `libkrun` ephemeral VMs kept strictly for untrusted PR triage, CI runners, and State-1 canary verification. | Same-user host processes lack throwaway rootfs; use microVMs when true disposability is required. |
