# Atlassian Forge "Orphan App" Sniper

- **Date:** 2026-12-31
- **Type:** Business / B2B Marketplace Micro-SaaS (Atlassian Forge App Portfolio)
- **Verdict:** `REMODEL FIRST`
- **Status:** Downgraded to Benchmark #4 (2026-12-31 swarm census + Monte Carlo simulation exposed high stall risk & Q4 2026 Forge crowding)

## Context & Verified Marketplace Window (as of 31 Dec 2026)
- **Atlassian Connect End of Support hits on 31 January 2027** (pure Connect apps have been frozen since March 2026, and Jira/Confluence admins have been seeing `LEGACY` warning banners since summer 2026). Hundreds of older apps were never migrated by small/inactive vendors.
- **0% Marketplace revenue share up to $1,000,000:** Since 1 January 2026, Atlassian takes **0% revenue share** on eligible pure **Forge** apps until hitting **$1M lifetime revenue** (17% thereafter vs. 25% for Connect).
- **Corporate per-seat pricing:** December 2026 Marketplace data (9,675 apps) shows typical Cloud apps charging **$0.70–$1.20/user/month** (top apps charge **$1.85–$4.40/user/month**). One 250-seat company at $1.00/user/month = **$250/month** from a single install; ~25 mid-size companies = **$6,000+/month** with zero cold calling.

## Swarm & Simulation Audit Update (2026-12-31)
- **Marketplace census reality (BigIdeasDB 8,800-app census & Maplesprint Oct–Dec 2026):** Median Cloud app has **3 installs** (29.4% have **0 installs**; 65.3% have **0 reviews**). **48.6%** of stranded Connect installs sit in unbuildable giants (Figma, Sentry, Miro, Google Chat, Clockify). **Jira permission/admin audits are flooded** by 6+ brand-new Q4 2026 Forge apps (`AuditSnap`, `AdminLedger`, `Access Auditor`, `User Access Review`), and **Comala Document Control is already on Forge**.
- **2,000-run Monte Carlo result (early Slovenian `s.p.` burn trap):** Launching Global Day 1 forces full Slovenian *s.p.* + `atipični P` (~€586+/mo fixed floor) on first EU payout while installs are tiny → **44.9% stall rate**, median 24m profit only **€2,776** (P10 **-€7,212**), vs. **0.9% stall / €55,125 median profit** for local-first `#1 Posted Worker Vault`. Only reconsider if targeting a verified 100+ user workflow/Git-CI integration gap after running free beta first.

---

## 1. Classification & Steelman
- **Type:** Business / B2B Marketplace Micro-SaaS (Atlassian Forge App Portfolio)
- **Steelman:** Identify **high-install (500–10,000+ installs), unmigrated legacy Connect apps** or badly rated utilities on the Atlassian Marketplace whose vendors abandoned them ahead of the **31 January 2027 Connect End of Support**, and build a cleaner, faster, 100% native **`Runs on Atlassian` (Forge)** replacement that solves the exact same job without external servers or data leaving Atlassian's cloud.

---

## 2. Quick Scorecard (1–10)
| Criterion | Score | Why |
| :--- | :---: | :--- |
| **Value / Demand** | **9/10** | Proven demand before writing code: you only replace apps that hundreds/thousands of companies already installed and rely on. |
| **Student Feasibility** | **8/10** | Pure Forge apps use Node.js/TypeScript + React/UI Kit and are **hosted serverlessly by Atlassian**—no AWS servers crashing during FERI exam weeks. |
| **Distribution / Getting Users** | **8/10** | Built-in corporate search inside Atlassian Marketplace; admins actively filter by **`Runs on Atlassian`** to clear `LEGACY` security warnings. Zero connections required. |
| **Legal & Admin Friction (SI/EU)** | **7/10** | Atlassian handles global customer billing/invoicing, and data stays inside Atlassian's cloud (minimal GDPR/procurement friction). Still requires *s.p.* / *d.o.o.* in Slovenia before collecting paid payouts. |
| **Reversibility / Low Cost to Quit** | **9/10** | €0 to research stranded apps and build a Forge prototype on a free Atlassian developer site. Forge/TypeScript skills also translate straight to high-paying remote jobs. |

---

## 3. Brutal Reality Check (How This Fails)
1. **Cloning a dead app nobody actually pays for.** Many unmigrated Connect apps are *free* utilities or abandoned experiments with 200 installs and $0 willingness to pay. **Rule:** Only target **paid** (or heavily reviewed) apps with real company usage and recent complaints/unanswered support tickets.
2. **Atlassian "Sherlocks" you (builds it natively).** Atlassian aggressively ships native features (for example, Jira's Summer 2026 release added native Formula fields, Capacity views, and Rovo AI search). Target **boring niche admin, compliance, export, governance, Confluence macro, or JSM workflow gaps** Atlassian ignores.
3. **Marketplace ranking inertia.** Even if an old Connect app displays a `LEGACY` warning, it continues working after 31 January 2027 (no announced hard shutoff date—Atlassian just stops supporting/evolving Connect, so features gradually break). Expect 3–6 months of Marketplace SEO, clean docs, and first reviews to rank and compound rather than overnight riches.
4. **Forge platform limits & enterprise support.** Forge enforces strict runtime/storage quotas and UI constraints—some complex Connect features cannot be replicated cleanly in pure Forge. Also, a 300-seat enterprise paying $300/month expects fast, professional bug fixes even during exam week.
5. **Mega-vendor competition (Appfire, Tempo, Adaptavist).** Do not try to rebuild ScriptRunner or Tempo Timesheets. Hunt **small, focused single-job apps** owned by tiny/solo vendors who walked away.

---

## 4. Slovenia & Student Legal/Status Flags
- **Research, building, and launching a FREE app:** €0 cost and **zero business registration** needed to build on a free Atlassian developer site and validate real installs.
- **Turning on Paid-via-Atlassian:** Selling marketplace apps is commercial software revenue—it **cannot** go through *študentski servis* (*napotnica*). Before activating paid payouts on Atlassian Marketplace, you need a registered business entity (typically *s.p.*—check *normirani s.p.* eligibility—or *d.o.o.*).
- **Student status & benefits:** Opening a full *s.p.* can impact *status študenta*, subsidized meals (*boni*), dorm eligibility (*študentski dom*), scholarships (*štipendije*), health insurance, and parent tax relief (*vzdrževani družinski član*). Double-check current contribution amounts, income caps, and rules on **FURS**, **SPOT**, and your scholarship portal (or with a *računovodja*) before registering.
- **Cross-border payouts / VAT:** Atlassian Marketplace payouts come from an international entity (typically US/AU/EU corporate structure depending on partner agreement). Confirm exact VAT (*atipični davčni zavezanec* / reverse charge / export of services) and withholding-tax form (`W-8BEN-E`) handling with a Slovenian *računovodja* before taking your first payout.
- **IP rule (critical):** Never copy a competitor's code, trademarks, or exact UI branding—build an original implementation from scratch targeting the same underlying user need.

---

## 5. The Remodel (How to Maximize Money & Minimize Risk)
- **Keep:** 100% pure **Atlassian Forge** (`Runs on Atlassian` badge + 0% revenue share up to $1M + zero hosting bills).
- **Cut:** Building any large complex suite (Gantt charts, full time-tracking, AI agents—Rovo/Appfire own those).
- **Change:** Focus strictly on **1 of 3 high-retention, low-support mini-categories**:
  1. **Jira / Confluence Admin & Governance Cleanup** (permission audits, inactive-user/stale-page cleanup, bulk config/field audits, compliance/approval sign-offs).
  2. **Confluence Macros & Structured Export/Reporting** (clean PDF/Excel/audit-ready exports, regulated document control, tables/templates for ISO/QA teams).
  3. **Jira Service Management (JSM) Workflow Utilities** (canned responses, SLA/escalation helpers, customer-portal form/validation helpers).

---

## 6. Verdict
**`TEST NOW`** *(7-day Marketplace sniper audit first—zero code until picking 1 proven target).*

With zero business connections and a goal of making real money cleanly, **Atlassian Forge** offers the highest money-per-customer, lowest hosting/GDPR overhead, and strongest built-in B2B distribution available to a solo CS student in 2027.

---

## 7. Smallest Real Test (7 Days — €0, Zero Code)
1. **Days 1–4 (Mine the Atlassian Marketplace):** Spend 1–2 hours/day filtering Paid Jira Cloud, Confluence Cloud, and JSM apps. Look specifically for apps with:
   - **500+ installs** (proves corporate demand),
   - **Still on Connect** (no `Runs on Atlassian` badge—check for a Connect *Descriptor* link under Resources or release dates frozen since early 2026), **AND/OR**
   - **Recent 1–2 star reviews** complaining about broken features, abandoned support, or bloated pricing.
   - Build a shortlist of **10 candidate apps**.
2. **Days 5–6 (Feasibility & Sherlock check):** For the top 3 candidates, verify:
   - Can the core 80% job be built cleanly in **pure Forge** (Node.js/TS + Forge Storage/UI) in **under 3 weeks**?
   - Check Atlassian's public Cloud Roadmap to confirm Atlassian isn't shipping that exact feature natively in 2027.
3. **Day 7 (Demand proof before coding):** Check Atlassian Community forums for users complaining about that exact missing feature or `LEGACY` app, and reply helpfully (or post a short validation question asking admins what they need in a `Runs on Atlassian` replacement).
4. **Pass / Fail Threshold:**
   - **PASS:** You find **≥ 1 paid Connect/abandoned app with 500+ installs** (or a 2–3 star paid app with 1,000+ installs) whose core job is buildable in pure Forge in ≤ 3 weeks AND not on Atlassian's native roadmap → **build MVP & submit to Marketplace**.
   - **FAIL:** Every good target requires complex external servers, hits hard Forge API limits, or is already replaced by 3+ fresh `Runs on Atlassian` competitors → **pivot the same 1-star review sniper method to the Shopify App Store**.

---

## 8. Open Questions
1. Have you ever used **Jira or Confluence** before (or Node.js/TypeScript/React)? *(A free Atlassian developer site takes 5 minutes to spin up, so zero prior Jira experience is not a blocker.)*
2. Should we kick off the Day 1–4 Marketplace sniper search right now to build our first shortlist of stranded Connect / 2-star Jira & Confluence apps?
