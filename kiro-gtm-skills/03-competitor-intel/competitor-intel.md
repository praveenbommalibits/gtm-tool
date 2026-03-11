# Competitor Intelligence (Kiro-Adapted)

> Adapted from [goose-skills/competitor-intel](https://github.com/athina-ai/goose-skills)
> **Kiro-only mode:** Uses web_search and web_fetch (no paid APIs).
> **Enhanced mode:** Add Apify API token for Reddit/Twitter scraping.

## What This Does

Tracks competitors across multiple sources — web, social media, reviews, hiring, and content. Produces competitor profiles and ongoing monitoring reports.

## How to Run

### One-Time Deep Research
```
Research competitor [Company Name] for MedhaLink AI. Follow kiro-gtm-skills/03-competitor-intel/competitor-intel.md
```

### Monitoring Run
```
Run a competitor monitoring scan for MedhaLink AI's competitors. Follow kiro-gtm-skills/03-competitor-intel/competitor-intel.md
```

## Process

### Mode 1: Deep Competitor Profile (One-Time)

For each competitor, research and document:

#### Company Overview
- web_fetch their website (homepage, product, pricing, about)
- web_search: `<competitor> funding OR raised OR valuation`
- web_search: `<competitor> team size OR employees linkedin`

#### Product & Positioning
- What do they sell? Key features, pricing model
- How do they position? Tagline, value props, differentiators
- web_search: `<competitor> vs` — who do THEY compare against?

#### GTM Channels
- web_search: `site:<competitor-domain> blog` — content strategy
- web_search: `"<founder>" site:linkedin.com` — founder activity
- web_search: `<competitor> podcast OR conference OR speaking`
- web_search: `<competitor> site:reddit.com` — community mentions
- web_search: `<competitor> review G2 OR Capterra`

#### Customer Sentiment
- web_search: `<competitor> review` — what do customers love/hate?
- web_search: `<competitor> complaints OR problems OR issues`
- web_fetch G2/Capterra pages if available

#### Strengths & Weaknesses
- What are they doing well?
- Where are they vulnerable?
- What can MedhaLink AI exploit?

### Mode 2: Monitoring Scan (Recurring)

Quick scan for recent changes:

1. web_search: `<competitor> news this week`
2. web_search: `<competitor> launch OR announce OR release`
3. web_search: `<competitor> hiring OR layoffs`
4. web_search: `<competitor> site:reddit.com` (recent mentions)
5. web_search: `<competitor> site:twitter.com OR site:x.com` (recent mentions)
6. web_fetch their blog for new posts since last scan

### Enhanced Mode (with Apify)

If `APIFY_API_TOKEN` is set, run the Python scripts from the cloned repo:

```bash
# Reddit monitoring
python3 goose-skills/skills/capabilities/reddit-scraper/scripts/search_reddit.py \
  --subreddit "relevant,subreddits" \
  --keywords "<competitor name>" \
  --days 7 --sort hot --output json

# Twitter monitoring
python3 goose-skills/skills/capabilities/twitter-scraper/scripts/search_twitter.py \
  --query "<competitor name>" \
  --since YYYY-MM-DD --until YYYY-MM-DD \
  --max-tweets 30 --output json
```

## Output

Save to: `outputs/YYYY-MM-DD-competitor-intel/`

### Competitor Profile Template

```markdown
# Competitor Profile: [Name]

**Last Updated:** YYYY-MM-DD
**Website:** [URL]
**Category:** [Direct / Indirect / Adjacent]

## Overview
[What they do, founding, funding, team size]

## Product & Pricing
[Key features, pricing model, tiers]

## Positioning
[Tagline, value props, who they target]

## GTM Channels
| Channel | Activity Level | Notes |
|---------|---------------|-------|
| Blog/Content | | |
| Founder LinkedIn | | |
| Paid Ads | | |
| SEO | | |
| Events | | |
| Community | | |

## Customer Sentiment
**What customers love:** [list]
**What customers complain about:** [list]
**G2/Capterra rating:** [if available]

## Strengths
1. [Strength]

## Vulnerabilities
1. [Weakness MedhaLink can exploit]

## Key Takeaways for MedhaLink AI
[What should we do differently based on this intel?]
```

### Monitoring Report Template

```markdown
# Competitor Monitor — Week of YYYY-MM-DD

## Alerts (Action Required)
- [Any significant competitor moves]

## News & Announcements
| Competitor | Update | Source | Impact |
|-----------|--------|--------|--------|

## Content Published
| Competitor | Title | Type | URL |

## Hiring Changes
| Competitor | Roles | Signal |

## Community Mentions
[Notable Reddit/Twitter/forum discussions]

## Recommended Actions for MedhaLink AI
1. [Action based on intel]
```
