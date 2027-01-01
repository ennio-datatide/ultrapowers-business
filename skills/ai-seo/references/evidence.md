# Evidence

Checked 2027-01-01. "Read" says how: **page** = the page or paper was opened; **summary** = opened through a tool that summarizes, or only a secondary source. "Sells" = the author sells something related.

## Sources

| # | Level | What it says | Scope and limits | Source, date, read |
|---|---|---|---|---|
| 1 | Official | `OAI-SearchBot` is for ChatGPT search, `GPTBot` for training, `ChatGPT-User` for pages a user asks for (robots.txt may not apply), `OAI-AdsBot` checks ads. Opted-out sites aren't shown in search answers. Changes take about 24 hours | OpenAI can change it at any time | [OpenAI crawlers](https://developers.openai.com/api/docs/bots), summary |
| 2 | Official | ChatGPT search rewrites the question and may use partners (Microsoft is named). Allow the bot and its addresses. Placement isn't guaranteed. Links carry `utm_source=chatgpt.com` | It doesn't say how results are chosen beyond relevance and recency | [ChatGPT search](https://help.openai.com/en/articles/9237897-chatgpt-search), [publishers FAQ](https://help.openai.com/en/articles/12627856) (this one only through search), summary |
| 3 | Official | For AI Overviews and AI Mode a page must be indexed and allowed a snippet. No llms.txt, Markdown versions, special schema, or cutting into pieces. Avoid commodity content. Inauthentic mentions don't help as much as it seems | Google Search only | [Guide](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide), May 2026 and later; [AI features](https://developers.google.com/search/docs/appearance/ai-features), summary |
| 4 | Official | `Claude-SearchBot` indexes for search, `Claude-User` fetches for a user, `ClaudeBot` is for training. Blocking the first two **may reduce** visibility | It doesn't name the index behind search | [Anthropic](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler), summary |
| 5 | Association | Anthropic's supplier list names Brave for web search, still there on 2 July 2026, and since May 2026 a second one. In March 2025 Claude's citations matched Brave's results | Secondary reading of the list; the test is old | [Willison](https://simonwillison.net/2025/Mar/21/anthropic-use-brave/), [Xponent21](https://xponent21.com/insights/claude-web-search-brave-turbopuffer/) (sells), summary |
| 6 | Official | `BraveSearchBot` replaced `Bravebot` on 2026-12-30 and follows Googlebot's rules if it has none. Addresses can be submitted | | [Brave](https://search.brave.com/help/brave-search-crawler), summary |
| 7 | Association | 158,099 answers. **ChatGPT**, home internet market: search explains 32% of the variation between pages of one site, page features 2.8%. Small-vendor market: 30% against 10%, difference not significant. Title match: +26% citations per standard deviation there, +14% in the big one, engines together. FAQ blocks and schema: no gain within a site. 97% of the pages that ChatGPT retrieved weren't in Google's top 50 for the same search, and 99% weren't in Bing's top 30. When a cited page by somebody else names a small vendor, the odds that ChatGPT names it are about 40 times higher | Two US markets, 55 questions in the small one, small models through the API, June to September 2026 | [Chen and Koudas](https://arxiv.org/html/2610.15033v1), Oct 2026, summary |
| 8 | Association | ChatGPT (GPT-5.2 to 5.5): pages found more often, ranked higher or closer to the query are cited more; video and forums less. Google and OpenAI's API together cover about a quarter of the pages cited | 80 queries, English and Chinese, 20 runs each in the main settings | [Jiang et al., WSDM 2027](https://arxiv.org/abs/2610.15382), Dec 2026, page |
| 9 | Tested | Adding quotes, figures and sources raised a page's share of the answer, 41% at most on one measure. Citing sources gave the 5th page +115% and took 30% from the 1st | Five pages already chosen, lab setting, 2023 models. No visits or sales measured | [GEO, KDD 2024](https://arxiv.org/abs/2311.09735), numbers through 10 |
| 10 | Tested | Survey, 2023 to 2026. Relevance to the query is the lever that repeats best. C-SEO Bench: 3 of 54 combinations helped. Rewriting only the body lowered final citations 6% in one large test. Keyword stuffing: nothing or a loss. No technique with a stable effect on being found, visits or sales | Preprint that reviews others | [Survey](https://arxiv.org/html/2607.14035v1), July 2026, summary |
| 11 | Tested | 60,000 answers from ChatGPT, Gemini and Perplexity: the same prompt gives a different first item 32% of the time. Seven or eight runs find a clear leader, and a close one only half the time | Anonymous use, one week of July 2026 | [Busch-Geertsema et al.](https://arxiv.org/abs/2611.30819), Nov 2026, page |
| 12 | Tested | 2,961 answers from ChatGPT, Claude and Google: less than 1 in 100 chance of the same list twice with ChatGPT and Google, slightly more with Claude. How often a brand appears is steadier, more so in narrow categories | Late 2025; one author sells tracking | [SparkToro](https://sparktoro.com/blog/new-research-ais-are-highly-inconsistent-when-recommending-brands-or-products-marketers-should-take-care-when-tracking-ai-visibility/), Jan 2026, summary |
| 13 | Association | 75,000 brands: YouTube mentions 0.74, web mentions 0.66 to 0.71, number of pages 0.19, backlinks very weak | Established brands only. The author says it isn't cause. Sells | [Ahrefs](https://ahrefs.com/blog/ai-brand-visibility-correlations/), Dec 2025, summary |
| 14 | Tested | 1,885 pages that added JSON-LD against 4,000 that didn't: ChatGPT +2.2% and AI Mode +2.4% (both noise), AI Overviews -4.6% | Pages already cited often, 30 days. Says nothing about pages never cited. Sells | [Ahrefs](https://ahrefs.com/blog/schema-ai-citations/), May 2026, summary |
| 15 | Association | 137,210 domains: 97% of llms.txt files got no request in a month. In a separate test, pages listed only there were never visited in three months | Domains of one tool's customers; the test had two sites. Both sell | [Ahrefs](https://ahrefs.com/blog/llmstxt-study/), June 2026; [Reboot](https://www.rebootonline.com/geo/llms-txt-experiment/), 2026, summary |
| 16 | Association | Grok, 1.9 million US questions: Reddit 16.3%, YouTube 15.1%, Facebook 13.9%, x.com 1.4% of the citations of the top 50 sites | One month. Sells | [Ahrefs](https://ahrefs.com/blog/most-cited-domains-grok/), June 2026, summary |
| 17 | Official | Separate controls for Search, Agent and Training. Block also stops crawlers with two jobs, Googlebot included. "Disallow AI Training" blocks training crawlers and lets Googlebot go on for search | Cloudflare only | [Cloudflare](https://blog.cloudflare.com/accountable-mixed-use-ai-crawlers/), 15 Sep 2026, summary |
| 18 | Official | Bing's report counts citations in Copilot and Bing's answers. Microsoft recommends IndexNow to keep pages current | No visits, and not ChatGPT | [Bing](https://blogs.bing.com/webmaster/February-2026/Introducing-AI-Performance-in-Bing-Webmaster-Tools-Public-Preview), Feb 2026, summary |
| 19 | Association | A new site with only IndexNow had nothing in ChatGPT after three days. Within ten days Google had 3 pages, Bing 1 or 2, and ChatGPT showed 3 | One site | [Yesilyurt](https://metehan.ai/blog/what-happens-when-you-launch-a-website-without-google-or-bing-ai-citation-test/), July 2025, summary |
| 20 | Official | xAI's page on web search says nothing about the index, the crawler or robots.txt | The names in use come from directories | [xAI](https://docs.grok.com/docs/guides/tools/search-tools); [directory](https://knownagents.com/agents/xai-searchbot), summary |
| 21 | Official | `PerplexityBot` is for search and not for training. `Perplexity-User` generally ignores robots.txt | | [Perplexity](https://docs.perplexity.ai/guides/bots), summary |
| 22 | Official | Abuse is many pages made **mainly to manipulate rankings and not to help users**. Many useful pages aren't abuse. Trying to manipulate Google's AI answers counts as spam. So does hidden text | Google Search | [Spam policies](https://developers.google.com/search/docs/essentials/spam-policies), summary |
| 23 | Official | `Google-Extended` covers training and the sources of Google products other than Search, such as the Gemini app. It doesn't affect inclusion or ranking in Search | | [Google](https://developers.google.com/crawling/docs/google-extended), [blog](https://developers.google.com/search/blog/2026/10/ai-training-control), Oct 2026, summary |
| 24 | Official | Search Console has a switch to leave AI Overviews and AI Mode, on "included" by default, and reports on AI features with clicks since 1 Dec 2026 | Some parts are still rolling out | [Control](https://support.google.com/webmasters/answer/16908024), [reports](https://developers.google.com/search/blog/2026/12/search-generative-ai-insights), summary |
| 25 | Association | Reddit's share of ChatGPT's citations went from 3.8% to 0.5% between early and mid August 2026. In Google's AI answers it fell much less | One vendor, which doesn't rule out a fault in its own data | [Semrush on Promptwatch](https://www.semrush.com/blog/reddits-citations-in-chatgpt-fall/), Aug 2026, summary |
| 26 | Association | Lists in ChatGPT: 6.0% of citations to 1.0%, and official pages 63% to 74%, Oct 2025 to Aug 2026. Another set: down 30% in one month. In a test of self-promotion, 43% of answers that cited the author's page for an event never named the event | B2B software questions in the first; all three sell. The third is a small test | [Discovered Labs](https://discoveredlabs.com/blog/chatgpt-stopped-citing-listicles), [Seer](https://www.seerinteractive.com/insights/the-listicle-window-is-closing-in-ai-search-30-decline-mom), [Ahrefs](https://ahrefs.com/blog/self-promotional-content-ai-seo-experiment/), 2026, summary |
| 27 | Association | 75% of dated pages that were cited had been updated within a year | Four brands. No test found that changes only the date. Sells | [Seer](https://www.seerinteractive.com/insights/study-content-recencys-impact-on-ai-visibility-in-2026), 2026, summary |
| 28 | Tested | A hidden instruction took the target brand from 54% to 8% with Claude Opus 4.6, from 26% to 8% with Sonnet 4.6, and raised it with GPT-4o-mini | Earphones, in Korean, fixed documents, workshop paper | [Injection Paradox](https://arxiv.org/html/2606.09204v1), June 2026, summary |
| 29 | Association | Share of relevant answers that name the brand: global 73%, mid-size 44%, small 11% | More than 100 brands of one tool's customers, one author. Sells | [Ranqo](https://arxiv.org/abs/2606.20065), 2026, summary |
| 30 | Association | 28% of the mentions of one brand carried a link to it, and 27% in ChatGPT | One brand, 31,000 mentions. Sells | [Ahrefs](https://ahrefs.com/blog/ai-citations-vs-impressions-study/), Nov 2025, summary |
| 31 | Association | YouTube is in 38% of AI Overviews answers, 20% of AI Mode's and 0.8% of Gemini's, and isn't in ChatGPT's first five | US, commercial questions. Sells | [Peec](https://peec.ai/blog/top-domains-cited-by-ai-search-analysis-based-on-30m-sources), Nov 2026, summary |
| 32 | Official | FAQ rich results ended on 2026-05-07 | Google Search | [Google updates](https://developers.google.com/search/updates), summary |

## How to check it again

Every three months, or before a big piece of work:

1. **Crawlers (1, 4, 6, 20, 21, 23).** Open each official page. Look for new names and for changes in what blocking does. Update platforms.md.
2. **Google (3, 22, 24, 32).** Read the guide and the [list of changes](https://developers.google.com/search/updates) since the last date here.
3. **Cloudflare and Bing (17, 18).** Open the settings or the report and see if the names are still the same.
4. **Where the assistants look (2, 5, 8, 16, 19, 25, 26, 31).** Search for the newest study of each one. If a figure has moved by more than half, treat every old share as gone.
5. **Papers (7, 9, 10, 11, 12, 28, 29).** On arXiv, search "generative engine optimization" from the last date here. Look first for experiments on live assistants, and for repeats that failed.
6. **Vendors' studies (13, 14, 15, 27, 30).** Look for somebody independent who repeated them. Until then they stay as they are.
7. Change `evidence-checked` in SKILL.md and the date here only when all of it is done. If you only checked some, write the date in those rows.

A claim with no source that can be opened goes out.

## What changed from the version of March 2026

| Old claim | Now | Why |
|---|---|---|
| `Google-Extended` decides AI Overviews | Out | It doesn't affect Search (23) |
| `GPTBot` powers ChatGPT search, and you can't separate search from training | Out | They are separate crawlers (1). `OAI-SearchBot`, `Claude-SearchBot` and `Claude-User` were missing |
| Schema is "the single biggest lever", 30 to 40% more visibility | Out | No source, and the one controlled study found nothing (14). Google says it isn't needed (3) |
| FAQPage and HowTo schema as a priority | Out | FAQ blocks made no difference within a site (7). Google ended the FAQ result (32) |
| The GEO table of +40%, +37%, +30% as a forecast | Kept as one line with its limits | The pages had already been chosen, and repeats mostly failed (9, 10) |
| Passages of 40 to 60 words are best | Out | No source. Google says no length or cutting is needed (3) |
| Optimized content is cited 3 times more, brands 6.5 times more through others, +132%, +89%, 55% "answer fit" | Out | No source that could be opened |
| Shares by type of content (comparisons 33%) and by site (Wikipedia 7.8%, Reddit 1.8%) | Out | Old, and they moved a lot in 2026 (25, 26) |
| Update every month because fresh content is cited 3.2 times more | Weaker | Association only (27) |
| PDFs, publishing speed, pages under 2 seconds, GitHub and LinkedIn "boosts" | Out | No source |
| Check each question once a month | At least 8 runs, never positions | 11, 12 |
| Lists and comparisons as the formats that win | Comparisons for the reader, lists with yourself first out | 26 |
| Voice search, and recipes by industry | Out | No evidence, and not about assistants |
| A tools registry | Out | The link went to a file that isn't in this plugin |
| Nothing on Grok, firewalls, new brands or deception | Added | 16, 17, 20, 22, 28, 29 |
