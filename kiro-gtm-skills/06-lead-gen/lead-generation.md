# Lead Generation & Intent Signals (Kiro-Adapted)

> Adapted from [goose-skills/company-contact-finder](https://github.com/athina-ai/goose-skills) and [job-posting-intent](https://github.com/athina-ai/goose-skills)
> **Kiro-only mode:** Free web research for intent signals.
> **Enhanced:** Crustdata API for contact data, Apify for LinkedIn scraping.

## What This Does

Two capabilities:
1. **Job Posting Intent** — Detect companies showing buying signals through their hiring patterns
2. **Contact Finder** — Find decision-makers at target accounts

## How to Run

### Job Intent Signals
```
Find companies showing buying intent for MedhaLink AI's product. Follow kiro-gtm-skills/06-lead-gen/lead-generation.md
```

### Contact Finding
```
Find decision-makers at [Company Name] for MedhaLink AI. Follow kiro-gtm-skills/06-lead-gen/lead-generation.md
```

---

## Skill 1: Job Posting Intent Detection

### What It Does
Searches job postings to find companies hiring for roles that signal they need MedhaLink AI's product.

### Process

1. Define intent keywords based on MedhaLink AI's product:
   - What job titles suggest a company needs your product?
   - What skills/tools in job descriptions signal buying intent?
   - What team-building patterns indicate readiness?

2. web_search for job postings:
   - `"<intent keyword>" hiring OR "job posting" site:linkedin.com`
   - `"<intent keyword>" careers site:greenhouse.io OR site:lever.co`
   - `"<role title>" "looking for" <relevant technology>`

3. For each company found:
   - Company name, size, industry
   - Job title and key requirements
   - Why this signals intent for MedhaLink AI
   - Urgency level (High/Medium/Low)

### Output

Save to: `outputs/YYYY-MM-DD-lead-gen/job-intent-signals.md`

```markdown
# Job Intent Signals — YYYY-MM-DD

## High Intent Companies
| Company | Role Hiring | Signal | Industry | Size | Urgency |
|---------|------------|--------|----------|------|---------|

## Medium Intent
| Company | Role Hiring | Signal | Industry | Size | Urgency |

## Recommended Outreach Priority
1. [Company] — [Why they're the best target right now]
```

---

## Skill 2: Company Contact Finder

### Kiro-Only Mode (Free)

1. web_search: `<company> <target role> site:linkedin.com`
2. web_search: `<company> "<title>" email`
3. web_fetch company's about/team page
4. web_search: `<company> <person name>` for additional context

### Enhanced Mode (with Crustdata API)

If `CRUSTDATA_API_KEY` is set:
```bash
python3 goose-skills/skills/capabilities/company-contact-finder/scripts/find_contacts.py \
  --company "<company name>" \
  --titles "VP Engineering,CTO,Head of Product" \
  --output json
```

### Output

Save to: `outputs/YYYY-MM-DD-lead-gen/contacts-<company>.md`

```markdown
# Decision Makers at [Company]

| Name | Title | LinkedIn | Notes |
|------|-------|----------|-------|

## Recommended Approach
[How to reach these people based on their profiles]
```
