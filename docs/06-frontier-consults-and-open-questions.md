# 06 — Frontier Consults Synthesis & Open Scope Decisions

Two independent **non-Gemini frontier consults** (Anthropic **Claude Fable 5.2** and xAI **Grok 4.7**) reviewed the initial drafts of `AGENTS.md`, `.github/workflows/lint.yml`, `SECURITY.md`, and `docs/01`–`05` against the live codebases on disk. Both consults produced deep, high-signal critiques that directly reshaped `docs/01`–`05` and `.github/workflows/lint.yml` prior to publication.

---

## 1. Frontier Consult Provenance

| Consult | Provider / Model / Effort | Paseo Designation | Workspace & Tab | Status & Closing Search |
|---|---|---|---|---|
| **Consult 1 (Architecture, Trust Model, & Git Edge Cases)** | `claude/fable` (Claude Fable 5.2, `--thinking high`, `--mode bypassPermissions`) | `ee17a0e (ee17a0ea-ec98-40e0-9280-12cd62871f01)` | `wks_88564a28b00bc590` / `WORKER djbclark-ade (workers)` / `worker fiefd-consult-fable` | Completed, dual-acked, archived. Verified `git 2.56.1` docs, `josh-project/josh` (`r26.08.28`), `fief-dev/fief`, PyPI names, `tendcf` `architecture-DEFINITIVE-v3.md` & `goal-file.schema.json` (`v9`). |
| **Consult 2 (Over-Engineering, Deduplication, & Migration Order)** | `pi/xai-oauth/grok-4.7` (xAI Grok 4.7 via Pi) | `d92f14e (d92f14e5-1f2a-452f-b652-6195679637ad)` | `wks_88564a28b00bc590` / `WORKER djbclark-ade (workers)` / `worker fiefd-consult-grok` | Completed, dual-acked, archived. Verified file sizes, function overlap across `release.py` / `ledger.py` / `overlay.py`, `route_agent.py` (`4,905` lines), and `ade_sched.py` (`4,503` lines). |

*(Both temporary worker sessions and their shared `WORKER djbclark-ade (workers)` workspace were dual-acked and archived cleanly after completion.)*

---

## 2. Consult 1 Summary & Disposition (Claude Fable 5.2)

Fable returned **8 HIGH**, **10 MEDIUM**, and **8 LOW** findings plus 6 operator decision prompts:

1. **HIGH-1 & HIGH-2 (VM-Less Capsule Pipeline Order & Byte Binding):** Caught that staging/rendering templates or expanding globs (`{{ module_root }}`, `skills/*`, `merge_strategy`) on the device *before* signature verification re-introduced Model A's device-side interpreter (`tendcf` D43) and bound names instead of bytes (`DC-11`).
   - **Disposition (Applied to `docs/04`):** Reordered pipeline strictly to `compile (all rendering at compile time to digest-bound bytes) -> sign -> validate (tendcf-validate) -> stage verified bytes (copy fallback, never hardlinks) -> re-verify digest -> activate`. Adopted unprivileged user-mode `cf-agent` (`~/.cfagent`) as the single executor rather than a custom symlink flipper, and split **Enforcing Mode** from explicit `not-yet-migrated` **Developer Link Mode**.
2. **HIGH-3 (`scope` Privilege, Agent-Writable Gate State, & Daily-Driver Ruling):** Caught that proposer-set `scope = "user"` violates `tendcf` §9.8 ("Privilege is validator-held"), that `~/.local/state/fiefd/` would be writable by the same agents it governs unless consent uses an unforgeable boundary (Touch ID via `sudo-ask` or root-owned baseline, explicitly excluded from auto-permit), and that activating on a daily-driver Mac amends `tendcf` §12 B6 sub 2.
   - **Disposition (Applied to `docs/04` & Section 5 Decision Q2):** Moved privilege derivation solely to validator-held path lists (`~/.claude/settings.json`, `~/.claude/hooks/`, `~/.local/bin/`, shell rc, `~/.ssh`, git config, `LaunchAgents`, secret declarations, and the fief state dir itself), added the unforgeable consent requirement, and logged daily-driver enforcement as an explicit operator decision.
3. **HIGH-4 & HIGH-5 (`fief adopt`, `rollback`, and `down` Consent Violations):** Caught that `fief adopt` could launder unauthorized host/agent edits or tokens into public repos, and that unconsented `rollback` / `down` breaks TUF high-water marks and `tendcf` §9.8 tombstones.
   - **Disposition (Applied to `docs/04`):** Restricted `fief adopt` to emitting redacted, secret-scanned candidate patches to private site storage (refusing privileged paths, routing back through `compile -> sign -> diff`; owned keys restore+log while unowned keys report). Restricted automatic revert strictly to *pre-applied* activation rollback before `doctor` passes; any older-generation move (within `schema_version` monotonicity rules) or teardown requires a new signed tombstone release (`state: "absent"`).
4. **HIGH-6 & HIGH-7 (Submodules in Linked Worktrees & Force-Pushed Fork Pins):** Verified `git-worktree` `BUGS` documentation warns against submodules in linked worktrees (`--new-workspace worktree` across 20+ agents), noted `git sparse-checkout set` already manages per-worktree config without non-existent `--worktree`/`--config` flags, and flagged orphaned/imposter SHAs on rebased forks with `shallow = true`.
   - **Disposition (Applied to `docs/01`, `docs/02`, `docs/05`, `AGENTS.md`):** Converted Ring 3 (`vendor/`) from ~20 submodules to a **declarative manifest registry (`manifests/topology.toml` + protected `fiefd-pin/<date>` reachable tags + base-branch URL allowlist CI check)** with no shallow clones on actively rebased forks.
5. **HIGH-8 (Write-Authority & D46(9d) Governance Tension on `tendcf` Import):** Flagged that merging `tendcf` into `djbclark-ade`'s lead-merge cadence violates D46(9d)'s strict pin-descent and required-review rules unless protected by path-scoped rulesets and dual commit+subtree pinning.
   - **Disposition (Applied to `docs/05` & Section 5 Decision Q1):** Held `tendcf` monorepo import pending explicit operator ruling and path-scoped ruleset design; kept Wave 0/1 non-destructive.
6. **MEDIUM-1 & MEDIUM-2 (License Accuracy & Public-Repo Leakage Scrub):** Corrected `handqa` (`GPL-3.0-or-later`, not MIT), `Obtainium` (`GPL-3.0`), `upstream-watch`/`RevengeQuickSwitcher` (unlicensed), and flagged relicensing decisions + REUSE `LICENSES/` layout. Caught private repo names, local machine hostname, local macOS home paths, numeric App ID, and no-op `lint.yml` check in the initial draft!
   - **Disposition (Applied repo-wide):** Scrubbed all private repo names, hostnames, local home-path literals, and private file names from `AGENTS.md` and `docs/01`–`05`; upgraded `.github/workflows/lint.yml` to fail closed on local home paths and private patterns.
7. **MEDIUM-3 through MEDIUM-10 & LOW Fixes:** Fixed `aiuse` Homebrew formula strategy (scoped tags + PyPI sdist tarball to prevent bundling GPL `tendcf` inside MIT `aiuse`), `git filter-repo` `#N` -> `owner/repo#N` rewrite callback + commit-map preservation, `ade-merge-ready` "one repo = one project" coupling, `sudo-secretspec` external `requires` isolation (not a `fief`-managed lifecycle capsule), schema `v11+` sequencing, `fief-dev/fief` / PyPI `fief` name collision, and doc corrections (`tendcf` `#63` & `#119` are closed/shipped, `audit_log.py` copies JCS inline, `fief` port conflict `7263` removed).

---

## 3. Consult 2 Summary & Disposition (xAI Grok 4.7)

Grok independently verified local line counts, function-level overlaps, and migration friction, delivering five decisive simplifications:

1. **Aggressive Cut on Submodule Sprawl (`docs/01` & `docs/03`):** Argued strongly against creating 5 new Ring 2 repos and 20 Ring 3 gitlinks upfront before multiple external consumers exist. Recommended extracting **only narrowed `frdminc/ci-offload` (`github-ci-run` + capacity fallback scripts)** in Wave 1 — explicitly leaving `release.py` files (`aiuse` `635` lines vs `sudo-secretspec` `2,209` lines only share `main` and `parse_args`), `gh-pr-wait` (`3,131` lines), `fork-steward`, `agent-guardrails`, and `append-ledger` (`audit_log.py` `3,474` lines) out of new standalone Python repos until real cross-consumer code exists (using shared Apache-2.0 wire JSON schemas for `append-ledger`, `android-fleet-kit`, and `secretspec.toml`).
   - **Disposition:** Adopted in `docs/01`, `docs/03`, and `docs/05`! Ring 2 stays lean (`handqa` + narrowed `ci-offload` + wire-format schemas initially).
2. **False-Friend & Real-Overlap Catches (`docs/03`):**
   - Caught overstated overlaps: `aiuse/ledger.py` vs `handqa/ledger.py`, `tendcf/tools/overlay.py` vs `handqa/overlay.py`, `tendcf` vs `sudo-secretspec` `common.schema.json`, and `release.py` scripts.
   - Caught real overlooked gaps: `secretspec.toml` declared across `djbclark-ade`, `aiuse`, and `sudo-secretspec` with no shared schema check; exact `route_agent.py` (`4,905` lines) quota-normalization split (`route_agent` calls `aiuse --available --json` as meter authority rather than moving routing into `aiuse`); `ade_sched.py` (`4,503` lines).
   - **Disposition:** All added to `docs/03`!
3. **Minimal Viable State-1 Capsule Scope (`docs/04`):** Warned that adding schema `v11+`, systemd/runit, `adopt`, Landlock, and multi-OS packaging simultaneously would drown `tendcf` State 1. Proposed a concrete **Minimal State-1 Capsule Boundary**: one user-scope capsule (`djbclark-ade` dry-run on one Mac canary), symlink collision proofs + `managed-links.tsv` + read-only `doctor`, deferring `ade_sched.py`, `adopt`, multi-OS services, and Linux Landlock to State 2/3.
   - **Disposition:** Added as the dedicated **Minimal State-1 Cut** section in `docs/04` and Wave 4 in `docs/05`.
4. **In-Place PR Cleanup Before Any Subtree Import (`docs/05`):** Re-ordered Waves 0–4 so open PRs and critical fixes (`tendcf#150` & `#98`, `sudo-secretspec#9/#20/#22/#26`, `aiuse#64/#66/#67/#68`, `ShizukuTendCF#44` & rebase) finish cleanly in their existing repos before any `git filter-repo` subtree move — and placed `djbclark-ade` and `aiuse` after `ci-offload` stabilization so live agent claims and Homebrew formulas never break mid-flight.
5. **Naming & Scope Picks:** Endorsed **`Declarative`** (`Freedom Included Electronics Fleet, Declarative`) for `-d`, and recommended excluding hardware/games (`PalmChord`, `ssmaxx-pub`, `wristchess*`, `physiboard`, `VESTI`), `plektra-djbclark`, and legacy `herdr*` from default profiles.

---

## 4. Cross-Consult Synthesis: Consensus vs. Divergences

| Topic | Fable 5.2 Position | Grok 4.7 Position | Integrated Plan Ruling |
|---|---|---|---|
| **Ring 3 (`vendor/`) as 20+ Submodules** | Rejects submodules in linked worktrees (`git-worktree` BUGS); use `manifests/topology.toml` + sibling checkouts. | Rejects ~20 gitlinks as N+1 bump sprawl; use `manifests/topology.toml` catalog. | **Full Consensus -> Adopted:** `manifests/topology.toml` registry + reachable `fiefd-pin/` tags; zero Ring 3 gitlinks in `fiefd`. |
| **5 Proposed Ring 2 Repos** | Extract narrowed `ci-offload` only; `append-ledger` & `android-fleet-kit` as wire schemas/fixtures; `aiuse` fits Ring 2 rubric. | Extract `ci-offload` (`github-ci-run` scripts) only; keep `append-ledger` in `tendcf` + publish JSON schema; defer others until 2 real callers. | **Full Consensus -> Adopted:** Wave 1 creates `frdminc/ci-offload` only (Action/CLI, no `release.py`/`gh-pr-wait`) + publishes shared JSON schemas; keeps `handqa` independent. |
| **User-Scope VM-Less Execution (`docs/04`)** | Must render everything at compile time to digest-bound bytes + use unprivileged `cf-agent`; root/Touch-ID consent boundary + no unconsented `adopt`/`rollback`/`down`. | Keep `fief` State 1 minimal (dry-run user symlink collisions on Mac canary; defer `adopt`, `ade_sched`, multi-OS, Landlock to State 2/3). | **Complementary -> Both Adopted:** `docs/04` enforces Fable's trust invariants AND stages rollout via Grok's minimal State-1 boundary. |
| **Importing `tendcf` into `fiefd`** | Advises keeping `tendcf` external (or gating `projects/tendcf/{schema,tools,policy}` with strict path-scoped human review + D46(9d) amendment). | Import `tendcf` first in Wave 2 only after `PR #150` merges and a quiet week; keep `djbclark-ade` last. | **Deferred to Operator (`/steps` Decision 1):** Both routes documented cleanly in `docs/05` with exact guardrails if imported. |
| **`aiuse` Placement** | By rubric (PyPI/Homebrew/MIT), `aiuse` belongs in Ring 2 (or uses scoped tags + PyPI sdist formula). | Keep in Ring 1 later in Wave 2 once tap/PyPI transition is ready. | **Documented in Decision 4 below** for operator ruling. |

---

## 5. Open Scope Decisions (Ready for `/steps`)

These prioritized decisions are ready to walk through one at a time via `/steps`:

| # | Decision | Options (Recommended First) | Impact |
|---|---|---|---|
| **1** | **Include `tendcf` inside `fiefd/projects/tendcf/` vs. keep `frdminc/tendcf` external with a contract?** | `1. Keep frdminc/tendcf external for State 1 (Recommended)` (preserves D46(9d) pin-descent & human-review governance while `fiefd` pilots `ci-offload` + `djbclark-ade`/`aiuse`) · `2. Import into fiefd/projects/tendcf/ in Wave 2` (with path-scoped ruleset on `schema/`, `tools/`, `policy/` and `site.lock` subtree-digest pinning) | Governs Wave 2 and D46(9d) amendment need. |
| **2** | **`-d` expansion & CLI/package naming (given `fief-dev/fief` and PyPI `fief` collisions)?** | `1. Freedom Included Electronics Fleet, Declarative — CLI & package named fiefd (Recommended)` (`fiefd` is free on PyPI; avoids daemon implication against D45) · `2. ... Distribution (fiefd)` · `3. ... Daemon (fiefd)` · `4. Keep short local CLI alias fief alongside fiefd package` | Finalizes branding & PyPI namespace. |
| **3** | **Daily-driver workstation (`scope: user`) enforcement vs. `tendcf` §12 B6 sub 2 (`dry-run` only)?** | `1. Keep daily-driver Mac dry-run only in State 1; enforce user-scope capsule first on Mac VM / test host (Recommended)` · `2. Amend B6 sub 2 to allow Touch-ID-consented unprivileged cf-agent user-scope apply on daily-driver Mac` | Determines Wave 4 acceptance criteria. |
| **4** | **`aiuse` placement & standalone release packaging?** | `1. Keep frdminc/aiuse (moved from personal account) as Ring 2 submodule OR publish via scoped monorepo tags + PyPI sdist Homebrew formula (Recommended)` · `2. Ring 1 subtree + Josh read-only mirror` | Preserves MIT license isolation & PyPI/Homebrew continuity. |
| **5** | **Relicensing rule for cross-project shared code (`handqa` GPL-3.0-or-later, `tendcf` GPL-3.0-or-later, `Obtainium` GPL-3.0, `ShizukuPlus`/`sudo-secretspec` Apache-2.0)?** | `1. Share wire JSON schemas/test vectors permissively (Apache-2.0/MIT) while keeping GPL tools in GPL repos and ci-offload scripts MIT/Apache-2.0 (Recommended)` · `2. Operator explicitly relicenses extracted utility files as copyright holder under REUSE LICENSES/` | Prevents accidental GPL/Apache mixing. |
| **6** | **Borderline & legacy repositories (`PalmChord`, `ssmaxx-pub`, `wristchess-*`, `physiboard`, `plektra-djbclark`, `superbrain`, `VESTI`, `Thaw`, `right-folder`, `herdr*`, `RevengeQuickSwitcher`)?** | `1. Exclude hardware/external-app/legacy Herdr repos from fiefd; keep external or archive as appropriate (Recommended)` · `2. Include non-hardware personal apps under an optional extra/ profile` | Keeps `fiefd` focused on config mgmt + agent fleet. |
| **7** | **MIT/SIPB skills bundled inside `djbclark-ade/skills/` (`forgejo`, `forgejo-ci`, `hyades-docker`, `sipb-llm-bench`, `barnowl`)?** | `1. Exclude/strip MIT-specific skills during djbclark-ade import so MIT/SIPB tooling stays on MIT Forgejo (Recommended)` · `2. Keep generic skill wrappers in fiefd while leaving Forgejo repos external` | Honors clean MIT Forgejo separation. |
| **8** | **Update `frdminc/START-HERE-djbclark-frdminc` index?** | `1. Add frdminc/fiefd summary row to START-HERE README.md in a dedicated PR/commit (Recommended)` · `2. Wait until Wave 1 ci-offload ships` | Keeps public repo directory accurate. |
