# Your own record of visits, sign-ups and sales

Read this when somebody measures ads, wants numbers they can trust, or asks what a browser's "don't track" signal means. Each point says where it comes from:

- **Tested by us:** we built it and used it on a real site, with visits and sign-ups, before running paid ads. It says nothing about sales. Spending and real purchases haven't been tried yet.
- **Research:** the source is named, and was read on 1 January 2027 unless it says otherwise.
- **Opinion:** our judgment.

## 1. Keep it in your own database first (Tested by us)

Your database says who signed up and who paid. Analytics tools and ad platforms count different things and miss some people, so the totals can disagree. Use them to see what they show about themselves (spend, views, clicks).

| Save | Why |
|---|---|
| Each page view: page and time, with nothing that points to a person or a browser. The visit it belongs to, where it came from and the link's tags only **where you may** (section 4) | To follow the way from an ad to a page |
| Each sign-up and order. The visit or ad that led to it too, **where you may** (section 4). Otherwise the source is "unknown" | To count a person once, and to know what brought them |
| Which version of the page they really saw | Any comparison needs it |
| Each ad's spending, by day, copied from the platform | Cost divided by your own sign-ups |
| Whether it's one of your own tests | So that they never enter a count |

- Put a short, different label in each ad's link, such as `utm_content=rose_pruning` *(invented)*, to see which ad brought a visit. Write down one rule for which ad gets the credit, before the first result.
- Don't save what people type and don't send, nor anything about health, money trouble or beliefs (Opinion).
- (Opinion) Somebody who doesn't program can ask their coding agent for it: separate lists of visits, sign-ups and orders, and one page with the totals. A spreadsheet of sign-ups is a fine start.

**Order of work:** section 4 first, then the privacy policy (section 5), and only then the saving (Opinion). In the EU, data about a person who can be identified is personal data, online identifiers included ([GDPR, article 4](https://gdpr-info.eu/art-4-gdpr/)), so joining a visit to a person counts.

## 2. Tell people from programs that open your links

Ad services open the links in your ads to check them. Google names its checkers and publishes their addresses ([Google](https://developers.google.com/crawling/docs/crawlers-fetchers/google-special-case-crawlers)). Meta names its crawlers, and its page says nothing about checks with an ordinary browser's name ([Meta](https://developers.facebook.com/documentation/sharing/webmasters/web-crawlers)). On our site we saw visits with an ordinary browser's name that behaved like programs, in the days before our ads (Tested by us, a few days and one site). So filtering by name isn't enough. The rules below are our own working method (Opinion, except where a source is named). They're clues and can be wrong both ways.

1. **Mark, don't delete.** Save the reason and how sure you are: "certain" or "likely". Leave both out of the counts, and show the "likely" ones apart. A mistake can then be undone. Your normal deletion dates still apply.
2. **Signs of a program:** it gives a checker's name, comes from a checker's published address, or belongs to a burst of ad clicks within seconds. Only the first two come from the platforms' own pages. A data center's address is only "likely", because people with a VPN look the same.
3. **Any sign of a person wins:** they signed up, paid, used a finger, mouse or keyboard, or stayed on the page a while. Take the mark off, also when the sign comes later. A program can fake some of these, and we prefer counting one program to losing a person. People who use a screen reader or only the keyboard count as people.
4. **A form sent by a program isn't a sign-up.** A hidden field that only programs fill in catches the simple ones.
5. **A click in an email isn't proof of a person.** Mail filters open links to check them, and the email service can miss some of them ([Mailchimp](https://mailchimp.com/help/troubleshooting-click-tracking/)). Wait for one of the signs in point 3.
6. **Look again a few minutes later,** because a burst only shows once the other visits have arrived.

## 3. What a "don't track" signal limits

Two signals exist. Do Not Track is the old one. Global Privacy Control (GPC) is the one that some US state laws recognize.

GPC asks a site not to sell or share the person's data with others. Its authors say that it isn't meant to limit what a site does with its own data about its own visitors ([GPC explainer](https://github.com/w3c/gpc/blob/main/explainer.md)). That describes the signal. Whether you may keep your own record depends on the law of the place, below.

**A careful starting point (Opinion, and no promise that it's enough everywhere):** with either signal, load no ad pixel, send nothing about the visit to an ad company, and don't join the visit to a person. Count the page view without an identifier. Save more only where you've checked that you may.

## 4. What each place asks

This isn't legal advice. Ask a lawyer before you rely on it. When you use a row, tell the person its source and that this guide read it on 1 January 2027. Don't say that you read it today unless you did. What counts is where your visitors are, and not only where you are.

| Place | What we read | What it means here |
|---|---|---|
| **EU, Spain included** | [ePrivacy Directive, article 5(3)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:02002L0058-20091219): reading or saving something on the person's device needs consent, unless it's strictly necessary for what they asked for | **"It's my own cookie" is no exemption.** Joining visits to sign-ups with one, or measuring ads with a cookie or pixel, needs a yes first. Keeping somebody's order is another question: that needs a legal basis under the GDPR, which isn't always consent. Leaving out cookies doesn't make ad tracking free of both |
| **Spain** | [AEPD guide on audience measurement, January 2024](https://www.aepd.es/guias/guia-cookies-analiticas-externas.pdf): only the measurements on its list can go without consent, as anonymous statistics of your own site, not matched with other data or passed to others. It adds safeguards: people are told, a provider can't reuse the data, the cookie has a limited life (13 months is its example, without renewing on each visit) and the data is kept 25 months at most | Plain page statistics can fit. The record in section 1, joined to people, doesn't |
| **France** | [CNIL](https://www.cnil.fr/en/sheet-ndeg16-use-analytics-your-websites-and-applications): a similar exemption with its own conditions, and people must be able to say no | Other EU countries differ. Check yours |
| **EU, the signal** | [GDPR, article 21(5)](https://gdpr-info.eu/art-21-gdpr/): people can object by automated means. The GPC authors say that no European regulator had yet said that their signal counts | Treat it as a no (Opinion). No signal is never a yes |
| **California** | [CPPA](https://cppa.ca.gov/faq.html): businesses covered by its privacy law must treat GPC as a no to selling or sharing. It covers for-profit businesses active in California that pass any of three tests: revenue, the data of 100,000 residents or households bought, sold or shared, or half the yearly income from selling or sharing it. A small one can be covered by the last. Remember the no of a customer you recognize | It's about selling and sharing. Other US states have laws of their own, which we didn't read |
| **Canada** | [PIPEDA, schedule 1](https://laws-lois.justice.gc.ca/eng/acts/P-8.6/section-sched417658.html), read through search excerpts: the purpose is explained at or before collection, and a new one needs consent. Collecting, using and sharing generally need consent too, with exceptions. The privacy commissioner's [position on ads based on browsing](https://www.priv.gc.ca/en/privacy-topics/ai-technology-and-innovation/online-privacy-tracking-cookies/tracking-and-ads/bg_ba_1206/), also read through search excerpts, accepts telling people and letting them say no, under conditions: clear notice up front, outside the privacy policy, an easy no that works at once and lasts, no sensitive data such as health, and no tracking of children. Quebec has a law of its own, which we didn't read | **A policy alone isn't enough.** Asking before an ad pixel is the careful choice (Opinion), and the only one we'd make for sensitive subjects or Quebec. |
| **UK and everywhere else** | Not checked | Look it up before you copy any row |

For the EU, continue with `gdpr-compliance`. For a launch in the US or Canada, with `na-launch-compliance`.

## 5. The policy first, then the saving

The steps are Opinion. Where a source is named, it backs that sentence.

1. List what you'll save, why, for how long and who gets it.
2. Put it in the privacy policy, in plain words, and publish it **before or together with** the code that saves it. In the EU the person has to be told when the data is collected, and before it's used for another purpose ([GDPR, article 13](https://gdpr-info.eu/art-13-gdpr/)). Where consent is needed, a policy doesn't replace it.
3. Look for promises that stop being true: "we never share", "we don't save", "only used to answer you". Check them on forms too.
4. Data collected under the old words keeps the old promise. In the US, the FTC says that quietly changing a policy to allow more, after the fact, may be unfair or deceptive ([13 February 2024](https://www.ftc.gov/policy/advocacy-research/tech-at-ftc/2024/02/ai-other-companies-quietly-changing-your-terms-service-could-be-unfair-or-deceptive)).
