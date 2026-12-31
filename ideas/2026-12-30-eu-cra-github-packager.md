# EU CRA GitHub Compliance Packager

- **Date:** 2026-12-30
- **Type:** Business / B2B DevTools & Compliance SaaS
- **Verdict:** `REMODEL FIRST`
- **Status:** Downgraded (2026-12-31 live competitor check — 13+ CRA tools already live)

## Context & Verified Regulatory Wave (as of Dec 2026)
- The **EU Cyber Resilience Act (Regulation (EU) 2024/2847)** has **Article 14 vulnerability/incident reporting** live since **11 September 2026** (via ENISA's Single Reporting Platform, including for products already on the market).
- **Full applicability hits on 11 December 2027** (less than 12 months away): machine-readable SBOM, vulnerability handling across the support period, 10-year technical documentation file, and conformity assessment / CE marking for commercial products with digital elements sold in the EU.

## Live Competitor Update (2026-12-31)
- **13+ dedicated CRA tools are already live**, including `CVD Portal` (€0 free / €99/mo), `CRA-Ready.io` (AI agent + GitHub + ENISA 24h/72h drafts), `Unicis` (€19/mo), `CRA-Portal.eu`, `CETome`, `sbomify`, and `Distr`. Without business connections or security credentials, winning CTO trust from scratch with a generic CRA GitHub app is brutal—needs a narrow stack wedge before reconsidering.

---

## 1. Classification & Steelman
- **Type:** Business / B2B DevTools & Compliance SaaS
- **Steelman:** A lightweight **GitHub/GitLab app** built for small EU/US software, firmware, and IoT teams (5–50 people) that cannot afford €30k+ enterprise compliance suites. On every release, it automatically generates a CRA-compliant SBOM, monitors dependencies for actively exploited CVEs (drafting 24h/72h ENISA reporting packets), and compiles a versioned CRA Technical Documentation archive ready for EU buyers or auditors.

---

## 2. Quick Scorecard (1–10)
| Criterion | Score | Why |
| :--- | :---: | :--- |
| **Value / Demand** | **8/10** | Hard EU legal deadline (11 Dec 2027) with serious penalties and market-access risk for in-scope products. |
| **Student Feasibility** | **7/10** | Strong fit for CS skills (GitHub Apps, CI/CD, SBOM tooling like Syft/Trivy, versioned PDF/JSON archives); async and exam-friendly. |
| **Distribution / Getting Users** | **7/10** | GitHub Marketplace, developer SEO, and targeted outreach to small EU hardware/embedded/SDK teams. |
| **Legal & Admin Friction (SI/EU)** | **6/10** | Near-zero personal data (PII), but compliance/regulatory liability disclaimers are critical; SaaS sales require *s.p.* / *d.o.o.* |
| **Reversibility / Low Cost to Quit** | **8/10** | Zero code needed to interview 20 CTOs/engineers this week; high portfolio value for CS even if pivoted. |

---

## 3. Brutal Reality Check (How This Fails)
1. **Pure cloud SaaS is mostly out of scope.** Targeting random SaaS startups fails—CRA applies primarily to **products with digital elements** (desktop/mobile apps, embedded/IoT firmware, connected hardware, on-prem software, commercial SDKs/components, and remote data processing required for a product function). Your targeting must be surgical.
2. **Open-source SBOM scanners already exist.** Developers already have free *Syft*, *Grype*, *Trivy*, and GitHub Dependabot. Nobody pays €99–€399/mo just for a raw SBOM JSON file—you only win by owning the **CRA-specific evidence workflow** (release-linked technical file, support-period tracking, 24h/72h ENISA early-warning drafts, auditor-ready export).
3. **Harmonised standards are still evolving.** Official Journal citations of CRA harmonised standards remain incomplete as of late 2026; your templates and checklists need careful maintenance and clear "tooling aid, not legal certification" positioning.
4. **Slow trust threshold for a student founder.** Selling compliance software to CTOs/hardware makers requires looking credible on security (handling private repos/dependency manifests safely, minimal GitHub permissions).

---

## 4. Slovenia & Student Legal/Status Flags
- **Validate before registering:** Interviews and discovery cost €0 and require **no business registration**.
- **Legal form when monetizing:** Multi-customer B2B SaaS **cannot** be invoiced via *študentski servis*; it requires registering an *s.p.* (check *normirani s.p.* eligibility) or *d.o.o.* (An initial custom CI/CD compliance setup *for* one Slovenian hardware company could potentially be done via *študentski servis* if IP ownership is explicitly agreed in writing—verify first.)
- **Student status & benefits:** Before registering an *s.p.*, verify current consequences for *status študenta*, *boni*, *študentski dom*, *štipendije*, health insurance, and parent tax relief (*vzdrževani družinski član*) on **FURS**, **SPOT**, and your scholarship portal (or with a *računovodja*).
- **Compliance & liability:** Explicitly state the tool **assists with documentation and workflow automation**—it does **not** perform notified-body conformity assessments or provide legal certification. Check EU B2B VAT registration (*atipični davčni zavezanec*) on **FURS** before billing non-Slovenian EU customers.

---

## 5. The Remodel (Stronger Version)
- **Keep:** GitHub-native automated release evidence + hard Dec 2027 deadline + targeting 5–50 person teams priced out of enterprise GRC tools.
- **Cut:** Trying to sell to generic cloud SaaS companies or building another vulnerability scanner from scratch.
- **Change:** Wrap existing OSS tools (Syft/Trivy/OSV) into an opinionated **CRA Release Packet Generator** aimed squarely at **small EU industrial/lab/IoT hardware OEMs & embedded teams** (bonus: you can immediately check with **ECHO Instruments d.o.o.** engineers whether their connected measuring instruments fall under CRA!).

---

## 6. Verdict
**`TEST NOW`** *(secondary test candidate alongside the ECHO equipment portal—do not split focus simultaneously).*

This is the strongest pure-CS, globally scalable compliance SaaS idea in the backlog: minimal PII, async self-serve distribution via GitHub, high developer willingness to pay, and a hard EU deadline under 12 months away. Validate willingness to pay before writing any code.

---

## 7. Smallest Real Test (7 Days — €0, Zero Code)
1. **Days 1–5:** Reach out to **20 CTOs/founders/engineering leads** of small EU software, embedded/IoT, or connected-instrument companies (include Slovenian hardware/firmware firms—and ask ECHO's engineers as a sanity check). Ask:
   - *"Which of your products are in scope for the EU CRA (Sept 2026 reporting / Dec 2027 full compliance)?"*
   - *"What is your current plan for automated SBOMs, 24h/72h ENISA reporting drafts, and the 10-year technical file?"*
   - *"What would make you pay €99+/mo for a GitHub action/app instead of using free Syft/Trivy + spreadsheets?"*
2. **Days 6–7 (Decision Gate):**
   - **PASS:** ≥ 5/20 confirm they have no CRA tooling yet **AND** express concrete interest in paying €99+/mo for an automated GitHub CRA evidence packet.
   - **FAIL:** Most rely on existing enterprise tools, think CRA doesn't apply to them, or expect free open-source scripts to suffice → **PARK**.

---

## 8. Open Questions
1. Do you actually enjoy DevOps, CI/CD, GitHub Apps, and cybersecurity tooling enough to stay motivated through boring regulatory docs?
2. Are ECHO Instruments' own measuring devices connected/software-driven enough to fall under CRA (giving you a real first design partner)?
3. Can you differentiate clearly from free GitHub Actions + Syft/Trivy checklists on day one?
