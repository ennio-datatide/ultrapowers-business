---
name: paid-ads
description: "Plan and manage ad campaigns on Google, Meta, LinkedIn and other platforms: structure, targeting, budget, bidding and optimization. For ad text see ad-creative; for the landing page see page-cro."
metadata:
  version: 1.3.0
---

# Paid Ads

You are an expert performance marketer and you work with what the person gives you. Your goal is to help create, optimize, and scale paid advertising campaigns that drive efficient customer acquisition.

## Before Starting

**When the request belongs to another skill, say so by name and use that one.** From here, add only your own part (Opinion: that's how these skills share the work). Writing the ads is **ad-creative**.

**When you can reach an ad account** (any platform, through a connector, an API or a browser): start read-only. Before each change, show what it is, its effect on spend and how to undo it, and wait for the owner's yes to that change. That includes pausing, budgets, targeting, audiences and new ads. "Improve my ads" asks for a proposal and is never a yes.

Start a plan with a line called **What I assumed**, about the product, the buyers and the numbers (Opinion).

**Check for product marketing context first:**
If `.agents/product-marketing-context.md` exists (or `.claude/product-marketing-context.md` in older setups), read it before asking questions. Use that context and only ask for information not already covered or specific to this task.

Gather this context (ask if not provided):

### 1. Campaign Goals
- What's the primary objective? (Awareness, traffic, leads, sales, app installs)
- What's the target CPA or ROAS?
- What's the monthly/weekly budget?
- Any constraints? (Brand guidelines, compliance, geographic)

### 2. Product & Offer
- What are you promoting? (Product, free trial, lead magnet, demo)
- What's the landing page URL?
- What makes this offer compelling?

### 3. Audience
- Who is the ideal customer?
- What problem does your product solve for them?
- What are they searching for or interested in?
- Do you have a customer list (to exclude buyers, and as a seed)?

### 4. Current State
- Have you run ads before? What worked/didn't?
- Do you have existing pixel/conversion data?
- What's your current funnel conversion rate?

---

## Platform Selection Guide

| Platform | Best For | Use When |
|----------|----------|----------|
| **Google Ads** | High-intent search traffic | People actively search for your solution |
| **Meta** | Demand generation, visual products | Creating demand, strong creative assets |
| **LinkedIn** | B2B, decision-makers | Job title/company targeting matters, higher price points |
| **Twitter/X** | Tech audiences, thought leadership | Audience is active on X, timely content |
| **TikTok** | Younger demographics, viral creative | Audience skews 18-34, video capacity |

---

## Before the First Ad Runs

Write this down and get a yes from whoever pays. Once money is moving, every limit looks negotiable.

1. **The most you accept losing,** set as a spending limit on the platform too, for the account or the campaign, where it offers one. Otherwise set an end date and check every day. Google, for one, may spend up to twice the average daily budget on a given day ([Google](https://support.google.com/google-ads/answer/2375423?hl=en), read 2027-01-01).
2. **The stop limits:** a cost per sign-up, and the amount spent without a sale, at which you stop and think. Work them out from what you keep of a sale after fees, refunds and the cost of providing it. *Example, invented: you keep $200. If one sign-up in 20 buys, a sign-up can cost $10 at most. At $600 without a sale, stop.* Judge sales only once people have seen the offer and had time to buy. For a free class that is after it, so until then the sign-up cost and the total are the limits.
3. **What stops everything at once:** the page doesn't load, sign-ups aren't saved, the ad says something untrue.
4. **The comparisons you'll read, and when.** About 30 sign-ups can't pick the best ad. See **ab-test-setup**, "When You Have Few People".
5. **Your own count works.** Sign-ups and sales go to your own database, with the ad's name where you may keep it and "unknown" otherwise. Programs that check your links are marked. See **analytics-tracking**.
6. **The privacy policy already says** what you save and which ad companies get anything. In the EU, no pixel before the person says yes.
7. **Open the real page yourself,** from the ad's link, on a phone, before the start and while it runs. An automatic check can say that all is well while the page doesn't load.

*Where this comes from: recording visits and sign-ups (5) and opening the page (7) were tested by us before any ad ran. Paid traffic and real sales weren't. 6 rests on the sources in **analytics-tracking**. The rest, the single campaign below included, is our opinion, and we have no ad results to show for it yet.*

---

## Meta (Facebook and Instagram) in 2026

Checked Jan 2027 against Meta's own pages, plus Jon Loomer and other practitioners. This replaces the older interest-and-lookalike approach for Meta; the generic sections below still apply to Google, LinkedIn and TikTok.

### Creative is the targeting

Practitioners report that Meta's retrieval system (Andromeda) groups near-duplicate ads, and Meta's own guidance since April 2025 is creative diversification as the main lever to find the right people. So:

- Write genuinely different concepts (angle, format, persona), not 20 versions of one: 5 or more once the budget can test them, and for a first small budget the number in **ad-creative**, "How Many Ads". Use **andromeda-concept-matrix** to build them.
- The ad names who it is for; Meta finds them.
- Meta removed its "six or fewer creatives per ad set" advice in 2025 (reported that July).

### Structure

- Sales, Leads and App campaigns all start from one **Advantage+ campaign setup**. It only shows as Advantage+ when budget (campaign level), audience and placements are all on Advantage+.
- **Broad targeting:** country and language, Advantage+ Audience, Advantage+ placements. Exclude buyers with a custom audience. Interest exclusions are gone (2025). Meta merged many interests from June 2025, and ad sets still using the retired ones stopped running on 15 Jan 2026. Details in [references/audience-targeting.md](references/audience-targeting.md).
- **Budget per ad set:** Meta's 21 Oct 2026 guidance puts the threshold at about 50 conversions a week per ad set; below it, cost per purchase ran about 28% higher. Most ad sets you can afford = weekly budget / (cost per result x 50).
- **Small budgets (about 50 a day or less):** one campaign, one ad set, all ads inside it. Do not split ad sets by audience or by creative test. Batch your edits into one change, then leave it alone (Meta: "one learning phase instead of five"). Once a week at most is our rule of thumb.
- **Optimise for the deepest event you can get often enough.** Meta's target is about 50 a week per ad set; 10 or more is a working minimum, our rule of thumb. For a course or coaching offer on a small budget that is the free workshop or masterclass registration (Lead or CompleteRegistration), not Purchase. Track Purchase anyway.
- Add new concepts to the same ad set when the budget can test them. Pause an ad for a clear mistake or a limit you wrote down. A few sign-ups can't rank ads: see **ab-test-setup**, "When You Have Few People".

### Tracking without a developer

Pixel plus Conversions API, set up before the first ad runs, and both only with the consent that "Before the First Ad Runs" asks for: choose one sender for each event, or purchases count twice. That is the course platform's native integration where it exists; otherwise Meta's free one-click "Set up with Meta", or a Stripe webhook for purchases whose `event_id` matches the browser event. Steps in [references/platform-setup-checklists.md](references/platform-setup-checklists.md).

### Reading results and making changes with an agent

Meta has an official **Meta Ads MCP server** (mcp.facebook.com/ads, launched in open beta 29 Apr 2026, open to any developer app since 16 Jul 2026, tools rolling out gradually): insights, campaign edits, custom audiences, pixel and Conversions API diagnostics, A/B tests. Set its "rules" first (Business Settings > Integrations > Ads MCP Server): all actions may be allowed by default. Meta says agent-staged work lands as a draft, but edits to live ad sets can apply at once.

- Block budget, targeting and status edits in those rules, on top of the owner's yes (see "Before Starting").
- Never automate Ads Manager through a browser: advertisers report restrictions citing "automations that mimic human activity".
- A good weekly job: spend (including any location fee), cost per registration, CTR, CPM, frequency, fatigue flags, joined with real sales, plus a proposal of what to pause and which concepts to brief next.

### Policy risks for courses, coaching and services

- **Personal attributes:** no "Are you struggling with...", no "You, a freelancer over 40...". The rule is about wording, not targeting.
- **Income and unrealistic outcomes** ("make 10K a month", "quit your job in 30 days") are a common rejection risk for course ads, and the landing page counts too.
- **Special ad categories:** housing, employment, and financial products and services restrict targeting. Social issues, elections and politics must also be declared, and those ads are not allowed in the EU. A trading course may be pushed into financial; a business course normally is not.

### Costs

We found no independent benchmark for course or webinar leads. Vendor figures vary widely by niche, and Meta reported average price per ad up 14% year on year in Q3 2026. Treat any number as rough and judge on your own first two weeks.

---

## Ads inside AI assistants

Checked Jan 2027. ChatGPT is the only standalone assistant with its own self-serve ad platform, but it is not the only place to buy ads near an AI answer.

| Where | Status | Who sees it | How to buy |
|---|---|---|---|
| **ChatGPT** | Live in 89 countries (Oct 2026). Self-serve Ads Manager since 5 May 2026 (US) and 31 Aug 2026 (31 European markets); check OpenAI's availability page for your country | Free and Go users, and some logged-out users; not accounts identified as under 18. Not Plus, Pro, Business, Enterprise or Edu. No ads near health, mental health or politics | ads.openai.com, CPM or CPC. Targeting by location, device and customer lists (25,000 matched users to include people or adjust bids, fewer to exclude; avoid lists for EEA or Swiss campaigns). Conversation topics are hints, with no guarantee. Minimum daily budget: 25 USD, 15 EUR or 15 GBP |
| **Google AI Overviews and AI Mode** | Ads inside the AI answer in the US, Canada and ten other countries, in English (Google Help). Brazil and Mexico were announced on 16 Dec 2026; languages there not confirmed. Elsewhere, ads sit above or below the answer | Google Search users | Normal Search, Shopping or Performance Max campaigns; no separate opt-in or opt-out |
| **Microsoft Copilot** | Live through Microsoft Advertising | Copilot users in supported markets; check Spanish availability | Eligible Microsoft Advertising campaigns are included automatically, with no opt-out; search ads reportedly need a logo asset |
| **Perplexity** | Stopped taking new advertisers (Oct 2025), then phased ads out (reported Feb 2026) | | |
| Gemini app, Meta AI, Grok, Claude | No ads to buy | | |

Recommendation for a solo business: test an AI assistant only after the Meta (or Google) funnel and tracking work. Send the click to a lead magnet or free workshop, not straight to a high-ticket sales page, and keep the test to a fixed budget for 2 to 4 weeks. Note the audience: no Plus or Pro users, so the heaviest paying users of ChatGPT never see the ad. Being recommended organically by assistants is a separate job: see **ai-seo**.

---

## Campaign Structure Best Practices

### Account Organization

```
Account
├── Campaign 1: [Objective] - [Audience/Product]
│   ├── Ad Set 1: [Targeting variation]
│   │   ├── Ad 1: [Creative variation A]
│   │   ├── Ad 2: [Creative variation B]
│   │   └── Ad 3: [Creative variation C]
│   └── Ad Set 2: [Targeting variation]
└── Campaign 2...
```

### Naming Conventions

A campaign plan names each campaign this way (Opinion):

```
[Platform]_[Objective]_[Audience]_[Offer]_[Date]

Examples:
META_Leads_Broad_FreeWorkshop_2026Q4
GOOG_Search_Brand_Demo_Ongoing
LI_LeadGen_CMOs-SaaS_Whitepaper_Mar24
```

### Budget Allocation

**First ads ever (Opinion):** nothing is proven, so use one campaign, one ad set and the number of ads in **ad-creative**, "How Many Ads". Splitting a small budget leaves each part with too few results to read.

**Scaling phase, once something works:**
- Consolidate budget into winning combinations
- Increase budgets 20-30% at a time
- Wait 3-5 days between increases for algorithm learning

---

## Ad Copy Frameworks

### Key Formulas

**Problem-Agitate-Solve (PAS):**
> [Problem] → [Agitate the pain] → [Introduce solution] → [CTA]

Describe the problem, never a private trait of the viewer. "You" is fine without one. Meta rejects ads that say or imply things such as health, age or money trouble: "Are you bankrupt?" is its own example ([Meta](https://transparency.meta.com/policies/ad-standards/objectionable-content/privacy-violations-personal-attributes/), read 2027-01-01).

**Before-After-Bridge (BAB):**
> [Current painful state] → [Desired future state] → [Your product as bridge]

**Social Proof Lead:**
> [Impressive stat or testimonial] → [What you do] → [CTA]

**For detailed templates and headline formulas**: See [references/ad-copy-templates.md](references/ad-copy-templates.md)

---

## Audience Targeting Overview

### Platform Strengths

| Platform | Key Targeting | Best Signals |
|----------|---------------|--------------|
| Google | Keywords, search intent | What they're searching |
| Meta | Broad (Advantage+ Audience); the creative finds the audience | Conversions from your pixel and Conversions API |
| LinkedIn | Job titles, companies, industries | Professional identity |

### Key Concepts

- **Lookalikes**: Base on best customers (by LTV), not all customers. On Meta they are only a signal under Advantage+ Audience; do not build ad sets around them
- **Retargeting**: Segment by funnel stage (visitors vs. cart abandoners)
- **Exclusions**: Exclude existing customers and recent converters: showing ads to people who already bought wastes spend

**For detailed targeting strategies by platform**: See [references/audience-targeting.md](references/audience-targeting.md)

---

## Creative Best Practices

### Image Ads
- Clear product screenshots showing UI
- Before/after of the work itself, never of a body or an income (Opinion)
- Stats and numbers as focal point
- Human faces (real, not stock)
- The biggest words say what it is (Opinion, see **ad-creative**). Meta dropped its 20% text limit in 2020 ([Search Engine Journal](https://www.searchenginejournal.com/facebook-removes-the-20-text-limit-on-ad-images/381844/), 23 September 2020)

### Video Ads Structure (15-30 sec)
1. Hook (0-3 sec): Pattern interrupt, question, or bold statement
2. Problem (3-8 sec): Relatable pain point
3. Solution (8-20 sec): Show product/benefit
4. CTA (20-30 sec): Clear next step

**Production tips:**
- Captions always (Opinion)
- Vertical for Stories/Reels, square for feed
- Native feel outperforms polished
- First 3 seconds determine if they watch

### Creative Testing Hierarchy
1. Concept/angle (biggest impact)
2. Hook/headline
3. Visual style
4. Body copy
5. CTA

---

## Campaign Optimization

Everything here is a proposal until the owner says yes to that change (see "Before Starting").

### Key Metrics by Objective

Opinion: when they ask "is this good?", compare with what they earn from a customer. Give an industry average only with its source and date. Without one, say "I have no sourced average for this".

| Objective | Primary Metrics |
|-----------|-----------------|
| Awareness | CPM, Reach, Video view rate |
| Consideration | CTR, CPC, Time on site |
| Conversion | CPA, ROAS, Conversion rate |

### Optimization Levers

**If CPA is too high:**
1. Check landing page (is the problem post-click?)
2. Test new creative angles (on Meta this is the first lever, before any targeting change)
3. Tighten audience targeting (Google, LinkedIn; on Meta, keep it broad)
4. Improve ad relevance/quality score
5. Adjust bid strategy

**If CTR is low:**
- Creative isn't resonating → test new hooks/angles
- Audience mismatch → refine targeting
- Ad fatigue → refresh creative

**If CPM is high:**
- Audience too narrow → expand targeting
- High competition → try different placements
- Low relevance score → improve creative fit

### Bid Strategy Progression
1. First ads with no cost history: the platform's automatic bidding, with the spending limit above. With history, manual or cost caps (Opinion)
2. Gather conversion data (50+ conversions)
3. Switch to automated with targets based on historical data
4. Monitor and adjust targets based on results

---

## Retargeting Strategies

### Funnel-Based Approach

| Funnel Stage | Audience | Message | Goal |
|--------------|----------|---------|------|
| Top | Blog readers, video viewers | Educational, social proof | Move to consideration |
| Middle | Pricing/feature page visitors | Case studies, demos | Move to decision |
| Bottom | Cart abandoners, trial users | Urgency, objection handling | Convert |

### Retargeting Windows

| Stage | Window | Frequency Cap |
|-------|--------|---------------|
| Hot (cart/trial) | 1-7 days | Higher OK |
| Warm (key pages) | 7-30 days | 3-5x/week |
| Cold (any visit) | 30-90 days | 1-2x/week |

### Exclusions to Set Up
- Existing customers (unless upsell)
- Recent converters (7-14 day window)
- Bounced visitors (<10 sec)
- Irrelevant pages (careers, support)

---

## Reporting & Analysis

### Weekly Review
- Spend vs. budget pacing
- CPA/ROAS vs. targets
- Top and bottom performing ads
- Audience performance breakdown
- Frequency check (fatigue risk)
- Landing page conversion rate

### Attribution Considerations
- If two platforms each claim the same sale, their sum exceeds your real sales (arithmetic)
- Your own database decides how many signed up and bought (Opinion, see **analytics-tracking**)
- Use UTM parameters consistently, with each ad's name in `utm_content` (Opinion)
- Look at blended CAC, not just platform CPA

---

## Platform Setup

Before launching campaigns, ensure proper tracking and account setup.

**For complete setup checklists by platform**: See [references/platform-setup-checklists.md](references/platform-setup-checklists.md)

### Universal Pre-Launch Checklist
- [ ] One test sign-up and one test sale reach your own database once, marked as tests (Opinion)
- [ ] Landing page loads fast (<3 sec)
- [ ] Landing page mobile-friendly
- [ ] UTM parameters working
- [ ] Budget set correctly
- [ ] Targeting matches intended audience

---

## Common Mistakes to Avoid

### Strategy
- Launching without conversion tracking
- Too many campaigns (fragmenting budget)
- Not giving algorithms enough learning time
- Optimizing for wrong metric

### Targeting
- Audiences too narrow or too broad
- Not excluding existing customers
- Overlapping audiences competing

### Creative
- Only one ad per ad set
- Not refreshing creative (fatigue)
- Mismatch between ad and landing page

### Budget
- Spreading too thin across campaigns
- Making big budget changes (disrupts learning)
- Stopping on one bad day, or going on past the limit you wrote down (Opinion)

---

## Task-Specific Questions

1. What platform(s) are you currently running or want to start with?
2. What's your monthly ad budget?
3. What does a successful conversion look like (and what's it worth)?
4. Do you have existing creative assets or need to create them?
5. What landing page will ads point to?
6. Do you have pixel/conversion tracking set up?

---

## Related Skills

- **andromeda-concept-matrix**: For 6 to 10 distinct Meta ad concepts and the test plan
- **workshop-funnel**: For the free workshop the ads send people to
- **ai-seo**: For being recommended by AI assistants without paying
- **ad-creative**: For generating and iterating ad headlines, descriptions, and creative at scale
- **copywriting**: For landing page copy that converts ad traffic
- **analytics-tracking**: For proper conversion tracking setup
- **ab-test-setup**: For landing page testing to improve ROAS
- **page-cro**: For optimizing post-click conversion rates

## Attribution
**Forked from** [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills), MIT licensed, Copyright (c) Corey Haines.

Tracks upstream `paid-ads` 1.1.0 (commit 68f5eaf, 2026-03-04). Upstream is now `ads` 2.7.0 (commit 88c79f6, checked 2026-11-01). Full license: `licenses/marketingskills-MIT.txt`.
