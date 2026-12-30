# E-Commerce Agency Checkout & Pixel Monitor

- **Date:** 2026-12-30
- **Type:** Business / B2B SaaS (Monitoring / QA Automation)
- **Verdict:** `PARK`
- **Status:** Parked fallback (easy to build technically, but weaker differentiation and zero insider edge)

---

## 1. Classification & Steelman
- **Type:** Business / B2B SaaS (E-Commerce Synthetic Monitoring)
- **Steelman:** A zero-config automated monitor sold **to Shopify/WooCommerce agencies** (where 1 agency manages 10–40 client stores) that runs hourly Playwright checks across product → cart → shipping → checkout → Meta/Google conversion pixel firing, sending instant Slack/WhatsApp alerts with screenshots/videos on silent breakage plus a branded weekly "all checks passed" report agencies forward to their clients.

---

## 2. Quick Scorecard (1–10)
| Criterion | Score | Why |
| :--- | :---: | :--- |
| **Value / Demand** | **7/10** | One silently broken checkout or ad pixel over a weekend burns thousands in ad spend; clear financial pain. |
| **Student Feasibility** | **8/10** | Clean CS build (Playwright + scheduler + Slack/WhatsApp alerts + PDF/HTML report). Fully async and exam-friendly. |
| **Distribution / Getting Users** | **6/10** | Agency sales multiply each close by 10–40 stores, but cold agency outreach is crowded and noisy. |
| **Legal & Admin Friction (SI/EU)** | **8/10** | Uses synthetic test paths (minimal/no real customer PII); standard SaaS registration (*s.p.* / *d.o.o.*) when monetizing. |
| **Reversibility / Low Cost to Quit** | **9/10** | Trivial to pilot manually for 1 agency before building a multi-tenant dashboard. |

---

## 3. Brutal Reality Check (How This Fails)
1. **Crowded generic monitoring market.** Established tools (*Checkly*, *Ghost Inspector*, *Datadog Synthetics*, *UptimeRobot*, plus Shopify-specific alert apps) already handle synthetic browser tests. You lose immediately if you look like a generic uptime checker.
2. **High churn when nothing breaks.** Clients cancel monitoring subscriptions after 3 quiet months thinking "we don't really need this." Retention depends heavily on the weekly client-facing report proving visible value to the agency's end clients.
3. **Flaky test maintenance.** Dynamic cookie banners, Cloudflare/bot checks, CAPTCHAs, changing themes, and regional shipping rules break Playwright scripts constantly—creating annoying support noise during exam weeks unless carefully constrained.
4. **Zero unfair advantage.** Compared to your warm access inside scientific/industrial instruments (`ECHO Instruments d.o.o.`), you have no insider relationships with e-commerce agencies.

---

## 4. Slovenia & Student Legal/Status Flags
- **Validate before registering:** Outreach and scoping cost €0 with no registration needed.
- **Legal form when monetizing:** Multi-agency recurring SaaS **cannot** run through *študentski servis*; requires *s.p.* (check *normirani s.p.* eligibility) or *d.o.o.* (A one-off custom QA script setup for a single Slovenian agency could potentially be invoiced via *študentski servis*—verify terms first.)
- **Student status & benefits:** Verify current rules for *status študenta*, *boni*, *študentski dom*, *štipendije*, health insurance, and parent tax relief (*vzdrževani družinski član*) on **FURS**, **SPOT**, and your scholarship portal (or with a *računovodja*) before registering an *s.p.*
- **Compliance note:** Ensure automated test runs **never trigger real payments or spam merchant analytics/ad pixels** (use explicit test flags/URL params or non-submitting checkout steps), and check EU B2B VAT (*atipični davčni zavezanec*) on **FURS** before billing non-Slovenian EU agencies.

---

## 5. The Remodel (Stronger Version)
- **Keep:** Selling to agencies (10x multiplier), Meta/Google pixel + checkout focus (higher urgency than plain HTTP uptime), and branded weekly proof reports (anti-churn).
- **Cut:** Full self-serve multi-tenant builder for v1 and trying to monitor arbitrary sites with anti-bot challenges.
- **Change:** Position strictly as a **"Client-Retention & Ad-Spend Insurance Report"** for small **Shopify/WooCommerce performance-marketing agencies** (e.g., €99/mo for 5 stores), where the agency explicitly allowlists your test runner.

---

## 6. Verdict
**`PARK`**

Technically clean, low legal friction, and easy to maintain as a FERI CS student—making it a sensible backup idea. However, it has high churn risk, flaky bot-protection maintenance, tough competition, and zero insider distribution edge compared to the ECHO vertical or EU CRA.

---

## 7. Smallest Real Test (7 Days — €0, Manual Pilot)
1. **Days 1–5:** DM/email **25 small Shopify/WooCommerce agencies** (UK/US/EU). Ask: *"When was the last time a client's checkout, discount code, or conversion pixel broke silently after an update?"*
2. **Offer:** Monitor **5 of their client stores** for 14 days using a simple manual Playwright script + Slack alert + weekly PDF summary, converting to **€99/mo** if useful.
3. **Pass / Fail Threshold:**
   - **PASS:** ≥ 3/25 agencies commit to a paid pilot (or written willingness to pay €99/mo after 14 days).
   - **FAIL:** Fewer than 3 bite or they already rely on Checkly/built-in alerts → keep **PARKED**.

---

## 8. Open Questions
1. Do you have any interest in e-commerce/marketing agencies, or would you find this boring compared to dev tooling or industrial B2B?
2. How would you prevent automated hourly checkout tests from polluting real Meta/Google ad attribution metrics for paying stores?
3. Only revisit this if both the ECHO equipment portal and EU CRA fail validation—agreed?
