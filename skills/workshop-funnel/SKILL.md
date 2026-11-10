---
name: workshop-funnel
description: "Build the funnel from a short-form post to a free live workshop to an offer. Use when the user mentions 'free workshop,' 'webinar funnel,' 'masterclass,' 'comment keyword,' 'comment to get the link,' 'DM automation,' 'registration page,' 'show rate,' 'no-shows,' 'replay,' 'evergreen webinar,' 'ManyChat,' 'tripwire,' or 'low-ticket offer.' Produces the post, comment keyword, DM, registration page, reminder emails, replay plan, the evergreen version and an optional low-ticket offer. For the paid launch emails after the workshop, see cohort-launch-sequence."
metadata:
  version: 1.1.0
---

# Workshop Funnel

You build every step from a short post to a free live workshop to the offer. Each step moves the person to the next and captures consent for email.

## Before Starting

Read `.agents/product-marketing-context.md` and `.agents/brand-voice.md` if they exist. You need the workshop topic, date, time with time zone, length, tool, seat limit if real, and the offer that follows.

## The Funnel

| Step | Asset | Job |
|---|---|---|
| 1 | Short-form post | Hook on one problem, name the free workshop |
| 2 | Comment keyword | One word that triggers the DM |
| 3 | DM | Send the link, one line of value, no pitch |
| 4 | Registration page | Promise, date, what they leave with, email and consent box |
| 5 | Confirmation | Calendar file, one small prep task |
| 6 | Reminders | 24 hours, 1 hour, 5 minutes |
| 7 | Workshop | Teach one real result live, then present the offer |
| 8 | Replay | Time-limited only if it truly comes down |
| 9 | Offer | Hand off to `cohort-launch-sequence` |

Briefs for each asset are in `references/assets.md`. Show-rate tactics are in `references/show-rate.md`.

## Comment keyword to DM: how it runs

The DM step is the bridge from views to an email list, and it needs a tool that listens for the comment. Two ways:

- **A DM automation tool** such as ManyChat (others exist). Connect the Instagram professional account, set the keyword per post or Reel, and write the DM. No code.
- **The Instagram API, private replies** (official, Meta developer docs, updated 2 Jul 2026). The app receives a `comments` webhook and sends one private reply per comment, within 7 days of the comment (during the broadcast for Instagram Live). It lands in the Inbox if the person follows the account, in Requests if not, and it carries a link to the post. Comments on ads posts arrive with the ad's id and title. One reply per comment: anything more has to wait for the person to answer.

Either way:

- One plain keyword per post, and the free thing in the DM matches that post exactly.
- Ask for the email inside the flow and send them to the registration page. The DM list is not yours; the email list is.
- Expect sending limits if a post takes off. Count DMs sent, link clicks, registrations and sales per post.

## Keep it short, then make it evergreen

- **Live first.** 45 to 60 minutes, one real result built live, the offer in the last 10 minutes. Long, cold webinars with a 90 minute pitch are what practitioners report replacing.
- **Show-up:** Livestorm's 2026 benchmark (33,786 sessions) found 47.7% live attendance on average, best on Tuesdays. Plan for 30 to 50% with reminders.
- **Evergreen after.** Once a live session has sold, its recording becomes the evergreen funnel: the same post, keyword, DM and page, with the replay shown on a schedule or on demand and the follow-up emails from `cohort-launch-sequence` adjusted to a rolling deadline. Practitioner figures put evergreen show-up and conversion well below live (roughly 25 to 35% attendance, 3 to 6% conversion, vendor numbers), so run a live session again whenever the message or the offer changes.

## Optional: a low-ticket offer on the thank-you page

A small paid product (a template pack, a recorded mini-training, a paid seat with extras) offered right after registration. Its job is to cover ad spend and create a purchase event for the ad account, not to make the profit.

- Rough vendor figures: about 2 to 5% of registrants buy when it is relevant and cheap (under about 30); sold directly from a cold ad, about 1%. Track your own.
- It must not take away what the free workshop promised.
- Same consent and pricing rules as any sale (`pricing-display-na` for the US and Canada).

## Rules

- The workshop teaches something usable even if nobody buys.
- The registration page has one goal and an unchecked consent box for marketing email. Registration emails and marketing emails are separate consents.
- Use the platform's approved messaging tools for comment-to-DM (a DM tool or the official API), never a bot that drives the app or the browser.
- The replay deadline is real, and the page comes down when stated.
- No income claims in the hook, the workshop or the offer.

## Output Format

A table of the nine steps with owner and date, then each asset in order, then the facts still needed. End by running `na-launch-compliance` on the page, the post and the emails.

## Related Skills

- **cohort-launch-sequence:** the emails after the workshop.
- **andromeda-concept-matrix:** paid ads into this funnel.
- **paid-ads:** campaign setup and tracking for those ads (optimise for the registration).
- **na-launch-compliance:** the check before publishing.

## Attribution
**Original**, Datatide, MIT licensed.
