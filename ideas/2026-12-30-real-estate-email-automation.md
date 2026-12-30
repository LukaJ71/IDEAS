# Real Estate Email & Viewing Automation

- **Date:** 2026-12-30
- **Type:** Business / B2B SaaS (PropTech automation)
- **Verdict:** `REMODEL FIRST`
- **Status:** Active validation (7-day code freeze)

## Original Pitch
- Plugin web application for real estate agents to automate email responding.
- One interface showing all emails received for an inputted real estate listing.
- Automatically generated email replies using only information provided in the listing or inputted by the real estate agent.
- Automatic calendar integration that offers open slots to view the property.
- Option to automatically send replies.

## Additional Context (Follow-up)
- Already built a **demo and landing page**.
- Looking to build a **scalable business** (not just local custom automation services).
- Does **not** yet have info on where target agents get their inquiry volume (email vs. phone vs. WhatsApp vs. portal chat).

---

## 1. Classification & Steelman
- **Type:** Business / B2B SaaS (PropTech automation)
- **Steelman:** A web app/email plugin for real estate agents that aggregates all incoming inquiries per property listing, drafts or auto-sends replies strictly grounded in the listing's data and agent notes, and proposes open viewing times from the agent's synced calendar.

---

## 2. Quick Scorecard (1–10)
| Criterion | Score | Why |
| :--- | :---: | :--- |
| **Value / Demand** | **6/10** | Real pain for high-volume rentals (50–150 repetitive emails per listing), much weaker for high-ticket sales where agents prefer phone calls. |
| **Student Feasibility** | **4/10** | An MVP is buildable, but production email OAuth verification, multi-provider inbox sync, and B2B support during exam weeks are heavy. |
| **Distribution / Getting Users** | **3/10** | Real estate agents are slow tech adopters, often locked into local CRMs (e.g., *Agent1* in Slovenia) and flooded with generic AI/PropTech tools globally. |
| **Legal & Admin Friction (SI/EU)** | **4/10** | High GDPR exposure (processing buyer/renter inbox data + LLM APIs), AI misrepresentation liability on auto-send, and SaaS cannot be sold via *študentski servis*. |
| **Reversibility / Low Cost to Quit** | **7/10** | Cheap to test now that a demo/landing page exist, provided product code is frozen until demand is verified. |

---

## 3. Brutal Reality Check (How This Fails)
1. **Real estate viewings do not work like dentist appointments.** Syncing an agent's calendar to offer "any open slot" breaks in practice: agents need travel buffers between locations, permission from the current tenant or property owner to enter, and in high-demand markets (like Ljubljana rentals) they batch 5–10 prospects into one fixed viewing window rather than scattering 1-on-1 slots across the week.
2. **Blind auto-send is a liability and trust killer.** Even with strict "only use listing data" prompting, LLMs misinterpret edge cases (*"Ali ima uporabno dovoljenje?"*, *"Ali so stroški fiksni?"*, *"Ali so dovoljeni hišni ljubljenčki?"*). One hallucinated promise can lose a deal or create a legal headache. Most agents will refuse blind auto-send; they want **draft-and-approve** or structured pre-qualification.
3. **The Gmail/Outlook integration wall.** Connecting directly to agents' inboxes via Gmail API (`gmail.modify`/`gmail.readonly` restricted scopes) requires Google OAuth verification and an annual **CASA Tier 2 security assessment** once you scale past test users. Meanwhile, many small Slovenian agencies use random IMAP/webmail servers (cPanel, Outlook desktop, local hosts), which turns a "simple plugin" into an integration nightmare.
4. **Channel mismatch & existing incumbents.** In Slovenia, serious property buyers often call rather than email, and agencies already run local CRMs (like *Agent1* by Kabi, integrated with `nepremicnine.net`). Outside Slovenia, you are competing directly with established platforms that already do AI lead response and scheduling (Follow Up Boss, BoldTrail, Lofty, Wingman, Cal.com/Calendly, AI Emaily, Zapier/Make).
5. **Market size squeeze.** Slovenia (~2M people) has a small ceiling of agencies willing to pay for standalone SaaS. Going EU/English-speaking from day one solves market size but drops you into a brutal, saturated market with zero distribution advantage.

---

## 4. Slovenia & Student Legal/Status Flags
- **Validate before registering:** You can interview agents and run a free pilot with 1–3 agencies **without registering any business**. Do not open an *s.p.* until you have proven willingness to pay.
- **Legal form when monetizing:** Selling a recurring SaaS product **cannot** be invoiced via *študentski servis* (*napotnica* only covers occasional work performed for an employer/client, not selling your own software product). Monetizing SaaS typically requires registering an *s.p.* (e.g., *normirani s.p.* if eligible) or a *d.o.o.*. (If you instead pivot to doing one-off custom automation work *for* an agency, verify with *študentski servis* whether that specific contract qualifies.)
- **Student status & benefits:** Opening a full *s.p.* can affect *status študenta*, subsidized meals (*boni*), dorm eligibility (*študentski dom*), scholarships (*štipendije*), health insurance, and parent tax relief (*vzdrževani družinski član*). Double-check current income caps, contribution rules, and *normirani s.p.* eligibility on **FURS**, **SPOT**, and your scholarship portal—or with an accountant (*računovodja*)—before registering.
- **GDPR & B2B data compliance (major flag):** Reading prospective buyers'/renters' emails means you process third-party personal data as a **Data Processor**. You will need a Data Processing Agreement (*pogodba o obdelavi osebnih podatkov* / DPA) with each agency, a zero-data-retention API agreement with your LLM provider, and clear disclosure of data handling.
- **Cross-border EU VAT:** If you sell B2B SaaS to agencies outside Slovenia, check VAT (*DDV*) identification requirements (*atipični davčni zavezanec*) on **FURS** before issuing your first EU invoice.

---

## 5. The Remodel (Stronger Version)
- **Keep:** Per-listing inquiry grouping + strictly fact-grounded reply drafting + eliminating repetitive scheduling back-and-forth.
- **Cut:**
  - **Blind auto-send** → replace with 1-click "Approve & Send" drafts (or an auto-reply that only sends a pre-qualification + viewing-slot link).
  - **Direct Gmail/Outlook plugin for v1** → replace with a **dedicated forwarding address per listing** (or automatic parsing of `nepremicnine.net` / `bolha.com` lead notification emails). Zero OAuth/CASA headaches.
  - **Naive open-calendar slots** → replace with **property-specific viewing blocks** (agent sets *"Thu 16:00–18:00, 15-min slots"* per listing, and leads pick from that block).
- **Change:**
  - **Narrow the niche to high-volume rental agents / property managers** (Ljubljana, Maribor, Coast, or student/urban rentals in EU cities). Rentals get flooded with 50–100 repetitive emails in 48 hours—that's where the pain is acute enough to pay for.
  - **Start as a productized setup, not a self-serve SaaS:** Build the workflow for 2–3 agencies using off-the-shelf glue (email forwarding + n8n/Make + Cal.com + LLM) to learn real edge cases and test pricing before building a multi-tenant web app.

---

## 6. Updated Reality Check (Post Follow-up)
1. **Builder trap — freeze the code today.** Building a demo and landing page before knowing where agents even get their lead volume is backwards. The upside is that your demo is now a useful **conversation prop**; the danger is sunk-cost bias tricking you into building integrations nobody asked for. Do not write another line of product code until you have real channel data.
2. **"Scalable business" means Slovenia is only your test lab, not your market.** Slovenia (~2M people) cannot support a scalable standalone SaaS here. Use Slovenian agents for fast, cheap, native-language discovery this week, but design for a larger market (e.g., DACH / UK / NL / US) where rental/sales portals generate massive structured inquiry volume.
3. **Bigger market = real competitors.** In larger EU/US markets, portal-email overload *is* real—especially in urban rentals—which is why tools already exist (e.g., *immomio*, *onOffice*, *Propstack* in DACH; *Follow Up Boss*, *Lofty*, *Wingman*, *Street.co.uk* in UK/US). A generic "AI email responder + open calendar" will get crushed on distribution. To scale as a student founder, you need a sharper wedge (e.g., **high-volume rental screening + batched viewing coordination** plugged into 1–2 specific portals).
4. **The #1 unknown is fatal until answered:** It is currently unknown whether target buyers get 80% of their leads via **email**, **phone calls**, **WhatsApp/SMS**, or **inside a portal's closed chat**. If email is only 20% of their headache, an email-only plugin is a vitamin, not a painkiller.

---

## 7. Verdict
**`REMODEL FIRST`** — with an immediate **7-day code freeze**.

The underlying problem (drowning in repetitive listing inquiries) is real in high-volume rentals, so this isn't a dead end. However, the version as pitched—an inbox plugin with naive calendar availability and blind auto-send—will stall on viewing logistics, agent distrust, Google OAuth/GDPR overhead, and hard B2B distribution. Your next job is not building; it is finding out whether email volume is actually big enough to pay for, and in which segment (rentals vs. sales, solo agents vs. property managers, SI vs. EU/UK/US).

---

## 8. Smallest Real Test (7 Days — Using Your Existing Demo)
1. **Day 1:** Record a **60–90 second Loom/screen recording** of your demo (no polishing—just show an incoming listing email → grounded reply → viewing slot).
2. **Days 2–6:** Reach out to **25 agents / property managers**:
   - **10 in Slovenia** (call or email agencies with active rental listings on `nepremicnine.net`—fastest way to get a real 10-minute conversation).
   - **15 in one larger target market** (e.g., UK, Netherlands, Germany, or US—via cold email, LinkedIn, or niche communities like `r/PropertyManagement` / `r/realtors`).
   - Do **not** lead with "buy my SaaS." Ask 3 concrete questions first, then show the 60-second demo:
     1. *Where do most of your listing inquiries come from (email, phone, WhatsApp, portal chat), and roughly how many per listing?*
     2. *What part of replying and booking viewings wastes the most time?*
     3. *(After showing demo)* *What would break if you tried using this on your next listing?*
3. **Day 7 (Decision Gate):**
   - **PASS → Remodel & Pilot:** At least **5/25** confirm email inquiries are a major weekly bottleneck, **≥ 2** ask to test it on live listings, and you see a clear pattern on *which* portal/workflow they share.
   - **FAIL → Pivot or KILL:** Most say inquiries are mostly phone/WhatsApp/closed portal chat, their CRM already handles it, or nobody is willing to spend 10 minutes looking at the demo.

---

### Initial Test Variant (Reference — Non-Demo Concierge Pilot)
Before knowing a demo existed, the original 14-day option was:
- **Days 1–4:** Call/email 15–20 Slovenian rental agents on `nepremicnine.net` to quantify email vs. phone volume.
- **Days 5–10:** Run a free concierge pilot on **1 live rental listing** (email forwarding → simple script/n8n + LLM draft + Cal.com fixed viewing window).
- **Days 11–14:** Ask for written commitment to pay **€50+/month** (or **€250+ one-time setup**).
- **Pass:** ≥ 3/15 confirm email triage is a top weekly bottleneck AND ≥ 1 agent commits in writing to pay after a live pilot.

---

## 9. Open Questions (Recorded)
1. ~~Do you already know 1–2 real estate agents in Slovenia (family/friends) who would let you watch their inbox and workflow for 20 minutes this week?~~ *(Still unanswered — useful for fast discovery.)*
2. ~~Are you trying to build a scalable SaaS business (EU/global) or a student-friendly side income / portfolio project?~~ *(Answered: scalable business.)*
3. ~~Have you checked whether your target agents actually get their lead volume via email rather than phone calls / SMS?~~ *(Answered: unknown — primary blocker for the 7-day test.)*
