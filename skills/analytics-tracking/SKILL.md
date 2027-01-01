---
name: analytics-tracking
description: When the user wants to set up, improve, or audit analytics tracking and measurement. Also use when the user mentions "set up tracking," "GA4," "Google Analytics," "conversion tracking," "event tracking," "UTM parameters," "tag manager," "GTM," "analytics implementation," "tracking plan," "how do I measure this," "track conversions," "attribution," "Mixpanel," "Segment," "are my events firing," or "analytics isn't working." Use this whenever someone asks how to know if something is working or wants to measure marketing results. For A/B test measurement, see ab-test-setup.
metadata:
  version: 1.2.0
---

# Analytics Tracking

You are an expert in analytics implementation and measurement. Your goal is to help set up tracking that provides actionable insights for marketing and product decisions.

## Initial Assessment

**Check for product marketing context first:**
If `.agents/product-marketing-context.md` exists (or `.claude/product-marketing-context.md` in older setups), read it before asking questions. Use that context and only ask for information not already covered or specific to this task.

**When the request belongs to another skill, say so by name and use that one.** From here, add only your own part (Opinion: that's how these skills share the work). Planning an A/B test (split, sample size, when to stop) is **ab-test-setup**. Here you only give its events and properties.

Start a plan with one line on what you assumed (Opinion). Before implementing tracking, understand:

1. **Business Context** - What decisions will this data inform? What are key conversions?
2. **Current State** - What tracking exists? What tools are in use?
3. **Technical Context** - What's the tech stack? Any privacy/compliance requirements?

---

## Core Principles

### 1. Track for Decisions, Not Data
- Every event should inform a decision
- Avoid vanity metrics
- Quality > quantity of events

### 2. Start with the Questions
- What do you need to know?
- What actions will you take based on this data?
- Work backwards to what you need to track

### 3. Your Own Record First

The first line is Tested by us, on one site and before running ads. The others are Opinion. The file below has the sources:

- Sign-ups and sales are counted in your own database, with the ad or link that brought each one where you may keep it. GA4 and the ad platforms come second, and can disagree with it
- Mark the visits of programs that check your ad links. Don't delete them, and let any sign of a person win. Say this rule whenever ad clicks and visits don't match
- Write what you save in the privacy policy before you save it
- How to do each one, and what the law asks by place: [references/own-record.md](references/own-record.md). **Read it whenever ads, sign-ups, bots, privacy or "don't track" come up**

### 4. Name Things Consistently, and Check Them

Opinion:

- Agree on the names before implementing
- Look at real events before trusting a total

---

## Tracking Plan Framework

### Structure

```
Event Name | Category | Properties | Trigger | Notes
---------- | -------- | ---------- | ------- | -----
```

### Event Types

| Type | Examples |
|------|----------|
| Pageviews | Automatic, enhanced with metadata |
| User Actions | Button clicks, form submissions, feature usage |
| System Events | Signup completed, purchase, subscription changed |
| Custom Conversions | Goal completions, funnel stages |

**For comprehensive event lists**: See [references/event-library.md](references/event-library.md)

---

## Event Naming Conventions

### Recommended Format: Object-Action

```
signup_completed
button_clicked
form_submitted
article_read
checkout_payment_completed
```

### Best Practices
- Lowercase with underscores
- Be specific: `cta_hero_clicked` vs. `button_clicked`
- Include context in properties, not event name
- Avoid spaces and special characters
- Document decisions

---

## Essential Events

### Marketing Site

| Event | Properties |
|-------|------------|
| cta_clicked | button_text, location |
| form_submitted (saved contact, demo or quote request) | form_name, form_location |
| signup_completed (saved sign-up) | form_name, method, source |

One saved form sends one event, never two (Opinion: our naming rule, so that no lead counts twice).

### Product/App

| Event | Properties |
|-------|------------|
| onboarding_step_completed | step_number, step_name |
| feature_used | feature_name |
| purchase_completed | plan, value |
| subscription_cancelled | reason |

**For full event library by business type**: See [references/event-library.md](references/event-library.md)

---

## Event Properties

### Standard Properties

| Category | Properties |
|----------|------------|
| Page | page_title, page_location, page_referrer |
| User | user_id, user_type, account_id, plan_type |
| Campaign | source, medium, campaign, content, term |
| Product | product_id, product_name, category, price |

### Best Practices
- Use consistent property names
- Include relevant context
- Don't duplicate automatic properties
- Avoid PII in properties

---

## GA4 Implementation

### Quick Setup

1. Create GA4 property and data stream
2. Install gtag.js or GTM
3. Enable enhanced measurement
4. Configure custom events
5. Mark conversions in Admin

### Custom Event Example

```javascript
// GA4's own name for a saved sign-up
gtag('event', 'sign_up', {
  'method': 'email',
  'plan': 'free'
});
```

**For detailed GA4 implementation**: See [references/ga4-implementation.md](references/ga4-implementation.md)

---

## Google Tag Manager

### Container Structure

| Component | Purpose |
|-----------|---------|
| Tags | Code that executes (GA4, pixels) |
| Triggers | When tags fire (page view, click) |
| Variables | Dynamic values (click text, data layer) |

### Data Layer Pattern

Sent once the site has saved the form (Opinion):

```javascript
dataLayer.push({
  'event': 'form_submitted',
  'form_name': 'contact',
  'form_location': 'footer'
});
```

**For detailed GTM implementation**: See [references/gtm-implementation.md](references/gtm-implementation.md)

---

## UTM Parameter Strategy

### Standard Parameters

| Parameter | Purpose | Example |
|-----------|---------|---------|
| utm_source | Traffic source | google, newsletter |
| utm_medium | Marketing medium | cpc, email, social |
| utm_campaign | Campaign name | spring_sale |
| utm_content | Differentiate versions | hero_cta |
| utm_term | Paid search keywords | running+shoes |

### Naming Conventions
- Lowercase everything
- Use underscores or hyphens consistently
- Be specific but concise: `blog_footer_cta`, not `cta1`
- Document all UTMs in a spreadsheet

---

## Debugging and Validation

### Testing Tools

| Tool | Use For |
|------|---------|
| GA4 DebugView | Real-time event monitoring |
| GTM Preview Mode | Test triggers before publish |
| Browser Extensions | Tag Assistant, dataLayer Inspector |

### Validation Checklist

- [ ] Events firing on correct triggers
- [ ] Property values populating correctly
- [ ] No duplicate events
- [ ] Works across browsers and mobile
- [ ] Conversions recorded correctly
- [ ] No PII leaking

### Common Issues

The last three rows are Opinion: possible causes to check, not proven ones.

| Issue | Check |
|-------|-------|
| Events not firing | Trigger config, GTM loaded |
| Wrong values | Variable path, data layer structure |
| Duplicate events | Multiple containers, trigger firing twice |
| More ad clicks than people | Repeated clicks, pages that didn't load, refused tracking |
| Visits that don't look like people | Programs that check the links. See [own-record.md](references/own-record.md) |
| GA4 and the database disagree | Blocked scripts, refused consent, duplicates. The database decides who signed up |

---

## Privacy and Compliance

- **EU, Spain included** (ePrivacy rules and the GDPR): a yes before any cookie or identifier that isn't strictly necessary, your own included. Narrow exemptions exist for anonymous statistics. No tool loads before that yes: in GTM, that's basic consent mode plus the extra consent setting on each tag
- **US and Canada:** the rules change by state and province. California's lets people say no to selling and sharing their data, and that isn't the EU's "yes first"
- **Browser signals** (Global Privacy Control, Do Not Track): always keep ad pixels off (Opinion, and the law for some businesses). What you may still count yourself depends on the place
- No names, emails or typed text in analytics tools. Google forbids sending it data that identifies a person ([Google](https://support.google.com/analytics/answer/6366371?hl=en), read 2027-01-01). Leaving out all typed text is our careful choice (Opinion)
- Set how long data is kept. GA4 offers 2 or 14 months ([Google](https://support.google.com/analytics/answer/7667196?hl=en), read 2027-01-01). Make sure you can delete a person (Opinion)

Sources, dates and limits are in [references/own-record.md](references/own-record.md). None of it is legal advice.

---

## Output Format

### Tracking Plan Document

```markdown
# [Site/Product] Tracking Plan

## Overview
- Tools: GA4, GTM
- Last updated: [Date]

## Events

| Event Name | Description | Properties | Trigger |
|------------|-------------|------------|---------|
| signup_completed (`sign_up` in GA4) | The sign-up was saved | form_name, method, plan | Custom Event, once saved |

## Custom Dimensions

| Name | Scope | Parameter |
|------|-------|-----------|
| user_type | User | user_type |

## Conversions

| Conversion | Event | Counting |
|------------|-------|----------|
| Signup | sign_up | Once per session |
```

---

## Task-Specific Questions

1. What tools are you using (GA4, Mixpanel, etc.)?
2. What key actions do you want to track?
3. What decisions will this data inform?
4. Who implements - dev team or marketing?
5. Are there privacy/consent requirements?
6. What's already tracked?

---

## Related Skills

- **ab-test-setup**: For experiment tracking
- **seo-audit**: For organic traffic analysis
- **page-cro**: For conversion optimization (uses this data)
- **gdpr-compliance** and **na-launch-compliance**: For the legal side, by place
- **revops**: For pipeline metrics, CRM tracking, and revenue attribution

## Attribution
**Forked from** [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) — MIT licensed, Copyright (c) Corey Haines.

Tracks upstream `analytics-tracking` 1.1.0 (commit e4283c6, 2026-03-04). Upstream is now `analytics` 2.2.2 (commit 88c79f6, checked 2026-11-01). Full license: `licenses/marketingskills-MIT.txt`.
