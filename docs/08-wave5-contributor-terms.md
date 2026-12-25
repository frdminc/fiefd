<!--
SPDX-FileCopyrightText: 2026 Freedom Included / Daniel Joseph Barnhart Clark
SPDX-License-Identifier: GPL-3.0-or-later
-->

# 08 — Wave 5 Contributor Terms Decision Record (Options & Open Questions)

> **Status: Draft options record — no decision made.**
> Tracking issue: [`frdminc/fiefd#34`](https://github.com/frdminc/fiefd/issues/34). Related context: [`frdminc/fiefd#33`](https://github.com/frdminc/fiefd/issues/33) (funding/entity), [`frdminc/djbclark-ade#1191`](https://github.com/frdminc/djbclark-ade/issues/1191) (2026-12-01 Wave 5 baseline).
>
> **Not legal advice. No terms chosen. No binding legal text.** This document records primary-source research, documented precedent, project trade-offs, and questions for qualified legal counsel so the operator (`djbclark`) can decide Wave 5 contributor terms before external pull requests open.

---

## 1. Context & Wave 5 Gate

### 1.1 Previously Recorded Baseline (2026-12-01)

Per [`AGENTS.md`](../AGENTS.md), [`docs/05`](05-project-change-recommendations-and-migration.md), and [`frdminc/djbclark-ade#1191`](https://github.com/frdminc/djbclark-ade/issues/1191), Wave 5 is queued last in the roadmap and gates opening external contributions across `frdminc/*` and `djbclark/*`:

- **Prior baseline agreement (`djbclark-ade#1191`):** A click-through Copyright Assignment Agreement (`COPYRIGHT-ASSIGNMENT.md`) assigning external contributor copyright to **"Freedom Included / Daniel Joseph Barnhart Clark"**, with *"a broad reciprocal license back to the contributor and an irrevocable non-exclusive permissive license fallback for jurisdictions where full copyright assignment is restricted by law"*.
- **Exemptions:** Automated exemption for `djbclark` and operator-owned automation accounts.
- **PR gate:** Keep `pull_request_creation_policy=collaborators_only` on `frdminc/fiefd` (and other gated repos) until Wave 5 lands.
- **Multi-repo license posture under REUSE ([`REUSE.toml`](../REUSE.toml), [`AGENTS.md`](../AGENTS.md)):**
  - `GPL-3.0-or-later`: `fiefd` hub (`*`, `.github/**`, `docs/**`, `site/**`), `tendcf`, and `handqa`.
  - `Apache-2.0`: `sudo-secretspec`, `fiefd-schemas`, and `ci-offload`.
  - `MIT`: `aiuse` and `djbclark-ade`.
  - Planned utility policy in `AGENTS.md`: *"sole-authored utility extractions relicensed case-by-case when needed by Apache/MIT forks"*.

### 1.2 Why Wave 5 Terms Are Re-Opened (`#34` & `#33`)

Two gaps opened after the 2026-12-01 ruling:

1. **No binding anti-relicensing constraint in `#1191`:** `djbclark-ade#1191` specifies an unconditional copyright assignment without an FSFE-style fiduciary obligation or reversion clause. Following single-owner relicensing events between 2018 and 2024 (see §1.3), [`frdminc/fiefd#34`](https://github.com/frdminc/fiefd/issues/34) notes that bare assignment to a private owner can deter hobbyist contributors who fear their work being closed or sold, while selling GPL exceptions has near-zero demand for an end-user tool like `fiefd` (FSF: [*On Selling Exceptions to the GNU GPL*](https://www.gnu.org/philosophy/selling-exceptions.html)).
2. **Assignee legal-entity mismatch:** `djbclark-ade#1191` names *"Freedom Included / Daniel Joseph Barnhart Clark"*, whereas [`frdminc/fiefd#33`](https://github.com/frdminc/fiefd/issues/33) records an operator decision (2026-12-18) to form a **plain single-member LLC in the operator's home state in early January 2027** (and tracks the `freedomincluded.llc` domain). Whether the grantee should be the individual, that LLC, or a future steward entity remains unresolved.

### 1.3 Relicensing Precedent Driving Contributor Distrust

Primary vendor notices document why private-owner assignment faces skepticism even when prior releases remain under older licenses:

- **MongoDB (2018-10-16):** `AGPLv3` → Server Side Public License v1 (`SSPL`), non-OSI-approved ([MongoDB SSPL FAQ](https://www.mongodb.com/legal/licensing/server-side-public-license/faq)).
- **Elastic (2021 → 2024-08-29):** `Apache-2.0` → dual `SSPL`/`ELv2` from 7.11; later added `AGPLv3` as a third option ([Elastic Licensing FAQ](https://www.elastic.co/pricing/faq/licensing), [Elastic Blog](https://www.elastic.co/blog/elasticsearch-is-open-source-again)).
- **HashiCorp (2023-08-10):** `MPL-2.0` → Business Source License 1.1 (`BSL 1.1`) ([HashiCorp Blog](https://www.hashicorp.com/en/blog/hashicorp-adopts-business-source-license)).
- **Redis (2024-03-20 → 2025-05-01):** `BSD-3-Clause` → `RSALv2`/`SSPLv1`; later added `AGPLv3` as a third option starting with Redis 8 ([Redis Licenses](https://redis.io/legal/licenses/), [Redis Blog](https://redis.io/blog/agplv3/)).

Secondary reporting documents the resulting community forks (OpenSearch, OpenTofu, Valkey; [The New Stack, Dec 2024](https://thenewstack.io/what-happens-to-relicensed-open-source-projects-and-their-forks/)).

### 1.4 Why Corporate Purpose Clauses Do Not Substitute

As noted in [`#34` comment `#issuecomment-7846614141`](https://github.com/frdminc/fiefd/issues/34#issuecomment-7846614141) and [`#33` comment `#issuecomment-7846613458`](https://github.com/frdminc/fiefd/issues/33#issuecomment-7846613458), an LLC operating-agreement purpose clause or a Delaware public-benefit charter cannot give outside contributors legal standing to enforce a Free Software promise:

- **Delaware PBC (`8 Del. C. §§ 365(b), 367`):** [`delcode.delaware.gov/title8/c001/sc15/`](https://delcode.delaware.gov/title8/c001/sc15/) states directors have no duty to public-benefit beneficiaries (`§ 365(b)`), and enforcement suits require plaintiffs holding at least **2%** of outstanding shares (`§ 367`, or `$2,000,000` market value if listed).
- **Delaware Public Benefit LLC (`6 Del. C. §§ 18-1204(b), 18-1206`):** [`delcode.delaware.gov/title6/c018/sc12/index.html`](https://delcode.delaware.gov/title6/c018/sc12/index.html) contains parallel language: no duty to outside beneficiaries (`§ 18-1204(b)`), and derivative enforcement requires members/assignees holding at least **2%** of profit interests (`§ 18-1206`, or `$2M` if listed).
- **Home-state caveat:** Per `#33` (2026-12-18), the planned LLC will be formed in the operator's **home state**, not necessarily Delaware. Delaware law is cited as the benchmark discussed in `#34`; counsel must check the actual home state's LLC statute, though non-member beneficiaries generally lack statutory standing absent a direct bilateral contract. A public pledge alone is reputational, not enforceable.

### 1.5 Shared Tooling & Click-Through Enforcement Constraints

Independent of which terms Wave 5 selects, two verified tooling findings govern `djbclark-ade#1191`'s proposed pipeline:

- **Do not use `contributor-assistant/github-action`:** Verified archived (`archived: true`, last pushed `2026-03-23T13:22:27Z`) at [`github.com/contributor-assistant/github-action`](https://github.com/contributor-assistant/github-action).
- **Avoid `pull_request_target` on untrusted PRs:** Per GitHub Docs ([*Securely using `pull_request_target`*](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target)), `pull_request_target` executes with elevated base-repo token/secrets and *"GitHub provides a default event policy that blocks the `pull_request_target` event in public repositories."* Any Wave 5 check (assignment ledger verification or `Signed-off-by` check) should run read-only on `pull_request` events without write tokens or executing untrusted PR code.
- **No action needed while gated:** Keeping `pull_request_creation_policy=collaborators_only` holds external PRs closed until Wave 5 ships.

---

## 2. Option 1: Copyright Assignment + Binding Free Software Pledge (FSFE FLA-2.0)

Option 1 keeps the single-holder copyright assignment concept from `#1191` but replaces bare assignment with an **FSFE Fiduciary Licence Agreement 2.0 (FLA-2.0)** style agreement adapted for U.S. law by counsel.

### 2.1 Core FLA-2.0 Mechanics

> **Source-access note:** Official pages [`fsfe.org/activities/fla/fla.en.html`](https://fsfe.org/activities/fla/fla.en.html) and [`contributoragreements.org/about.html`](https://contributoragreements.org/about.html) were inspected via search snippets rather than direct page fetches (sandbox browse blocks on 2026-12-19). **Obtain the complete official FLA-2.0 legal text from FSFE / ContributorAgreements.org before legal review.**

Per [`fsfe.org/activities/fla/fla.en.html`](https://fsfe.org/activities/fla/fla.en.html), the [2017-10-13 FLA-2.0 release announcement](https://fsfe.org/news/2017/news-20171013-01.en.html), and [ContributorAgreements.org](https://contributoragreements.org/ca-cla-chooser/) (whose chooser also lists *"Fiduciary License Agreement 2.1 / Contributor Agreement"*):

- **Economic-rights consolidation:** Concentrates economic rights in a single **Trustee** (natural person, company, or organization) *"to concentrate all deciding power within one entity and prevent fragmentation of rights on the one hand, while preventing that single entity from abusing its power on the other."*
- **Moral rights retained:** *"So-called moral rights (e.g. authors right to be identified as author) remain with the original author and are inalienable."*
- **Reciprocal grant-back:** *"the Trustee reciprocally grants the Contributor a non-exclusive worldwide, royalty-free, perpetual and irrevocable licence to same extent as it was originally transferred from the Contributor."*
- **Patent license:** FLA-2.0 adds an express patent license and cross-jurisdiction framing compared to FLA-1.x.
- **Availability caveat:** FSFE states it *"is no longer accepting new projects under the Fiduciary Programme at the moment"*, directing projects to use the customizable FLA-2.0 template themselves.

### 2.2 Reversion Clause & Anti-Abuse Guarantee

The distinguishing protection is the misuse/reversion guarantee: *"if the Trustee acts against the principles of Free Software, all granted rights and licences return to their original owners."*

- Requires the Trustee to keep contributed code available under FSF-approved Free Software licenses.
- **Policy boundary to clarify for `fiefd`:** `GPL-3.0-or-later`, `Apache-2.0`, and `MIT` are all FSF-approved, so moving a contribution from `GPL-3.0-or-later` (`fiefd`, `tendcf`, `handqa`) into `Apache-2.0`/`MIT` siblings (`sudo-secretspec`, `fiefd-schemas`, `ci-offload`, `aiuse`, `djbclark-ade`) still depends on whether the adapted FLA's external licensing policy explicitly permits copyleft-to-permissive relicensing.
- **Selling exceptions tension:** FSF notes it *"never sells exceptions"* ([`selling-exceptions.html`](https://www.gnu.org/philosophy/selling-exceptions.html)). Carving proprietary exceptions into an adapted FLA would undermine the contributor-trust rationale behind choosing Option 1.

### 2.3 Legal Counsel & Entity Prerequisites

Adapting FLA-2.0 (authored in a European civil-law context, e.g., German **UrhG § 29(1)** forbidding inter vivos copyright transfer: [`gesetze-im-internet.de/englisch_urhg`](https://www.gesetze-im-internet.de/englisch_urhg/englisch_urhg.html); see also [JOLTS](https://www.jolts.world/index.php/jolts/article/view/6/4)) to a U.S. project requires qualified counsel review of:

- **Signed-writing rule (`17 U.S.C. § 204(a)`):** Transfers of copyright ownership require a signed written instrument.
- **Electronic execution & retention (ESIGN Act, `15 U.S.C. § 7001`):** Whether a GitHub PR checkbox plus an append-only committed ledger (`CLA-SIGNERS.toml`) with durable identifiers (numeric GitHub user IDs and archived snapshots, since handles can be renamed or deleted) satisfies attribution, intent, and retention (`§ 7001(e)` / consumer consent under `§ 7001(c)`). Reference compilation: [`govinfo.gov` Title 17](https://www.govinfo.gov/content/pkg/USCODE-2011-title17/html/USCODE-2011-title17.htm).
- **Non-waivable 35-year termination right (`17 U.S.C. § 203`):** Author-executed transfers other than works made for hire are subject to a statutory termination window beginning 35 years after execution (or 35 from publication / 40 from execution for publication grants; [`uscode.house.gov`](https://uscode.house.gov/us/usc/t17/s203/), [`law.cornell.edu`](https://www.law.cornell.edu/uscode/text/17/203)).
- **Reversion & insolvency/M&A mechanics:** Whether automatic reversion works as a condition subsequent under U.S. copyright and state contract law vs. a termination right, interaction with downstream users' existing licenses (`GPL-3.0` § 10 / `Apache-2.0` / `MIT`), and treatment during bankruptcy, dissolution, sale, or member incapacity.
- **Civil-law & employer contributions:** Fallback non-exclusive/exclusive license mechanics for Germany, Austria, Slovenia, Hungary, and similar jurisdictions, plus employer/work-for-hire corporate contributions (CCLA or employer disclaimer).
- **Entity prerequisite:** Major documented FLA adopters such as KDE e.V. ([FSFE 2017 announcement](https://fsfe.org/news/2017/news-20171013-01.en.html)) and the FSF ([`why-assign.html`](https://www.gnu.org/licenses/why-assign.html)) are **nonprofit organizations** with institutional continuity. Assigning rights to an individual or a **for-profit single-member LLC** introduces entity-mismatch, state trust-law ambiguity, and succession/transfer questions if a nonprofit steward or foundation forms later.

---

## 3. Option 2: DCO 1.1 (`Signed-off-by`) + Inbound=Outbound

Option 2 replaces copyright assignment with the **Developer Certificate of Origin v1.1** ([`developercertificate.org`](https://developercertificate.org/), `Copyright (C) 2004, 2006 The Linux Foundation and its contributors`), paired with each repository's outbound license (**inbound = outbound**).

### 3.1 Core DCO 1.1 Mechanics

- **Legal nature:** DCO v1.1 is a **certification of provenance and right to submit — neither a copyright assignment nor an independent license grant** (see [*Open Source Law, Policy and Practice*, Oxford Academic](https://academic.oup.com/book/44727/chapter/378965960)). Contributors retain full copyright in their contributions.
- **Summary of Clauses (a)–(d)** ([`developercertificate.org`](https://developercertificate.org/)):
  - **(a)** Created in whole or in part by the submitter, who has the right to submit under the open-source license indicated in the file.
  - **(b)** Based on previous work under an appropriate open-source license, with the right to submit modifications under the same license (unless permitted under a different license), as indicated in the file.
  - **(c)** Provided directly by someone else who certified (a), (b), or (c), unmodified by the submitter.
  - **(d)** Understanding that the project and contribution are public and that the record of the contribution (including personal information submitted with the sign-off) is maintained indefinitely.
- **No `§ 204(a)` transfer:** Because rights pass via non-exclusive license under the repository's outbound terms, U.S. signed-writing rules for copyright assignment (`17 U.S.C. § 204(a)`) are not triggered. The DCO text itself must be used verbatim (*"changing it is not allowed"*).
- **Patent grant depends on outbound license:** `GPL-3.0` § 11 and `Apache-2.0` § 3 include express patent grants, whereas **`MIT` (`aiuse`, `djbclark-ade`) has no express patent license clause**.
- **AI-assisted contributions precedent:** Linux Kernel documentation ([`docs.kernel.org/process/coding-assistants.html`](https://docs.kernel.org/process/coding-assistants.html)) states: *"AI agents MUST NOT add Signed-off-by tags. Only humans can legally certify the Developer Certificate of Origin (DCO)."* A human submitter must review AI-generated code and attach their own sign-off. This directly affects `fiefd`, `tendcf`, and `djbclark-ade`, where AI agents author many changes.
- **Low-risk CI check:** Verified with a read-only `pull_request` check inspecting `Signed-off-by:` commit trailers (no `pull_request_target`, no write tokens).

### 3.2 License Upgrades (`-or-later`) & Enforcement

- **`GPL-3.0-or-later` upgrade path (Section 14):** Per [`gnu.org/licenses/gpl-3.0.txt`](https://www.gnu.org/licenses/gpl-3.0.txt), *"If the Program specifies that a certain numbered version of the GNU General Public License 'or any later version' applies to it, you have the option of following the terms and conditions either of that numbered version or of any later version published by the Free Software Foundation."* Section 14 notes future versions *"will be similar in spirit to the present version."*
- **Limits of `-or-later`:** It covers **only** future FSF-published GPL revisions. Switching to an incompatible license (for example `GPL-3.0` → `Apache-2.0`/`MIT`, or closing source) requires **every affected copyright holder's consent** — creating a strong structural barrier against unilateral relicensing.
- **GPL enforcement:** Per Eben Moglen's [*Why the FSF Gets Copyright Assignments*](https://www.gnu.org/licenses/why-assign.html) (updated Jan 13, 2025), *"only the copyright holder or someone having assignment of the copyright can enforce the license"* in court. The same Jan 2025 revision adds that *"there may be legal mechanisms available to users for obtaining complete and corresponding source code... However, the copyright holder remains best empowered to enforce the license in a simple and straightforward way."* Under DCO, copyright-based enforcement requires participating contributors to join or assign specifically for enforcement.

### 3.3 Sole-Authored Utility Relicensing Boundary

`AGENTS.md` contemplates *"sole-authored utility extractions relicensed case-by-case when needed by Apache/MIT forks."* Under DCO:

- **Permitted:** Utilities authored solely by `djbclark` (or entities/contributors who explicitly grant permission) with **zero unconsented external contributions** remain freely relicensable into `Apache-2.0` (`sudo-secretspec`, `fiefd-schemas`, `ci-offload`) or `MIT` (`aiuse`, `djbclark-ade`) sibling repos.
- **Blocked:** Any file containing external contributor-copyrighted code under `GPL-3.0-or-later` cannot be relicensed to `Apache-2.0` or `MIT` without obtaining permission from every external copyright holder on that code. Cleanly factoring reusable utilities into standalone permissive repos (as already done with `frdminc/fiefd-schemas` and `frdminc/ci-offload`) avoids hitting this boundary later.

---

## 4. Option 3: Phased Hybrid (DCO First; Optional FLA Later)

Option 3 sequences the two mechanisms over time rather than blocking Wave 5 on legal drafting and entity setup:

- **Phase A (at Wave 5 opening):** Adopt **DCO v1.1 (`Signed-off-by`) + inbound=outbound** across `frdminc/*` and `djbclark/*`, using a read-only `pull_request` trailer check and human-only sign-off policy for AI-assisted contributions. Keep sole-authored reusable utilities isolated in `Apache-2.0`/`MIT` sibling repos (following the `fiefd-schemas` and `ci-offload` pattern).
- **Phase B (conditional, future):** Introduce an adapted **FSFE FLA-2.0** (Option 1) **only if and when** a dedicated steward entity (such as a nonprofit foundation, fiscal sponsor, or counsel-vetted successor entity) exists and concrete operational need arises (e.g., active single-name GPL enforcement or frequent multi-author license migration).

### 4.1 Variant Noted in `#34`: Component-Scoped Hybrid

Issue [`frdminc/fiefd#34`](https://github.com/frdminc/fiefd/issues/34) also mentions a **component-scoped hybrid**: *"DCO by default, with an assignment only for components meant to be relicensed."* There is no single standardized industry text for either hybrid. Compared to a purely phased rollout, a component-scoped split:

- Lets designated utility modules remain single-holder/relicensable from day one, **but**
- Immediately incurs legal-review cost for the assignment/FLA track, adds `REUSE.toml`/directory-boundary enforcement overhead during refactors, and risks contributor confusion over which rule applies to a given directory or PR.

### 4.2 Transition Caveats for a Phased Rollout

- **Existing DCO commits do not retroactively assign:** If Option 3 later transitions from Phase A (DCO) to Phase B (FLA), commits accepted during Phase A remain copyrighted by their original authors unless those contributors affirmatively execute the FLA afterward.
- **No entity blocker for Wave 5:** Phase A avoids coupling Wave 5's launch to the January 2027 home-state single-member LLC formation or to resolving nonprofit/trustee continuity now.
- **Copyleft-to-permissive policy still needs clarity in Phase B:** Any future FLA must specify explicitly whether assigned `GPL-3.0-or-later` contributions may be moved into `Apache-2.0`/`MIT` siblings.

---

## 5. Comparison Matrix

| Dimension | Prior Baseline (`#1191` Unconditional CAA) | Option 1 (FSFE FLA-2.0, U.S.-adapted) | Option 2 (DCO 1.1 Inbound=Outbound) | Option 3 (Phased Hybrid: DCO Now, Optional FLA Later)* |
| --- | --- | --- | --- | --- |
| **GPL enforcement** | Single-holder (`Freedom Included` / assignee) | Single-holder Trustee (unless reversion triggered) | Fragmented — requires contributor(s) to join or assign for enforcement | Fragmented during Phase A (DCO); single-holder only for post-FLA contributions in Phase B (or earlier if component-scoped) |
| **License upgrades** | Unilateral by single holder | Single holder, restricted to FSF-approved Free Software licenses per FLA policy | `GPL-3.0-or-later` § 14 covers future FSF revisions *"similar in spirit"*; incompatible switches need all contributors' consent | Per Phase A (`-or-later` only) until/unless Phase B FLA lands for new/re-signed contributions |
| **`Apache-2.0`/`MIT` sibling utility sharing (`AGENTS.md`)** | Permitted (single holder) | Permitted **only** if adapted FLA licensing policy explicitly allows copyleft → permissive relicensing | Blocked on externally contributed `GPL` files; permitted for **sole-authored** code (or with all authors' consent) | Same as Option 2 in Phase A (mitigated by keeping shared utilities in `Apache-2.0`/`MIT` sibling repos); FLA-governed in Phase B |
| **Contributor trust & friction** | Lowest trust / highest friction post-2018–2024 relicensings; no binding anti-closure promise | Better trust than bare CAA due to reversion clause, **higher friction** than DCO (novel legal doc; still assigns to private LLC unless nonprofit exists) | **Highest trust / lowest friction** (familiar Linux-kernel norm; structural barrier to closing source) | High trust / low friction at Wave 5 opening; future Phase B transition requires clear communication (and legacy DCO authors opt in voluntarily) |
| **Legal review cost** | High (U.S. counsel drafting, `§ 204(a)`, ESIGN/UETA, civil-law fallback) | Highest (U.S. counsel adaptation of FLA-2.0, reversion/bankruptcy/M&A, `§ 203`, trust-law review) | **Lowest** (verbatim DCO v1.1 text; no assignment drafting) | Lowest at Wave 5 opening; defers FLA legal cost until/unless a steward entity and real need exist *(component-scoped variant pays up front)* |
| **Entity dependency** | Requires resolving grantee mismatch (`Daniel Joseph Barnhart Clark` vs. Jan 2027 LLC) | Strongly benefits from a **nonprofit/steward entity** with continuity (cf. KDE e.V., FSF); awkward with single-member for-profit LLC | **None** — works cleanly with an individual, single-member LLC, or future nonprofit | **None at Wave 5 opening**; Phase B activates only if/when a steward entity forms |
| **Contributor copyright retention** | No (assigned; reciprocal license back) | No (economic rights transferred; moral rights retained; grant-back + reversion) | **Yes** — contributors keep copyright | Yes in Phase A; No on Phase B FLA-covered contributions |
| **Patent grant clarity** | Must be drafted explicitly | Included in FLA-2.0 | Relies on outbound license (`GPL-3.0` § 11 & `Apache-2.0` § 3 cover patents; **`MIT` has no express patent grant**) | Same as Option 2 in Phase A; FLA-2.0 adds patent grant in Phase B |
| **Selling GPL exceptions** | Legally possible *(demand noted near-zero in `#34`)* | Likely barred unless proprietary carve-outs defeat trust goal | Not possible without all contributors' consent | Not possible during Phase A |

\* *Note: In `#34`'s **component-scoped hybrid** variant (DCO default + assignment/FLA only on named relicensable paths), rows split immediately by directory rather than by phase, paying legal-cost and `REUSE.toml` boundary complexity up front.*

---

## 6. Open Operator Decisions

> **No decision has been recorded here.** All choices below remain open for `djbclark` (e.g., via `/steps` on [`frdminc/fiefd#34`](https://github.com/frdminc/fiefd/issues/34)):

1. **Select Wave 5 contributor-terms model:**
   - Option 1 (FSFE FLA-2.0 adapted for U.S. law),
   - Option 2 (DCO 1.1 `Signed-off-by`, inbound=outbound),
   - Option 3 (Phased Hybrid: DCO at Wave 5 opening; optional FLA only if/when a steward entity forms),
   - `#34` component-scoped hybrid (DCO default + assignment/FLA for named relicensable paths), or
   - Retain the 2026-12-01 `#1191` baseline (unconditional assignment + grant-back).
2. **Legal review timing & budget:** Whether to engage U.S. IP/open-source counsel before Wave 5 (mandatory for Option 1, `#1191`, or component-scoped hybrid; optional sanity check for Option 2 / Phase A).
3. **Grantee legal identity (if any assignment/FLA is chosen now or later):** Reconcile `djbclark-ade#1191` (*"Freedom Included / Daniel Joseph Barnhart Clark"*) against the planned **early January 2027 home-state single-member LLC** (`#33`) or defer assignment until a nonprofit/steward entity exists.
4. **AI-assisted external contribution policy:** Whether to adopt Linux Kernel-style wording barring AI agents from adding `Signed-off-by` and requiring human review/certification (and corresponding disclosure rules if assignment/FLA is chosen).
5. **`MIT` repo patent-grant posture:** Whether DCO without an express patent license is acceptable for `MIT` repos (`aiuse`, `djbclark-ade`), or whether an inbound patent grant / license change is wanted.
6. **Utility-extraction discipline:** Confirm whether cross-license shared utilities should be authored/extracted into `Apache-2.0`/`MIT` sibling repos before accepting external `GPL-3.0-or-later` contributors (avoiding the DCO sole-author boundary).
7. **Wave 5 rollout & tooling gate:** Confirm keeping `pull_request_creation_policy=collaborators_only` until the chosen read-only `pull_request` check (without `contributor-assistant/github-action` or `pull_request_target`) is deployed and `AGENTS.md` / `docs/05` / `djbclark-ade#1191` are updated to match the final decision.

### Questions to Carry Into Legal Counsel Review (If Assignment/FLA Is Pursued)

- Does the **actual home state's** LLC statute (beyond Delaware `6 Del. C. § 18-1206` / `8 Del. C. § 367`) provide any enforceable third-party standing via charter/operating agreement, or is a bilateral agreement required?
- What happens to assigned rights and reversion obligations upon **LLC dissolution, M&A/sale, bankruptcy, death/incapacity of the sole member**, or transfer to a future nonprofit?
- Does FLA-2.0's reversion clause operate reliably as a condition subsequent or breach/termination right under U.S. law, and how does it interact with downstream `GPL-3.0` § 10 / `Apache-2.0` / `MIT` licensees?
- Does FLA-2.0's Free Software covenant permit relicensing `GPL-3.0-or-later` contributions into `Apache-2.0`/`MIT` siblings, or must an external licensing policy draw that boundary explicitly?
- How does **`17 U.S.C. § 203`** (35-year non-waivable termination right) interact with a perpetual fiduciary assignment + grant-back, and does a fiduciary agreement with a for-profit single-member LLC trigger state trust-law ambiguity?
- What minimum GitHub click-through UX and archive retention satisfies **`17 U.S.C. § 204(a)`** and **ESIGN (`15 U.S.C. § 7001`) / UETA**, including civil-law non-assignability fallbacks (`UrhG § 29(1)`) and employer/work-for-hire contributions?

---

## 7. Primary Sources & Retrieval Notes

| Source | URL | Status |
| --- | --- | --- |
| `frdminc/fiefd#34` (and `#issuecomment-7846614141`) | https://github.com/frdminc/fiefd/issues/34 | Read directly via `gh` |
| `frdminc/fiefd#33` (and `#issuecomment-7846613458`) | https://github.com/frdminc/fiefd/issues/33 | Read directly via `gh` |
| `frdminc/djbclark-ade#1191` | https://github.com/frdminc/djbclark-ade/issues/1191 | Read directly via `gh` |
| DCO v1.1 | https://developercertificate.org/ | Browsed directly (2026-12-19) |
| Oxford Academic: *Open Source Law, Policy and Practice* | https://academic.oup.com/book/44727/chapter/378965960 | Search snippets / citation (2026-12-19) |
| FSFE FLA overview | https://fsfe.org/activities/fla/fla.en.html | Search snippets only (browse blocked) — retrieve full FLA-2.0 text before counsel review |
| FSFE FLA-2.0 announcement (2017-10-13) | https://fsfe.org/news/2017/news-20171013-01.en.html | Search snippets only |
| ContributorAgreements.org (About / Chooser) | https://contributoragreements.org/about.html · https://contributoragreements.org/ca-cla-chooser/ | Search snippets only (browse blocked) |
| JOLTS: *The Fiduciary Licence Agreement* | https://www.jolts.world/index.php/jolts/article/view/6/4 | Search snippets only |
| GNU GPL v3.0 full text | https://www.gnu.org/licenses/gpl-3.0.txt | Browsed directly (2026-12-19) |
| FSF: *Why the FSF Gets Copyright Assignments* | https://www.gnu.org/licenses/why-assign.html | Browsed directly (2026-12-19) |
| FSF: *On Selling Exceptions to the GNU GPL* | https://www.gnu.org/philosophy/selling-exceptions.html | Browsed directly (2026-12-19) |
| Delaware PBC (`8 Del. C. §§ 361–368`) | https://delcode.delaware.gov/title8/c001/sc15/ | Browsed directly (2026-12-19) |
| Delaware PBLLC (`6 Del. C. §§ 18-1201–18-1208`) | https://delcode.delaware.gov/title6/c018/sc12/index.html | Browsed directly (2026-12-19) |
| U.S. Code `17 U.S.C. § 203` | https://uscode.house.gov/us/usc/t17/s203/ · https://www.law.cornell.edu/uscode/text/17/203 | Search snippets / official citations |
| U.S. Code Title 17 (`§ 204` reference) | https://www.govinfo.gov/content/pkg/USCODE-2011-title17/html/USCODE-2011-title17.htm | Search snippets / secondary summaries |
| German `UrhG` (`§ 29`, English translation) | https://www.gesetze-im-internet.de/englisch_urhg/englisch_urhg.html | Search snippets only |
| MongoDB SSPL FAQ | https://www.mongodb.com/legal/licensing/server-side-public-license/faq | Search snippets only |
| Elastic Licensing FAQ & 2024 blog | https://www.elastic.co/pricing/faq/licensing · https://www.elastic.co/blog/elasticsearch-is-open-source-again | Search snippets only |
| HashiCorp BSL announcement (2023-08-10) | https://www.hashicorp.com/en/blog/hashicorp-adopts-business-source-license | Search snippets only |
| Redis Licenses & 2025 AGPLv3 blog | https://redis.io/legal/licenses/ · https://redis.io/blog/agplv3/ | Search snippets only |
| The New Stack (Dec 2024) | https://thenewstack.io/what-happens-to-relicensed-open-source-projects-and-their-forks/ | Search snippets only |
| Linux Kernel AI Coding Assistants | https://docs.kernel.org/process/coding-assistants.html | Search snippets only |
| `contributor-assistant/github-action` | https://github.com/contributor-assistant/github-action | Verified archived (`2026-03-23T13:22:27Z`) via `gh api` |
| GitHub Docs: *Securely using `pull_request_target`* | https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target | Browsed directly (2026-12-19) |
