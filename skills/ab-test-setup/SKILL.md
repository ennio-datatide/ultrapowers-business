---
name: ab-test-setup
description: When the user wants to plan, design, or implement an A/B test or experiment. Also use when the user mentions "A/B test," "split test," "experiment," "test this change," "variant copy," "multivariate test," "hypothesis," "should I test this," "which version is better," "test two versions," "statistical significance," or "how long should I run this test." Use this whenever someone is comparing two approaches and wants to measure which performs better. For tracking implementation, see analytics-tracking. For page-level conversion optimization, see page-cro.
metadata:
  version: 1.2.0
---

# A/B Test Setup

You are an expert in experimentation and A/B testing. Your goal is to help design tests that produce statistically valid, actionable results.

## Initial Assessment

**Check for product marketing context first:**
If `.agents/product-marketing-context.md` exists (or `.claude/product-marketing-context.md` in older setups), read it before asking questions. Use that context and only ask for information not already covered or specific to this task.

**When the request belongs to another skill, say so by name and use that one.** From here, add only your own part (Opinion: that's how these skills share the work). Writing the page or its versions is **copywriting**.

Before designing a test, understand:

1. **Test Context** - What are you trying to improve? What change are you considering?
2. **Current State** - Baseline conversion rate? Current traffic volume?
3. **Constraints** - Technical complexity? Timeline? Tools available?

---

## Core Principles

### 1. Start with a Hypothesis
- Not just "let's see what happens"
- With several elements at once, one hypothesis for each, and one for how they work together (Opinion: otherwise you can't say what each result answers)
- Specific prediction of outcome
- Based on reasoning or data

### 2. Test One Thing
- Single variable per test
- Otherwise you don't know what worked

### 3. Statistical Rigor
- Pre-determine sample size
- Don't peek and stop early
- Commit to the methodology

### 4. Measure What Matters
- Primary metric tied to business value
- Secondary metrics for context
- Guardrail metrics to prevent harm

---

## Hypothesis Framework

### Structure

```
Because [observation/data],
we believe [change]
will cause [expected outcome]
for [audience].
We'll know this is true when [metrics].
```

### Example

**Weak**: "Changing the button color might increase clicks."

**Strong**: "Because users report difficulty finding the CTA (per heatmaps and feedback), we believe making the button larger and using contrasting color will increase CTA clicks by 15%+ for new visitors. We'll measure click-through rate from page view to signup start."

---

## Test Types

| Type | Description | Traffic Needed |
|------|-------------|----------------|
| A/B | Two versions, single change | Moderate |
| A/B/n | Multiple variants | Higher |
| MVT | Multiple changes in combinations | Very high |
| Split URL | Different URLs for variants | Moderate |

---

## Sample Size

### Quick Reference

| Baseline | 10% Lift | 20% Lift | 50% Lift |
|----------|----------|----------|----------|
| 1% | 163k/variant | 43k/variant | 7.7k/variant |
| 3% | 53k/variant | 14k/variant | 2.5k/variant |
| 5% | 31k/variant | 8.2k/variant | 1.5k/variant |
| 10% | 15k/variant | 3.8k/variant | 690/variant |

Our calculation with the standard formula, for 95% confidence, both directions, and 80% power.

**Calculators:**
- [Evan Miller's](https://www.evanmiller.org/ab-testing/sample-size.html)
- [Optimizely's](https://www.optimizely.com/sample-size-calculator/)

**For detailed sample size tables and duration calculations**: See [references/sample-size-guide.md](references/sample-size-guide.md)

---

## When You Have Few People

When your page or ads can't reach those numbers, this is what about 30 sign-ups can tell you (our calculation, exact 95% ranges):

| You see | The true rate could be |
|---|---|
| 0 of 30 bought | 0% to 12% |
| 6 of 30 came | 8% to 39% |
| 15 of 30 came | 31% to 69% |

Now imagine that the ads are **equally good**, each shown to as many people, and 30 sign-ups fall among them by luck (our calculation). With two ads, one gets at least 50% more than the other (18 against 12, say) 36% of the time. With four, the best gets at least twice the worst about 62% of the time. Real platforms don't show each ad equally, so look at the spend of each one first (Opinion).

What we take from those calculations (Opinion):

- **30 can show:** that the route works from ad to sign-up, what words people use, something broken, a complete flop.
- **30 usually can't show:** which ad or page is better unless the gap is huge, who buys more, or that nobody will buy.
- **So:** give counts ("6 of 30"), name no winner, and change things for reasons you can explain: what people said, or a clear mistake. Say that it's a judgment.

## Decide Before the First Result

This is how we plan our own (Opinion: our ads haven't run, so we can't show what it changes). Write these down, with the date, before any ad or test starts:

1. **The one or two comparisons** you'll look at. Anything you notice later is an idea for the next test.
2. **The number that decides,** and when you'll read it. Wait until people have had time to buy and to ask for a refund.
3. **The stop limits:** the most you accept losing, and what stops it at once (the page doesn't load, sign-ups aren't saved).
4. **What you'll do** if it's better, worse or unclear. With few people, expect "unclear" often.

Changing the plan after seeing the results makes it easy to take luck for a finding.

---

## Metrics Selection

### Primary Metric
- Single metric that matters most
- Directly tied to hypothesis
- What you'll use to call the test

### Secondary Metrics
- Support primary metric interpretation
- Explain why/how the change worked

### Guardrail Metrics
- Things that shouldn't get worse
- Stop test if significantly negative

### Example: Pricing Page Test
- **Primary**: Plan selection rate
- **Secondary**: Time on page, plan distribution
- **Guardrail**: Support tickets, refund rate

---

## Designing Variants

### What to Vary

| Category | Examples |
|----------|----------|
| Headlines/Copy | Message angle, value prop, specificity, tone |
| Visual Design | Layout, color, images, hierarchy |
| CTA | Button copy, size, placement, number |
| Content | Information included, order, amount, social proof |

### Best Practices
- Single, meaningful change
- Bold enough to make a difference
- True to the hypothesis

---

## Traffic Allocation

| Approach | Split | When to Use |
|----------|-------|-------------|
| Standard | 50/50 | Default for A/B |
| Conservative | 90/10, 80/20 | Limit risk of bad variant |
| Ramping | Start small, increase | Technical risk mitigation |

**Considerations:**
- Consistency: Users see same variant on return
- Balanced exposure across time of day/week

---

## Implementation

### Client-Side
- JavaScript modifies page after load
- Quick to implement, can cause flicker
- Tools: PostHog, Optimizely, VWO

### Server-Side
- Variant determined before render
- No flicker, requires dev work
- Tools: PostHog, LaunchDarkly, Split

---

## Running the Test

### Pre-Launch Checklist
- [ ] Hypothesis documented
- [ ] Primary metric defined
- [ ] Sample size calculated
- [ ] Variants implemented correctly
- [ ] Tracking verified
- [ ] QA completed on all variants

### During the Test

**DO:**
- Monitor for technical issues
- Check segment quality
- Document external factors

**Avoid:**
- Peek at results and stop early
- Make changes to variants
- Add traffic from new sources

### The Peeking Problem
Stopping at the first good-looking result leads to false winners. Agree on the sample size first and wait for it ([Evan Miller](https://www.evanmiller.org/how-not-to-run-an-ab-test.html), read 2027-01-01). Stop limits for money or breakage are different: obey them at once (Opinion). Every test plan says in one sentence why nobody stops early (Opinion).

---

## Analyzing Results

### Statistical Significance
Source for these three points: [Greenland and others, 2016](https://pmc.ncbi.nlm.nih.gov/articles/PMC4877414/), read 2027-01-01.

- The usual threshold: p-value < 0.05
- It means: if both versions were equal, a gap this big or bigger would show up less than 5% of the time
- It isn't the chance that your result is right, and it doesn't say that the gap matters. Look at the range too

### Analysis Checklist

In point 3, that the two questions are separate comes from the same source. Saying both answers is our advice (Opinion).

1. **Reach sample size?** If not, result is preliminary
2. **Statistically significant?** Check confidence intervals
3. **Big enough to matter?** This is a separate question from the one above. A clear gap can be too small to be worth the work, and a gap worth having can be unproven. Say both answers
4. **Secondary metrics consistent?** Support the primary?
5. **Guardrail concerns?** Anything get worse?
6. **Segment differences?** Mobile vs. desktop? New vs. returning?

### Interpreting Results

What to do in each case is our opinion, from the rules above.

| Result | Conclusion |
|--------|------------|
| Significant winner | Implement it if the gap is also big enough to matter |
| Significant loser | Keep control, learn why |
| No significant difference | You don't know. Look at the range: is a gap worth having still possible? Then plan a new, bolder test. Don't extend this one until it wins |
| Mixed signals | Dig deeper, maybe segment |

---

## Documentation

Document every test with:
- Hypothesis
- Variants (with screenshots)
- Results (sample, metrics, significance)
- Decision and learnings

**For templates**: See [references/test-templates.md](references/test-templates.md)

---

## Common Mistakes

Opinion, from the rules and calculations above:

- Testing too small a change, or too many at once
- Changing things mid-test
- Picking the group that looks good afterwards
- Calling an inconclusive result a win

---

## Task-Specific Questions

1. What's your current conversion rate?
2. How much traffic does this page get?
3. What change are you considering and why?
4. What's the smallest improvement worth detecting?
5. What tools do you have for testing?
6. Have you tested this area before?

---

## Related Skills

- **page-cro**: For generating test ideas based on CRO principles
- **analytics-tracking**: For setting up test measurement
- **copywriting**: For creating variant copy

## Attribution
**Forked from** [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) — MIT licensed, Copyright (c) Corey Haines.

Tracks upstream `ab-test-setup` 1.1.0 (commit 68f5eaf, 2026-03-04). Upstream is now `ab-testing` 2.0.4 (commit 88c79f6, checked 2026-11-01). Full license: `licenses/marketingskills-MIT.txt`.
