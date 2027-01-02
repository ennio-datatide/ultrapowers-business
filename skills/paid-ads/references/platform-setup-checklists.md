# Platform Setup Checklists

Complete setup checklists for major ad platforms.

## Contents
- Google Ads Setup (Account Foundation, Conversion Tracking, Analytics Integration, Audience Setup, Campaign Readiness, Ad Extensions, Brand Protection)
- Meta Ads Setup (Business Manager Foundation, Pixel & Tracking, Domain, Audience Setup, Catalog, Creative Assets, Compliance)
- LinkedIn Ads Setup (Campaign Manager Foundation, Insight Tag & Tracking, Audience Setup, Lead Gen Forms, Document Ads, Creative Assets, Budget Considerations)
- Twitter/X Ads Setup (Account Foundation, Tracking, Audience Setup, Creative)
- TikTok Ads Setup (Account Foundation, Pixel & Tracking, Audience Setup, Creative)
- Universal Pre-Launch Checklist

## For Every Platform: Permission First

*Our careful choice (Opinion). The law by place, with sources, is in the file named below. The consent lines in the lists further down follow it and have the same backing.*

Check it apart for each of these: ad cookies and pixels, sales or sign-ups sent from your server, and lists of customers' emails. Leave out anybody who refused, took the yes back, or whose browser sends Global Privacy Control or Do Not Track. In the EU each one needs its own legal basis, and platforms add their own conditions. See **analytics-tracking**, `references/own-record.md`.

## Google Ads Setup

### Account Foundation

- [ ] Google Ads account created and verified
- [ ] Billing information added
- [ ] Time zone and currency set correctly
- [ ] Account access granted to team members

### Conversion Tracking

- [ ] Google tag installed, waiting for consent where the visitor's place asks for it
- [ ] Conversion actions created (purchase, lead, signup)
- [ ] Conversion values assigned (if applicable)
- [ ] Enhanced conversions enabled
- [ ] Test conversions firing correctly
- [ ] Import conversions from GA4 (optional)

### Analytics Integration

- [ ] Google Analytics 4 linked
- [ ] Auto-tagging enabled
- [ ] GA4 audiences available in Google Ads
- [ ] Cross-domain tracking set up (if multiple domains)

### Audience Setup

- [ ] Remarketing tag verified
- [ ] Website visitor audiences created:
  - All visitors (180 days)
  - Key page visitors (pricing, demo, features)
  - Converters (for exclusion)
- [ ] Customer match lists uploaded, only with people who may be on them

### Campaign Readiness

- [ ] Negative keyword lists created:
  - Universal negatives ("free" unless your offer is free, jobs, careers, reviews, complaints) (Opinion)
  - Competitor negatives (if needed)
  - Irrelevant industry terms
- [ ] Location targeting set (include/exclude)
- [ ] Language targeting set
- [ ] Ad schedule configured (if B2B, business hours)
- [ ] Device bid adjustments considered

### Ad Extensions

- [ ] Sitelinks (4-6 relevant pages)
- [ ] Callouts (key benefits, offers)
- [ ] Structured snippets (features, types, services)
- [ ] Call extension (if phone leads valuable)
- [ ] Lead form extension (if using)
- [ ] Price extensions (if applicable)
- [ ] Image extensions (where available)

### Brand Protection

- [ ] Brand campaign running (protect branded terms)
- [ ] Competitor campaigns considered
- [ ] Brand terms in negative lists for non-brand campaigns

---

## Meta Ads Setup

### Business Manager Foundation

- [ ] Business Manager created
- [ ] Business verified (if running certain ad types)
- [ ] Ad account created within Business Manager
- [ ] Payment method added
- [ ] Team access configured with proper roles

### Pixel & Tracking

- [ ] Meta Pixel installed on the registration page, the thank-you page and checkout, waiting for consent where the visitor's place asks for it, and off for browsers that send Global Privacy Control or Do Not Track (see **analytics-tracking**)
- [ ] Standard events configured:
  - PageView (automatic)
  - Lead or CompleteRegistration (once the signup has been saved, on the thank-you page) (Opinion)
  - Purchase, with value and currency
  - InitiateCheckout (if you sell on your own checkout)
  - ViewContent and AddToCart (if e-commerce)
- [ ] Conversions API on, without a developer where possible, with the same yes or no as the pixel. Sending from your server doesn't get around a refusal:
  - "Set up with Meta" (free, one click, web only): Events Manager > Connect Data > Web > your pixel > See other ways to set up > Set up with Meta. It mirrors what the pixel sends and deduplicates on its own.
  - Course platforms with a native integration (for example Kajabi, Lead and Purchase server side): paste the Pixel ID and access token there, and do not add a second server-side tool on top, or purchases count twice. Turn on its consent mode too, with a consent tool it supports: the access token alone sends events without asking ([Kajabi](https://help.kajabi.com/en/articles/17175672-meta-pixel-with-kajabi)).
  - We found no native Stripe to Meta integration: send Purchase from a Stripe webhook (your own small endpoint, or a Zapier template), with value, currency and an `event_id` that matches the browser event so Meta deduplicates. Stripe doesn't know the buyer's choice: save it with the order, send only after a yes, and check the latest choice before sending, in case the buyer withdrew it.
  - CAPI Gateway or Signals Gateway only if you already run a cloud account or a host such as Stape.
- [ ] Event Match Quality score > 6
- [ ] Test events in Events Manager: Lead/CompleteRegistration and Purchase arrive once each, deduplicated
- [ ] Test again saying no to consent: nothing arrives, from the browser or from the server

### Domain

- [ ] Domain verified in Business Manager
- [ ] Ignore old advice about prioritising "the top 8 events" for iOS 14: Meta removed that limit. Check Events Manager only for which events are received and deduplicated.

### Audience Setup

- [ ] Custom audience of buyers (customer list or Purchase), to exclude from acquisition
- [ ] Website visitors and video viewers audiences, for retargeting later
- [ ] No interest-layered saved audiences or lookalike ladders needed: start Advantage+ Audience broad (see audience-targeting.md)

### Catalog (E-commerce)

- [ ] Product catalog connected
- [ ] Product feed updating correctly
- [ ] Catalog sales campaigns enabled
- [ ] Dynamic product ads configured

### Creative Assets

- [ ] Images in correct sizes:
  - Feed: 1080x1080 (1:1)
  - Stories/Reels: 1080x1920 (9:16)
  - Landscape: 1200x628 (1.91:1)
- [ ] Videos in correct formats
- [ ] Ad copy variations ready
- [ ] UTM parameters in all destination URLs

### Compliance

- [ ] Special Ad Categories declared if they apply (housing, employment, financial products and services, social issues or politics). A trading or investing course may be pushed into financial products; a business or AI course normally is not.
- [ ] No "personal attributes" in the copy: the ad must not assert or imply things about the viewer ("Are you struggling with...", "You, a freelancer over 40...")
- [ ] No income or unrealistic outcome claims in the ad or on the landing page
- [ ] Business Portfolio verified, two admins with two-factor authentication, one stable payment method

---

## LinkedIn Ads Setup

### Campaign Manager Foundation

- [ ] Campaign Manager account created
- [ ] Company Page connected
- [ ] Billing information added
- [ ] Team access configured

### Insight Tag & Tracking

- [ ] LinkedIn Insight Tag installed, with the same consent rules
- [ ] Tag verified and firing
- [ ] Conversion tracking configured:
  - URL-based conversions
  - Event-specific conversions
- [ ] Conversion values set (if applicable)

### Audience Setup

- [ ] Matched Audiences created:
  - Website retargeting audiences
  - Company list uploaded (for ABM)
  - Contact list uploaded
- [ ] No plan that needs new lookalike audiences: LinkedIn ended them on 29 February 2024 ([LinkedIn](https://www.linkedin.com/help/lms/answer/a420552/linkedin-matched-audiences?lang=en), read 2027-01-01)
- [ ] Saved audiences for common targeting

### Lead Gen Forms (if using)

- [ ] Lead gen form templates created
- [ ] Form fields selected (minimize for conversion)
- [ ] Privacy policy URL added
- [ ] Thank you message configured
- [ ] CRM integration set up (or CSV export process)

### Document Ads (if using)

- [ ] Documents uploaded (PDF, PowerPoint)
- [ ] Gating configured (full gate or preview)
- [ ] Lead gen form connected

### Creative Assets

- [ ] Single image ads: 1200x627 (1.91:1) or 1080x1080 (1:1)
- [ ] Carousel images ready
- [ ] Video specs met (if using)
- [ ] Ad copy within character limits:
  - Intro text: 600 max, 150 recommended
  - Headline: 200 max, 70 recommended

### Budget Considerations

- [ ] Budget realistic for LinkedIn CPCs ($8-15+ typical)
- [ ] Audience size validated (50K+ recommended)
- [ ] Daily vs. lifetime budget decided
- [ ] Bid strategy selected

---

## Twitter/X Ads Setup

### Account Foundation

- [ ] Ads account created
- [ ] Payment method added
- [ ] Account verified (if required)

### Tracking

- [ ] Twitter Pixel installed
- [ ] Conversion events created
- [ ] Website tag verified

### Audience Setup

- [ ] Tailored audiences created:
  - Website visitors
  - Customer lists
- [ ] Follower lookalikes identified
- [ ] Interest and keyword targets researched

### Creative

- [ ] Tweet copy within 280 characters
- [ ] Images: 1200x675 (1.91:1) or 1200x1200 (1:1)
- [ ] Video specs met (if using)
- [ ] Cards configured (website, app, etc.)

---

## TikTok Ads Setup

### Account Foundation

- [ ] TikTok Ads Manager account created
- [ ] Business verification completed
- [ ] Payment method added

### Pixel & Tracking

- [ ] TikTok Pixel installed
- [ ] Events configured (ViewContent, Purchase, etc.)
- [ ] Events API set up (recommended)

### Audience Setup

- [ ] Custom audiences created
- [ ] Lookalike audiences created
- [ ] Interest categories identified

### Creative

- [ ] Vertical video (9:16) ready
- [ ] Native-feeling content (not too polished)
- [ ] First 3 seconds are compelling hooks
- [ ] Captions added (most watch without sound)
- [ ] Music/sounds selected (licensed if needed)

---

## Universal Pre-Launch Checklist

Before launching any campaign:

- [ ] One test sign-up and one test sale recorded once, marked as tests and out of the totals (Opinion)
- [ ] Landing page loads fast (<3 sec)
- [ ] Landing page mobile-friendly
- [ ] UTM parameters working
- [ ] Budget set correctly (daily vs. lifetime)
- [ ] Start/end dates correct
- [ ] Targeting matches intended audience
- [ ] Ad creative approved
- [ ] Team notified of launch
- [ ] Reporting dashboard ready
