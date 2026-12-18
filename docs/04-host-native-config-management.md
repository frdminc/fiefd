# 04 — Soup-to-Nuts Host-Native Configuration Management (Virtual Machines Optional)

> **Ruling (2026-12-18, `docs/06` §6 row 21):** fiefd will support virtual machines as an option, so it must never claim "no VMs" or "VM-less". Host-native modules are the default path and need no VM. The selling point is low RAM and disk use compared with Docker Desktop, Podman and Kiri, not the absence of VMs. "VMs aren't required" is fine as supporting copy, but not as a headline. Historical consult text below may still say "VM-less"; read it as "host-native, no VM required".

## 1. The Goal & Mental Model (`frdminc/djbclark-ade#1177`)

> *"I eventually want to merge `djbclark-ade` with `tendcf`, having it be a `tendcf` 'module' — the idea is sort of like docker configs/microvm configs/podman configs but instead of an entire virtual environment the user gets the stuff on-system but without the overhead of VMs."* — `djbclark` (2026-12-01, [`frdminc/djbclark-ade#1177`](https://github.com/frdminc/djbclark-ade/issues/1177))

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
   - Uses existing `tendcf` service schemas (Schema `v11` live on `master`; `v9+` already includes `user-gui` / `user-background` launchd domains; `pre_action.command` remains tightly narrowed, not arbitrary freeform `argv`).
   - `doctor` (`run_v11_doctor`) is strictly **read-only status observation** and must remain bounded without slow per-key secret fetches (`sudo-secretspec#9` latency issue is closed). In Phase 1 `U1`, `doctor` adds a 5-value display halt label (`self-clearing | needs-reconverge | needs-owner | needs-release | integrity`) while retaining underlying finding codes.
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
- **Daily-Driver Workstation Posture (Ruled 2026-12-01, Ruling 3 in `docs/06`; `tendcf` `map §12` 2026-12-03 erratum):** `tendcf`'s `2026-12-03` erratum already authorizes non-root macOS user-scope apply behind two unbuilt runtime prerequisites: (1) a real Touch ID per-change ceremony binding `briefing_sha256` without diff truncation (`Ruling A` on SE P-256 vs `v11`-compatible Ed25519 custody; changing `sig_alg` requires two-frontier schema review, bump `v12`, and `§12` applicability amendment), and (2) an independent off-filesystem rollback anchor refusing `TENDCF_ALLOW_SIMULATED_ANCHOR` (`Ruling B`). First validate the standalone Phase 1 `U1` ADE capsule canary on the SIP-enabled Tart Mac VM (`Wave 4a`, using VM root-baseline consent); immediately after `U1` + the full normative `U2` gate (`Rulings A & B`, `E9` decision, and `N1`–`N6` / `E1`–`E11` / `L1`–`L6` in `tendcf` [`master-implementation-plan-2026-12-10.md`](https://github.com/frdminc/tendcf/blob/master/docs/architecture/master-implementation-plan-2026-12-10.md) §3.1) pass review, unlock `U2` daily-driver non-root apply (root `launchd` stays VM-only). Same-UID convergence defends against accidental edits and non-privileged proposer overreach, not a hostile process already running as the user's own UID.

### 4.2 Consented `adopt`, `rollback`, & `down` (Closing Unconsented Mutation Holes)
1. **No Unconsented `fiefd adopt`:** Live interactive tools (GUI settings, `~/.codex/config.toml`) mutate files on disk. Owned keys are restored and logged (`extra_entry`); unowned keys are reported (never silently clobbered). State-3 `fiefd adopt` is a separate verb targeting **private site overlays only** — emitting **key names and structure by default** (values only by explicit human selection after local secret scanning), stamped `"host-originated, unreviewed"` in the owner briefing, **refusing `--allow-privileged` and privileged paths permanently**, and never auto-committing to a public repo — which must then pass non-weakening `V1–V4` and fresh `compile -> sign -> validate` owner consent. Any domain tolerating live adoptable drift stays explicitly `not-yet-migrated`.
2. **Pre-Activation Auto-Revert vs. Signed Rollback / `down`:**
   - *Mid-activation auto-revert:* Permitted ONLY inside a single uncommitted activation transaction *before* `doctor` passes and the baseline advances.
   - *Post-apply rollback (`fiefd rollback`) & Teardown (`fiefd disable` / `fiefd down`):* Moving backward across a `schema_version` bump is forbidden (`D46(9d)` roll-forward only). Returning to an older configuration or removing a capsule MUST ship as a **new signed release** using **`state: "absent"` tombstones** (`tendcf` §9.8) with its own approval record!
   - *Generation Copy Rule:* Generation trees use digest-addressed IDs (`sha256` of rendered tree), re-verified immediately before flip, using APFS `clonefile` / Linux reflink or full copy fallback — **never hardlinks** (shared inodes violate generation immutability).

---

## 5. Fastest Usable Phase 1 Cut (`U0 -> U1 -> U2`) & Staged Expansion

Schema `v11` (`artifact-tree`, `file`, `symlink`, `link-writer`) and an ephemeral-key generic Tart VM canary (`24` pass, `10` artifact-only skip, `2026-12-03`) are now live on `tendcf` `master`. To reach daily-driver usability immediately without stalling on Android (`v12`/`v13+` per `Ruling A`), `nix-darwin` Slices 4–5 (`v13+`/`v14+`), or `fiefd` Waves 2–3, we execute Phase 1 in three sub-steps (synced with [`tendcf/docs/architecture/master-implementation-plan-2026-12-10.md`](https://github.com/frdminc/tendcf/blob/master/docs/architecture/master-implementation-plan-2026-12-10.md)):

1. **`U0` (Daily-driver non-actuating preview + Nix-to-Job-A/Job-B + O1 Day-1 spikes):**
   - Run non-actuating release verification (`verify` / `apply --dry-run` at `tools/tendcf_validate.py:21041–21053`, which skips activation/HWM/nonce writes while still acquiring/`fchmod(0600)`ing `<state_dir>/lock` at `:10779, 1099–1123` and unpacking into temporary staging at `:9907, 9918–9925, 3141–3147` — use an isolated scratch `--state-dir` when literal zero writes to live daily-driver state are required) and add an explicitly non-persisting Step-9 preview path before running `propose` on the daily driver (`propose_release` at `tools/tendcf_validate.py:11234–11238, 11415, 11464` runs with `read_only=False` and persists store/nonce state, and `doctor` at `:16825` requires an active committed generation), prepare the `#98` single-writer site selector in authoring/VM trees only, wire restricted `plugins/frontends/nix/eval.py` through `release_job_a.py` (unsigned Job A) and `release_pipeline.py` (Job B TUF signing), and run the unprivileged `O1` Ruling A (Touch ID) / Ruling B (anchor) spike with throwaway keys.
2. **`U1` (Standalone `djbclark-ade` Capsule Canary — Prototype `Wave 4a`, SIP-enabled Mac Tart VM):**
   - **Scope:** One single-writer user-scope capsule (`djbclark-ade` symlink/hook links) on macOS arm64 only (imperative installer releases destination ownership).
   - **Capabilities & transaction boundary:** Compiler destination/prefix collision proofs, signed dry-run, **VM root-baseline consent apply**, digest-verified copy/CoW staging (zero hardlinks), `managed-links.tsv` ledger, **defined uncommitted pre-activation auto-revert boundary** distinct from `tendcf_validate.py`'s already-committed `apply-user` HWM path, five fault-injection negative fixtures (`managed-links.tsv` corruption, broken/redirected link, occupied collision, wrong mode, staging digest mismatch), read-only `doctor` with the 5-value halt label, and separately signed `state: "absent"` removal.
   - **Authoring & test gates:** Non-weakening `compiler/tendcf/verify_patch.py` (`<= 2` retries, `VERIFIED | FAILED | INCONCLUSIVE`, zero covered signers on synthesized output) plus a pinned, derandomized `hypothesis` property suite with an independent reference oracle.
3. **`U2` (Daily-Driver Non-Root Apply Unlock):**
   - Satisfy the full normative `U2` unlock checklist (`Rulings A & B`, `E9` decision, and `N1`–`N6` / `E1`–`E11` / `L1`–`L6` in [`tendcf` master plan §3.1](https://github.com/frdminc/tendcf/blob/master/docs/architecture/master-implementation-plan-2026-12-10.md)), rehearse in VM, consent to one limited daily-driver change, verify `doctor` across restart, and prove `state: "absent"` cleanup (root `launchd` remains VM-only; State 1 `G8.1` still requires Phase 2 Stages 3–8). Under `Ruling A`, `v11` Ed25519 custody keeps `U2` at `v11` (`D1` -> Android `v12` -> Darwin `v13+`); a P-256 `sig_alg` schema change moves `U2` to `v12` (two-frontier review + `§12` amendment) and shifts Android/Darwin to `v13+`/`v14+`.
4. **Backend Freeze Now; Phase 2 (`G8.1` Stages 3–8) & Phase 3 (`Waves 1–3`, `Wave 4b`, `G8.2`):**
   - Freeze new OS scheduler backends in `djbclark-ade/bin/ade_sched.py` immediately; migrate/retire existing OS backends onto `tendcf` capsules, add Linux `systemd --user` & Android (`v12`/`v13+`) / Termux / `ShizukuPlus`, `nix-darwin` Slices 4–5 (`v13+`/`v14+`), `#167` `mise`, and `Wave 4b` re-verification from manifest-pinned sibling repos (`#5`; no import, MODIFY 2026-12-10) in their phased order; keep redacted `adopt` in Phase 4 (`State 3`).

---

## 6. Host-Native Security & Isolation Boundaries (Honest Summary)

| Isolation Axis | Container / VM Mechanism | Host-native `fiefd` + `tendcf` Mechanism | Honest Residual Gap |
|---|---|---|---|
| **Secrets** | `.env` / mounted inside container. | `sudo-secretspec` external broker (`sudo-secretspec run --reason ...` + fail-closed audit). | Child process still receives secret in env; broker currently authenticates calling UID via `sudoers`. |
| **Filesystem Writes** | OverlayFS rootfs. | macOS `sandbox-exec` / agent `denyRead`; Linux `systemd` `ProtectSystem=strict` + `Landlock`/`seccomp`; Android UID + `--user N`. | Interactive same-UID tools share user home permissions unless wrapped in OS sandbox. |
| **Supply Chain** | Signed OCI digests. | Signed Goal Files (`tendcf` §9), `fiefd-pin/<date>` reachable tags, 40-hex pinned Actions, `zizmor`. | Unpinned `brew`/`apt` packages run maintainer scripts (`not-yet-migrated`). |
| **Ephemeral Runs** | Throwaway container/VM rootfs. | `tart` / `libkrun` ephemeral VMs kept strictly for untrusted PR triage, CI runners, and State-1 canary verification. | Same-user host processes lack throwaway rootfs; use microVMs when true disposability is required. |
