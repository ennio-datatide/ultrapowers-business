<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/logo-dark.png">
    <img src=".github/assets/logo.png" alt="Ultrapowers Business" width="140" />
  </picture>
</p>

<h1 align="center">Ultrapowers Business</h1>

<p align="center">
  <strong>Business skills for your AI agent.</strong><br/>
  Marketing, sales, pricing, finance and compliance.<br/>
  Companion plugin to <a href="https://github.com/ennio-datatide/ultrapowers">Ultrapowers</a>.
</p>

<p align="center">
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/github/license/ennio-datatide/ultrapowers-business?color=6d28d9&style=flat-square"></a>
  <a href="https://github.com/ennio-datatide/ultrapowers-business/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/ennio-datatide/ultrapowers-business?color=6d28d9&style=flat-square"></a>
  <a href="https://github.com/ennio-datatide/ultrapowers-business/pulls"><img alt="PRs Welcome" src="https://img.shields.io/badge/PRs-welcome-6d28d9?style=flat-square"></a>
  <a href="https://docs.claude.com/en/docs/claude-code"><img alt="Claude Code" src="https://img.shields.io/badge/Claude%20Code-plugin-6d28d9?style=flat-square"></a>
</p>

<p align="center">
  <a href="https://datatide.io/ultrapowers"><strong>Documentation</strong></a> ·
  <a href="https://github.com/ennio-datatide/ultrapowers-business"><strong>GitHub</strong></a> ·
  <a href="https://github.com/ennio-datatide/ultrapowers-business/issues"><strong>Issues</strong></a>
</p>

---

## How It Works

Your agent opens a skill when the work calls for it: a landing page, a cold email, a price, a pitch deck. There is no command to remember. The plugin works alone, or next to [Ultrapowers](https://github.com/ennio-datatide/ultrapowers), which uses these skills in its plans.

### Example

> "Create a landing page for our launch."

The agent writes the text with `copywriting`, arranges the page with `page-cro`, adds the data search engines read with `schema-markup`, and sets up the measuring with `analytics-tracking`.

## Installation

### Claude Code (via Ultrapowers Marketplace)

Add the marketplace once:

```bash
/plugin marketplace add ennio-datatide/ultrapowers
```

Then install:

```bash
/plugin install ultrapowers-business@ultrapowers
```

### From Source

```bash
git clone https://github.com/ennio-datatide/ultrapowers-business.git
claude --plugin-dir ./ultrapowers-business
```

### Verify Installation

Start a new session and ask for something like "write me a cold email sequence" or "audit this page for SEO". The agent should open the matching skill.

## What's Inside

### Marketing and Growth

| Skill | What it covers |
|-------|---------------|
| `seo-audit` | Site-wide SEO analysis, technical issues, content gaps |
| `ai-seo` | Getting found, cited and recommended by ChatGPT, Claude, Gemini, Google's AI answers and Grok, with the evidence for each step |
| `programmatic-seo` | Template-driven pages at scale, dynamic content generation |
| `site-architecture` | Information architecture, URL structure, internal linking |
| `schema-markup` | Structured data, rich snippets, JSON-LD implementation |
| `content-strategy` | Editorial planning, content pillars, distribution channels |
| `social-content` | Platform-native content, engagement patterns, scheduling |
| `copywriting` | Headlines, CTAs, AIDA framework, tone of voice, conversion copy |
| `copy-editing` | Style consistency, clarity, grammar, brand voice alignment |
| `voice-and-memory` | Your voice and your business memory, built from your ChatGPT history, your corrections and what you published, so every text sounds like you |
| `marketing-ideas` | Campaign ideation, channel strategy, creative briefs |
| `marketing-psychology` | Behavioral triggers, persuasion patterns, cognitive biases |
| `paid-ads` | PPC campaigns, ad copy, targeting, budget allocation |
| `ad-creative` | Visual and copy direction for ad campaigns |

### Brand

| Skill | What it covers |
|-------|---------------|
| `brand-identity` | Logo system, color, typography, imagery, iconography and motion |
| `logo-design` | Logo variants, typography, small-size tests and delivery files |

### Conversion and Growth

| Skill | What it covers |
|-------|---------------|
| `page-cro` | Landing page optimization, A/B test hypotheses, layout |
| `form-cro` | Form design, field optimization, friction reduction |
| `signup-flow-cro` | Registration flow optimization, progressive profiling |
| `onboarding-cro` | User activation, first-run experience, time-to-value |
| `popup-cro` | Exit intent, scroll triggers, timing, frequency capping |
| `paywall-upgrade-cro` | Free-to-paid conversion, plan comparison, upgrade triggers |
| `ab-test-setup` | Experiment design, statistical significance, test duration |
| `analytics-tracking` | Event tracking, your own record of sign-ups and sales, programs that open ad links, "don't track" signals |

### Outbound and Sales

| Skill | What it covers |
|-------|---------------|
| `cold-email` | Outbound sequences, personalization, deliverability |
| `email-sequence` | Drip campaigns, nurture flows, lifecycle messaging |
| `lead-magnets` | Gated content strategy, value exchange, capture forms |
| `free-tool-strategy` | Free tool as acquisition channel, viral loops |
| `referral-program` | Referral mechanics, incentives, tracking |
| `launch-strategy` | Go-to-market planning, launch sequences, PR |
| `competitor-alternatives` | Competitive positioning, comparison pages, switching guides |
| `sales-enablement` | Sales collateral, battle cards, objection handling |
| `product-marketing-context` | Positioning, messaging, value propositions |

### Finance and Business

| Skill | What it covers |
|-------|---------------|
| `financial-modeling` | Revenue projections, unit economics, burn rate, runway |
| `pitch-deck` | Slide structure, storytelling, metrics, investor Q&A prep |
| `pricing-strategy` | Pricing models, willingness-to-pay, packaging |
| `churn-prevention` | Retention analysis, intervention triggers, win-back |
| `revops` | Revenue operations, pipeline metrics, forecasting |

### Compliance and Legal

| Skill | What it covers |
|-------|---------------|
| `gdpr-compliance` | Data subject rights, consent, DPO, DPIA, breach notification |
| `soc2-compliance` | Trust service criteria, Type I vs Type II, evidence collection |
| `na-launch-compliance` | US and Canada launch lint: FTC, CASL, CAN-SPAM, pricing, urgency, Meta and TikTok rules |

### Course Launch

| Skill | What it covers |
|-------|---------------|
| `cohort-launch-sequence` | Waitlist warm-up, three-touch open cart, deliverability guardrails |
| `workshop-funnel` | Post, comment keyword, DM, registration page, reminders, replay, offer |
| `andromeda-concept-matrix` | 6 to 10 distinct Meta concepts, near-duplicate check, test plan |
| `proof-and-voice-guard` | AI tells, banned phrasing, a source for every claim |
| `build-in-public-clips` | One session recording into a tutorial, Shorts and a carousel |
| `pricing-display-na` | USD and CAD display, tax wording, payment plan disclosure |

### Content and Communication

| Skill | What it covers |
|-------|---------------|
| `technical-writing` | API docs, READMEs, changelogs, architecture decision records |

## Companion Plugins

- **[ultrapowers](https://github.com/ennio-datatide/ultrapowers)**: takes an idea from the first questions to finished, reviewed work
- **[ultrapowers-dev](https://github.com/ennio-datatide/ultrapowers-dev)**: programming languages, frameworks, architecture and AI agents

## Updating

```bash
/plugin update ultrapowers-business
```

## Contributing

Skills live directly in this repository. To contribute:

1. Fork the repository
2. Create a branch for your skill
3. Submit a PR

## Credits and License

Made by [Ennio Maldonado](https://www.enniomaldonado.com) at [DataTide](https://datatide.io), under the [MIT License](LICENSE). Most of the marketing and sales skills are forks of [Corey Haines's marketing skills](https://github.com/coreyhaines31/marketingskills) (MIT). `brand-identity` and `logo-design` are forks of [RampStack's skills](https://github.com/rampstackco/claude-skills) (MIT). [licenses/SOURCES.md](licenses/SOURCES.md) says which skill comes from where, and the original licenses are in [licenses/](licenses/).
