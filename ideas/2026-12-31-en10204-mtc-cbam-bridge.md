# Lightweight EN 10204 3.1 Material Test Certificate (MTC) Checker + 2028 CBAM Downstream Bridge

- **Date:** 2026-12-31
- **Rank:** #3 Overall (Ready Backup — activate if #1 and #2 fail validation)
- **Type:** Business / Vertical B2B SaaS (Manufacturing QA & Trade Compliance)
- **Verdict:** `PARK` *(Ready Backup #3 — do not split focus during #1's 14-day sprint)*
- **Status:** Validated swarm survivor; parked behind #1 and #2

## Verified Market & Regulatory Context (as of Dec 31, 2026)
- **Local density right beside FERI:** Cona Tezno (Maribor) hosts **200+ industrial/automotive suppliers** feeding Magna Steyr, Mercedes, VW, and Iveco, alongside Celje/Štajerska metalworking & CNC shops exporting to AT/DE.
- **Proven live SI/DACH demand:** Consulting/AI agencies in **Slovenia (`aecagents.si`, Dec 15, 2026)** and **Austria (`eurokommerz.at`, Dec 24, 2026)** are actively pitching custom on-prem EN 10204 3.1 certificate checkers—proving real buyer pain where SaaS rivals are overpriced or wrong-niche (`GoSmarter` £350/mo UK stockholder tool; `SteelAxis` €500/mo EN 1090 welding OS; `StahlNorm` focused on structural welding/WPS).
- **2028 CBAM Downstream Expansion Bridge (Breaking Dec 1, 2026):** EU Parliament & Council reached provisional agreement (ENVI endorsed Dec 10, 2026; plenary vote indicative **12 April 2027** — *not yet final law*) to extend CBAM from **1 January 2028** to **417 downstream steel & aluminium CN codes** (machinery parts, motors, cables, vehicle parts, fasteners) + pre-consumer scrap. Only **2 of 39** live CBAM vendors currently cover downstream metal precursors—and EN 10204 3.1 mill certs already carry heat numbers, grades, chemical composition (CEQ), and melt/pour origin!

---

## 1. Classification & Steelman
- **Type:** Business / Vertical B2B SaaS (Manufacturing QA + Future CBAM Precursor Data)
- **Steelman:** An affordable (€99–€169/mo) EN 10204 3.1 (`Abnahmeprüfzeugnis 3.1`) certificate checker & customer handover-dossier builder for **non-welding CNC shops, flange/valve machinists, and small metal distributors** in SI/DACH: OCR/VLM extracts heat number, grade, cert type (flagging 2.2 sent instead of 3.1), chemistry, and mechanical properties with **click-to-source bounding boxes**, runs a **deterministic spec rule engine** (never letting an LLM pass/fail steel), and bundles 1-click customer handover ZIPs—creating a natural 2028 upsell into CBAM downstream BOM precursor packs.

---

## 2. Quick Scorecard (1–10)
| Criterion | Score | Why |
| :--- | :---: | :--- |
| **Value / Demand** | **7/10** | Strong for high-volume steel stockholders/flange machinists (40+ certs/mo), weak for tiny CNC shops handling only 5–15 certs/mo. |
| **Student Feasibility** | **7/10** | ~190 hrs MVP; multi-mill scanned PDF layouts & EN 10168 codes require disciplined OCR + deterministic verification UX. |
| **Distribution / Getting Users** | **7/10** | Cona Tezno/Maribor/Celje/Graz industrial density right next to FERI; pan-EU standard (EN 10204) + global ASTM MTR expansion. |
| **Legal & Admin Friction (SI/EU)** | **7/10** | Minimal PII (mill certificates); strict disclaimer *"extraction assistant—human QA signs off"* to avoid material-failure liability. |
| **Reversibility / Low Cost to Quit** | **8/10** | €0 zero-code test asking 20 local shops/distributors for monthly cert volume + 5 redacted sample PDFs. |

---

## 3. Monte Carlo Simulation Summary (2,000 Runs)
- **€99/mo SI → €169/mo DACH/EU from M7+:**
  - Month 12 MRR: **€1,041 median** | Month 24 MRR: **€2,856 median** (P10 €811 / P90 €6,745; ~20 companies)
  - 24m Net Profit: **€11,126 median** (P10 -€2,638 / P90 €42,689)
  - P(MRR ≥ €3k @ M18): **29.4%** | P(Stall): **15.8%** | P(Burnout): **30.5%**

---

## 4. Brutal Reality Check (How This Fails)
1. **Low volume at small job shops:** A 10-person CNC shop processing 10 certs/month won't pay €99/mo—you must target **metal stockholders, flange/valve/pressure-part machinists, and automotive Tier-2s** processing 40+ certs/month.
2. **Messy real-world mill scans:** Skewed bilingual faxes/scans with multi-heat tables break naive LLM extractors; one silent misread destroys QA trust unless every field links to a highlighted PDF crop.
3. **2028 CBAM downstream law not finalized yet:** Watch the **12 April 2027** EU plenary vote before building CBAM precursor features.

---

## 5. Slovenia & Student Legal/Status Flags
- Same verified 2026/2027 Slovenian student-founder rules as `#1`: €0/no registration for discovery; *študentski servis* valid only for custom SI dev work (keep IP in writing); full *normirani s.p.* (~€465.78/mo Year 1 with 50% PIZ discount, pending Mar 1, 2027 reset) once ≥€700/mo MRR is committed; `atipični P` EU VAT registration (`DDV-P2`) before foreign API spend/EU billing; verify student-benefit impacts first.

---

## 6. The Remodel (Keep / Cut / Change)
- **Keep:** Non-welding CNC/distributor wedge (avoid `StahlNorm`'s EN 1090 welding territory) + deterministic rule checks + click-to-source PDF highlights.
- **Cut:** Full ERP/MES replacement and competing with `GoSmarter` on UK cutting optimization.
- **Change:** Treat EN 10204 3.1 handover packs as the 2027 wedge, then layer on **CBAM 417 downstream precursor reporting** once finalized in Q2 2027.

---

## 7. Smallest Real Test (14 Days — Activate Only If #1 and #2 Fail)
1. Call/visit **20 Cona Tezno / Štajerska metal distributors & automotive/pressure-part machinists**.
2. Ask: *"How many EN 10204 3.1 certs do you verify per month, and how many minutes does checking + customer dossier assembly take?"*
3. **Pass:** ≥ 5 firms process **40+ certs/month** (3+ hrs/week) and share 5 redacted sample PDFs for a free demo check.

---

## 8. Open Questions
1. Are there enough 40+ cert/month metal distributors & Tier-2 machinists within reach of Maribor/Graz to validate fast?
2. Will the April 12, 2027 EU CBAM downstream vote preserve mill-level precursor tracing (amplifying this wedge dramatically)?
