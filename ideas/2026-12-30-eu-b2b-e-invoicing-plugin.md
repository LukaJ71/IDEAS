# EU B2B E-Invoicing Plugin (WooCommerce / Shopify / Stripe)

- **Date:** 2026-12-30
- **Type:** Business / B2B Micro-SaaS (Compliance Plugin)
- **Verdict:** `PARK`
- **Status:** Parked (2026-12-31 live competitor check)

## Context & Verified Regulatory Wave (as of Dec 2026)
- Mandatory B2B structured e-invoicing is rolling out across Europe: Belgium, Croatia, and Poland mandates active in 2026–2027; France SMEs from **1 September 2027**; Germany phased issuing through 2027–2028; **Slovenia's ZIERDED Act** makes domestic B2B e-invoicing mandatory from **1 January 2028** (PDFs no longer qualify—must be structured XML such as e-SLOG 2.0 or EN 16931-compliant standards via certified providers/Peppol).
- EU-wide cross-border B2B e-invoicing and digital reporting under **ViDA** (Directive (EU) 2025/516) take effect **1 July 2030**.

## Live Competitor Update (2026-12-31)
- Already heavily crowded—including free plugins and a strong Slovenian incumbent. `POP` (free WordPress/WooCommerce plugin for SdI/Peppol/KSeF/ZUGFeRD), `Verteco` (free Peppol plugins for WooCommerce/Shopify with a Slovenia page), `Germanized Pro`, and Slovenian incumbent `Space Invoices` (Shopify/WooCommerce/Stripe + UJP/bizBox/FINA/XRechnung) already cover this category well, leaving little room for a zero-connection founder.

---

## 1. Classification & Steelman
- **Type:** Business / B2B Micro-SaaS (E-commerce Compliance Plugin)
- **Steelman:** A merchant-facing plugin for **WooCommerce, Shopify, or Stripe** that collects the buyer's VAT/Peppol ID at checkout, validates it via VIES, generates compliant structured XML (EN 16931 / Peppol / ZUGFeRD / e-SLOG 2.0), and dispatches it through an existing certified e-delivery/Peppol API provider (e.g., Storecove, Banqup, DDD Invoices) instead of building an access point from scratch.

---

## 2. Quick Scorecard (1–10)
| Criterion | Score | Why |
| :--- | :---: | :--- |
| **Value / Demand** | **8/10** | Legal deadline forces SMEs to act—PDF invoices by email stop being legally valid for domestic B2B. |
| **Student Feasibility** | **6/10** | Core plugin + API dispatch is buildable, but country-by-country XML edge cases, credit notes, and tax-rule updates eat time during exams. |
| **Distribution / Getting Users** | **8/10** | High-intent search traffic inside Shopify App Store, WooCommerce Marketplace, and Stripe App Marketplace. |
| **Legal & Admin Friction (SI/EU)** | **5/10** | Accuracy/compliance liability risk (must clearly disclaim tax advice), cross-border EU VAT rules, and SaaS revenue requires *s.p.* / *d.o.o.* |
| **Reversibility / Low Cost to Quit** | **8/10** | Cheap to validate via plugin review mining and store-owner interviews before writing production integrations. |

---

## 3. Brutal Reality Check (How This Fails)
1. **Incumbent invoicing plugins will ship this too.** Established tools (e.g., *Sufio*, *Quaderno*, *Lexoffice*, WooCommerce PDF Invoice extensions, local ERPs) already own merchant trust and marketplace rankings. A generic plugin launched too broadly gets buried.
2. **Country-by-country compliance sprawl.** e-SLOG 2.0 (Slovenia), XRechnung/ZUGFeRD (Germany), Peppol (Belgium/Croatia), and France's PPF/PA model each carry edge cases (credit notes, partial refunds, reverse charge, multi-tax carts). Maintaining many countries solo as a 2nd-year student creates brutal support spikes.
3. **API margin squeeze.** Relaying invoices through third-party Peppol APIs (Storecove, Banqup, DDD Invoices) avoids accreditation overhead, but per-invoice API fees eat into margins on low-ARPU plugins.
4. **No warm insider access.** Zero existing relationships with B2B e-commerce merchants or accountants to accelerate initial trust and edge-case feedback.

---

## 4. Slovenia & Student Legal/Status Flags
- **Validate before registering:** You can audit reviews and interview store owners **without registering any business**.
- **Legal form when monetizing:** Recurring SaaS/plugin subscriptions **cannot** be billed via *študentski servis* (*napotnica* only covers occasional work for a client/employer, not selling your own product). Monetizing typically requires opening an *s.p.* (check *normirani s.p.* eligibility) or a *d.o.o.*
- **Student status & benefits:** Opening a full *s.p.* can affect *status študenta*, subsidized meals (*boni*), dorm eligibility (*študentski dom*), scholarships (*štipendije*), health insurance, and parent tax relief (*vzdrževani družinski član*). Verify current rules, contribution amounts, and income caps on **FURS**, **SPOT**, and your scholarship portal (or with a *računovodja*) before registering.
- **Compliance & liability:** Clearly contract as a **software formatting/dispatch tool, not tax or legal advice**. Check EU cross-border B2B VAT registration (*atipični davčni zavezanec*) on **FURS** before issuing your first EU invoice. Maintain GDPR compliance for buyer company/contact data processed through the plugin.

---

## 5. The Remodel (Stronger Version)
- **Keep:** Using an existing Peppol/e-delivery API under the hood + marketplace-driven distribution + regulatory urgency.
- **Cut:** Trying to support WooCommerce, Shopify, *and* Stripe across all EU countries at once.
- **Change:** Narrow to **1 platform + 1–2 tightly linked markets** (e.g., **WooCommerce** focused specifically on **SI e-SLOG 2.0 + AT/DE ZUGFeRD/XRechnung** or **HR**), where generic global apps are slow to support local rules and you can read native Slovenian docs directly.

---

## 6. Verdict
**`REMODEL FIRST`**

The regulatory wave is real and marketplace distribution solves your weak spot from the real estate idea. However, going broad across platforms and countries will bury you in XML edge cases and incumbent competition. Only proceed if you narrow to one ecosystem + one underserved country pair and verify an actual gap in existing plugin reviews first.

---

## 7. Smallest Real Test (7 Days — €0, Zero Code)
1. **Days 1–3:** Audit 1–3 star reviews of existing Shopify/WooCommerce EU invoicing plugins searching for `Peppol`, `ZUGFeRD`, `XRechnung`, `e-SLOG`, `B2B XML`, and `credit note`. Document repeated complaints.
2. **Days 4–6:** Message **20 EU B2B store owners** (DE/HR/BE/SI) asking: *"How are you handling mandatory structured B2B e-invoicing (XML/Peppol) from your store right now—what broke or is still missing?"*
3. **Day 7 (Decision Gate):**
   - **PASS:** ≥ 5/20 confirm no affordable working XML/Peppol checkout plugin solves their exact workflow **AND** ≥ 2 agree to pilot/pay once built.
   - **FAIL:** Most say their ERP/accountant/existing plugin already covers it → **PARK**.

---

## 8. Open Questions
1. Are you interested in accounting/tax/XML workflows enough to maintain boring compliance rules during exam weeks?
2. Which single platform would you pick first (WooCommerce/PHP vs. Shopify/JS vs. Stripe)?
3. Can you get 1–2 local accountants or small Slovenian B2B webshops to validate exact e-SLOG 2.0 requirements before building?
