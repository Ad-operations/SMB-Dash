# Amazon Ads India Proactive RFP: Master Strategy, Architecture & Slide Playbook

**Prepared For:** Kapil Sharma (Director, Growth Customer Sales, Amazon Ads India) & Head of Agency Partnerships (Dual Entry Point), plus Cross-Functional Leads (Product/Engineering, Operations/SP&S, Trust & Policy)  
**Prepared By:** Sutherland — Advertising, Commerce & Applied Intelligence  
**Target Session:** 90-Minute Working Backwards Executive Session (30-min structured walkthrough + 60-min pilot prioritization & diagnostic scoping)  
**Governing Message:** *"The inventory is built. The next wave of Amazon Ads India revenue comes from activation depth, AI-assisted commercial selling, and three emerging India surfaces—backed by operational guardrails and outcome-linked commercials."*

---

## 1. Strategic Evolution & Deck Audit Summary

This master playbook synthesizes and reconciles all research, deck audits, and architectural iterations into one unified, conflict-free narrative built specifically for Amazon Ads India's Growth Customer Sales mandate.

### 1.1 Audit of Earlier Drafts: What Was Cut, Fixed, or Kept

| Source Artifact | Critical Defects Removed | Strategic Elements Kept & Upgraded |
| :--- | :--- | :--- |
| **`Amazon Advertiser Journey Mapping` (v1 & v4)** | • Duplicate baseline tables & 70% blank cells in v1; 3x repeated tables and unfinished `To be updated` boxes in v4.<br>• Targeting error: `"Amazon Business"` (B2B portal) instead of **Amazon.in Seller Central**.<br>• Outdated blocker: `"no SQL skills for AMC"` (Amazon's native **Ads Agent** already runs natural-language AMC queries in India).<br>• Legacy BPO metrics (`calls made`, onboarding `star ratings`). | • **30/60/90-day activation vs. ongoing scale** cadence.<br>• **Vernacular CaaS** and **Festive War Rooms**.<br>• v4's upgraded **Outcome KPI Dictionary** (*Time to activate*, *First-pass approval*, *TACoS*, *Wasted spend %*, *Insight-to-action rate*) and **DPDP readiness**. |
| **`Sales Assistant Automation Flow` (D365 Template)** | • Fatal tech-stack mismatch: **Microsoft D365, SharePoint, Qlik, BOQs, LBP quotes, ERP PO gating**.<br>• Wrong sales motion (enterprise hardware/ERP quoting instead of auction/event media sales).<br>• Operational drift in v1 Stages 5–7 (campaign trafficking/moderation instead of commercial selling). | • **"Single Front Door"** multi-agent copilot architecture.<br>• **"What Changed"** alerts across 200–1,500 accounts.<br>• Strict **Human-in-the-Loop (HITL)** approval guardrails—rebuilt as **AWS-native** over **Amazon Ads MCP** and pure commercial media selling. |
| **`Transformation Proposal` (11-Play Word Doc)** | • Buyer-mandate overreach: **Play 7 (RL Yield Tuning)** and **Play 10 (Ad-Tech Cloud FinOps)** cross into core Ads Engineering/AWS turf (moved to Phase 2 Appendix).<br>• Unvalidated outside-in projections (`₹1,200–1,900 cr`) presented as headline numbers.<br>• Overlap with Amazon's free native AI (`Creative Agent`, `Ads Agent`). | • **Working Backwards** mechanics (PR/FAQ, 6-week joint diagnostic, matched-control pilots, outcome-linked fees).<br>• **22-year Amazon partnership**, **11,500+ Amazon-aligned consultants**, strict info barriers, and Amazon-controlled VPC delivery. |
| **Operational Leak Research vs. Pure-Growth Steer** | • Standalone support deflection, Day-1 suspension anecdotes, US billing boycotts ($12,500 credits), and $10/day US throttling stories removed from main pitch slides (quarantined to diagnostic hypotheses).<br>• Core ad-tech/yield plays (`Performance+`, `Dynamic TV Creative`, `IVT filtration`) excluded as Amazon Product Engineering turf. | • Pivoted primary lens to **Pure Growth**: every play is judged strictly on **Breadth** (active advertisers), **Depth** (spend per advertiser), or **Surface** (new ad inventory).<br>• Retained high-leverage operational guardrails (Catalog/Buy Box readiness, Pre-Flight India Policy/DPDP, State-Aware Diagnostics, Dec 2026 Reporting Crunch) embedded seamlessly inside the growth engines. |

---

### 1.2 Critical Fact-Checks & Data Traps (Never Violate in the Room)

1. **Never pitch IPL or ICC cricket on Prime Video / MX Player:** IPL and ICC streaming rights belong to **JioHotstar**. Prime Video India held live cricket only for **New Zealand Cricket** home series. Anchor event pitches on **Marketplace Tentpoles** (Great Indian Festival, Prime Day, Great Republic Day Sale, Great Summer Sale, Black Friday) and **Prime Video Originals / MX Player Flagships**.
2. **Never compare Amazon's ₹8,342–8,370 cr FY25 line directly to Flipkart's ₹9,597 cr:** Amazon Seller Services' filing bundles *advertising and allied services* (including logistics), not pure ad revenue. Use illustrative lift ranges with explicitly labeled assumptions instead of head-to-head revenue bar charts.
3. **Never treat Prime Video and MX Player as separate services—or pitch a "Prime Video masthead" gap:** Amazon merged MX Player into Prime Video as **one unified service** (announced May 7, 2026; integrated July 16, 2026), and Prime Video already sells **First Impression Takeover (FITO)** homepage takeovers.
4. **Correct legacy reporting sunset dates:** Official Amazon notices set legacy Sponsored Ads and DSP console report pages to **read-only on December 17, 2026** and **permanently decommissioned on December 31, 2026** (legacy reporting APIs sunset **June 30, 2027**). **DVA display impression-count changes** take effect **January 1, 2027** (~63% drop in counted impressions).
5. **Respect DPDP & Timing:** India's **DPDP Rules** carry penalties up to **₹250 crore** starting **May 13, 2027** (directly impacting QR/send-to-phone CTV ads and audience consent). Anchor major pilot kickoffs to **Q1 2027** rather than pitching late-stage 2026 festive setups.
6. **Never pitch ChatGPT Ads or ad-credit financing as Sutherland-led plays:** Steering sellers to off-platform ChatGPT ads (₹725/day in India) or pitching deferred billing ("Advertise Now, Pay Later") are sensitive Amazon corporate/policy decisions.
7. **Evidence discipline on unconfirmed surfaces:** Always describe Rufus/Alexa+ ads in India, Amazon Now ad specs, and Fire TV/FAST supply as **"not publicly evidenced—to confirm with Amazon."** Never present single-source US anecdotes as verified India facts.

---

## 2. India Market Intelligence, Competitive Landscape & Amazon Inventory Map

### 2.1 Competitive Landscape: Why Amazon Needs an Assisted Growth Engine

India's retail media market is estimated at up to **~₹30,000 crore in 2026** (~15% of Indian ad spend, growing ~30% YoY; e-retail ad spend grew >50% in 2025). Competitors are aggressively monetizing SMBs and quick-commerce demand:

| Competitor | Market Practice | Verified Evidence & Strategic Implication for Amazon Ads India |
| :--- | :--- | :--- |
| **Flipkart** | **Saarthi** (launched ~Sept 2, 2026): platform-funded AI dashboard + zero-cost agency management (Accenture, Dentsu); **Advertise Now, Pay Later (ANPL)**. | ANPL reached 24,000+ sellers; ads grew ~31% YoY in FY26. **Crucial takeaway:** Managed services for Growth sellers is *no longer white space*—but Saarthi has published **zero outcome/ROAS proof**. Amazon's counter must win on **AI cost-to-serve + outcome-linked gain-share**. |
| **Quick Commerce** *(Blinkit, Zepto, Instamart)* | High-intent hyperlocal ads as primary profit engine. | Zepto ad revenue jumped from ₹49 cr (FY24) $\rightarrow$ ₹651 cr $\rightarrow$ **₹1,636 cr (FY26)** (+151%). Combined quick-commerce ads estimated at ₹4,900–6,000 cr in 2026; brand ROAS cited at 5–8x (Zepto IPO filing / Redseer). Creates urgent pressure to monetize **Amazon Now**. |
| **Meesho** | Ads as core monetization lever on a zero-commission marketplace. | Seller ad budgets more than doubled in FY26; >2/3 of sellers by GMV advertise. Proves deep SMB appetite when onboarding friction is removed. |
| **JioHotstar $\times$ Instamart** | Signal-led CTV ads closed into quick-commerce purchases + shoppable carousels & "send to phone." | Launched April 21, 2026. Competes directly for CTV + commerce budgets; requires Amazon to position Prime Video/MX on **verified commerce precision** rather than raw cricket reach. |
| **Meta India & Mercado Libre** | Messaging-native SMB ads & WhatsApp AI Advisors. | **Meta:** 200,000+ SMBs use Click-to-WhatsApp monthly; training 4,000 agencies. **Mercado Libre:** Ad revenue **+73% YoY**, driven by a **WhatsApp AI Advisor** sending automated budget/ROAS nudges to tens of thousands of sellers monthly. |
| **Walmart Connect** | Self-serve CTV for SMBs (**Vibe.co**) + shopping agent ads (**Sparky**). | Vibe.co onboarded 10,000+ SMB/mid-market CTV advertisers; Connect (ex-Vizio) grew 43%. Validates bridging SMBs onto CTV. |

---

### 2.2 Amazon Ads India Surfaces Today: Built Inventory vs. Activation Bottleneck

**Core Finding:** Amazon India has already built most of the CTV, video, and commerce inventory it needs. The binding constraint is **advertiser activation** and **monetizing three emerging surfaces**.

#### A. Unified Prime Video + MX Player CTV Slot Taxonomy
* **What Is Sold Today (High Confidence):** Pre-roll & mid-roll non-skippable video (4–6 mins/hr since June 17, 2025; ₹129/mo ad-free tier), **First Impression Takeover (FITO)**, static Pause Ads & branded carousels, QR-scan shoppable ads, **Interactive Video Ads** (launched Oct 7, 2026—*free for a limited time* with "Add to Cart" / "Get a quote" CTAs), self-serve **Sponsored TV** (₹0 minimum), **Fatafat** micro-drama ads, and in-show integrations/sponsorships.
* **The Commercial Proof Point:** Amazon's Connected Worlds India showcase highlights that **78% of Prime Video India viewers shop on Amazon.in monthly, spending 8.8x more** than non-viewers—yet only **80+ brands** have run Prime Video ads since June 2025 (**<0.1%** of the advertiser base).
* **The Mid-Tier Gap:** Self-serve Sponsored TV has a **₹0 minimum**, while managed DSP reportedly starts around **$35,000**. Mid-market brands (₹2 lakh–₹25 lakh/quarter) lack a packaged, turnkey bridge.
* **Not Publicly Evidenced in India (To Confirm with Amazon):** Interactive pause ads beyond static frames, productized Fire TV home-screen / Fire TV Channels offers (Fire TV reaches 99% of India PIN codes), FAST channels/OEM home screens via DSP (ranked low-priority due to Amazon's strict ad-load discipline), rewarded ads on free tier, and "send-to-phone" formats.

#### B. Content & Shopping Tentpoles Amazon Actually Owns
* **Marketplace Tentpoles:** Great Indian Festival (Diwali), Prime Day, Great Republic Day Sale, Great Summer Sale, Black Friday Sale.
* **Prime Video SVOD Originals:** Flagship premieres (*Mirzapur Movie*, *The Revolutionaries*, *Vansh*) and returning franchises (*Farzi*, *Dahaad*, *Call Me Bae*).
* **MX Player Free Tier ("Free to Me"):** Mass-reach reality/youth slates (*Rise & Fall S2*, *Battleground S2*, *Raktanchal S3*, *Sankalp*) and *Fatafat* micro-dramas (indicative CTV CPM bands: ₹150–350 open programmatic; ₹200–450+ / ₹350–700 audience-targeted deals; exact Amazon rate cards not public).

#### C. Three Emerging Surfaces (Activation & Readiness Plays)
1. **Amazon Now (Quick Commerce):** Scaling past **120+ cities** (~$1B annualized GMV). Ad formats (sponsored listings, banners, brand stores, contextual micro-activations) are still being defined per Amazon's PM job postings—creating an immediate catalog and brand onboarding play.
2. **Rufus & Alexa+ (Conversational Commerce):** Both **Rufus** (1 crore+ India users) and **Alexa+** (launched Sept 16, 2026 in Hindi/English/Hinglish, including Fire TV) are live in India with **no public India ad product yet**. In the US, Rufus Sponsored Prompts moved to paid CPC billing on March 25, 2026 (auto-enrolled, CPCs 15–30% above standard), and only **~22%** of page-1 organic listings appear in Rufus answers because AI surfaces pull from product details, reviews, and Q&A rather than keywords. Position this as a **Catalog & Content Readiness Play** today.
3. **Creator Connections & Amazon Live:** Connecting brands with **5 lakh+ creators**; requires scalable recruitment, vetting, briefing, disclosure compliance, and vernacular production.

#### D. Amazon's Native AI Stack & Integration Hooks
* **Live in India:** **Creative Agent** (free inside Creative Studio) and **Ads Agent** (natural-language analytics inside AMC; expanding to Campaign Manager).
* **Global Integration Hooks for Partners:** **Amazon Ads MCP Server (Lite)** and **AMC Expert Tool** allow AWS-native partner copilots to integrate directly into Amazon Ads workflows without rebuilding native tools.
* **Global Beta (India Unconfirmed):** *Full-Funnel Campaigns* (showing 67% higher long-term ROAS and 29% lower NTB acquisition cost in beta), *DVA+*, and *Dynamic TV Creative*.

---

### 2.3 Operational Friction Guardrails (Embedded Inside the Growth Engine)

While the pitch leads with **pure revenue growth**, four verified India friction points directly throttle spend ramp and must be sealed inside the delivery engine:

1. **Early-Life Switch-Off & Wallet Friction:** Amazon's Oct 14 seller video admits Indian sellers switch off ads after Week 1 when immediate ROI doesn't appear. New sellers recharge ₹10,000 (which drops to **~₹8,475 usable balance after 18% GST**) and enter the 2-month **Accelerate Program** (up to ₹26,000 ad credits; verified partners commit to health checks, biweekly optimization, and 2 calls/month)—yet uneven partner execution, unready listings, and a budget framing mismatch (₹15,000 starter advice vs. ₹500/day for 45–60 days = ₹22,500–30,000) cause early churn.
2. **Silent Moderation & India Policy Nuance:** Sponsored Brands, Display, and DSP deals undergo pre-publication review against strict India rules (e.g., zero-tolerance alcohol/surrogate bans, claim substantiation). Unapproved DSP deals sit **silent** rather than surfacing actionable errors.
3. **Live-State Diagnostic Blindness:** While `Ads Agent` queries reports, reporting agents lack live visibility into **campaign status, account-wide daily caps, bids, Buy Box ownership, and stock**, causing zero-impression stalls during peak sales.
4. **Dec 2026 / Q1 2027 Reporting & May 2027 DPDP Inflection:** Legacy console reports sunset **Dec 31, 2026**; DVA display impression counts drop **~63% on Jan 1, 2027** (creating invoice-vs-report reconciliation risk); **DPDP Act** consent enforcement hits **May 13, 2027**; credential-sharing takeovers require fast-track Seller $\leftrightarrow$ Ads Support routing.

---

## 3. Solution Architecture: The Assisted Growth Engine & AWS-Native Spine

### 3.1 The Revenue Growth Equation

$$\text{Amazon Ads India Revenue} = \text{Active Advertisers (Breadth)} \times \text{Spend per Advertiser (Depth)} \times \text{Active Inventory Surfaces}$$

$$\text{Advertiser Revenue Velocity} = \frac{\text{Active Advertisers} \times \text{Spend per Advertiser} \times \text{Share Reaching Scale Tier}}{\text{Time to Reach Scale Tier}}$$

Every Sutherland intervention sits on a **shared AWS data spine** (advertiser-level data model, propensity scores, WhatsApp channel, single scorecard) and plugs into **Amazon Ads MCP Server (Lite)**, **AMC Expert Tool**, and free **Creative Agent**.

---

### 3.2 Three Core Growth Modules (With Explicit Operating Models)

#### Module 1: Activate-to-Scale — 60-Day Ramp & WhatsApp Vernacular AI Advisor
* **Target Lever:** Breadth + Spend-Ramp Depth + Cost-to-Serve
* **Operating Model:** `80% Autonomous AI  |  20% HITL Onboarding Desk`
* **How It Works:**
  1. **Retail-Readiness Gate (Day 0):** Automatically scores stock, Buy Box, price competitiveness, A+ content, and GST wallet balance before credits burn on broken ASINs.
  2. **WhatsApp Vernacular AI Advisor (Days 1–60):** Inspired by Mercado Libre's proven WhatsApp model, delivers Hindi & 10+ regional language voice/chat nudges at Day 1, Day 7, Day 30, and Day 60—explaining early learning-phase metrics so sellers don't switch off at Week 1 and calibrating realistic 60-day budgets (fixing the ₹15K vs. ₹500/day gap).
  3. **HITL Intervention & Accelerate QA:** Human specialists step in strictly at stall triggers (no launch in 72 hrs, zero impressions due to account caps/Buy Box, budget exhausted by noon) and audit verified-partner SLA compliance.

#### Module 2: Outcome-Priced Managed Growth — The Flipkart Saarthi Counter
* **Target Lever:** Breadth + Depth (Mid-Market & High-Potential SMBs)
* **Operating Model:** `HITL Sales & Optimization Copilot  |  Specialist Pods`
* **How It Works:**
  1. **Tiered Opt-In Service:** Runs from monthly audit-and-guide through weekly/daily optimization for opted-in Growth advertisers while advertisers retain final approval.
  2. **Commercial Differentiator vs. Saarthi:** Flipkart funds agencies directly with zero published lift proof. Sutherland competes on **AI-compressed cost-to-serve** and **outcome-linked gain-share pricing** tied to verified incremental spend and ROAS against a matched control group.
  3. **Festive War Rooms & TACoS Defense:** Shifts sellers from rigid ACoS caps (which throttle campaigns when festive CPCs jump +62% to 2.5x) to **TACoS & budget-pacing rules** during Great Indian Festival and Prime Day.

#### Module 3: Surface Launch Pod & AI-Ready Vernacular Content Studio
* **Target Lever:** New Inventory Surfaces + Conversion + Trust
* **Operating Model:** `Amazon Native Creative Agent (AI)  |  HITL Pre-Flight Policy & CaaS Brand Guardians  |  Expert FTE Launch Pods`
* **How It Works:**
  * Repeatable **"Launch Kits"** (targeting list + creative templates + pre-flight policy/DPDP check + onboarding + early optimization) deployed sequentially per Amazon's roadmap:
    * **Kit A — Prime Video Interactive & Mid-Tier CTV Sprint:** Converts existing Sponsored Products brands into first-time CTV buyers timed to the free Interactive Video Ads window, bridging Sponsored TV (₹0 min) and DSP ($35K floor).
    * **Kit B — Amazon Now Brand Onboarding:** Prepares FMCG/D2C catalogs, pincode stock alignment, and micro-activation assets across 120+ cities as Amazon Now ad formats roll out.
    * **Kit C — Conversational Discovery (Rufus / Alexa+) Content Studio:** Upgrades product titles, bullet attributes, Q&A, and review signals so brands qualify for AI-surfaced answers today and future auto-enrolled prompts tomorrow.
    * **Kit D — Creator Connections Operations:** Recruits, vets, briefs, and enforces disclosure compliance across India's 5L+ creator pool.
  * **Built-In Trust Guardrail:** Pre-flight India policy/claims screening and **DPDP consent tagging** embedded inside creation—eliminating silent moderation holds before launch.

---

### 3.3 AWS-Native "Single Front Door" Technical Architecture

```text
+----------------------------------------------------------------------------------------+
| LAYER 1: SINGLE FRONT DOOR (AWS-Native Copilot inside Sales CRM & Ads Ops Workflow)    |
|                                                                                        |
|  [1. SIGNAL ENGINE]     [2. MEDIA & PITCH AI]  [3. OPS & POLICY STEWARD] [4. ANALYST]  |
|  • Propensity scoring   • Full-Funnel Media    • Pre-flight India policy • AMC NTB &   |
|    across 200-1,500       Mix Recommender        & DPDP consent check      Brand Lift  |
|    accounts daily       • Festive & Prime/MX   • Live-state diagnostics  • Report vs   |
|  • "What Changed"         tentpole packaging     (bids, caps, Buy Box)     invoice QA  |
|    alerts (credits,     • Hindi/regional       • Takeover/suspension     • Spend-lift  |
|    Buy Box, launches)     WhatsApp advisor       fast-track routing        vs control  |
+-------------+--------------------+-------------------------+-------------------+-------+
              |                    |                         |                   |
              v                    v                         v                   v
+----------------------------------------------------------------------------------------+
| LAYER 2: HUMAN-IN-THE-LOOP (HITL) GOVERNANCE & APPROVAL GATE (Zero Unsupervised Risk)  |
|  • Mandatory rep/specialist sign-off before WhatsApp/email send, quote, or write-back  |
|  • Vernacular CaaS brand guardians, policy edge-case reviewers & trust escalation pods |
+-------------------------------------------+--------------------------------------------+
                                            |
                                            v
+----------------------------------------------------------------------------------------+
| LAYER 3: AMAZON'S NATIVE STACK & DATA FOUNDATION (We Augment -- Never Replace)         |
| [Amazon Ads MCP Server (Lite)] [AMC Expert Tool] [Creative Agent] [Ads Agent] [DSP/SC] |
| Strictly hosted inside Amazon-controlled AWS VPCs; zero external egress; DPDP-ready    |
+----------------------------------------------------------------------------------------+
```

---

### 3.4 Unified Advertiser Lifecycle & Operating Model Matrix

| Lifecycle Phase & Window | Core India Friction / Opportunity | `[Autonomous AI]` Layer | `[HITL]` & `[Expert FTE]` Layer | Primary Outcome KPIs |
| :--- | :--- | :--- | :--- | :--- |
| **1. Activate**<br>*(Days 1–30: Prospect & Onboard)* | Week-1 ROI fear; GST wallet drop (₹10K $\rightarrow$ ₹8,475); Accelerate SLA variance; unready listings. | Propensity & surface white-space scoring; automated **Retail-Readiness Gate** (Buy Box, stock, A+); DPDP consent & regional setup. | **`[HITL]` Onboarding & Accelerate QA Desk** clearing GST/Brand Registry blocks.<br>**`[Expert FTE]` Vernacular Inside-Sales Pod** pitching ROI proof packs. | • Sign-up to 1st Campaign %<br>• Time to Activate<br>• Listing Readiness Score<br>• Cost / Activated Advertiser |
| **2. Accelerate**<br>*(Days 31–60/90: Ramp & Creative)* | Day-7 switch-off; ₹15K vs. ₹500/day budget gap; silent creative rejections; single-photo SMB bottleneck. | **WhatsApp Vernacular AI Advisor** (Day 7/30/60 nudges); **Pre-Flight Policy Checker** wrapping free Creative Agent; Rufus listing audit. | **`[HITL]` CaaS Brand Guardians & Policy Reviewers** polishing 10+ language video/brand variants & clearing edge-case claims. | • Day-60 Active & Spend Ramp<br>• First-Pass Ad Approval %<br>• Wasted Spend % (First 30d)<br>• Creative Approval SLA |
| **3. Scale & Expand**<br>*(Ongoing: Full-Funnel, Events & Trust)* | <0.1% Prime Video penetration (80+ brands); mid-tier CTV gap; +62% festive CPC spikes; Dec 2026 report sunset & Jan 2027 DVA drop. | **Full-Funnel Media-Mix Recommender**; live-state zero-impression diagnostics; automated report migration, invoice reconciliation & anomaly alerts. | **`[HITL]` Managed Growth Pods** (outcome-priced Saarthi counter).<br>**`[Expert FTE]` Surface Launch Pods, Festive War Rooms & AMC BI Analysts** driving SP $\rightarrow$ CTV/Now/Creators. | • Incremental Spend vs. Control<br>• Share on 2+ Ad Products<br>• TACoS & NTB %<br>• Billing Reconciliation & Insight-to-Action % |

---

## 4. Commercial Sales Copilot Workflow (8-Stage Pure-Sales Flow for Kapil's Team)

Unlike operational trafficking flows, this **8-stage pure commercial workflow** is engineered exclusively to help Kapil Sharma's Growth Sales reps and agency partners **target, pitch, package, negotiate, close, and expand media budgets**.

### 4.1 What Marketers Buy & How Reps Sell It

| What Marketers Buy | Commercial Pitch Angle ("How to Sell It") | Stages Activated |
| :--- | :--- | :--- |
| **Festive & Sale Event Packs**<br>*(Great Indian Festival, Prime Day, Republic Day, Summer Sale, Black Friday)* | Lock budgets **60–90 days ahead** using Share-of-Voice (SOV) scarcity and structured *Pre-Buzz $\rightarrow$ Peak Takeover $\rightarrow$ Sustain* bundles so brands avoid noon budget-outs and fixed-ACoS throttling. | Stage 3 (Calendar) $\rightarrow$ Stage 5 (Bundle/Price) $\rightarrow$ Stage 6 (Slot Hold) |
| **Prime Video & MX Show Sponsorships / CTV**<br>*(FITO, Pause, Interactive Video, Originals & Free-Tier Reality/Fatafat)* | Position as a **commerce-verified alternative to JioHotstar**: lead with the **8.8x shopping spend** proof (78% monthly Amazon shoppers) and use the **limited-time free Interactive Video Ads** window as a commercial sweetener for first-time CTV buyers. | Stage 4 (Show Match) $\rightarrow$ Stage 5 (CPM/Sponsorship Quote) $\rightarrow$ Stage 6 (Inventory Hold & Value-Adds) |
| **Full-Funnel & Mid-Tier CTV Bridges**<br>*(SP + SB + Sponsored TV / DSP)* | Bridge self-serve Sponsored TV (₹0 min) and managed DSP (~$35K floor) with turnkey ₹2L–₹25L quarterly plans anchored on **New-to-Brand (NTB)** and **AMC Brand Lift**, not last-click ROAS. | Stage 4 (Pitch Deck) $\rightarrow$ Stage 5 (60-Day Ramp) $\rightarrow$ Stage 8 (AMC QBR) |
| **Amazon Now & Creator Packs**<br>*(120+ Cities, 5L+ Creators)* | Defend share against Blinkit/Zepto and social-only influencer spend by bundling hyperlocal impulse packs with measurable **Creator Connections** campaigns inside one Amazon buy. | Stage 1 (White Space) $\rightarrow$ Stage 4 (Pitch Pack) $\rightarrow$ Stage 8 (Post-Event Upsell) |

---

### 4.2 End-to-End 8-Stage Commercial Sales Journey & AI Copilot Actions

| Stage | Sales Rep Action (Human Judgment) | AI Copilot Background Actions (3 Per Stage) |
| :--- | :--- | :--- |
| **1. Territory & Priority** | Pick top brands & agencies across 200–1,500 accounts. | • Score wallet headroom & surface white space.<br>• Rank festive & tentpole readiness (GIF, Prime Day).<br>• Surface **"What Changed"** triggers (new product launches, budget caps). |
| **2. Prospect & Engage** | Run brand & agency outreach, calls & log notes. | • Draft tailored WhatsApp/email & call openers.<br>• Transcribe calls & extract marketer KPIs/needs.<br>• Serve live battlecards vs. **Flipkart (Saarthi)** & **JioHotstar**. |
| **3. Qualify & Calendar** | Qualify budget, marketing goals & CRM hygiene. | • Score deal health (Red/Yellow/Green) on budget & catalog readiness.<br>• Map brand launch calendar to **Prime Video/MX shows & sale tentpoles**.<br>• Flag missing decision-makers & nudge stage updates. |
| **4. Solution & Pitch** | Build full-funnel decks & event story pitches. | • Auto-draft **Search + CTV + Creator + Amazon Now** decks *(powered by Media-Mix Recommender)*.<br>• Match target audience to Prime Originals & MX shows.<br>• Pull category ROAS & **8.8x Prime shopper** proof points. |
| **5. Package & Price Plan** | Build festive packs, show bundles & media plans. | • Pre-fill **Great Indian Festival, Prime Day & Republic Day** packs.<br>• Bundle **Prime FITO/Interactive** & **MX show sponsorships**.<br>• Model CPM bands (₹200–450+ CTV), SOV & 60-day spend ramps. |
| **6. Negotiate & Hold** | Negotiate terms, incentives & tentpole slots. | • Check live Prime/MX show & peak-sale slot availability.<br>• Suggest commercial value-adds (free Interactive trial window, Accelerate credits).<br>• Route rate-card exceptions, agency rebates & deal approvals. |
| **7. Commit & Handover** | Lock IO / wallet commit & hand over to Ops. | • Gate deal closure on signed IO, GST wallet top-up & **DPDP consent**.<br>• Auto-build Sales-to-Ad Ops & Creative Studio launch brief.<br>• Flag booking-to-billing drift & confirm partner/agency handoff. |
| **8. Prove & Expand** | Run QBRs, lock always-on & next-event upsells. | • Auto-assemble **AMC Brand Lift, NTB & QBR** decks.<br>• Spot post-event upsells (CTV, Amazon Now, Creators).<br>• Trigger early-bird pitches for next tentpole & update live forecast. |

* **Governance Footer:**
  * **Single Front Door:** Unified AWS-native AI copilot inside Sales CRM + **Amazon Ads MCP** orchestrating *Pitch, Media-Pricing & AMC Analyst* agents.
  * **Human-in-the-Loop:** Sales Rep approves every pitch, media quote, inventory hold, and CRM write-back before send.

---

## 5. Flagship Capability Module: Full-Funnel Ad Placement & Media-Mix Recommender

### 5.1 Strategic Positioning (Avoiding Amazon Product Roadmap Overlap)

Amazon Ads Product & Engineering is building automated cross-funnel optimization globally (**Full-Funnel Campaigns** in US beta, **Ads Agent**, **DVA+**). Pitching a standalone advertiser-facing optimization algorithm will trigger immediate turf resistance.

**The Winning Position:** Pitch this strictly as a **Sales-Enablement Media Planner** embedded inside **Stages 4 & 5 of the Commercial Sales Copilot** for Kapil's Growth Sales reps and verified **Agency Partners** (supporting the Head of Agency Partnerships).
1. **Bridges the India Rollout Gap:** Full-Funnel Campaigns is unconfirmed in India today; Growth reps need a structured planning engine now.
2. **Solves Pre-Sale Conviction:** Even after automated execution arrives, CMOs and D2C founders still need human reps to justify *why* they should shift ₹10–25 lakh out of Search or JioHotstar into a Prime Video + Search + Creator bundle before signing an IO.

### 5.2 How the Recommender Works End-to-End

| Architecture Layer | Functional Mechanics for Growth Reps & Agency Partners |
| :--- | :--- |
| **1. Inputs (Auto-Pulled + Prompted)** | Brand category, quarterly/event budget band (₹2L–₹25L+ mid-tier sweet spot), objective (new launch, festive SOV, NTB growth, clearance), live catalog/Brand Registry status, and target tentpole window (GIF, Prime Day, Republic Day, always-on). |
| **2. Funnel Placement & Budget Split** | Outputs tailored allocation across: **Sponsored Products** (harvest intent) + **Sponsored Brands / Brand Store** (consideration) + **Prime Video FITO/Interactive or MX Show Sponsorships** (upper-funnel reach) + **Amazon Now / Creator Connections** (impulse & trial). |
| **3. Eligibility & Readiness Guardrails** | Automatically suppresses ineligible placements—flags missing **Brand Registry** before pitching Sponsored Brands, weak PDP/Q&A readiness for **Rufus** discovery, or missing video assets (auto-routing to free **Creative Agent** + vernacular CaaS). |
| **4. Commercial Proof & Packaging** | Auto-populates category benchmarks, **AMC** cross-format halo/NTB lift proof, indicative CPM ranges, and a 60-day spend ramp (eliminating the ₹15K vs. ₹500/day mismatch) directly into a client-ready pitch deck and quote sheet. |
| **5. Honest Calibration Guardrail** | Transparently notes that generic 60/20/20 rules of thumb won't cut it—the **6-week joint diagnostic** calibrates the model inside Amazon's AWS environment using Amazon's actual category CPMs, sell-through rates, and AMC multi-product lift data. |

---

## 6. Master 8-Slide Executive Pitch Deck Flow

### 6.1 Brand & Visual Compliance Standards (Amazon Guidelines)
* **Color Palette:** Pure White `#FFFFFF` canvas & Light Neutral `#F3F5F7` / `#F8FAFC` cards; **Amazon Squid Ink `#232F3E`** primary headers/dark bars; **Amazon Orange `#FF9900`** primary accent (used sparingly for active stages, KPIs, and primary drivers); **Warm Amber Tint `#FFF4E5`** for shaded highlight cells; **Squid Ink Neutral `#333E48`** body text; **Amazon UI Border `#D5DBDB`**.
* **Typography:** `Amazon Ember Display` / `Amazon Ember` (or crisp `Arial` / `Inter` fallback; Bold 22–28pt action headlines, Regular 10.5–13pt body, zero sub-9pt text).
* **Tone ("Amazon's Peculiar Ways"):** Welcoming, Authentic, Optimistic, Empowering. Every slide title must state a crisp **business insight/outcome**, free of consulting jargon.

### 6.2 Slide-by-Slide Wireframe, Copy & Speaker Guide

| Slide | Action Headline | Visual Layout & Exact Content | Speaker Talking Point (30-Min Flow) |
| :--- | :--- | :--- | :--- |
| **Slide 1**<br>*(1 min)* | **Building the Next Decade of Amazon Ads India** | Full-bleed Squid Ink (`#232F3E`) cover + thin Amazon Orange rule. Subtitle: *The Inventory Is Built. Next Revenue Comes From Activation Depth, AI-Assisted Selling & Three Emerging Surfaces.* Footer: Prepared for Kapil Sharma & Amazon Ads India Leadership. | *"Amazon Ads India already built the country's richest commerce-and-streaming inventory. Our Working Backwards proposal focuses strictly on expanding active advertisers, spend depth, and new-surface adoption—at lower cost-to-serve."* |
| **Slide 2**<br>*(3 min)* | **The Growth Equation & Competitive Pressure in India's ₹30,000 Cr Market** | Top equation strip (`Active Advertisers` $\times$ `Spend/Advertiser` $\times$ `Surfaces`). Left column: Competitive heat (**Flipkart Saarthi** funded agencies w/ zero outcome proof, Zepto **₹1,636 cr** quick-commerce pull, JioHotstar CTV). Right column: Amazon's own Oct 14 Week-1 switch-off signal + GST wallet reality (₹10K $\rightarrow$ ₹8,475) + May 2027 DPDP bar. | *"Managed services for Growth sellers is no longer white space because Flipkart funds agencies via Saarthi. But Saarthi publishes zero lift proof—creating an opening for an AI-leveraged, outcome-priced model."* |
| **Slide 3**<br>*(4 min)* | **Slots Aren't the Constraint: 80+ Brands on Unified Prime Video + MX Player** | Left: Unified **Prime Video + MX Player** slot taxonomy (~12 formats including FITO, Pause, Oct 7 Interactive Video Ads free window, Sponsored TV ₹0 min, Fatafat). Right: The **<0.1% penetration gap** (80+ brands vs. hundreds of thousands of advertisers), **8.8x shopper spend** proof, and the missing **mid-tier CTV bridge** (₹0 Sponsored TV vs. ~$35K DSP). | *"Amazon doesn't need more ad slots—it needs an activation engine to move existing Sponsored Products brands into CTV, starting with the free Interactive Video window."* |
| **Slide 4**<br>*(3 min)* | **Three Emerging India Surfaces Ready for an Adoption Engine** | 3 crisp vertical cards (all unconfirmed ad specs carefully worded *"not publicly evidenced—to validate with Amazon"*): (1) **Amazon Now** (120+ cities, ~$1B annualized GMV, formats in definition); (2) **Rufus & Alexa+** (live in India; ~22% US page-1 overlap $\rightarrow$ AI-catalog readiness play); (3) **Creator Connections** (5L+ creator vetting & compliance). | *"Before formats even fully standardize, brands need catalog readiness for Rufus/Alexa+ and turnkey onboarding for Amazon Now and Creators."* |
| **Slide 5**<br>*(4 min)* | **The Assisted Growth Engine: Three Modules on Amazon's Native AI Spine** | 3 clean horizontal swimlanes with explicit `[Autonomous AI]` / `[HITL]` / `[Expert FTE]` tags: (1) **Activate-to-Scale** (60-day ramp + WhatsApp Vernacular AI Advisor); (2) **Outcome-Priced Managed Growth** (Saarthi counter + Festive TACoS defense); (3) **Surface Launch Pod & AI-Ready Content Studio** (wrapping free Creative Agent with Pre-Flight India Policy & DPDP checks). | *"We never rebuild Amazon's native AI. We wrap your free Creative Agent and Ads Agent with vernacular guidance, policy pre-flight, and human supervision where it converts spend."* |
| **Slide 6**<br>*(5 min)* | **End-to-End Commercial Sales Copilot & Full-Funnel Media-Mix Recommender** | Embed the **8-Stage Commercial Sales Flow** (4$\times$2 card grid: Territory $\rightarrow$ Prospect $\rightarrow$ Qualify/Calendar $\rightarrow$ Solution/Pitch $\rightarrow$ Package/Price $\rightarrow$ Negotiate/Hold $\rightarrow$ Commit/Handover $\rightarrow$ Prove/Expand) highlighting the **Full-Funnel Media-Mix Recommender** powering Stages 4–5 over **AWS + Amazon Ads MCP** + HITL footer. | *"Here is how Kapil's reps and agency partners sell festive packs, Prime/MX tentpoles, and full-funnel bundles across 200–1,500 accounts without manual bottlenecks."* |
| **Slide 7**<br>*(5 min)* | **Illustrative Sizing Ranges & 12-Week Matched-Control Pilots** | Top: Honest proof-point vs. scale arithmetic (**SMB CTV**: ₹2–8 cr fastest proof point; **Amazon Now**: $10M–$50M at 1–5% take-rate assumption; **Core Base**: ~₹84 cr per 1% lift on FY25 baseline—all labeled illustrative). Bottom: 4 matched-control pilots (**60-Day Ramp vs. Accelerate**, **WhatsApp Advisor**, **Outcome-Priced Managed Growth**, **Prime Video Interactive Sprint**) + gain-share pricing. | *"We separate fast proof points from scale levers—and every pilot runs against a matched control group with risk-shared fees."* |
| **Slide 8**<br>*(5 min)* | **Questions for Amazon & 6-Week Joint Diagnostic Plan** | Left: **"Questions for Amazon"** (Day-30/60 cohort drop-off, CTV rate cards/fill rates, Amazon Now placement specs, Fire TV installed base, Rufus roadmap). Right: 3-phase chevron (**Weeks 1–6 Joint Diagnostic** inside Amazon VPC $\rightarrow$ **Weeks 7–18 Pilots** $\rightarrow$ **Months 6–12 Scale**) + Sutherland trust strip (22 yrs, 11,500+ consultants, AWS alliance, strict info barriers). | *"Instead of guessing behind closed doors, let's spend the next 60 minutes picking 2–3 priority cohorts and scoping a 6-week diagnostic inside your AWS environment."* |

---

## 7. Commercial Sizing, Pilot Design, Discovery Agenda & Governance

### 7.1 Honest Proof-Point vs. Scale Sizing (Illustrative Arithmetic Only)

| Growth Lever | Stated Assumptions (To Replace in Weeks 1–6) | Illustrative Annualized Revenue Range | Strategic Role in Pitch |
| :--- | :--- | :--- | :--- |
| **SMB CTV Activation Sprint** | 250 / 500 / 1,000 newly activated CTV advertisers spending an assumed ₹2 lakh/quarter. | **₹2 – ₹8 crore / yr** | **Fastest Proof Point** (proves activation model quickly; *not* framed as primary revenue engine). |
| **Amazon Now Brand Onboarding** | 1% / 3% / 5% ad take-rate on ~$1B annualized gross sales as ad formats roll out. | **$10M – $50M / yr** | **Major Emerging-Surface Scale Lever**. |
| **60-Day Ramp + Managed Growth + WhatsApp Advisor** | 0.25% / 0.5% / 1.0% incremental lift on Amazon India's ~₹8,370 cr FY25 *ads & allied* benchmark *(re-baselined to pure ad cohorts in diagnostic)*. | **~₹21 / ₹42 / ₹84 crore** per 0.25%–1.0% lift | **Core Growth Sales Scale Engine** (Breadth + Depth). |
| **Full Multi-Year Transformation (Appendix Benchmark)** | 7 overlapping revenue plays after ~35% overlap haircut on illustrative ₹10,000 cr planning base (24–36 mos), plus 15–30% ad-ops cost compression. | **₹1,200 – ₹1,900 crore** (12%–19%) + **25–35% ops cost reduction** | **Long-Term P&L Horizon** (Engineering-adjacent Plays 7 & 10 held for Phase 2). |

---

### 7.2 Matched-Control Pilot Portfolio (12 Weeks Following 6-Week Diagnostic)

| Pilot Priority | Pilot Scope | Matched Control Group | Primary Success KPI |
| :--- | :--- | :--- | :--- |
| **Pilot 1 (Lead)** | **60-Day Ramp + Retail-Readiness Gate** | New Amazon.in advertisers vs. current Accelerate cohort. | Spend per new advertiser at Day 60 & Day-60 active rate. |
| **Pilot 2 (Lead)** | **WhatsApp Vernacular AI Advisor** | Opted-in SMB sellers vs. matched non-advisor sellers. | Recommendation adoption rate & incremental spend lift. |
| **Pilot 3 (Lead)** | **Outcome-Priced Managed Growth + Sales Copilot** | Opted-in Growth accounts vs. self-managed matched group. | Incremental spend, ROAS/TACoS & cost per activated advertiser. |
| **Pilot 4 (Time-Boxed Quick-Win)** | **Prime Video Interactive & Mid-Tier CTV Kit** | Targeted SP advertisers pitched with Interactive kit vs. non-pitched control. | % of SP advertisers activating CTV & post-free-window retention. |

*Note: **Amazon Now Onboarding** and **Creator Connections** kits launch sequentially inside Module 3 as Amazon confirms format specs and India rollout dates.*

---

### 7.3 "Questions for Amazon" & 6-Week Diagnostic Validation Hypotheses

Turning public unknowns into a collaborative diagnostic agenda proves intellectual rigor:

1. **Cohort & Spend-Ramp Baseline (H1):** What are actual Day-7, Day-30, and Day-60 advertiser drop-off curves segmented by Accelerate partner agency, listing readiness, and ₹10K first-recharge cohort?
2. **CTV Supply & Mid-Tier Pricing (H2):** What are Prime Video/MX sell-through rates, pod limits, indicative rate cards, and Fire TV India installed-base scale—and where is the exact spend floor between Sponsored TV and DSP?
3. **Emerging Surface Roadmaps (H3):** What are target timelines and placement specs for **Amazon Now** ads, **Creator Connections** India scale-up, and any **Rufus/Alexa+** monetization milestones?
4. **Operational Bottlenecks (H4 & H5 — Secondary Guardrails):** What share of SP&S (Hyderabad) tickets stem from zero-impression live-state mismatches, silent creative rejections, **Dec 31, 2026** report migration / **Jan 1, 2027** DVA reconciliation, or account-takeover escalations?
5. **Commercial Data Sharing:** What control-group telemetry can be shared inside Amazon's AWS environment to govern outcome-linked gain-share pricing?

---

### 7.4 Executive Objection-Handling Playbook

| Anticipated Executive Objection | Direct, Amazon-Native Response |
| :--- | :--- |
| **"We already build AI in-house (Creative Agent, Ads Agent, Full-Funnel Campaigns). Why use Sutherland?"** | *"We don't compete with your product roadmap—we plug into **Amazon Ads MCP** and wrap your free tools with last-mile vernacular execution, pre-flight India policy/DPDP QA, and rep-facing media packaging until global betas mature in India."* |
| **"We already offer ₹26,000 in ad credits and 2 months of free Accelerate partner support."** | *"Our 60-Day Ramp and WhatsApp Advisor are tested strictly against your existing Accelerate cohort as a matched control. We only scale—and only earn gain-share—if we beat your current baseline on Day-60 spend and activation."* |
| **"Amazon deliberately limits ad load on Prime Video and Amazon Now to protect shopper trust."** | *"Every play treats shopper-experience metrics as hard constraints, and we prioritize activating your already-built slots (80+ Prime Video brands today) and catalog quality before touching new ad load or FAST supply."* |
| **"Sutherland works with competing retailers and ad platforms. What about data confidentiality?"** | *"All diagnostics, agents, and pods operate exclusively inside Amazon-controlled AWS environments with dedicated teams, zero external data egress, strict contractual information barriers, and 22 years of proven Amazon governance."* |
| **"Outside-in revenue numbers are always optimistic."** | *"Agreed—every range here is labeled illustrative arithmetic. Weeks 1–6 replace every assumption with Amazon's actuals inside your VPC, and every pilot carries matched controls and clear stop rules."* |

---

### 7.5 Upgraded Outcome KPI Dictionary (Appendix Reference)

| Stage | Top 5 Commercial Outcome Metrics | Legacy BPO Metrics Retired |
| :--- | :--- | :--- |
| **1. Prospecting** | Qualified lead rate • Contact-to-meeting rate • Sign-up to 1st-campaign conversion • Dormant reactivation rate • Cost to acquire per activated advertiser | *Calls made, raw sign-up counts* |
| **2. Onboarding** | Time to activate • Step-wise completion & drop-off • Brand Registry/Store turnaround • Listing readiness score (A+, Buy Box, stock, Rufus Q&A) • Support tickets per onboarded advertiser | *Star rating, review count* |
| **3. Launch & Ramp** | First-pass ad approval rate • Time to 1st impression & Day-60 spend ramp • Wasted spend % (first 30 days) • ACoS/ROAS vs. target • Organic rank & BSR lift | *Static CTR/CPC snapshots* |
| **4. Scale & Full-Funnel** | TACoS & ROAS vs. target • Budget pacing (out-of-budget hours) • Priority keyword impression share • Funnel conversion (CTR, ATC, purchase) • NTB % & share on 2+ ad products (CTV/Now/Creators) | *Siloed SP-only ACoS* |
| **5. Measurement & Trust** | Report turnaround vs. SLA • % advertisers receiving AMC/incrementality insight • Discrepancy, IVT & takeover resolution SLA • Billing reconciliation accuracy • Insight-to-action rate (budget shifts triggered) | *On-time report counts, subjective insight scores* |