# Where each assistant looks

Checked 2027-01-01. Levels: Official, Tested, Association, Opinion (see SKILL.md). Sources: [evidence.md](evidence.md), by number.

## By assistant

| Assistant | Where its pages come from | What must be allowed | How a new site gets in |
|---|---|---|---|
| **ChatGPT** | Its own search plus partners; OpenAI names Microsoft (Official, 2). Its results rarely match the top of Google or Bing for the same search (Association, 7) | `OAI-SearchBot` (Official, 1) | Allow the bot, and its published addresses in the firewall. No form to send a site. Be in Google and Bing too: one small test saw a new site appear once Google had it (Association, 19) |
| **Claude** | Anthropic's list of suppliers names Brave for web search, and tests matched Brave's results in 2025 (Association, 5). It also runs its own search crawler (Official, 4) | `Claude-SearchBot`, `Claude-User` (Official, 4) and `BraveSearchBot` (Official, 6) | Look for yourself on search.brave.com and submit the address there |
| **Google AI Overviews and AI Mode** | Google's index (Official, 3) | `Googlebot`, and the site included in Search Console's generative AI setting (Official, 24) | Be indexed and allowed to show a snippet. Nothing else is required |
| **Gemini app** | Google's index, if `Google-Extended` isn't blocked (Official, 23) | `Googlebot` and `Google-Extended` | The same as Google |
| **Grok** | Web and X. xAI's page doesn't say which index or which crawler (Official, 20) | Unknown. Directories list `xAI-SearchBot` and `GrokBot`, not confirmed by xAI | Nothing official. Be in normal search. In June 2026 it cited Reddit, YouTube and Facebook most, and x.com only 1.4% of the top 50's share (Association, 16) |
| **Perplexity** | Its own crawler, and perhaps others: it doesn't say | `PerplexityBot` (Official, 21) | Allow the bot |
| **Copilot** | Bing: its citations are in Bing's own report (Official, 18) | `Bingbot` | Bing Webmaster Tools, sitemap, IndexNow |

## Crawlers, by what they do

| For | Crawlers | If you block it |
|---|---|---|
| Search | `OAI-SearchBot`, `Claude-SearchBot`, `PerplexityBot`, `Googlebot`, `Bingbot`, `BraveSearchBot` | ChatGPT: you aren't shown in search answers, though a plain link may remain (Official, 1, 2). Claude: it may reduce your visibility (Official, 4). Google and Bing: your text can't be read for their answers. **Blocking doesn't remove an address that is already indexed**, for that use `noindex` or their removal tools (Opinion here, check their help first) |
| A user asked for the page | `ChatGPT-User`, `Claude-User`, `Perplexity-User` | `Claude-User` can be blocked in robots.txt, and it may reduce your visibility (Official, 4). For `ChatGPT-User` the file may not apply (Official, 1), and `Perplexity-User` generally ignores it (Official, 21) |
| Training | `GPTBot`, `ClaudeBot`, `CCBot` | It isn't a block on search (Official, 1, 4). Future models may know you less (Opinion) |
| Checking ads | `OAI-AdsBot` | Only matters if you advertise on ChatGPT (Official, 1) |
| A switch, not a crawler | `Google-Extended` | Out of Gemini's training **and** out of the sources of the Gemini app. Google Search and its AI answers don't change (Official, 23) |

- `BraveSearchBot` follows the rules for Googlebot when it has no group of its own. It replaced `Bravebot` on 2026-12-30 (Official, 6).
- A group for one bot replaces the `*` group for it, so repeat the rules you still want (Opinion here, check each crawler's help).
- The simplest file is one `User-agent: *` group that allows everything public. Add others only for a decision that somebody made (Opinion).
- On Cloudflare: since 2026-09-15 there are separate controls for Search, Agent and Training. "Block" on Training also stops crawlers that do both jobs, Googlebot included. "Disallow AI Training" leaves search crawlers alone (Official, 17).

## A test for the firewall

Opinion:

1. Ask for the page with each user agent and compare the status and the size. This finds rules by name.
2. Look in the CDN's bot report or the access log for real visits from the published addresses. Only this proves that they get in.
