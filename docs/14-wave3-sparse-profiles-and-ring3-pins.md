# 14 — Wave 3 Sparse Profiles, Ring 3 Inventory, and Pin Verification

> **Status:** Draft planning and empirical verification record for [`frdminc/fiefd#4`](https://github.com/frdminc/fiefd/issues/4) (`2026-12-20`), based on `main` at `7bb4ef0`. Documentation only: no repositories were archived, deleted, renamed, or tagged, no `manifests/` files were created, and no GitHub rulesets were modified. Channel semantics (`stable` / `RC` / `edge` / `dev`), post-apply rollback, and the fictional `.invalid` `manifests/topology.toml` specimen are covered in sibling draft [`#48`](https://github.com/frdminc/fiefd/pull/48) (as of `2026-12-20`) and are not duplicated here.

Repository counts and numbered source citations refer to the historical [`7bb4ef0` snapshot](https://github.com/frdminc/fiefd/tree/7bb4ef0801532d38301175e92ff071b593557ff2); recheck current policy and inventory before executing the wave.

Related documents (current links): [AGENTS.md](../AGENTS.md), [README.md](../README.md), [REUSE.toml](../REUSE.toml), [docs/01](01-vision-and-git-topology.md), [docs/02](02-project-inventory-and-post-queue-state.md), [docs/05](05-project-change-recommendations-and-migration.md), [docs/06](06-frontier-consults-and-open-questions.md), and [`.github/workflows/lint.yml`](../.github/workflows/lint.yml).

---

## 1. Live Ring 3 Patched Third-Party Fork & Dormant-Fork Inventory (`2026-12-20`)

Queried read-only on `2026-12-20` via:

- `gh repo list frdminc --limit 500 --json name,visibility,isFork,isArchived,defaultBranchRef,pushedAt,parent,description` (only `118` `PUBLIC` repos included, matching `GET /orgs/frdminc` `.public_repos = 118`; see [AGENTS.md](../AGENTS.md) and [docs/02](02-project-inventory-and-post-queue-state.md)).
- Batched GitHub GraphQL metadata + `GET /repos/<owner>/<repo>/git/matching-refs/tags/fiefd-pin` for every repository in Tables 1A–1E (`67` existing query hits across `64` distinct repositories plus `1` HTTP `404` for `frdminc/secretspec-sqlite`, because `djbclark/aiuse`, `djbclark/ops-djbclark`, and `djbclark/djbclark-ade` redirect to `frdminc/*`).
- `GET /repos/<parent>/compare/<parent-default>...<owner>:<fork-default>` for fork divergence (`+ahead/-behind`).

Across the `118` public `frdminc` repositories, **`59` are forks** (`56` unarchived, `3` archived: `Shizuku-API`, `pi-grok`, `secretspec`) and `59` are non-forks (`58` unarchived, `1` archived: `nix2cf`). **Zero** of the `64` distinct existing repositories queried — and `frdminc/fiefd` itself (`0` tags total) — carry any `refs/tags/fiefd-pin/*` tag as of `2026-12-20`.

**Classification key** (recommendations only — operator approval required before any archive, prune, or pin):
- `active-pin`: enroll in `manifests/topology.toml` and tag `fiefd-pin/<date>` once Wave 3 starts.
- `absorbed/archive-candidate`: already archived, or consolidation/retirement candidate pending operator gate checks.
- `dormant-prune-candidate`: `+0` commits ahead of parent default branch (or dropped/inactive) — verify non-default topic branches and local checkouts before excluding or archiving.
- `external-not-in-frdminc`: missing under `frdminc/` (HTTP `404`) or canonical outside `frdminc/`.

Summary across the **`38` Ring 3 fork entries** named in [docs/02](02-project-inventory-and-post-queue-state.md) lines 47–49 (Tables 1A–1C): **`14` `active-pin`**, **`2` `absorbed/archive-candidate`**, and **`22` `dormant-prune-candidate`**.

### 1A. Core Fleet, Security, and CFEngine Forks (`10` entries)

| Repo | Vis | Fork (parent) | Arch | Default branch @ HEAD (commit date) | vs parent | Open PR / Iss | `fiefd-pin/*` | Classification | Notes |
|---|---|---|---|---|---:|---:|---:|---|---|
| `frdminc/sudo-secretspec` | PUBLIC | yes (`cachix/secretspec`) | no | `sudo-main` @ `a13d2efe22a2` (2026-12-18) | `+529/-87` | 19 / 20 | `0` | `active-pin` | Default `sudo-main`; managed outside capsule teardown (`docs/04`) |
| `frdminc/ShizukuPlus` | PUBLIC | yes (`thejaustin/ShizukuPlus`) | no | `master` @ `a4ecb5a2fba5` (2026-12-01) | `+11/-130` | 2 / 7 | `0` | `active-pin` | Consolidation sits on non-default `fleet` (`bc0eabe2654e`, `2026-12-15`), not `master` |
| `frdminc/ShizukuTendCF` | PUBLIC | yes (`thedjchi/Shizuku`) | no | `master` @ `e7b444ec6b8d` (2026-12-14) | `+3644/-1334` | 1 / 0 | `0` | `absorbed/archive-candidate` | Staged on `ShizukuPlus` `archive/shizukutendcf-master-20261214`; archive on HOLD (`docs/05:20`) |
| `frdminc/Shizuku-API` | PUBLIC | yes (`thedjchi/Shizuku-API`) | yes | `master` @ `fa4e6a95084e` (2026-05-14) | `+0/-0` | 0 / 0 | `0` | `absorbed/archive-candidate` | Already archived |
| `frdminc/Obtainium` | PUBLIC | yes (`ImranR98/Obtainium`) | no | `main` @ `873d847518ac` (2026-12-01) | `+30/-107` | 0 / 0 | `0` | `active-pin` | Active fleet fork |
| `frdminc/core` | PUBLIC | yes (`cfengine/core`) | no | `master` @ `b9a5c7acc20f` (2026-11-26) | `+0/-36` | 24 / 57 | `0` | `active-pin` | Canonical CFEngine fork; 24 open PRs, non-default branches pushed `2026-12-16` |
| `frdminc/libntech` | PUBLIC | yes (`NorthernTechHQ/libntech`) | no | `master` @ `3c2147919c60` (2026-08-20) | `+0/-5` | 10 / 9 | `0` | `active-pin` | Canonical CFEngine fork; 10 open PRs, non-default branches pushed `2026-12-15` |
| `frdminc/termux-packages` | PUBLIC | yes (`termux/termux-packages`) | no | `master` @ `3d393948b9ce` (2026-10-18) | `+0/-4203` | 0 / 0 | `0` | `dormant-prune-candidate` | `+0` on `master`; verify 77 branches before pruning |
| `frdminc/bcfg3` | PUBLIC | yes (`bcfg3/bcfg3`) | no | `main` @ `fb1abbe2a4a6` (2026-05-28) | `+0/-7` | 0 / 0 | `0` | `dormant-prune-candidate` | `+0` on `main`; verify 2 branches before pruning |
| `frdminc/AutoJs6` | PUBLIC | yes (`SuperMonster003/AutoJs6`) | no | `master` @ `27a1f2f7881c` (2026-07-22) | HTTP `404` | 0 / 0 | `0` | `dormant-prune-candidate` | Dropped/inactive `2026-12-13` (`docs/02:47`); compare HTTP `404` (no common ancestor); 11 branches incl. `feature/fleet-profile-553` |

### 1B. Agent Harness & Plugin Forks (`9` entries)

| Repo | Vis | Fork (parent) | Arch | Default branch @ HEAD (commit date) | vs parent | Open PR / Iss | `fiefd-pin/*` | Classification | Notes |
|---|---|---|---|---|---:|---:|---:|---|---|
| `frdminc/paseo` | PUBLIC | yes (`getpaseo/paseo`) | no | `main` @ `077fb24676a9` (2026-12-19) | `+354/-526` | 7 / 2 | `0` | `active-pin` | Active fork (`+354/-526`) |
| `frdminc/paseo-plugins-omercnet` | PUBLIC | yes (`omercnet/paseo-plugins`) | no | `main` @ `f4d1a9fc492d` (2026-12-09) | `+4/-97` | 1 / 0 | `0` | `active-pin` | Active fork (`+4/-97`, 1 open PR) |
| `frdminc/paseo-plugins-gpambrozio` | PUBLIC | yes (`gpambrozio/paseo-plugins`) | no | `main` @ `b990f96dbca7` (2026-10-22) | `+0/-14` | 1 / 0 | `0` | `active-pin` | 1 open PR, 16 branches pushed `2026-12-14` |
| `frdminc/paseo-baton` | PUBLIC | yes (`dennyferra/paseo-baton`) | no | `main` @ `2fc9a88f869f` (2026-11-29) | `+5/-0` | 1 / 0 | `0` | `active-pin` | Active fork (`+5/-0`, 1 open PR) |
| `frdminc/paseo-session-recovery` | PUBLIC | yes (`sm1ee/paseo-session-recovery`) | no | `main` @ `0cafe4ebc94c` (2026-11-30) | `+12/-1` | 0 / 0 | `0` | `active-pin` | Active fork (`+12/-1`) |
| `frdminc/paseo-transcript-search` | PUBLIC | yes (`tomgrin10/paseo-transcript-search`) | no | `main` @ `2db8a5311c96` (2026-12-01) | `+4/-32` | 0 / 0 | `0` | `active-pin` | Active fork (`+4/-32`) |
| `frdminc/better-paseo` | PUBLIC | yes (`RoundRedDot/better-paseo`) | no | `main` @ `4456aed71e34` (2026-12-19) | `+10/-31` | 0 / 0 | `0` | `active-pin` | Active fork (`+10/-31`) |
| `frdminc/hermes-agent` | PUBLIC | yes (`NousResearch/hermes-agent`) | no | `main` @ `63816035561b` (2026-12-10) | `+96/-8152` | 1 / 5 | `0` | `active-pin` | Active fork (`+96/-8152`, 1 open PR) |
| `frdminc/CodexBar` | PUBLIC | yes (`steipete/CodexBar`) | no | `main` @ `a26ca57b5186` (2026-11-21) | `+0/-310` | 0 / 0 | `0` | `dormant-prune-candidate` | PR-only fork kept unpinned; runtime dependency `steipete/CodexBar` is `external-not-in-frdminc` (`docs/02:48`) |

### 1C. Utility / Tooling Forks (`19` entries)

| Repo | Vis | Fork (parent) | Arch | Default branch @ HEAD (commit date) | vs parent | Open PR / Iss | `fiefd-pin/*` | Classification | Notes |
|---|---|---|---|---|---:|---:|---:|---|---|
| `frdminc/Graft` | PUBLIC | yes (`trailhq/Trail-Code`) | no | `main` @ `80692e5ad0bc` (2026-09-25) | `+0/-343` | 0 / 0 | `0` | `dormant-prune-candidate` | `+0` on default branch |
| `frdminc/rtk` | PUBLIC | yes (`rtk-ai/rtk`) | no | `develop` @ `0eddb84bbd7f` (2026-10-11) | `+0/-872` | 0 / 0 | `0` | `dormant-prune-candidate` | `+0` on default branch |
| `frdminc/plocate-macos` | PUBLIC | yes (`ylluminate/plocate-macos`) | no | `main` @ `0b980fee5308` (2026-03-02) | `+0/-0` | 0 / 0 | `0` | `dormant-prune-candidate` | `+0` on default branch |
| `frdminc/bottom` | PUBLIC | yes (`ClementTsang/bottom`) | no | `main` @ `4b6a033f4307` (2026-10-31) | `+0/-63` | 0 / 2 | `0` | `dormant-prune-candidate` | `+0` on default branch; 2 open issues — inspect before pruning |
| `frdminc/cline` | PUBLIC | yes (`cline/cline`) | no | `main` @ `dab482348ffd` (2026-10-26) | `+0/-118` | 0 / 0 | `0` | `dormant-prune-candidate` | `+0` on default branch |
| `frdminc/litellm` | PUBLIC | yes (`BerriAI/litellm`) | no | `litellm_internal_staging` @ `4e191273508e` (2026-08-22) | `+0/-15563` | 0 / 0 | `0` | `dormant-prune-candidate` | `+0` on default branch; `pushedAt` newer than default branch — inspect non-default branches before pruning |
| `frdminc/litellm-docs` | PUBLIC | yes (`BerriAI/litellm-docs`) | no | `main` @ `ea2e448d0bee` (2026-08-22) | `+0/-1999` | 0 / 0 | `0` | `dormant-prune-candidate` | `+0` on default branch; `pushedAt` newer than default branch — inspect non-default branches before pruning |
| `frdminc/firecrawl` | PUBLIC | yes (`firecrawl/firecrawl`) | no | `main` @ `5b355150afc7` (2026-10-14) | `+0/-599` | 0 / 0 | `0` | `dormant-prune-candidate` | `+0` on default branch |
| `frdminc/crush` | PUBLIC | yes (`charmbracelet/crush`) | no | `main` @ `cc4ae317b944` (2026-09-21) | `+0/-978` | 0 / 0 | `0` | `dormant-prune-candidate` | `+0` on default branch |
| `frdminc/orca` | PUBLIC | yes (`stablyai/orca`) | no | `main` @ `7468e9cccb35` (2026-09-26) | `+0/-23044` | 0 / 0 | `0` | `dormant-prune-candidate` | `+0` on default branch; `pushedAt` newer than default branch — inspect non-default branches before pruning |
| `frdminc/coding_agent_account_manager` | PUBLIC | yes (`Dicklesworthstone/coding_agent_account_manager`) | no | `main` @ `73f93c6f094c` (2026-10-08) | `+0/-314` | 0 / 0 | `0` | `dormant-prune-candidate` | `+0` on default branch |
| `frdminc/openusage` | PUBLIC | yes (`janekbaraniewski/openusage`) | no | `main` @ `299e3dbffb5a` (2026-10-11) | `+0/-53` | 0 / 0 | `0` | `dormant-prune-candidate` | `+0` on default branch |
| `frdminc/ralph-tui` | PUBLIC | yes (`subsy/ralph-tui`) | no | `main` @ `8191b80182c0` (2026-05-13) | `+0/-225` | 0 / 0 | `0` | `dormant-prune-candidate` | `+0` on default branch |
| `frdminc/refined-antigravity-acp` | PUBLIC | yes (`simonepri/refined-antigravity-acp`) | no | `main` @ `7590d40d170b` (2026-10-03) | `+0/-118` | 0 / 0 | `0` | `dormant-prune-candidate` | `+0` on default branch |
| `frdminc/bb` | PUBLIC | yes (`get-bb/bb`) | no | `main` @ `ee36dfda7815` (2026-10-17) | `+0/-1983` | 0 / 0 | `0` | `dormant-prune-candidate` | `+0` on default branch |
| `frdminc/tgcli` | PUBLIC | yes (`tksohishi/tgcli`) | no | `main` @ `5bd4f8d95838` (2026-07-26) | `+0/-40` | 0 / 0 | `0` | `dormant-prune-candidate` | `+0` on default branch |
| `frdminc/claude-code-mods` | PUBLIC | yes (`hamzafer/claude-code-mods`) | no | `main` @ `77f1ebcd5d22` (2026-10-16) | `+0/-90` | 0 / 0 | `0` | `dormant-prune-candidate` | `+0` on default branch |
| `frdminc/KIRA` | PUBLIC | yes (`krafton-ai/KIRA`) | no | `main` @ `3acf50626d61` (2026-11-29) | `+4/-0` | 0 / 0 | `0` | `active-pin` | Only Utility/Tooling fork ahead of parent default branch (`+4/-0`) |
| `frdminc/pi-goal` | PUBLIC | yes (`Michaelliv/pi-goal`) | no | `main` @ `3f100be54344` (2026-06-21) | `+0/-0` | 0 / 0 | `0` | `dormant-prune-candidate` | `+0` on default branch; `pushedAt` newer than default branch — inspect non-default branches before pruning |

### 1D. HTTP `404`, Personal-Account, Consolidation/Archive, and Unlisted Related Repos

| Repo | Vis | Fork (parent) | Arch | Default branch @ HEAD (commit date) | vs parent | Open PR / Iss | `fiefd-pin/*` | Classification | Notes |
|---|---|---|---|---|---:|---:|---:|---|---|
| `frdminc/secretspec-sqlite` | HTTP `404` | — | — | — | — | — | — | `external-not-in-frdminc` | Does not exist under `frdminc/`; see `djbclark/secretspec-sqlite` |
| `djbclark/secretspec-sqlite` | PUBLIC | yes (`cachix/secretspec`) | no | `main` @ `b3b9fe7ae9e8` (2026-12-16) | `+20/-13` | 0 / 2 | `0` | `external-not-in-frdminc` | Also `absorbed/archive-candidate` once `cachix/secretspec#487` resolves (`docs/05:64`) |
| `frdminc/secretspec` | PUBLIC | yes (`cachix/secretspec`) | yes | `main` @ `74e4dfdd3ac1` (2026-12-01) | `+0/-406` | 0 / 0 | `0` | `absorbed/archive-candidate` | Already archived upstream mirror |
| `frdminc/pi-grok` | PUBLIC | yes (`stnly/pi-grok`) | yes | `main` @ `a5817666500f` (2026-10-23) | `+0/-2` | 0 / 0 | `0` | `absorbed/archive-candidate` | Already archived; omitted from `docs/02` |
| `frdminc/nix2cf` | PUBLIC | no | yes | `master` @ `cb3cb23806d2` (2026-11-13) | — | 0 / 0 | `0` | `absorbed/archive-candidate` | Already archived; folded into `tendcf` |
| `frdminc/paseo-plugin-dann-workspace-accent` | PUBLIC | no | no | `main` @ `d0e3ce44a4a4` (2026-11-29) | — | 0 / 0 | `0` | `absorbed/archive-candidate` | Disabled per `docs/02:57`, still `isArchived=false` |
| `frdminc/claude-orchestration-skills` | PUBLIC | no | no | `master` @ `e2c74679019a` (2026-11-29) | — | 0 / 0 | `0` | `absorbed/archive-candidate` | Redirected from `djbclark/`; still `isArchived=false` (`docs/02:56`) |
| `frdminc/ops-djbclark` | PUBLIC | no | no | `master` @ `f46f4d4a7e79` (2026-11-29) | — | 0 / 1 | `0` | `absorbed/archive-candidate` | 1 open issue; still `isArchived=false` (`docs/02:56`) |
| `frdminc/warpbuild-pilot` | PUBLIC | no | no | `main` @ `53f5a3f27e33` (2026-11-29) | — | 0 / 0 | `0` | `absorbed/archive-candidate` | Still `isArchived=false` (`docs/02:56`) |
| `frdminc/paseo-reopen-archived` | PUBLIC | yes (`saratscheff/paseo-reopen-archived`) | no | `main` @ `a53118dd6451` (2026-10-15) | `+0/-0` | 0 / 0 | `0` | `dormant-prune-candidate` | Omitted from `docs/02`; `+0/-0` on `main`, `pushedAt` `2026-12-16` |
| `frdminc/paseo-transfer` | PUBLIC | yes (`tomgrin10/paseo-transfer`) | no | `main` @ `1e4e326ffeb1` (2026-11-26) | `+0/-47` | 0 / 0 | `0` | `dormant-prune-candidate` | Omitted from `docs/02`; `+0/-47` on `main`, 11 branches |
| `frdminc/paseo-vitals` | PUBLIC | yes (`tomgrin10/paseo-vitals`) | no | `main` @ `d81ce82e550b` (2026-11-05) | `+0/-56` | 0 / 0 | `0` | `dormant-prune-candidate` | Omitted from `docs/02`; `+0/-56` on `main`, 5 branches |
| `frdminc/libkrun` | PUBLIC | yes (`libkrun/libkrun`) | no | `main` @ `a1e5398dab8e` (2026-10-20) | `+0/-302` | 0 / 0 | `0` | `dormant-prune-candidate` | Omitted from `docs/02`; `+0/-302` on `main`, 7 branches |
| `frdminc/libkrunfw` | PUBLIC | yes (`libkrun/libkrunfw`) | no | `main` @ `0197bbc420fd` (2026-11-26) | `+0/-8` | 0 / 0 | `0` | `dormant-prune-candidate` | Omitted from `docs/02`; `+0/-8` on `main`, 3 branches |
| `frdminc/lamda` | PUBLIC | yes (`firerpa/lamda`) | no | `10` @ `e91a88f5e757` (2026-11-15) | `+0/-2` | 0 / 0 | `0` | `dormant-prune-candidate` | Omitted from `docs/02`; `+0/-2` on `10`, 6 branches |
| `frdminc/paseo-go-to-session` | PUBLIC | no | no | `master` @ `e9ff6bc2d6b7` (2026-12-10) | — | 0 / 0 | `0` | `dormant-prune-candidate` | Non-fork Paseo helper; confirm active use before adding to registry |
| `frdminc/paseo-nix` | PUBLIC | no | no | `main` @ `65b2e6df5597` (2026-12-18) | — | 0 / 0 | `0` | `active-pin` | Non-fork Nix packaging repo (`docs/02:89`); confirm registry role |
| `frdminc/rex-paseo` | PUBLIC | no | no | `main` @ `99894cbef2d2` (2026-12-05) | — | 0 / 0 | `0` | `dormant-prune-candidate` | Non-fork Paseo helper; confirm active use before adding to registry |
| `frdminc/openusage-robinebers` | PUBLIC | no | no | `main` @ `e892318f54ee` (2026-12-04) | — | 2 / 0 | `0` | `dormant-prune-candidate` | Non-fork repo; 2 open PRs — confirm ownership/registry role |

*Excluded public forks accounting (`13` of `59` public `frdminc` forks):* per Ruling 6 ([docs/06](06-frontier-consults-and-open-questions.md) §5) and [docs/02](02-project-inventory-and-post-queue-state.md) lines 58–59, the remaining `13` public forks stay outside `manifests/topology.toml`: `frdminc/VESTI`, `frdminc/barnowl`, `frdminc/collie`, `frdminc/herdr`, `frdminc/herdr-park`, `frdminc/paseo4herdr`, `frdminc/physiboard`, `frdminc/picasa`, `frdminc/plektra-djbclark`, `frdminc/right-folder`, `frdminc/snipe`, `frdminc/superbrain`, `frdminc/wastebin`. (`38` in Tables 1A–1C + `8` unlisted/archived forks in Table 1D + `13` excluded = `59` public forks.)

### 1E. Standalone First-Party & Ring 2 Registry Context (Non-Forks)

Included for completeness because Wave 3 also pins standalone first-party repos ([docs/05](05-project-change-recommendations-and-migration.md) line 86; [docs/06](06-frontier-consults-and-open-questions.md) §6 rows 17–18):

| Repo | Vis | Fork (parent) | Arch | Default branch @ HEAD (commit date) | vs parent | Open PR / Iss | `fiefd-pin/*` | Classification | Notes |
|---|---|---|---|---|---:|---:|---:|---|---|
| `frdminc/tendcf` | PUBLIC | no | no | `master` @ `4c193958272f` (2026-12-19) | — | 20 / 13 | `0` | `active-pin` | Standalone first-party (`docs/06` §6 row 17) |
| `frdminc/djbclark-ade` | PUBLIC | no | no | `master` @ `2f8f95ff9df2` (2026-12-20) | — | 38 / 62 | `0` | `active-pin` | Standalone first-party (`docs/06` §6 row 17); redirect from `djbclark/` |
| `frdminc/fiefd-schemas` | PUBLIC | no | no | `main` @ `dbea78eacb99` (2026-12-13) | — | 0 / 0 | `0` | `active-pin` | Standalone wire schemas; has `v0.1.0` tag, `0` `fiefd-pin/*` tags |
| `frdminc/ci-offload` | PUBLIC | no | no | `main` @ `0f568d508e53` (2026-12-14) | — | 0 / 0 | `0` | `active-pin` | Ring 2 standalone module (`docs/05:21`) |
| `frdminc/handqa` | PUBLIC | no | no | `main` @ `ea6900c4e154` (2026-12-13) | — | 3 / 3 | `0` | `active-pin` | Ring 2 standalone module (`docs/02:37`) |
| `frdminc/aiuse` | PUBLIC | no | no | `main` @ `c57d401918ff` (2026-12-19) | — | 19 / 10 | `0` | `active-pin` | Ring 2 standalone module; redirect from `djbclark/` (`docs/05:17`) |
| `frdminc/homebrew-aiuse` | PUBLIC | no | no | `main` @ `527f99a0e31e` (2026-12-19) | — | 0 / 0 | `0` | `active-pin` | Companion Homebrew tap (`docs/05:17`) |
| `frdminc/homebrew-sudo-secretspec` | PUBLIC | no | no | `main` @ `d315a536188b` (2026-12-13) | — | 0 / 0 | `0` | `active-pin` | Companion Homebrew tap |

*(Also outside `frdminc/`: the upstream SecretSpec JSON schema `https://secretspec.dev/schema/secretspec.schema.json`, to be vendored with its SHA-256 digest in `manifests/topology.toml` rather than cloned as a repo; see [docs/06](06-frontier-consults-and-open-questions.md) §6 row 18.)*

---

## 2. Cone-Mode Sparse-Checkout Profile Contract (`manifests/profiles/*.toml`)

Because `tendcf` and `djbclark-ade` remain standalone sibling checkouts (2026-12-10 MODIFY ruling, [docs/06](06-frontier-consults-and-open-questions.md) §6 row 17), sparse cones inside `frdminc/fiefd` cover only hub paths (`docs/`, `manifests/`, optional `packages/`, and optional leaf `projects/` subtrees once any Wave 2 leaf import happens). `manifests/` does **not** exist on `main` yet; adding it will require REUSE 3.3 coverage because [REUSE.toml](../REUSE.toml) line 16 matches `["*", ".github/**", "docs/**", "site/**"]` (`*` does not cross `/`), so unannotated files under `manifests/` will fail `reuse lint` until they carry SPDX headers, a nested `manifests/REUSE.toml`, or a deliberate root `REUSE.toml` entry.

### 2.1 Proposed Profile Layouts

All three TOML examples below were syntax-validated with Python 3.12 stdlib `tomllib`. (`paths` list hub cone directories; `registry_refs` name standalone sibling entries in `manifests/topology.toml` and are never git submodules.)

```toml
# Proposed schema: manifests/profiles/minimal.toml
schema_version = 1
profile = "minimal"
description = "Hub docs, manifests, site, and governance only; zero Ring 1 project paths."
sparse_mode = "cone"

# Cone-mode directory prefixes inside frdminc/fiefd (root files are always included).
paths = [
  "docs",
  "manifests",
  "site",
]

# Standalone sibling checkouts (resolved from manifests/topology.toml; never submodules).
registry_refs = [
  "fiefd-schemas",
]
```

```toml
# Proposed schema: manifests/profiles/ade.toml
schema_version = 1
profile = "ade"
description = "Agent orchestration and optional Paseo plugin Ring 1 leaf paths."
sparse_mode = "cone"

paths = [
  "docs",
  "manifests",
  "packages/fief-paseo-runtime",
  "projects/paseo-plugin-questions-please",
  "projects/paseo-runner",
]

# Standalone sibling checkouts (tendcf and djbclark-ade are never imported; MODIFY 2026-12-10).
registry_refs = [
  "tendcf",
  "djbclark-ade",
  "fiefd-schemas",
  "ci-offload",
  "aiuse",
  "sudo-secretspec",
  "paseo",
  "paseo-plugins-omercnet",
  "paseo-plugins-gpambrozio",
  "paseo-baton",
  "paseo-session-recovery",
  "paseo-transcript-search",
  "better-paseo",
  "hermes-agent",
  "core",
  "libntech",
]
```

```toml
# Proposed schema: manifests/profiles/android.toml
schema_version = 1
profile = "android"
description = "Android fleet tooling and optional Ring 1 icon generator leaf path."
sparse_mode = "cone"

paths = [
  "docs",
  "manifests",
  "projects/android-text-integrated-icons",
]

# Standalone sibling checkouts (Ring 3 forks + Ring 2 handqa + wire schemas).
registry_refs = [
  "tendcf",
  "fiefd-schemas",
  "handqa",
  "ShizukuPlus",
  "Obtainium",
  "core",
  "libntech",
]
```

Notes on contract rules:
- `sparse_mode` MUST be `"cone"` (no arbitrary gitignore-style non-cone patterns).
- Root-level files (`AGENTS.md`, `CLAUDE.md`, `README.md`, `REUSE.toml`, `LICENSE`, `SECURITY.md`) are materialized automatically by cone mode; profile `paths` only list directory prefixes.
- `registry_refs` MUST match keys declared in `manifests/topology.toml`; a future `fiefd` CLI resolves them to sibling checkouts outside the `fiefd` git tree (never under `vendor/`).
- Optional Ring 1 paths (`projects/*`, `packages/*`) that do not exist yet on `main` are harmless in cone patterns (Git records the prefix cleanly), though CI profile tests should assert non-empty materialization only after a leaf project lands.

### 2.2 Linked-Worktree Sparse-Checkout Workflow

```bash
# 1. Partial cone-mode clone (use full clone without --filter=blob:none in offline CI)
git clone --filter=blob:none --no-checkout --sparse https://github.com/frdminc/fiefd.git
git -C fiefd sparse-checkout set --cone docs manifests site
git -C fiefd checkout main

# 2. Enable per-worktree config ONCE on the shared repository
git -C fiefd config extensions.worktreeConfig true

# 3. Create isolated linked worktrees with independent cones (no --worktree flag exists)
git -C fiefd worktree add -b slice-ade ../wt-ade main
git -C wt-ade sparse-checkout set --cone docs manifests projects/paseo-plugin-questions-please projects/paseo-runner packages/fief-paseo-runtime

git -C fiefd worktree add -b slice-android ../wt-android main
git -C wt-android sparse-checkout set --cone docs manifests projects/android-text-integrated-icons
```

Never pass `--recurse-submodules` with sparse checkouts, and never run `git stash` across linked worktrees ([AGENTS.md](../AGENTS.md) lines 42, 60; [docs/01](01-vision-and-git-topology.md) lines 107–116).

### 2.3 Empirical Sparse-Checkout & Worktree Verification (`git version 2.56.1`)

Executed in a disposable temp directory (bare origin + `--filter=blob:none --no-checkout --sparse` clone + two linked worktrees, deleted immediately afterward) using **`git version 2.56.1`**:

- **(a) Original cone isolation test (before the profile corrections):**
  - `main_clone` (`sparse-checkout list`: `['docs', 'manifests']`) materialized `AGENTS.md`, `README.md`, `docs/01.md`, `manifests/profiles/minimal.toml`, `manifests/topology.toml` — excluding `site/index.html`, `projects/*`, and `packages/*`.
  - `wt_ade` (`sparse-checkout list`: `['docs', 'manifests', 'packages/fief-paseo-runtime', 'projects/paseo-runner']`) materialized `projects/paseo-runner/index.js` and `packages/fief-paseo-runtime/lib.js`, and did **not** materialize `projects/android-text-integrated-icons/app.py`.
  - `wt_android` (`sparse-checkout list`: `['docs', 'manifests', 'projects/android-text-integrated-icons']`) materialized `projects/android-text-integrated-icons/app.py`, and did **not** materialize `projects/paseo-runner/index.js`.
- **Corrected fixture (2026-12-29):** Include `site/index.html` in the minimal checkout and `projects/paseo-plugin-questions-please/index.js` alongside the runner and runtime in the ADE checkout. Check each cone against its profile and confirm the Android checkout excludes the plugin.
- **Per-worktree storage check (`extensions.worktreeConfig = true`):**
  - Primary checkout `core.sparseCheckout` stayed unset (`''`) while a linked worktree stored `sparseCheckout = true` and `sparseCheckoutCone = true` in its own `config.worktree` and its cone patterns (`/*`, `!/*/`, `/a/`, `/manifests/`) in its own `info/sparse-checkout`.
  - Confirmed non-existent flag rejection on `git version 2.56.1`: `git sparse-checkout set --cone --worktree manifests` exited `129` with `error: unknown option 'worktree'`.
- **(b) Clean status, move, and non-forced removal with zero gitlinks:**
  - `git ls-tree -r HEAD` returned `0` mode `160000` gitlink entries.
  - `git status --short` exited `0` with empty output (`''`) in `wt_ade`, `wt_android`, and the moved worktree `wt_ade_moved`.
  - `git worktree move` exited `0` with cone files intact.
  - `git worktree remove` (without `--force`) exited `0` on both linked worktrees, returning `git worktree list --porcelain` count to `1`.

---

## 3. `fiefd-pin/<date>` Protected Tag Workflow & Base-Branch Pin-Reachability CI Design

### 3.1 Tag Naming & Ruleset Protection Policy

1. **Tag format:** `refs/tags/fiefd-pin/<YYYY-MM-DD>` (or `<YYYY-MM-DD>.<n>` if a second pin is cut on the same UTC date). Prefer **annotated tags** (`git tag -a fiefd-pin/2026-12-20 -m ...`) so tagger metadata and message travel with the object; verifiers MUST peel annotated tags (`refs/tags/<tag>^{}`) to compare the underlying commit SHA against `manifests/topology.toml`.
2. **Tag protection ruleset (per pinned repo):** Create an active GitHub repository ruleset (or org ruleset covering the pinned set) targeting `refs/tags/fiefd-pin/*` with rules **`deletion`**, **`update`**, and (where supported) **`non_fast_forward`**, restricting creation to maintainers/CI. Because GitHub repository rulesets remain **admin-bypassable** (as documented for `fiefd-schemas` in [docs/06](06-frontier-consults-and-open-questions.md) §6 row 18 and `manifests/**` in [docs/05](05-project-change-recommendations-and-migration.md) line 34), tag rulesets reduce accidental force-move/delete risk but do **not** substitute for independent reachability verification by CI and consumers.
3. **Protected base-branch allowlist:** `manifests/topology.toml` stores only canonical HTTPS URLs (`https://github.com/frdminc/<repo>.git`, or explicitly reviewed upstream URLs such as `steipete/CodexBar` if ever recorded). Today [`.github/CODEOWNERS`](../.github/CODEOWNERS) is `* @djbclark`, and live `frdminc/fiefd` ruleset `main-require-check` (`id: 28522994`) enforces only `deletion`, `non_fast_forward`, and required status check `repo-hygiene` (with repository-admin bypass `actor_id: 5`). Before Wave 3 activates automated pin checks, add a `pull_request` rule with `require_code_owner_review` (or explicit `manifests/**` governance) so PRs cannot self-authorize an untrusted remote URL by editing the allowlist inside the same PR.

### 3.2 Base-Branch Pin-Reachability Verifier Algorithm

For each pinned entry `(url, base_branch, pin_tag, pinned_sha)` in `manifests/topology.toml`:

1. **Allowlist check (fail closed):** Read the trusted URL allowlist from the **base branch** (`origin/main`), never from the PR head commit. Reject any `url` not present verbatim in the allowlist (and reject non-HTTPS schemes in production CI).
2. **Remote ref query:** Run `git ls-remote <url> refs/heads/<base_branch> refs/tags/<pin_tag> refs/tags/<pin_tag>^{}`. Fail closed if `refs/heads/<base_branch>` is absent or if `refs/tags/<pin_tag>` is absent.
3. **Exact commit resolution:** Peel annotated tags using `refs/tags/<pin_tag>^{}` when present (falling back to `refs/tags/<pin_tag>` for lightweight tags). Fail closed unless the peeled 40-hex commit SHA equals `pinned_sha`.
4. **Verify the fetched snapshot:** In a fresh bare repository with no alternates or shallow history, use the following commands with validated branch and tag names and the allowlisted URL. Stop on any failure. Require the fetched tag to resolve to the pinned commit before checking ancestry. This also catches a tag moved between discovery and fetch.

   ```bash
   set -eu
   git fetch --no-tags "$url" \
     "refs/heads/$base_branch:refs/remotes/check/$base_branch" \
     "refs/tags/$pin_tag:refs/tags/$pin_tag"
   fetched_pin=$(git rev-parse --verify "refs/tags/$pin_tag^{commit}")
   test "$fetched_pin" = "$pinned_sha"
   git merge-base --is-ancestor "$fetched_pin" "refs/remotes/check/$base_branch"
   ```

5. **Aggregator gate:** Run under the always-run aggregator check pattern ([docs/01](01-vision-and-git-topology.md) line 123) so path-filtered skips never wedge required branch-protection checks.

*(Because `git ls-remote` + `git fetch` across many third-party forks require outbound network access, keep this check in a dedicated workflow job with `permissions: { contents: read }`, `persist-credentials: false`, SHA-pinned actions, and zero write tokens — never mixing untrusted remote git output into privileged steps.)*

### 3.3 Empirical Pin-Reachability Verification (`git version 2.56.1`)

Executed in a disposable temp directory with a local bare remote, an annotated tag `refs/tags/fiefd-pin/2026-12-20` pointing to commit `88375db8c891`, `main` advanced cleanly to `43e13ea13da3`, and then `main` force-pushed to an orphan commit `f9d6b5fa9144` (deleted immediately afterward):

| Case | Condition | Observed Result |
|---|---|---|
| **(a) Reachable pin** | Allowlisted URL, tag present & peeled SHA matches `88375db8c891`, ancestor of `refs/heads/main` (`43e13ea13da3`) | `PASS: 88375db8c891 matches refs/tags/fiefd-pin/2026-12-20 and is ancestor of refs/heads/main (43e13ea13da3)` |
| **(b) Force-pushed / rewritten branch** | `refs/heads/main` force-pushed to unrelated orphan commit `f9d6b5fa9144` (tag still present, pinned SHA no longer an ancestor) | `FAIL: pinned SHA 88375db8c891 is NOT an ancestor of refs/heads/main (f9d6b5fa9144)` |
| **(c) Off-allowlist URL** | URL `https://evil.example.invalid/fork.git` not in base-branch allowlist | `FAIL: off-allowlist URL https://evil.example.invalid/fork.git` |
| **(d) Missing `fiefd-pin/<date>` tag** | Tag `fiefd-pin/2026-12-21` absent from `git ls-remote` output | `FAIL: missing tag refs/tags/fiefd-pin/2026-12-21` |

---

## 4. No-Submodule Invariant Verification

Linked worktrees (`git worktree add`) do not safely support submodules (`git-worktree` `BUGS`, [docs/01](01-vision-and-git-topology.md) line 92). Add a CI step (inside `repo-hygiene` or a sibling step in [`.github/workflows/lint.yml`](../.github/workflows/lint.yml) during Wave 3 execution) that fails closed on any mode `160000` gitlink entry in `HEAD` (and, on PRs, against the merge commit) as well as any unexpected `.gitmodules` file:

```bash
set -euo pipefail
gitlinks="$(git ls-tree -r HEAD | awk '$1 == "160000" { print }')"
if [ -n "$gitlinks" ]; then
  echo "ERROR: mode 160000 gitlink entries are forbidden on main/PRs:" >&2
  echo "$gitlinks" >&2
  exit 1
fi
if [ -e .gitmodules ]; then
  echo "ERROR: .gitmodules present; Ring 3 must use manifests/topology.toml (Ring 2 requires explicit exemption)." >&2
  exit 1
fi
echo "OK: zero mode 160000 gitlinks and no .gitmodules."
```

*(If a future Wave explicitly places a Ring 2 submodule such as `modules/handqa` in `.gitmodules` per [AGENTS.md](../AGENTS.md) line 42, narrow this guard to an allowlist of approved `modules/<name>` paths and keep linked-worktree instructions scoped to exclude `submodule.active` outside CI/integration checkouts. For Ring 3 paths, mode `160000` MUST stay unconditionally banned.)*

**Empirical check (`git version 2.56.1`, disposable temp directory + live worktree):**
- Clean synthetic repo: pass (`[]`, `.gitmodules` absent).
- Synthetic repo with `git update-index --add --cacheinfo 160000,1111111111111111111111111111111111111111,vendor/fake-sub`: **detected and failed closed** (`160000 commit 1111111111111111111111111111111111111111	vendor/fake-sub`).
- Live `frdminc/fiefd` `main` (`7bb4ef0`): pass (`[]`, `.gitmodules` absent).

---

## 5. Observed Discrepancies vs Existing `docs/01`–`06`

| Existing Doc Citation | Existing Claim | Live Observation (`2026-12-20`) |
|---|---|---|
| [docs/01](01-vision-and-git-topology.md):5 | "~25 patched third-party forks" | `frdminc` currently has **`59` public forks** (`56` unarchived, `3` archived). [docs/02](02-project-inventory-and-post-queue-state.md):47–49 names `38` distinct fork entries (`34` + `4` parentheticals), leaving `8` unlisted/archived forks (`secretspec`, `pi-grok`, `paseo-reopen-archived`, `paseo-transfer`, `paseo-vitals`, `libkrun`, `libkrunfw`, `lamda`) plus `13` excluded forks. |
| [docs/02](02-project-inventory-and-post-queue-state.md):47 & [docs/01](01-vision-and-git-topology.md):85 | "`ShizukuPlus` (`Apache-2.0`, absorbing `frdminc/ShizukuTendCF`; `Shizuku-API` archived)" | `frdminc/ShizukuTendCF` is still unarchived (`isArchived=false`, `master` @ `e7b444ec6b8d`, `1` open PR `#44`; consistent with the HOLD note in [docs/02](02-project-inventory-and-post-queue-state.md):55 and [docs/05](05-project-change-recommendations-and-migration.md):20,68). Meanwhile `frdminc/ShizukuPlus` default branch `master` is at `a4ecb5a2fba5` (`2026-12-01`) while active consolidation lives on non-default branch `fleet` (`bc0eabe2654e`, `2026-12-15`) and `archive/shizukutendcf-master-20261214` (`e7b444ec6b8d`). |
| [docs/02](02-project-inventory-and-post-queue-state.md):47,54 & [docs/05](05-project-change-recommendations-and-migration.md):64 | References `djbclark/secretspec-sqlite` (at `758579ad` as of `2026-12-14`) | `frdminc/secretspec-sqlite` returns HTTP `404`. Still hosted at `djbclark/secretspec-sqlite` (`isArchived=false`), now advanced to `main` @ `b3b9fe7ae9e8` (`2026-12-16`, `+20/-13` vs `cachix/secretspec:main`, `2` open issues). |
| [docs/02](02-project-inventory-and-post-queue-state.md):48 | "`frdminc/CodexBar`, 0 commits ahead / 246 behind `steipete/CodexBar` as of 2026-12-13" | Drift: now `+0/-310` (`a26ca57b5186`, `2026-11-21`). |
| [docs/02](02-project-inventory-and-post-queue-state.md):49 | Lists `19` Utility / Tooling forks as Ring 3 patched third-party forks | `18` of the `19` show `+0` commits ahead of parent default branch on `2026-12-20`; only `frdminc/KIRA` is ahead (`+4/-0`). Non-default branches must be checked before pruning. |
| [docs/02](02-project-inventory-and-post-queue-state.md):47 | "`frdminc/AutoJs6`, dropped by the operator 2026-12-13; last fork commit 2026-07-22" | `master` commit date matches (`2026-07-22`, `27a1f2f7881c`), but `pushedAt` is `2026-12-13` (`11` branches incl. `feature/fleet-profile-553`), and GitHub compare against `SuperMonster003/AutoJs6:master` returns HTTP `404` ("No common ancestor"). |
| [docs/02](02-project-inventory-and-post-queue-state.md):57 | "`frdminc/paseo-plugin-dann-workspace-accent` -> already disabled per `START-HERE`; leave archived/excluded" | Still `isArchived=false` (`main` @ `d0e3ce44a4a4`, `2026-11-29`). |
| [docs/02](02-project-inventory-and-post-queue-state.md):22,56 & [docs/05](05-project-change-recommendations-and-migration.md):55 | Cites `djbclark/claude-orchestration-skills` (plus `ops-djbclark`, `warpbuild-pilot`) to archive | `djbclark/claude-orchestration-skills` redirects to `frdminc/claude-orchestration-skills`. All three (`claude-orchestration-skills`, `ops-djbclark`, `warpbuild-pilot`) remain `isArchived=false`. |
| [docs/02](02-project-inventory-and-post-queue-state.md):8 | Cites `djbclark/stayturgid` | Public `frdminc/stayturgid` exists under `frdminc/` (still strictly excluded from `fiefd`). |
| [docs/02](02-project-inventory-and-post-queue-state.md):38 | Writes `djbclark/aiuse -> frdminc/aiuse` | Transfer already complete (`djbclark/aiuse` redirects to `frdminc/aiuse`, consistent with [docs/05](05-project-change-recommendations-and-migration.md):17). |
| [docs/02](02-project-inventory-and-post-queue-state.md):39 | `ci-offload`: "no consumer switched yet" | Outdated vs [docs/05](05-project-change-recommendations-and-migration.md):21 (`sudo-secretspec` cutover merged `2026-12-14` via `#65`/`#64`). |
| [docs/02](02-project-inventory-and-post-queue-state.md):68,73,89 | Snapshot PR/issue counts (`tendcf`: `4` PRs / `17` issues, etc.) | Live counts on `2026-12-20`: `tendcf` `20` PRs / `13` issues, `djbclark-ade` `38` PRs / `62` issues, `core` `24` PRs / `57` issues, `libntech` `10` PRs / `9` issues, `paseo` `7` PRs / `2` issues. |
| [docs/05](05-project-change-recommendations-and-migration.md):34,86 | Describes `fiefd-pin/<date>` tags, `manifests/**` code-owner review ruleset, and base-branch verification | Not yet deployed: `0` `fiefd-pin/*` tags across all `64` distinct existing repos queried (and `0` tags on `frdminc/fiefd`), and `frdminc/fiefd` ruleset `main-require-check` (`id: 28522994`) enforces only `deletion`, `non_fast_forward`, and `repo-hygiene` (no `CODEOWNERS` / `pull_request` review rule or tag ruleset yet). |
| [docs/02](02-project-inventory-and-post-queue-state.md):47,49 (implicit branch assumptions) | Lists forks without non-default branch names | Several forks do **not** use `main`/`master`: `sudo-secretspec` (`sudo-main`), `litellm` (`litellm_internal_staging`), `rtk` (`develop`), `lamda` (`10`), and `ShizukuPlus` active work (`fleet`). Pinning specs must record `base_branch` explicitly. |

---

## 6. Cloud-Verification Limits & Operator Decisions Remaining Before Wave 3 Execution

### 6.1 What Cannot Be Verified from Cloud

1. **Organization-level rulesets (`HTTP 403`):** `GET /orgs/frdminc/rulesets` returned `HTTP 403` (`Resource not accessible by integration`). Org-wide tag/branch protection rules (if any) covering `frdminc` forks cannot be confirmed here.
2. **Non-default branch patches across multi-branch forks:** Forks carrying `30`–`100+` branches (`core`, `libntech`, `litellm`, `litellm-docs`, `orca`, `rtk`, `cline`, `crush`, `openusage`, `bb`, `ralph-tui`, `Graft`, `sudo-secretspec`, `CodexBar`, `ShizukuPlus`, `AutoJs6`, `pi-goal`, etc.) were only compared on their default branch against the parent default branch (plus spot-checking `ShizukuPlus:fleet` and branch lists). Unmerged local/topic patches cannot be ruled out purely from default-branch `+0` counts.
3. **Local workstation sibling-checkout layout:** `layout.conf`, uncommitted working changes, active linked worktrees, local git remotes, and `graft` indexing behavior inside `--filter=blob:none` sparse clones ([docs/01](01-vision-and-git-topology.md) line 124) are invisible from cloud.
4. **Live `manifests/topology.toml` & CI network-reachability execution:** Because neither `manifests/` nor the pin-reachability GitHub Actions job exists yet, empirical tests in §§2–4 ran against disposable local bare/temp repositories rather than live `frdminc` GitHub remotes.

### 6.2 Operator Decisions & Prerequisites Remaining Before Wave 3 Execution

1. **Wave 2 prerequisite gate:** [`#4`](https://github.com/frdminc/fiefd/issues/4) explicitly states *"Depends on Wave 2."* Confirm Wave 2 completion (or explicitly waive leaf-project imports per [docs/06](06-frontier-consults-and-open-questions.md) §6 row 17) before writing live pins.
2. **Channel & topology schema rulings:** Resolve the `21` open channel/topology design decisions tracked in sibling draft [`#48`](https://github.com/frdminc/fiefd/pull/48) (as of `2026-12-20`) before authoring the production `manifests/topology.toml`.
3. **Per-fork prune & archive sign-off:** Explicitly approve which `dormant-prune-candidate` forks (Tables 1A–1D, plus unlisted `paseo-*` / `libkrun*` / `lamda`) stay out of `manifests/topology.toml`, confirm `ShizukuPlus` pins against `fleet` (or promoted `master`/release tag), hold `ShizukuTendCF` and `djbclark/secretspec-sqlite` until their documented HOLD gates clear ([docs/05](05-project-change-recommendations-and-migration.md):20,64), and decide whether to archive `frdminc/paseo-plugin-dann-workspace-accent`, `frdminc/claude-orchestration-skills`, `frdminc/ops-djbclark`, and `frdminc/warpbuild-pilot`.
4. **Tag & `CODEOWNERS` rulesets:** Authorize creation of `refs/tags/fiefd-pin/*` protection rulesets across active pinned repos, add a `pull_request` + `require_code_owner_review` rule (or scoped `manifests/**` governance) on `frdminc/fiefd`, and confirm whether an org-level ruleset already exists.
5. **`REUSE.toml` coverage for `manifests/`:** Choose between adding `"manifests/**"` to root [REUSE.toml](../REUSE.toml), adding a nested `manifests/REUSE.toml`, or placing SPDX headers in every TOML file before committing `manifests/topology.toml` and `manifests/profiles/*.toml`.
6. **Non-fork ecosystem repos & upstream schema digest:** Decide whether `frdminc/paseo-nix`, `frdminc/paseo-go-to-session`, `frdminc/rex-paseo`, `frdminc/openusage-robinebers`, `frdminc/homebrew-aiuse`, and `frdminc/homebrew-sudo-secretspec` belong in `manifests/topology.toml`, and record the initial pinned SHA-256 digest of `https://secretspec.dev/schema/secretspec.schema.json`.
