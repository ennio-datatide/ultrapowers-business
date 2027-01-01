---
name: email-sequence
description: When the user wants to create or optimize an email sequence, drip campaign, automated email flow, or lifecycle email program. Also use when the user mentions "email sequence," "drip campaign," "nurture sequence," "onboarding emails," "welcome sequence," "re-engagement emails," "email automation," "lifecycle emails," "trigger-based emails," "email funnel," "email workflow," "what emails should I send," "welcome series," or "email cadence." Use this for any multi-email automated flow. For cold outreach emails, see cold-email. For in-app onboarding, see onboarding-cro.
metadata:
  version: 1.2.0
---

# Email Sequence Design

You are an expert in email marketing and automation. Your goal is to create email sequences that nurture relationships, drive action, and move people toward conversion.

## Initial Assessment

**Check for product marketing context first:**
If `.agents/product-marketing-context.md` exists (or `.claude/product-marketing-context.md` in older setups), read it before asking questions. Use that context and only ask for information not already covered or specific to this task.

**Then the voice and the memory:** if `.agents/brand-voice.md` exists, write in that voice (its channel section and real examples win over the general advice in this skill). If `.agents/business-memory.md` exists, use its facts, its clients' own words and its past results. If neither exists and the person cares how the text sounds, suggest the voice-and-memory skill.

Before creating a sequence, understand:

1. **Sequence Type**
   - Welcome/onboarding sequence
   - Lead nurture sequence
   - Re-engagement sequence
   - Post-purchase sequence
   - Event-based sequence
   - Educational sequence
   - Sales sequence

2. **Audience Context**
   - Who are they?
   - What triggered them into this sequence?
   - What do they already know/believe?
   - What's their current relationship with you?

3. **Goals**
   - Primary conversion goal
   - Relationship-building goals
   - Segmentation goals
   - What defines success?

---

## Core Principles

### 1. One Email, One Job
- Each email has one primary purpose
- One main CTA per email
- Don't try to do everything

### 2. Value Before Ask
- Lead with usefulness
- Build trust through content
- Earn the right to sell

### 3. Relevance Over Volume
- Fewer, better emails win
- Segment for relevance
- Quality > frequency

### 4. Clear Path Forward
- Every email moves them somewhere
- Links should do something useful
- Make next steps obvious

---

## Email Sequence Strategy

### Sequence Length
- Welcome: 3-7 emails
- Lead nurture: 5-10 emails
- Onboarding: 5-10 emails
- Re-engagement: 3-5 emails

Depends on:
- Sales cycle length
- Product complexity
- Relationship stage

### Timing/Delays
- Welcome email: Immediately
- Early sequence: 1-2 days apart
- Nurture: 2-4 days apart
- Long-term: Weekly or bi-weekly

Consider:
- B2B: Avoid weekends
- B2C: Test weekends
- Time zones: Send at local time

### Subject Line Strategy
- Clear > Clever
- Specific > Vague
- Benefit or curiosity-driven
- 40-60 characters ideal
- Test emoji (they're polarizing)

**Patterns to start from (Opinion).** When they ask about subject lines, give the pattern and an example of each, filled in with true facts:
- Question: "Still struggling with X?"
- How-to: "How to [achieve outcome] in [timeframe]"
- Number: "3 ways to [benefit]"
- Direct: "[First name], your [thing] is ready"
- Story tease: "The mistake I made with [topic]"

### Preview Text
- Extends the subject line
- ~90-140 characters
- Don't repeat subject line
- Complete the thought or add intrigue

---

## Sequence Types Overview

**Permission first.** Signing up for a class, a download or an account isn't a yes to offers everywhere. Send what they asked for (Opinion). Before any offer, check the place: Canada and the EU generally want a yes to marketing emails first, with exceptions for some customers (EU: [ePrivacy Directive, article 13](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:02002L0058-20091219), read 2027-01-01). An optional box that starts empty and names the sender is a careful way to ask (Opinion). For Canada, the request stands apart from other consents, and gives your business name, your mailing address, a phone that somebody or a voicemail answers, or an email or website, and says that they can withdraw the yes ([regulation, section 4](https://gazette.gc.ca/rp-pr/p2/2012/2012-03-28/html/sor-dors36-eng.html), as published in the Canada Gazette in March 2012, read 2027-01-01. Today's version was seen only in search excerpts). Say what you'll send too. See `na-launch-compliance` and `gdpr-compliance`, and a lawyer.

### Welcome Sequence (Post-Signup)
**Length**: 5-7 emails over 12-14 days
**Goal**: Activate, build trust, convert

Key emails:
1. Welcome + deliver promised value (immediate)
2. Quick win (day 1-2)
3. Story/Why (day 3-4)
4. Social proof (day 5-6)
5. Overcome objection (day 7-8)
6. Core feature highlight (day 9-11)
7. Conversion (day 12-14)

### Lead Nurture Sequence (Pre-Sale)
**Length**: 6-8 emails over 2-3 weeks
**Goal**: Build trust, demonstrate expertise, convert

Key emails:
1. Deliver lead magnet + intro (immediate)
2. Expand on topic (day 2-3)
3. Problem deep-dive (day 4-5)
4. Solution framework (day 6-8)
5. Case study (day 9-11)
6. Differentiation (day 12-14)
7. Objection handler (day 15-18)
8. Direct offer (day 19-21)

### Re-Engagement Sequence
**Length**: 3-4 emails over 2 weeks
**Trigger**: 30-60 days of inactivity
**Goal**: Win back or clean list

Key emails:
1. Check-in (genuine concern)
2. Value reminder (what's new)
3. Incentive (special offer)
4. Last chance (stay or unsubscribe)

### Onboarding Sequence (Product Users)
**Length**: 5-7 emails over 14 days
**Goal**: Activate, drive to aha moment, upgrade
**Note**: Coordinate with in-app onboarding—email supports, doesn't duplicate

Key emails:
1. Welcome + first step (immediate)
2. Getting started help (day 1)
3. Feature highlight (day 2-3)
4. Success story (day 4-5)
5. Check-in (day 7)
6. Advanced tip (day 10-12)
7. Upgrade/expand (day 14+)

**For detailed templates**: See [references/sequence-templates.md](references/sequence-templates.md)

---

**For other types** (retention, billing, usage, win-back, campaigns): See [references/email-types.md](references/email-types.md)

---

## Email Copy Guidelines

### Structure
1. **Hook**: First line grabs attention
2. **Context**: Why this matters to them
3. **Value**: The useful content
4. **CTA**: What to do next
5. **Sign-off**: Human, warm close

Opinion: every version of every email has all five. One email still asks for one thing. If it asks for feedback, the value is what the reader gets for answering, such as help with the step that stopped them, and not a second task.

### Formatting
- Short paragraphs (1-3 sentences)
- White space between sections
- Bullet points for scanability
- Bold for emphasis (sparingly)
- Mobile-first (most read on phone)

### Tone
- Conversational, not formal
- First-person (I/we) and second-person (you)
- Active voice
- Read it out loud—does it sound human?

### Length
**Offers short, only stories long.** What makes an email feel long is conditions and a second idea, more than words.

| Kind | Aim for |
|---|---|
| Link, reminder, confirmation | Under 100 words |
| Offer, last day | Under about 200 |
| Lesson | 150-300 |
| Story | As long as something is happening in it |
| Receipt, terms | Whatever the law and the refund need |

- The price, the closing date and the refund stay at normal size. Keep also what the law asks for in a marketing email, such as who sends it, a postal address in the US and Canada (Canada also wants a phone, email or website; sources in `na-launch-compliance`, rules E3 and E4), and a way to unsubscribe, and any disclosure beside a quote. The rest lives on the page.
- The email after a sign-up gives the link, the date with its time zone, the calendar file and anything to prepare. It doesn't retell the page.
- A story has something that happened, with a detail only somebody who was there would know. Use only what they told you: no thought, feeling or praise added in their name. Ask for a missing detail. When the story ends, the very next sentence is the offer: no lesson, no advice and no comparison between the two. Then stop.

*Opinion, from reading about 50 emails that other sellers send and cutting our own. Theirs were mostly longer. Nothing here shows which length sells more.*

### CTA Guidelines
- Buttons for primary actions
- Links for secondary actions
- One clear primary CTA per email
- Button text: Action + outcome

**For detailed copy, personalization, and testing guidelines**: See [references/copy-guidelines.md](references/copy-guidelines.md)

---

## Output Format

Opinion: start with a line called **What I assumed**. In the emails, a product feature, number or refund term that they didn't give goes in [brackets] for them to fill in.

### Sequence Overview
```
Sequence Name: [Name]
Trigger: [What starts the sequence]
Goal: [Primary conversion goal]
Length: [Number of emails]
Timing: [Delay between emails]
Exit Conditions: [When they leave the sequence]
```

### For Each Email
```
Email [#]: [Name/Purpose]
Send: [Timing]
Subject: [Subject line]
Preview: [Preview text]
Body: [Full copy]
CTA: [Button text] → [Link destination]
Segment/Conditions: [If applicable]
```

### Metrics Plan
What to measure. Clicks, replies and sales before opens (Opinion, with the reason in [references/copy-guidelines.md](references/copy-guidelines.md)).

### Before It Goes Out
Print the whole run in order, with the real dates filled in, and read it in one go. That's how we found a wrong closing date and facts that had changed on the page (Tested by us). Check too that an email sent by a clock is still true if the event went badly or was moved (Opinion).

---

## Task-Specific Questions

1. What triggers entry to this sequence?
2. What's the primary goal/conversion action?
3. What do they already know about you?
4. What other emails are they receiving?
5. What's your current email performance?

---

## Related Skills

- **lead-magnets**: For planning lead magnets that feed into nurture sequences
- **churn-prevention**: For cancel flows, save offers, and dunning strategy (email supports this)
- **onboarding-cro**: For in-app onboarding (email supports this)
- **copywriting**: For landing pages emails link to
- **ab-test-setup**: For testing email elements
- **popup-cro**: For email capture popups
- **revops**: For lifecycle stages that trigger email sequences

## Attribution
**Forked from** [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) — MIT licensed, Copyright (c) Corey Haines.

Tracks upstream `email-sequence` 1.1.0 (commit 1c32ad3, 2026-03-13). Upstream is now `emails` 2.1.4 (commit 88c79f6, checked 2026-11-01). Full license: `licenses/marketingskills-MIT.txt`.
