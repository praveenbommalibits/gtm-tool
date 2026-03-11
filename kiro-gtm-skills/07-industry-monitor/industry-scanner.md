# Industry Scanner (Kiro-Adapted)

> Adapted from [goose-skills/industry-scanner](https://github.com/athina-ai/goose-skills)
> **Kiro-only mode:** Free web research. **Enhanced:** Apify for Reddit/Twitter scraping.

## What This Does

Daily/weekly intelligence scanner that finds industry-relevant events, trends, competitor moves, and signals. Produces a briefing with strategic GTM opportunities.

## How to Run

### Daily Scan
```
Run a daily industry scan for MedhaLink AI. Follow kiro-gtm-skills/07-industry-monitor/industry-scanner.md
```

### Weekly Deep Scan
```
Run a weekly industry scan for MedhaLink AI with 7-day lookback. Follow kiro-gtm-skills/07-industry-monitor/industry-scanner.md
```

## Configuration

Edit the keywords below to match MedhaLink AI's industry:

```json
{
  "industry_keywords": ["AI tools", "B2B SaaS", "your-specific-keywords"],
  "competitor_names": ["Competitor1", "Competitor2"],
  "subreddits": ["relevant_subreddit1", "relevant_subreddit2"],
  "blog_urls": ["https://competitor1.com/blog", "https://industry-pub.com"],
  "twitter_queries": ["your industry keyword", "competitor mention"],
  "web_search_queries": [
    "your industry news this week",
    "your category new tool launch",
    "your industry regulation change"
  ]
}
```

## Process

### Phase 1: Data Collection (Run in Parallel)

#### Web Search (always available)
Run 5-8 searches:
- `"<industry keyword> news this week"`
- `"<competitor> launch OR announce OR release"`
- `"<competitor> shutdown OR acquired"`
- `"<industry> conference speaker applications"`
- `"<industry> new regulation OR policy change"`
- `"<competitor> layoffs OR pivot OR rebrand"`
- `"<industry> funding round this week"`

#### Industry Blogs
- web_fetch each configured blog URL
- Look for posts published in the lookback period

#### Reddit (Kiro-only mode)
- web_search: `<keyword> site:reddit.com` for each keyword
- Look for recent discussions, complaints, recommendations

#### Twitter/X (Kiro-only mode)
- web_search: `<keyword> site:twitter.com OR site:x.com`
- Look for announcements, discussions, viral threads

#### Product Hunt
- web_search: `<industry keyword> site:producthunt.com` for new launches

#### Hacker News
- web_search: `<keyword> site:news.ycombinator.com`
- web_fetch: `https://hn.algolia.com/api/v1/search?query=<keyword>&tags=story&numericFilters=created_at_i>TIMESTAMP`

### Enhanced Mode (with Apify)

```bash
# Reddit
python3 goose-skills/skills/capabilities/reddit-scraper/scripts/search_reddit.py \
  --subreddit "<subreddits>" --keywords "<keywords>" --days 7 --output json

# Twitter
python3 goose-skills/skills/capabilities/twitter-scraper/scripts/search_twitter.py \
  --query "<query>" --since YYYY-MM-DD --until YYYY-MM-DD --max-tweets 30 --output json

# Product Hunt
python3 goose-skills/skills/capabilities/product-hunt-scraper/scripts/scrape_producthunt.py \
  --days 7 --output json

# Hacker News
python3 goose-skills/skills/capabilities/hacker-news-scraper/scripts/search_hn.py \
  --query "<keyword>" --days 7 --output json
```

### Phase 2: Analyze & Prioritize

For each signal found, classify:

| Priority | Criteria |
|----------|----------|
| 🔴 Urgent | Competitor launch, market shift, regulation change |
| 🟡 Important | New funding, hiring changes, content trends |
| 🟢 Monitor | Community discussions, minor updates |

### Phase 3: Generate GTM Opportunities

For each significant signal, suggest:
- What MedhaLink AI should do in response
- Timeline (immediate / this week / this month)
- Channel (content, outreach, product, positioning)

### Phase 4: Save Output

Save to: `outputs/YYYY-MM-DD-industry-scan/`

```markdown
# Industry Intelligence Briefing — YYYY-MM-DD

## 🔴 Urgent Signals
[Signals requiring immediate action]

## 🟡 Important Developments
[Signals to plan around this week]

## 🟢 Monitoring
[Trends and discussions to watch]

## Competitor Activity
| Competitor | Activity | Source | Impact |
|-----------|----------|--------|--------|

## Industry Trends
[Emerging themes from community discussions]

## New Launches & Products
[Product Hunt, announcements, launches]

## GTM Opportunities
| Opportunity | Action | Channel | Timeline |
|------------|--------|---------|----------|

## Recommended Actions for MedhaLink AI
1. [Highest priority action]
2. [Second priority]
3. [Third priority]
```
