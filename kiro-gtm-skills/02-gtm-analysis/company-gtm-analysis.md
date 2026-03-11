# Company GTM Analysis (Kiro-Adapted)

> Adapted from [goose-skills/company-current-gtm-analysis](https://github.com/athina-ai/goose-skills)
> **No paid APIs required** — uses Kiro's web_search and web_fetch only.

## What This Does

Deep-research skill that produces a comprehensive analysis of what a target company is currently doing across all go-to-market dimensions. Identifies what's working, what's missing, and where white space exists.

## How to Run

```
Run a GTM analysis for MedhaLink AI. Read context from kiro-gtm-skills/medhalink-context.md and follow kiro-gtm-skills/02-gtm-analysis/company-gtm-analysis.md
```

## Process

### Phase 1: Load Context

Read `kiro-gtm-skills/medhalink-context.md` for company overview, competitors, founders, and current channels.

### Phase 2: Data Collection (Run in Parallel)

#### 2A. Blog & Content Strategy

1. web_fetch the blog page (`/blog`, `/resources`, `/insights`)
2. Catalog content types: product updates, comparison pages, how-tos, case studies, thought leadership, SEO posts
3. Assess: publishing frequency, author diversity, content depth, funnel coverage, downloadable assets
4. web_search: `site:<website> vs OR alternative OR compare` — find comparison content gaps

#### 2B. Founder/Exec LinkedIn Activity

1. web_search: `"<founder name>" LinkedIn <company>` to find profiles
2. web_search: `"<founder name>" site:linkedin.com posts` for recent activity
3. Assess: posting frequency, content types, engagement levels, thought leadership posture

#### 2C. SEO & Web Traffic

1. web_search: `<website> traffic site visitors similarweb`
2. web_fetch SimilarWeb page if available
3. web_search: `site:<website>` to estimate indexed pages
4. Check for programmatic SEO, competitor keyword targeting, paid ads signals

#### 2D. Hiring & Team Signals

1. web_fetch: `<website>/careers` or `/jobs`
2. web_search: `<company> careers open positions` + check Greenhouse, Lever, LinkedIn Jobs
3. Catalog roles by department and interpret signals:
   - Heavy engineering = product-led
   - First sales hires = transitioning from PLG
   - Marketing hires = investing in demand gen
   - Senior/VP hires = moving upmarket

#### 2E. Social Media & Community

For each platform (Twitter/X, Reddit, YouTube, Product Hunt, Slack/Discord):
1. web_search for company presence
2. Rate as: Active / Present but Inactive / Absent

#### 2F. Customer Acquisition & Reviews

1. web_search: `<company> review G2 Capterra`
2. web_fetch review pages — note ratings, review count, common praise/complaints
3. web_fetch: `<website>/customers` or `/case-studies`
4. web_search: `<company> partner program OR integration marketplace`

#### 2G. Podcast & Speaking

1. web_search: `"<founder name>" podcast interview`
2. web_search: `<company> conference talk OR keynote`
3. web_search: `<company> TechCrunch OR Forbes OR news`

### Phase 3: Synthesize & Score

#### GTM Scorecard

| Dimension | Grade (A-F) | Evidence |
|-----------|-------------|----------|
| Product-Led Growth | | |
| SEO / Content Marketing | | |
| Social Proof / Case Studies | | |
| Review Site Presence | | |
| Founder Thought Leadership | | |
| Paid Advertising | | |
| Conference / Events | | |
| Analyst Coverage | | |
| Referral Program | | |
| Partner Programs | | |
| Community Engagement | | |
| Video / YouTube | | |
| Enterprise Sales Motion | | |
| Compliance / Trust | | |
| International Presence | | |

#### White Space Identification

For each dimension graded C or below:
- What specifically is missing
- Why it matters for their stage/market
- Impact level (High/Medium/Low)
- Effort level (Low/Medium/High)

### Phase 4: Save Output

Save to: `outputs/YYYY-MM-DD-gtm-analysis/`
- `gtm-analysis.md` — full report with all sections
- `scorecard.md` — just the scorecard and white space summary

## Report Template

```markdown
# <Company> — Comprehensive GTM Analysis

**Date:** YYYY-MM-DD

## Executive Summary
[3-5 sentences: primary GTM motion, strengths, biggest gaps, #1 finding]

## 1. Blog & Content Strategy
## 2. Founder LinkedIn Activity
## 3. SEO & Web Traffic
## 4. Hiring & Team Signals
## 5. Social Media & Community
## 6. Podcast & Speaking
## 7. Review Sites & Sentiment
## 8. Customer Acquisition Channels
## 9. Competitive Positioning
## 10. White Space Summary

### Critical (High Impact, Act Now)
### Significant (Medium Impact, Plan For)
### Emerging (Time-Sensitive)

## GTM Scorecard
[Table with grades and opportunities]
```

## Tips

- Grade relative to company stage — a seed startup doesn't need analyst coverage
- Founder LinkedIn is usually the #1 finding — almost every company underinvests here
- Flag unknowns as "[NEEDS VERIFICATION]" rather than guessing
