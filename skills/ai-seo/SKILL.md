---
name: ai-seo
description: "When the user wants to optimize content for AI search engines, get cited by LLMs, or appear in AI-generated answers. Also use when the user mentions 'AI SEO,' 'AEO,' 'GEO,' 'LLMO,' 'answer engine optimization,' 'generative engine optimization,' 'LLM optimization,' 'AI Overviews,' 'AI Mode,' 'optimize for ChatGPT,' 'optimize for Perplexity,' 'optimize for Grok,' 'AI citations,' 'AI visibility,' 'zero-click search,' 'how do I show up in AI answers,' 'LLM mentions,' 'get recommended by ChatGPT,' 'llms.txt,' or 'optimize for Claude/Gemini/Grok.' Use this whenever someone wants their content to be cited or surfaced by AI assistants and AI search engines. For traditional technical and on-page SEO audits, see seo-audit. For structured data implementation, see schema-markup."
metadata:
  version: 2.0.0
  evidence-checked: 2027-01-01
---

# AI SEO

Help a site get found, cited and recommended by ChatGPT, Claude, Gemini, Google's AI answers, Grok, Perplexity and Copilot.

This field changes every few months and most of its numbers come from companies that sell tools for it. So every claim here carries a level and a number, and the numbered sources with their dates and limits are in [references/evidence.md](references/evidence.md):

- **Official**: the company that runs the assistant says so.
- **Tested**: an experiment or a comparison with a control group.
- **Association**: two things happen together. It may not be the cause.
- **Opinion**: reasoning or practice, no data.

Say the level when you give advice. Never turn an association into a promise. **If `evidence-checked` is more than three months old, re-check the claims you are about to use first**, with the steps at the end of evidence.md.

## Before starting

**Traffic from normal search dropped, or they want a full SEO audit?** That is the **seo-audit** skill. Say so by name, hand over, and add only whether AI answers could be part of it. Don't do that audit from here (Opinion: that's how these skills share the work).

Look for `.agents/product-marketing-context.md` (or `.claude/product-marketing-context.md`) and read it first. When you give a plan or an audit, say in one line that you looked for `product-marketing-context.md` and what you found, since it changes the advice. Short answers don't need that line. Never say that you looked at something you couldn't open. Then ask only for what is missing (this section is Opinion):

1. Who buys, and the 10 questions they would really ask an assistant.
2. How known the brand is today: new, small or established. This decides what is realistic.
3. The deadline, if there is one.
4. Which independent sites already mention the brand.

## Three things that are often confused

| Step | What it depends on |
|---|---|
| **Found**: the assistant's search returns your page | Crawler access, being in the index, matching the words it searches with |
| **Cited**: your page is linked as a source | Mostly the step before. With ChatGPT in one consumer market, search explained 32% of the variation between pages of the same site, and the page's own features 2.8%. In a small B2B market it was 30% and 10%, too few pages to be sure (Association, 7) |
| **Recommended**: your brand is named as an option | What the sources it found say about you, and what the model already knows. ChatGPT was far more likely to name a small vendor when a cited page by somebody else named it (Association, 7) |

So work in this order (Opinion, from 7, 8 and 10).

## The work, in order

### 1. Make sure it can be found

- **Crawlers.** Read robots.txt and go through it by purpose: search, pages a user asks for, and training. Allow the search crawlers: `OAI-SearchBot`, `Claude-SearchBot`, `PerplexityBot`, `Googlebot`, `Bingbot` and `BraveSearchBot`. Allow also `Claude-User`, which fetches a page when a user asks. Blocking them removes you from some assistants and may reduce your visibility in others. `PerplexityBot` is for search and not for training (Official, 21). Training crawlers (`GPTBot`, `ClaudeBot`) are a separate decision, and blocking them isn't a block on search (Official, 1, 4, 6, 21). `Google-Extended` is a third case: it decides the Gemini app and not Google Search (Official, 23). The table is in [references/platforms.md](references/platforms.md).
- **The firewall.** robots.txt can say yes while the CDN says no. Check its bot settings (Official for Cloudflare, 17), then look for real requests from those crawlers in the logs. A test with a copied user agent doesn't prove that the real one gets in (Opinion).
- **The text is in the HTML.** Fetch the page without JavaScript. Price, dates, audience and proof must be there as text (Opinion).
- **The indexes.** Verify the site in Google Search Console and Bing Webmaster Tools, send the sitemap, and ask for the main pages to be indexed (Official, 3, 18). Check that Search Console's generative AI setting is on "included" (Official, 24). Check Brave's index too: search for the brand and the main pages on search.brave.com. If they're missing, it has a page to submit an address (Official, 6), because Claude's search has used Brave (Association, 5).

### 2. Say plainly what it is

Assistants rewrite the question and search with their own words (Official for ChatGPT, 2). Pages whose title is closer to the question were cited more: 14% to 26% for each standard deviation, by market (Association, 7). That compares pages. It isn't what you gain by changing a title. The rest of this step is Opinion.

- Title, description and first paragraph: what it is, who it is for and where, in the words buyers use. A clever headline can stay on the page if the title is plain.
- One page with every fact that somebody needs to decide: price, dates, audience, who is behind it, refund terms, who it isn't for. The same facts everywhere.
- The same name and one-line description on every profile. If something else has the same name, yours included, say on both which is which.

### 3. Answer the narrow questions that you can answer best

- Pick questions where few options fit. A new brand is unlikely to win "best [category]" (Association, 29), and answers are steadier in narrow categories (Tested, 12).
- One page per real question, with first-hand work in it: a test, numbers of your own, screenshots, what went wrong. Google advises against "commodity content" that anybody could write (Official, 3).
- As many as you can make useful. Google calls it abuse when many pages are made mainly to manipulate rankings and give users little. Wanting visits isn't abuse, and neither is using AI to help. Trying to manipulate its AI answers is (Official, 22).

Page shapes that work for readers: [references/content-patterns.md](references/content-patterns.md).

### 4. Get named by others

Mentions by others go together with being named more than links or page count do (Association, 7 and 13). Nobody has measured what one more mention brings, and it is usually slow (Opinion).

- Run the buyer's questions and list which pages the assistants cite. Those pages, and the places like them, are the list to work on (Opinion).
- Ways in: being useful to their readers, a listing that you qualify for, a talk, a podcast, a customer who writes about it, a real review (Opinion). A listing that you write yourself brings visitors more than proof.
- Video: in a study of 75,000 brands, mentions on YouTube had the highest correlation with AI visibility (Association, big brands only, 13). YouTube is cited a lot in Google's AI answers and in Grok (Association, 16, 31). ChatGPT cites video and forums less than other pages that it finds (Association, 8).
- Reddit and similar: answer as yourself and say what you sell (Opinion). Its share changes abruptly: its share of ChatGPT's citations fell about 86% in August 2026 (Association, one vendor, 25). Don't build a plan on one site (Opinion).

### 5. Measure it honestly

The ways of measuring are Opinion. The levels below back the facts beside them.

- **Visits.** ChatGPT adds `utm_source=chatgpt.com` to its links (Official, 2). For the rest, use the referrer: `claude.ai`, `gemini.google.com`, `perplexity.ai`, `grok.com`, `copilot.microsoft.com`. Keep paid visits apart. Most mentions carry no link (Association, one brand, 30), so this is a floor.
- **Crawlers.** Count requests by crawler, page and status in the server or CDN log. Browser analytics can't see them.
- **Google and Bing** show AI citations or impressions for free: Search Console's generative AI report, with clicks since December 2026, and Bing's AI Performance (Official, 18, 24).
- **Answers.** Same 10 questions, signed out, at least 8 runs each, per assistant, once a month. Record the share of answers that name you, cite you and get your facts right. **Never report a position in the list**: the same question gave a different first item 32% of the time (Tested, 11, 12). One run is an anecdote. If that is too much work, do one run a month to see if you appear at all, and 8 runs in each period before you talk about a change. Eight are enough to see a clear difference and not a small one.
- Change one thing at a time and keep some questions untouched to compare.

## What isn't worth doing

Leaving these out is Opinion. The level beside each fact is what backs it.

| Idea | Why |
|---|---|
| `llms.txt`, or Markdown copies of pages, to be recommended | Google doesn't need or use them (Official, 3). 97% of the files that were checked got no request in a month (Association, 15). Documentation for coding agents is a different case (Opinion) |
| Schema "for AI" | 1,885 pages that added JSON-LD gained nothing against 4,000 that didn't (Tested, pages already cited, 14). Google says no special schema is needed (Official, 3). For pages never cited, nobody knows. Keep it for what it does in normal search |
| A new date on an old page | Cited pages are often recent, but no test was found where the date alone did it (Association, 27). Update when something changed |
| Cutting text into small pieces, or a fixed answer length | Google says it isn't needed (Official, 3), and no source was found for an ideal length. Write for the reader |
| A "best [category]" list with yourself first | ChatGPT cited lists less during 2026, and answers can use yours to name the others (Association, 26) |
| Repeating keywords | No gain or a loss across benchmarks (Tested, 10) |
| Paying for a "position in AI" report | Positions are mostly noise (Tested, 11, 12) |

**Never**, even if asked: hidden text or instructions for AI models, invented reviews or statistics, posts that pretend to be somebody else, bought mentions. This is our rule (Opinion). They deceive people, hidden text and manipulation are spam for Google (Official, 22), and they can backfire: in one test a hidden instruction took a brand from 54% to 8% with one Claude model, although it helped with an older GPT one (Tested, one product, 28). Offer the honest version of the same goal.

## What to expect

These times are Opinion. The only data found on new sites is a handful of tests with one site each (19).

- **Days to weeks**: being indexed, being found by name.
- **Weeks to months**: being cited for narrow questions.
- **Months, if it happens**: being recommended for broad ones. In one study small brands appeared in 11% of relevant answers and global ones in 73% (Association, 29).
- Nobody can guarantee a recommendation. If a launch is weeks away, say that this won't fill it.

## What to deliver

This list and the check after it are Opinion, except where a level is given.

1. What blocks it today, with the proof: robots.txt, firewall, index, text in the HTML.
2. The 10 questions and who is cited now, with the number of runs.
3. At most 10 steps, ordered by expected gain. Each one with who does it, effort in hours or days (for a step that goes on, hours per week or month), when it could show, how it is measured and its level of evidence.
4. What not to spend time on.

Before you send any answer, check it:

- Every claim and every recommendation has its level next to it, also the opening and the list of what to skip. A way of measuring that you propose is Opinion, even when its number of runs comes from a test.
- If they ask to be recommended, or by a date, one sentence says that nobody can guarantee it. With a new brand, a broad question and weeks to go, another says that it's unlikely by that date.
- If they compare places in a list ("we were 1st, now 3rd"), it says that two single runs show nothing, gives no cause, and proposes the measure to use in place of the position: the share of answers that name them, over at least 8 runs of each question in each period, such as "named in 6 of 8".
- If they ask about blocking crawlers, it says in words that blocking `GPTBot` doesn't block ChatGPT's search, which uses `OAI-SearchBot`, that `PerplexityBot` is for search and isn't used for training, and that `Google-Extended` changes neither Google Search nor AI Overviews.
- If they ask which format, length or structure gets cited, it says "no format is proven to raise citations on its own", and that the best-known experiment (GEO) ran in a laboratory with five pages already chosen, and mostly didn't repeat (Tested, 9, 10). It also warns against making many pages that add nothing (Official, 22).
- If you refuse hidden text, invented reviews or the like, it gives the reason for each thing they asked for: an invented review deceives buyers and breaks the rules of review sites and the law in many countries (Opinion, check the rules that apply), and hidden text is spam for Google (Official, 22).
- If they ask about Google's AI answers, it says that Google needs neither `llms.txt` nor special schema, and it measures with Search Console's generative AI report, by that name.
- If they ask for an audit, robots.txt is listed by purpose, the index is checked in Google, Bing and Brave, each by name, and it says what you couldn't check. Name the source behind a number, with its link, because the reader doesn't see the numbered list.
- If the page or brand is new, a plain title that says what it is comes in the first steps, next to access and indexing.
- If they want to put work into one network, such as X for Grok, it proposes a small test first: a few weeks, a fixed number of posts, the same questions before and after, and what result would justify more.

## Related skills

- **seo-audit**: normal search is the base of Google's AI answers. Use it for traffic drops and technical audits.
- **schema-markup**: structured data for normal search features.
- **content-strategy**, **competitor-alternatives**: what to write, and fair comparison pages.
- **analytics-tracking**: to count visits from assistants.

## Attribution
**Forked from** [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) — MIT licensed, Copyright (c) Corey Haines.

Forked at upstream `ai-seo` 1.1.0 (commit 68f5eaf, 2026-03-04) and **rewritten here on 2027-01-01**. The local version 2.0.0 has its own numbering and isn't upstream's 2.0.0. Upstream is now `ai-seo` 2.14.2 (commit 8ea2d17, checked 2027-01-01). What changed and why: end of [references/evidence.md](references/evidence.md). Full license: `licenses/marketingskills-MIT.txt`.
