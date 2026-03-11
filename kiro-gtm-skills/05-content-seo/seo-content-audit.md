# SEO Content Audit (Kiro-Adapted)

> Adapted from [goose-skills/seo-content-audit](https://github.com/athina-ai/goose-skills)
> **Kiro-only mode:** Free web research. **Enhanced:** Add Semrush/Ahrefs for deeper metrics.

## What This Does

Full SEO audit: content inventory + traffic metrics + keyword gaps + content recommendations. Identifies what content exists, what's performing, and what's missing.

## How to Run

```
Run an SEO content audit for MedhaLink AI. Follow kiro-gtm-skills/05-content-seo/seo-content-audit.md
```

## Process

### Phase 1: Content Inventory

1. web_fetch `<website>/blog` — catalog all posts (title, date, URL, category)
2. web_search: `site:<domain>` — estimate total indexed pages
3. web_fetch `<website>/sitemap.xml` — get full URL list if available
4. Categorize content:
   - Product updates / changelogs
   - How-to guides / tutorials
   - Case studies / customer stories
   - Comparison / "vs" pages
   - Thought leadership
   - SEO list posts ("Best X tools for Y")

### Phase 2: SEO Metrics (Free Methods)

1. web_search: `<domain> traffic similarweb` — estimate monthly visits
2. web_search: `site:<domain>` — count indexed pages
3. web_search: `<domain> backlinks` — estimate backlink profile
4. Check for:
   - Meta titles/descriptions on key pages (web_fetch and inspect)
   - Header tag structure (H1, H2 hierarchy)
   - Internal linking patterns
   - Page load indicators (heavy JS, images)

### Phase 3: Keyword Gap Analysis

1. web_search for category keywords: `<industry> tools`, `<problem> solution`, `best <category>`
2. Check if MedhaLink AI ranks for these (web_search and look for domain in results)
3. web_search: `site:<competitor-domain> blog` — what topics do competitors cover that MedhaLink doesn't?
4. Identify:
   - Keywords MedhaLink should target but doesn't
   - Competitor content MedhaLink should create alternatives for
   - Long-tail opportunities

### Phase 4: Content Gap Recommendations

For each gap, provide:
- Suggested title
- Target keyword
- Content type (blog, landing page, comparison)
- Priority (High/Medium/Low)
- Estimated effort

### Phase 5: Save Output

Save to: `outputs/YYYY-MM-DD-seo-audit/`
- `content-inventory.md` — full catalog of existing content
- `seo-audit.md` — metrics, gaps, and recommendations
- `content-calendar.md` — prioritized list of content to create

## Content Asset Creator

For creating branded HTML content (reports, one-pagers, landing pages), ask Kiro:

```
Create a branded HTML report about [topic] for MedhaLink AI. Use the brand voice from outputs/YYYY-MM-DD-brand-voice/ and follow kiro-gtm-skills/05-content-seo/seo-content-audit.md
```

This generates standalone HTML files with inline CSS, ready to share or host.
