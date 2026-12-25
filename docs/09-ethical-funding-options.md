<!--
SPDX-FileCopyrightText: 2026 Freedom Included / Daniel Joseph Barnhart Clark
SPDX-License-Identifier: GPL-3.0-or-later
-->

# 09 — Ethical Funding & Sustainability Options

> **Status:** Options and research synthesis for [`frdminc/fiefd#33`](https://github.com/frdminc/fiefd/issues/33) (cross-referencing Wave 5 contributor terms in [`frdminc/fiefd#34`](https://github.com/frdminc/fiefd/issues/34) and draft manifest PR [`#35`](https://github.com/frdminc/fiefd/pull/35)). **Not legal, tax, or financial advice.** All open funding, pricing, grant, credit, loan, entity, trademark, and contributor-terms decisions remain with the operator (`djbclark`); this document records options, constraints, verified sources, and prior `#33` thread notes without claiming any new decisions.

**Source-verification legend** (used throughout so unverified details are never conflated with primary sources):

- **Primary-source verified:** confirmed directly against a cited primary URL in [`#33` Comment 1](https://github.com/frdminc/fiefd/issues/33#issuecomment-7846399774), [`#34`](https://github.com/frdminc/fiefd/issues/34), or repository files.
- **Reported in `#33` research:** drawn from the 2026-12-18 research summaries posted in [`#33` Comments 1–2](https://github.com/frdminc/fiefd/issues/33#issuecomment-7846399774) without primary-source URLs in the issue thread; re-verify current terms before applying or filing.
- **Not verified in `#33`:** named in `#33` scope or flagged unconfirmed in `#33` Comment 1; no verified URLs, dollar amounts, fees, deadlines, or reporting-overhead figures are claimed here.

---

## 1. Context, Goal & GNU/FSF Ethical Constraints

### 1.1 Context and Goal

`fiefd` (**Freedom Included: Effortless, Flexible Devices**) is early-stage Free Software in the "Omarchy for the agent fleet" direction ([`README.md`](../README.md), [`#6`](https://github.com/frdminc/fiefd/issues/6)): host-native configuration management is the default and needs no virtual machine, while virtual machines will be supported as an option ([`docs/06`](06-frontier-consults-and-open-questions.md) §6 row 21). `tendcf` and `djbclark-ade` remain standalone, registry-pinned repositories ([`AGENTS.md`](../AGENTS.md), [`docs/06`](06-frontier-consults-and-open-questions.md) §6 row 17).

The question posed in [`#33`](https://github.com/frdminc/fiefd/issues/33) is how `fiefd` can raise money ethically — especially to pay for the AI model tokens used during human-directed, AI-assisted development — across three stages: pre-release (now), first daily-usable release (v1), and family-ready v2.

### 1.2 Licensing Baseline

- The `fiefd` hub (`README.md`, `AGENTS.md`, `docs/`, `site/`, CI) is licensed `GPL-3.0-or-later`, copyright `2026 Freedom Included / Daniel Joseph Barnhart Clark`, following [REUSE 3.3](https://reuse.software/spec-3.3/) metadata in [`REUSE.toml`](../REUSE.toml) (trivial configuration files use `CC0-1.0`).
- Sibling repositories retain their own licenses ([`README.md`](../README.md)): `GPL-3.0-or-later` (`tendcf`, `handqa`), `Apache-2.0` (`sudo-secretspec`, `ShizukuPlus`, `frdminc/fiefd-schemas`), and `MIT` (`aiuse`).

### 1.3 Hard GNU/FSF Ethical Constraints

Every funding option considered for `fiefd` must satisfy the constraints recorded in [`#33`](https://github.com/frdminc/fiefd/issues/33), [`#34`](https://github.com/frdminc/fiefd/issues/34), [`AGENTS.md`](../AGENTS.md), and [`docs/06`](06-frontier-consults-and-open-questions.md):

1. **No open-core lock-in or feature gating:** Nothing may make users less free. Paid tiers must not remove Free Software features from free users or pressure them to pay.
2. **No non-consensual telemetry or tracking:** Zero tracking or telemetry without explicit user consent.
3. **No ads and no dark patterns:** Revenue cannot rely on advertising, behavioral manipulation, or coercive upgrade flows.
4. **The user decides everything ([`docs/06`](06-frontier-consults-and-open-questions.md) §6 row 19):** Including how much the AI checks in and whether default-on safeguards remain enabled (product copy must not promise per-change approval). Paid options may not override user agency or penalize free users.
5. **Model-agnostic AI:** `fiefd` works with any AI model, including local open-weights models. Revenue must not depend on routing users to a single vendor, and **vendor tokens or data-sharing credits must never be bundled into anything touching user setups** ([`#33` Comment 1](https://github.com/frdminc/fiefd/issues/33#issuecomment-7846399774)).
6. **Contributor trust and fund separation:** External contributions stay gated (`collaborators_only`) until Wave 5 contributor terms are settled ([`#34`](https://github.com/frdminc/fiefd/issues/34), [`AGENTS.md`](../AGENTS.md)). Any future 501(c)(3) funds must stay strictly separated from privately held IP ([`#33` Comment 1](https://github.com/frdminc/fiefd/issues/33#issuecomment-7846399774)).

---

## 2. Staged Funding Roadmap

### 2.1 Top-5 Priority Ranking Reported in `#33`

From [`#33` Comment 1](https://github.com/frdminc/fiefd/issues/33#issuecomment-7846399774), ranked by reported money per hour of effort:

| Rank | Channel | Summary from `#33` Comment 1 | Evidence Status |
|---|---|---|---|
| **1** | AI-credit programs | Pay directly in development tokens (`Claude for Open Source`, cloud startup credits post-entity, Together AI open-weights credits). Estimated total: about `$3k–15k/yr`. | Mixed (`Claude for Open Source` primary-source verified; others & aggregate range reported in `#33` research) |
| **2** | Paid convenience on fully free code | Notarized and app-store builds (Ardour / Conversations model); later optional zero-knowledge sync or backup relay (Nabu Casa / Home Assistant model). Everything stays self-hostable and model-agnostic. | Reported in `#33` research |
| **3** | Mission-aligned grants permitting AI-assisted work | FUTO microgrants (`$1–5k`, rolling), Mozilla Technology Fund or Builders, Open Technology Fund, FLOSS/fund (publish `funding.json`), and NSF POSE once US entity + external users exist. | Reported in `#33` research (verify primary sources before applying) |
| **4** | Setup, migration, and support | Fastest real cash once daily-usable v1 exists. | Reported in `#33` research |
| **5** | Simple US LLC + donation channels | Plain US LLC (with public-benefit charter caveats in §5), GitHub Sponsors, Liberapay, and `funding.json`. Defer independent 501(c)(3) until a community exists. | Reported in `#33` research; draft PR [`#35`](https://github.com/frdminc/fiefd/pull/35) open |

### 2.2 Three-Stage Plan

| Stage | Milestone Anchor | Candidate Ethical Funding Activities | Guardrails |
|---|---|---|---|
| **Now / Pre-release** | Wave 1 ([`#2`](https://github.com/frdminc/fiefd/issues/2)) + standalone `tendcf` Phase 1 (`U0 -> U1 -> U2`) | Complete domain/mail setup noted in `#33` [Comment 4](https://github.com/frdminc/fiefd/issues/33#issuecomment-7847376722), [Comment 5](https://github.com/frdminc/fiefd/issues/33#issuecomment-7853586582), and [Comment 6](https://github.com/frdminc/fiefd/issues/33#issuecomment-7853993198); submit individual [Claude for Open Source](https://claude.com/contact-sales/claude-for-oss) application (drafted per [`#33` Comment 3](https://github.com/frdminc/fiefd/issues/33#issuecomment-7846630437), no entity needed); finalize/merge draft donation manifest PR [`#35`](https://github.com/frdminc/fiefd/pull/35); post-LLC, obtain EIN, separate bank account, and Stripe, then evaluate entry-tier cloud/AI startup credits. | No loans for pre-revenue token spend. Keep website and domain email active for credit-program checks. Hold off on filing `"fiefd"` trademark before clearance (§5). |
| **Stage 1 — Daily-usable v1** | First owner-consented daily-driver release (post-`U2` / early external users) | Offer paid setup, migration, and support; offer paid notarized/signed or app-store builds alongside free self-buildable releases; activate recurring donations (GitHub Sponsors, Liberapay, published `funding.json`; evaluate Open Collective); pursue mission-aligned grants compatible with AI-assisted development (e.g., FUTO, Mozilla, OTF, FLOSS/fund). | Identical Free Software functionality for non-paying users. No vendor-locked token bundles. No NLnet applications for AI-generated artifacts or AI token reimbursement (§4.2). |
| **Stage 2 — Family-ready v2** | Broader non-technical / multi-device household adoption | Optionally launch zero-knowledge sync or backup relay (Nabu Casa / Home Assistant model), remaining fully self-hostable; evaluate transparent AI token pass-through / BYOK UX while keeping local open-weights models first-class; reassess NSF POSE (requires US entity, SAM.gov/UEI, external users) and whether community size justifies a 501(c)(3) or fiscal sponsor; revisit Kiva 0% loans only if real revenue exists. | Resolve Wave 5 contributor terms ([`#34`](https://github.com/frdminc/fiefd/issues/34)) before opening external PRs. Keep any 501(c)(3) funds strictly separate from privately held IP. |

---

## 3. User-Funded Models

Every model below must keep the underlying software 100% Free Software and usable without paying or relying on one AI vendor.

| Model | Ethical under GNU/FSF norms? | Notes from `#33` (Effort / Realistic Return / Examples) | Status & Caveats |
|---|---|---|---|
| **Donations & recurring sponsorship** (`funding.json`, GitHub Sponsors, Liberapay, Open Collective) | **Yes** — voluntary; no features gated. | Draft PR [`#35`](https://github.com/frdminc/fiefd/pull/35) configures `.github/FUNDING.yml` (`github: [frdminc]`, `liberapay: frdminc`) and `funding.json` (`https://fundingjson.org/schema/v1.1.1.json`) with planned channels `https://github.com/sponsors/frdminc` and `https://liberapay.com/frdminc`, plus open-amount `any-amount` (monthly) and `dev-compute` (yearly, AI tokens) plans. `#33` Comment 2 reports GitHub Sponsors for an org costs up to **6%** and Liberapay charges **no platform fee**. | PR [`#35`](https://github.com/frdminc/fiefd/pull/35) is a draft (not merged). Payment-processor fees (e.g., Stripe) and Open Collective fees/hosting terms were **not verified in `#33`**; confirm before enabling. Dollar return depends on audience size (no estimate in `#33`). |
| **Paid convenience builds** (notarized / signed binaries, app stores) | **Yes** — software remains freely available and self-buildable. | `#33` Comment 1 cites the **Ardour** and **Conversations** models. Ranked #2 alongside optional sync/backup relay. | Reported in `#33` research; no revenue projections or app-store fee figures recorded in `#33`. |
| **Optional hosted / managed relay** (zero-knowledge sync or backup relay) | **Yes** — provided everything remains self-hostable and model-agnostic. | `#33` Comment 1 cites the **Nabu Casa / Home Assistant** model, positioned for Stage 2 (family-ready v2). | Reported in `#33` research; introduces hosting, uptime, privacy, and support obligations. |
| **Paid setup, migration, support & consulting** | **Yes** — sells time and operational help, not software restrictions. | `#33` Comment 1 identifies this as the **fastest real cash at v1** (ranked #4 overall due to lower scalability per hour than token credits). | Reported in `#33` research; scales linearly with operator hours. |
| **Transparent AI token cost pass-through / BYOK** | **Yes, if optional and vendor-neutral** — users bring their own API key (BYOK) or run local open-weights models as first-class options. | Avoids locking users into one vendor; if a pass-through relay is ever offered at v2, costs must be transparent with no vendor kickbacks or bundled data-sharing credits ([`#33` Comment 1](https://github.com/frdminc/fiefd/issues/33#issuecomment-7846399774)). | No pricing, markup, or vendor ToS analysis recorded in `#33`; requires separate review before launching any hosted proxy. |
| **Hardware bundles, feature bounties, crowdfunding** | **Generally yes** (if output stays Free Software and rewards do not gate features). | Listed in [`#33`](https://github.com/frdminc/fiefd/issues/33) scope as candidates to examine. | **Not detailed in `#33` comments** — no verified revenue, fulfillment-effort, or comparable-project data recorded. |
| **Proprietary open-core, ads, non-consensual telemetry, dark patterns, vendor lock-in** | **No** — violates [`#33`](https://github.com/frdminc/fiefd/issues/33) constraints and [`docs/06`](06-frontier-consults-and-open-questions.md) §6 row 19. | Excluded outright. | Disallowed. |
| **Selling GPL exceptions** | **Legally permitted for a sole owner, poor practical fit here.** | [`#33` Comment 1](https://github.com/frdminc/fiefd/issues/33#issuecomment-7846399774) and [`#34`](https://github.com/frdminc/fiefd/issues/34) cite FSF's [On Selling Exceptions to the GNU GPL](https://www.gnu.org/philosophy/selling-exceptions.html): near-zero demand for an end-user tool like `fiefd`, and requiring private copyright assignment deters hobbyist contributors (§5). | Primary-source FSF reference cited in `#34`. |

Draft `funding.json` in PR [`#35`](https://github.com/frdminc/fiefd/pull/35) reflects the no-gating commitment explicitly: *"Everything stays Free Software; supporting gets you nothing that others lack."*

---

## 4. Grants, AI Credits, Fiscal Hosts & Ethical Financing

### 4.1 AI-Vendor & Cloud Startup Credit Programs (Direct Development Compute)

These programs offset AI development tokens and compute directly without touching user setups.

| Program | Stated Benefit & Key Tracks / Gates | Evidence Status | Notes |
|---|---|---|---|
| **[Claude for Open Source](https://claude.com/contact-sales/claude-for-oss)** | **6 months of Claude Ultra.** Individual program (no entity needed). Tracks: 500+ dependent repos or 200k+ monthly downloads; core foundation committer; 100+ PRs merged into repos you don't own in the last 12 months; 20+ external contributors to your repo; OpenSSF criticality 0.4 or above; or discretionary "apply anyway". | **Primary-source verified** by lead ([`#33` Comment 1](https://github.com/frdminc/fiefd/issues/33#issuecomment-7846399774)) | Application drafted for operator submission ([`#33` Comment 3](https://github.com/frdminc/fiefd/issues/33#issuecomment-7846630437)). |
| **Microsoft for Startups** | Entry tier about **`$5k`** (bootstrapped). | **Reported in `#33` research** (Comments 1–2; no URL in `#33`) | New no-revenue/no-funding LLC reported eligible (no C-corp needed); gates mainly on working website + domain email. |
| **Google for Startups Cloud Start** | Entry tier about **`$2k`**. | **Reported in `#33` research** (Comments 1–2; no URL in `#33`) | Same reported prerequisites (entity, website, domain email). |
| **AWS Activate Founders** | **`$1k`** (AWS account must be on a paid tier). | **Reported in `#33` research** (Comment 2; no URL in `#33`) | Verify paid-tier billing guardrails before activating. |
| **NVIDIA Inception** | Entry tier named; no dollar amount recorded in `#33`. | **Reported in `#33` research** (Comment 2; no URL in `#33`) | Confirm current terms and benefits directly. |
| **Together AI Build** | Open-weights credits named; no dollar amount recorded in `#33`. | **Reported in `#33` research** (Comments 1–2; no URL in `#33`) | Fits open-weights testing/evals; confirm terms directly. |
| **OpenAI "Codex for Open Source"** | Cited in initial research report, **not found** on `openai.com` during the lead's quick check. | **Unverified / unconfirmed** ([`#33` Comment 1](https://github.com/frdminc/fiefd/issues/33#issuecomment-7846399774)) | Do not budget for this unless primary-source verified. |

- Aggregate estimate reported in [`#33` Comment 1](https://github.com/frdminc/fiefd/issues/33#issuecomment-7846399774): about **`$3k–15k/yr`** across AI-credit programs (unverified planning range; depends on approvals and renewals).
- **Hard boundary:** credits are for *development* only — never bundle vendor tokens or data-sharing credits into anything touching user setups ([`#33` Comment 1](https://github.com/frdminc/fiefd/issues/33#issuecomment-7846399774)).

### 4.2 Mission-Aligned FOSS Grants & Public Funding

| Program | Fit / Eligibility / Cadence / Amount (as recorded in `#33`) | Reporting & Workflow Overhead | Evidence Status |
|---|---|---|---|
| **[NLnet](https://nlnet.nl/foundation/policies/generativeAI/2.0/) / NGI** | **Poor fit for an AI-heavy workflow.** [GenAI policy v2.0](https://nlnet.nl/foundation/policies/generativeAI/2.0/) (2026-10-20) states it is *"not allowed to use generative AI during the writing of proposals"*, *"not allowed to use generative AI for producing artefacts of any kind, including code"*, and *"Costs incurred for AI usage are not eligible for reimbursement."* Next deadline noted: **`2027-01-03`**. | Strict GenAI prohibition covers both proposal drafting and deliverables; incompatible with funding AI-assisted development tokens. | **Primary-source verified** by lead ([`#33` Comment 1](https://github.com/frdminc/fiefd/issues/33#issuecomment-7846399774)). |
| **FUTO microgrants** | Reported **`$1–5k`**, **rolling**; listed as allowing AI-assisted development. | Re-verify current proposal guidelines, GenAI rules, and payout/reporting terms directly before applying. | **Reported in `#33` research** (no URL in `#33`). |
| **Mozilla Technology Fund or Builders** | Listed as mission-aligned and allowing AI-assisted development; no amount or deadline recorded in `#33`. | Re-verify open cohorts, eligibility, GenAI policy, and reporting requirements directly. | **Reported in `#33` research** (no URL in `#33`). |
| **Open Technology Fund** | Listed as mission-aligned and allowing AI-assisted development; no amount or deadline recorded in `#33`. | Re-verify mission fit (internet freedom/privacy focus), GenAI policy, and milestone/reporting rules directly. | **Reported in `#33` research** (no URL in `#33`). |
| **FLOSS/fund** | Listed as mission-aligned; expects a published `funding.json` manifest (drafted in PR [`#35`](https://github.com/frdminc/fiefd/pull/35)). No amount or deadline recorded in `#33`. | Low entry requirement once `funding.json` is published; re-verify nomination/selection and reporting rules directly. | **Reported in `#33` research** (no URL in `#33`; manifest schema `https://fundingjson.org/schema/v1.1.1.json` in PR [`#35`](https://github.com/frdminc/fiefd/pull/35)). |
| **NSF POSE** | Accepts a US LLC, **only after** a US entity, **SAM.gov/UEI registration**, and **external users** exist ([`#33` Comments 1–2](https://github.com/frdminc/fiefd/issues/33#issuecomment-7846613458)). No amount or deadline recorded in `#33`. | Substantial federal registration (SAM.gov/UEI) and grant-administration overhead; deferred past pre-release. | **Reported in `#33` research** (no URL in `#33`). |
| **Sovereign Tech Agency / Fund** | Named in [`#33`](https://github.com/frdminc/fiefd/issues/33) scope as an example to evaluate. | Unknown eligibility, GenAI policy, cadence, amounts, and reporting requirements until primary sources are checked. | **Not verified in `#33`** (no details in `#33` comments). |
| **Prototype Fund** | Named in [`#33`](https://github.com/frdminc/fiefd/issues/33) scope as an example to evaluate. | Unknown eligibility (including residency/entity constraints), GenAI policy, cadence, amounts, and reporting requirements until primary sources are checked. | **Not verified in `#33`** (no details in `#33` comments). |

### 4.3 Fiscal Sponsorship, 501(c)(3) Nonprofit & Non-Dilutive Financing

- **Independent 501(c)(3) nonprofit:** [`#33` Comment 1](https://github.com/frdminc/fiefd/issues/33#issuecomment-7846399774) advises deferring formation until an external community exists, and strictly separating **501(c)(3) money from privately held IP**.
- **Fiscal sponsorship:** Listed in [`#33`](https://github.com/frdminc/fiefd/issues/33) scope as an alternative to forming a standalone nonprofit (potentially reducing administrative overhead while enabling tax-deductible grants/donations). **No specific fiscal hosts, fee percentages, or IP-assignment terms were verified in `#33` comments.** Any fiscal-host evaluation must verify IP ownership boundaries, Free Software licensing compatibility, administrative fees, and reporting overhead directly.
- **Loans and other capital:**
  - **Pre-revenue token spend:** [`#33` Comment 1](https://github.com/frdminc/fiefd/issues/33#issuecomment-7846399774) warns **no loans for pre-revenue token spend**.
  - **Kiva 0% loans:** flagged in [`#33` Comment 1](https://github.com/frdminc/fiefd/issues/33#issuecomment-7846399774) as the **only loan option that fits**, and **only once revenue exists**. Loan caps, repayment terms, and eligibility rules were not recorded in `#33`.
  - **Small-business microloans, revenue-based financing, and community capital:** listed in [`#33`](https://github.com/frdminc/fiefd/issues/33) scope; not researched in `#33` comments. Debt service or revenue-share obligations create cash-flow pressure that can conflict with user-freedom guarantees if growth lags.

---

## 5. Interaction with Entity Structure & Wave 5 Contributor Terms

> The entity notes below summarize [`#33` Comments 2–6](https://github.com/frdminc/fiefd/issues/33#issuecomment-7846613458) and [`#34`](https://github.com/frdminc/fiefd/issues/34). They are **not legal or tax advice**; consult a qualified attorney and CPA before filing or adopting contributor agreements.

### 5.1 Entity Structure & Operational Groundwork Noted in `#33`

- **Single-member home-state LLC:** [`#33` Comment 2](https://github.com/frdminc/fiefd/issues/33#issuecomment-7846613458) reports that a plain single-member LLC in the operator's **home state** avoids double fees (a Wyoming or Delaware LLC adds foreign-registration costs when living elsewhere) and still qualifies for the startup credit tiers in §4.1 and eventually NSF POSE.
- **Calendar-year fee/tax timing:** In states with a minimum tax (e.g., CA `$800/yr` cited in [`#33` Comment 2](https://github.com/frdminc/fiefd/issues/33#issuecomment-7846613458)) or high fees (e.g., MA, NY publication), forming on `2026-12-19..31` can trigger a full 2026 tax year. [`#33` Comment 3](https://github.com/frdminc/fiefd/issues/33#issuecomment-7846630437) records an operator thread decision (2026-12-18) to form a plain single-member LLC in the home state in **early January 2027**, followed by the free IRS EIN, a separate business bank account, and Stripe in the LLC's exact legal name.
- **Trademark caution:** [`#33` Comment 2](https://github.com/frdminc/fiefd/issues/33#issuecomment-7846613458) recommends holding off on a USPTO filing for `"fiefd"` (one letter from existing `"fief"` software — high likelihood-of-confusion risk; get an attorney clearance search first). `"Freedom Included"` is assessed as low-risk. Any trademarks should be owned by the entity, not an individual.
- **Domain & mail groundwork (thread notes, `#33` [Comment 4](https://github.com/frdminc/fiefd/issues/33#issuecomment-7847376722), [Comment 5](https://github.com/frdminc/fiefd/issues/33#issuecomment-7853586582), [Comment 6](https://github.com/frdminc/fiefd/issues/33#issuecomment-7853993198)):** Free accounts and outgoing mail were shifted from `djbclark@fiefd.com` to `djbclark@freedomincluded.llc` (domain registered at Spaceship; Cloudflare Free zone pending nameserver switch to `eleanor.ns.cloudflare.com` and `karl.ns.cloudflare.com` as of 2026-12-18). Outgoing mail plan: **SMTP2GO free plan** (1,000/mo, 200/day, no card, no footer), with Resend free as fallback only if SMTP2GO refuses signup for a new domain; paid mail options ruled out. `djbclark@fiefd.com` remains incoming-only via Cloudflare Email Routing to Gmail (delivery still needed a test from a second account as of 2026-12-18).

### 5.2 Why Entity Charters Do Not Replace Contributor Terms

Both [`#33` Comment 2](https://github.com/frdminc/fiefd/issues/33#issuecomment-7846613458) and [`#34` Comment 1](https://github.com/frdminc/fiefd/issues/34#issuecomment-7846614141) report that an LLC operating-agreement purpose clause or a Delaware public-benefit LLC/PBC charter **gives contributors no standing to enforce it** (under Delaware law, only members or stockholders holding 2% or more can sue). A public pledge alone is reputational only.

### 5.3 Wave 5 Contributor Terms ([`#34`](https://github.com/frdminc/fiefd/issues/34), [`djbclark-ade#1191`](https://github.com/frdminc/djbclark-ade/issues/1191))

External PRs currently remain gated (`collaborators_only`) until Wave 5 ([`AGENTS.md`](../AGENTS.md), [`docs/05`](05-project-change-recommendations-and-migration.md) §2, [`docs/06`](06-frontier-consults-and-open-questions.md) §5 row 10). Because of relicensings by MongoDB, Elastic, Redis, and HashiCorp ([`#34`](https://github.com/frdminc/fiefd/issues/34)), contributors widely distrust copyright assignment (CAA) to a private owner — and selling GPL exceptions has near-zero demand for an end-user tool (FSF: [On Selling Exceptions to the GNU GPL](https://www.gnu.org/philosophy/selling-exceptions.html)).

| Option in [`#34`](https://github.com/frdminc/fiefd/issues/34) | Mechanism | Key Trade-Offs | Funding / Entity Interaction |
|---|---|---|---|
| **Option 1: CAA + binding Free Software pledge** | FSFE-style [Fiduciary License Agreement](https://fsfe.org/activities/fla/) (FLA-2.0 adapted for US law by a lawyer), or reversion clause if assigned code ever stops being available under an FSF-approved Free Software license. | Retains single-name GPL enforcement, license upgrades, and sole-entity permissive relicensing; requires legal review and clear alignment with any future entity or foundation split. | Gives contributors enforceable protection (unlike an LLC purpose clause or PBC charter); avoids needing private-owner relicensing assurances. |
| **Option 2: DCO (`Signed-off-by`)** | [Developer Certificate of Origin](https://developercertificate.org/); contributors keep copyright under inbound=outbound license (`GPL-3.0-or-later` covers future GPL versions via `-or-later`). | Lowest friction, highest contributor trust, no legal-review cost; no unilateral relicensing (sole-authored Apache/MIT utility extractions stay limited to code without outside contributors) and GPL enforcement requires contributors to join. | Cleanest trust posture for donations, community growth, and public-interest grants; keeps IP ownership decentralized. |
| **Hybrid** (noted in [`#34`](https://github.com/frdminc/fiefd/issues/34)) | DCO by default, with an assignment only for components intended to be relicensed. | Balances low friction with selective relicensing flexibility, at the cost of explaining two contribution paths clearly. | Requires clear component boundaries matching `REUSE.toml` and any future entity/foundation split. |

---

## 6. Open Operator Decisions

Every decision below remains explicitly with `djbclark`. Items that appeared as thread decisions or plans on 2026-12-18 in [`#33`](https://github.com/frdminc/fiefd/issues/33) are noted as prior thread context only — confirm, adjust, or defer via `/steps` as needed.

| # | Decision Area | What Remains for `djbclark` to Confirm or Decide | Reference |
|---|---|---|---|
| **1** | **US LLC formation & banking** | Confirm CPA timing check and file plain single-member LLC in home state (early January 2027 noted in `#33` Comment 3); obtain IRS EIN, open separate business bank account, and configure Stripe in the LLC's exact legal name. | [`#33` Comments 2–3](https://github.com/frdminc/fiefd/issues/33#issuecomment-7846630437) |
| **2** | **Domain & mail setup completion** | Switch `freedomincluded.llc` nameservers at Spaceship to Cloudflare; complete SMTP2GO free signup (or Resend free fallback) and DNS records (`_dmarc` `p=none` first, two DNS-only CNAMEs, no root SPF change); test `djbclark@fiefd.com` forwarding from a second account. | `#33` [C4](https://github.com/frdminc/fiefd/issues/33#issuecomment-7847376722), [C5](https://github.com/frdminc/fiefd/issues/33#issuecomment-7853586582), [C6](https://github.com/frdminc/fiefd/issues/33#issuecomment-7853993198) |
| **3** | **Donation manifest PR [`#35`](https://github.com/frdminc/fiefd/pull/35)** | Review/finalize GitHub Sponsors and Liberapay account setup, decide whether to add Open Collective (after checking fees/terms), and decide when to mark PR [`#35`](https://github.com/frdminc/fiefd/pull/35) ready and merge. | [`#35`](https://github.com/frdminc/fiefd/pull/35) |
| **4** | **AI-credit applications** | Submit the drafted [Claude for Open Source](https://claude.com/contact-sales/claude-for-oss) application; choose which cloud/AI startup tiers (Microsoft, Google Cloud Start, AWS Activate Founders, NVIDIA Inception, Together AI Build) to apply to post-LLC after verifying current primary-source terms; verify or drop OpenAI "Codex for Open Source". | [`#33` Comments 1–3](https://github.com/frdminc/fiefd/issues/33#issuecomment-7846399774) |
| **5** | **Grant portfolio & primary-source checks** | Decide whether to apply to FUTO microgrants, Mozilla Technology Fund/Builders, Open Technology Fund, and FLOSS/fund (verifying GenAI policies, amounts, deadlines, and reporting overhead); decide whether to research Sovereign Tech Fund and Prototype Fund; confirm skipping NLnet for AI-assisted work; defer NSF POSE until US entity, SAM.gov/UEI, and external users exist. | [`#33`](https://github.com/frdminc/fiefd/issues/33) |
| **6** | **Paid v1/v2 offerings** | Choose whether and when to offer paid setup/migration/support, notarized/signed or app-store builds, optional zero-knowledge sync/backup relay, or transparent BYOK/pass-through token hosting — and whether to investigate bounties, crowdfunding, or hardware bundles. | [`#33`](https://github.com/frdminc/fiefd/issues/33) |
| **7** | **Fiscal sponsor / 501(c)(3) timing** | Decide whether to keep deferring a 501(c)(3) until a community exists, or evaluate a fiscal host earlier (with strict separation from privately held IP and explicit fee/IP review). | [`#33` Comment 1](https://github.com/frdminc/fiefd/issues/33#issuecomment-7846399774) |
| **8** | **Financing / loan policy** | Confirm zero loans for pre-revenue AI token spend; decide later whether Kiva 0% loans are worth evaluating once revenue exists. | [`#33` Comment 1](https://github.com/frdminc/fiefd/issues/33#issuecomment-7846399774) |
| **9** | **Trademark filings & clearance** | Decide whether to engage an attorney for a `"fiefd"` clearance search before any USPTO filing, and whether/when to file `"Freedom Included"` in the entity's name. | [`#33` Comment 2](https://github.com/frdminc/fiefd/issues/33#issuecomment-7846613458) |
| **10** | **Wave 5 contributor terms** | Choose Option 1 (FSFE FLA-2.0 adapted for US law), Option 2 (DCO), or a hybrid; decide whether to obtain legal review before Wave 5 opens external PRs. | [`#34`](https://github.com/frdminc/fiefd/issues/34), [`djbclark-ade#1191`](https://github.com/frdminc/djbclark-ade/issues/1191) |
