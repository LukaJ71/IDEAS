# QR Equipment Calibration & Spare-Parts Portal

- **Date:** 2026-12-30
- **Type:** Business / Vertical B2B SaaS (After-Sales & Spare-Parts Revenue Recovery)
- **Verdict:** `TEST NOW`
- **Status:** Top priority candidate (14-day zero-code discovery sprint at ECHO Instruments d.o.o. + peers)

## Context & Unfair Advantage (Updated)
- **Insider access:** Mum works at **ECHO Instruments d.o.o.** (Slovenske Konjice, ~20 employees, manufactures & distributes scientific, environmental, pharma, and biotech measuring instruments).
- **Critical new constraint from Luka (2026-12-30):** **ECHO is currently having a hard time selling enough machines and spare parts.**
  - *Strategic implication:* Do **not** pitch this as "back-office calibration tracking / admin efficiency" (companies with tight sales cut nice-to-have admin tools). Reframe the core value proposition around **direct spare-parts & calibration revenue recovery from the installed base** (turning past machine sales into recurring, high-margin filter/sensor/calibration orders before customers forget or buy generic third-party parts).

---

## 1. Classification & Steelman
- **Type:** Business / Vertical B2B SaaS (After-Sales Revenue Recovery for Industrial/Lab Equipment Distributors & OEMs)
- **Steelman:** A lightweight **QR-code equipment, calibration & spare-parts passport** for small/mid-size instrument manufacturers and distributors. Every machine sold gets a QR sticker; scanning it gives the buyer (lab, factory, pharma team) instant access to the manual, latest calibration certificate PDF, and a 1-click "Order Spare Filter/Sensor / Request Calibration" button—while the seller gets automated renewal reminders so high-margin spare-parts and service revenue stops leaking away.

*Why everyone wins:* The **seller/OEM** recovers recurring spare-parts & calibration orders from machines they already sold; the **lab/factory buyer** passes ISO/GMP audits in 5 seconds and reorders the exact right part without digging through old emails; **you** sell sticky B2B SaaS (€150–€400/mo per distributor/OEM).

---

## 2. Quick Scorecard (1–10)
| Criterion | Score | Why |
| :--- | :---: | :--- |
| **Value / Demand** | **8/10** | Measuring instruments require periodic calibration and consumables; missed renewals and forgotten part numbers directly lose high-margin revenue. |
| **Student Feasibility** | **8/10** | Clean CS web app (CRUD + QR pages + PDF vault + email reminders + CSV/ERP export). Zero messy Gmail OAuth or AI hallucination risk; easy to maintain during FERI exams. |
| **Distribution / Getting Users** | **7/10** | Warm insider door at ECHO for discovery/design; clear, findable ICP across SI/AT/DE/EU/US (exhibitor lists from *Analytica*, *Achema*, *IFAT*). Still requires B2B outreach—not viral. |
| **Legal & Admin Friction (SI/EU)** | **8/10** | B2B equipment serial numbers & calibration PDFs carry minimal personal data (tiny GDPR surface vs. consumer email inboxes). |
| **Reversibility / Low Cost to Quit** | **9/10** | Costs €0 to validate with ECHO + 15 similar distributors before writing code. Beats generic coursework as real-world B2B proof. |

---

## 3. Brutal Reality Check (How This Fails)
1. **Hard sell if framed as "efficiency" while sales are tight.** Because ECHO is struggling to sell enough machines and spare parts, a pure "tracking/admin dashboard" feels like an extra cost. It only earns urgency if it demonstrably **generates more spare-parts/calibration orders**—not just organizes PDFs.
2. **If customers buy third-party parts or skip calibration, QR codes alone won't fix pricing.** If ECHO's spare-parts slump is caused by price competitiveness, slow quotes, or shrinking customer budgets, a QR reorder button won't magically create demand. You must verify *why* spare parts aren't selling.
3. **The "ERP already sort of does it" trap.** Companies of ECHO's size often use *Pantheon*, *Vasco*, *Minimax*, *Odoo*, or *SAP B1* plus Excel. If Excel feels "annoying but good enough," switching requires clear revenue upside.
4. **CMMS / field-service incumbents.** Broad maintenance platforms exist (*MaintainX*, *UpKeep*, *SafetyCulture*, *ToolSense*, *ServiceMax*). You lose if you build an *internal* factory maintenance tool; you only win by focusing on **external multi-customer distributor/OEM portals + spare-parts reorders**.
5. **Single-customer custom-software trap.** Building strictly for ECHO creates a bespoke tool nobody else buys. Must verify **≥ 3 unrelated distributors/OEMs** share the exact same problem before scaling as SaaS.
6. **Slow B2B sales cycles.** Expect 2–6 week decision cycles and director/service-lead demos (slow acquisition, strong retention).

---

## 4. Slovenia & Student Legal/Status Flags
- **Discovery & validation:** €0 cost and **zero business registration** required.
- **Early paid pilot option (*študentski servis*):** Unlike multi-customer SaaS, if ECHO (or a similar Slovenian `d.o.o.`) pays you to build a pilot/internal tool *for* them, working via ***študentski servis* (*napotnica*)** is standard and legal—**CRITICAL:** negotiate **IP ownership in writing** up front so you retain rights to commercialize the generalized software later.
- **Scaling to multi-customer SaaS:** Selling subscriptions to multiple companies (SI/DACH/EU) **cannot** use *študentski servis*—requires registering an *s.p.* (check *normirani s.p.* eligibility) or *d.o.o.* and checking EU B2B VAT (*atipični davčni zavezanec*) on **FURS**.
- **Student benefits to check before registering *s.p.*:** Verify current rules, contribution amounts, and income thresholds for *status študenta*, *boni*, *štipendija*, *študentski dom*, health insurance, and parent tax relief (*vzdrževani družinski član*) on **FURS**, **SPOT**, and your scholarship portal (or with a *računovodja*).
- **Compliance boundary:** Explicitly state your software **stores and displays** certificates uploaded by the distributor—you are **not** an ISO 17025 / accredited metrology lab and carry zero measurement liability.

---

## 5. The Remodel (Stronger Version)
- **Keep:** B2B scientific/industrial instrument OEMs & distributors as your vertical (high margins, weak startup competition, scales directly SI → AT/DE/IT → EU/US).
- **Cut:** Building any demo or landing page before interviewing insiders; pitching it purely as "PDF organization."
- **Change:** Reframe around **revenue recovery & selling**—and probe **3 candidate pains** in the same ECHO discovery call so the data tells you which product to build:
  1. **Spare-parts & calibration revenue recovery** (this QR portal + automated reorder reminders for the installed base).
  2. **New-machine pipeline / EU public tender & research-grant radar** (helping small OEMs catch cross-border public tenders and funded lab projects early).
  3. **Self-serve product/spare-parts selector & instant quote generator** (removing PDF/email friction for foreign buyers and partner distributors).
  - *(Bonus cross-check: also ask ECHO's engineers whether their connected instruments fall under the **EU CRA** 11 Dec 2027 deadline.)*

---

## 6. Verdict
**`TEST NOW`** *(14-day zero-code discovery sprint—NO coding until Day 14).*

Strongest overall fit across all evaluated ideas: clean CS feasibility, minimal GDPR/OAuth headaches, low startup competition, sticky B2B economics, and—crucially—a real human door into the industry. Reframe around **selling more spare parts & calibrations** immediately so it solves a top-line revenue pain rather than a nice-to-have admin annoyance.

---

## 7. Smallest Real Test (14 Days — €0, Zero Code)
1. **Days 1–3 (Warm discovery at ECHO):** Meet your mom (30 min) and, if possible, whoever handles **sales / service / spare parts**. Do **not** pitch an app. Ask:
   - *"Why are machine and spare-part sales slower right now—losing deals on price, missing buyers/tenders, distributors not pushing, or existing customers forgetting/buying third-party parts?"*
   - *"Walk me through what happens after a machine is sold—how do you know when that customer needs calibration, filters, or sensors again?"*
   - *"Where do you copy-paste between Excel, Outlook, PDFs, and your ERP?"*
2. **Days 4–10 (External repeatability check):** Take the #1 revenue/spare-parts pain you heard at ECHO and contact **15 peer small lab/measuring/industrial equipment distributors** in SI/AT/DE (e.g., *Analytica* / *IFAT* exhibitors). Honest student outreach: *"I'm a CS student in Maribor researching how small instrument OEMs/distributors drive repeat spare-parts and service sales—can I ask 3 questions for 10 minutes?"*
3. **Days 11–14 (Mockup & WTP check):** Sketch 3 clickable screens (Figma or quick static HTML, max 4 hours) solving that exact revenue pain and ask: *"If this existed next month, would you pay €150/month for it—or what's missing?"*
4. **Pass / Fail Threshold:**
   - **PASS:** ECHO + **≥ 3 unrelated distributors** independently confirm the same revenue/spare-parts bottleneck **AND** ≥ 2 agree to pilot v1 with real machines/workflows (with clear willingness to pay if it brings in orders).
   - **FAIL:** Problem is purely macro demand/price competitiveness that software can't fix, ERP covers it cleanly, or pain is unique to ECHO → **PARK** SaaS (optionally pursue a paid *študentski servis* project for CS experience, then pick a different angle).

---

## 8. Open Questions
1. What is your mom's role at ECHO (sales, administration, accounting, logistics, engineering/service)?
2. *Why* specifically are machine and spare-parts sales hard right now (too few leads, losing quotes on price, foreign distributors underperforming, or past buyers not reordering)?
3. Are you willing to ask her for a 20-minute chat with one of her colleagues in sales or service this week?
