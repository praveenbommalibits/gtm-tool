# ICP Persona Builder (Kiro-Adapted)

> Adapted from [goose-skills/icp-persona-builder](https://github.com/athina-ai/goose-skills)
> **No paid APIs required** — uses Kiro's web_search and web_fetch only.

## What This Does

Researches MedhaLink AI's ideal customer profiles and builds 4-6 detailed synthetic buyer personas. These personas become reusable assets for evaluating content, messaging, websites, and campaigns.

## How to Run

Ask Kiro:
```
Build ICP personas for MedhaLink AI. Read the company context from kiro-gtm-skills/medhalink-context.md and follow the process in kiro-gtm-skills/01-icp-research/icp-persona-builder.md
```

## Process

### Phase 1: Company Research

Use web_search and web_fetch to understand who MedhaLink AI serves:

1. Fetch the website — homepage, product/solutions pages, pricing, "who it's for" pages
2. Search for:
   - "[company] customers" / "[company] case studies"
   - "[company] reviews" (G2, Capterra, TrustRadius)
   - "[company] vs" (comparison searches reveal buyer segments)
   - "[company] jobs" (hiring patterns reveal target segments)
3. Extract signals:
   - What problem do they solve?
   - Pricing/packaging (signals ACV and buyer type)
   - Industries/verticals served
   - Company sizes targeted
   - Roles/titles in case studies and testimonials
   - GTM motion (self-serve, sales-led, hybrid)

### Phase 2: Identify 4-6 ICP Segments

Each segment should be meaningfully different. For each, define:

| Attribute | Description |
|-----------|-------------|
| Segment name | Short label (e.g., "Enterprise IT Leader") |
| Role/titles | Typical job titles |
| Company profile | Size, stage, industry, tech stack |
| Core pain point | #1 problem driving them to look for a solution |
| Buying trigger | What event makes them start searching NOW |
| Decision criteria | What matters most when evaluating (ranked) |
| Sophistication | How well they understand the problem space |
| Alternatives | Competitors, DIY, status quo |
| Segment size | Primary, secondary, or emerging |

Diversity rules:
- At least one technical buyer
- At least one business buyer
- At least one skeptical profile
- At least one junior/researcher doing initial evaluation
- Cover different company sizes if applicable

### Phase 3: Build Synthetic Personas

For each segment, create a detailed persona with this structure:

```json
{
  "id": "persona-slug",
  "name": "Full Name",
  "segment": "Segment Name",
  "title": "Job Title",
  "company": {
    "type": "Company description",
    "size": "Employee range",
    "stage": "Funding stage",
    "industry": "Industry"
  },
  "demographics": {
    "experience_years": 0,
    "reports_to": "Title",
    "team_size": 0,
    "budget_authority": "Range"
  },
  "situation": "2-3 sentence narrative of their current situation",
  "pain_points": ["Pain 1", "Pain 2", "Pain 3"],
  "buying_trigger": "What triggered the search",
  "decision_criteria_ranked": ["Criterion 1", "Criterion 2", "Criterion 3"],
  "skepticism_profile": {
    "trust_level": "Low/Medium/High — with explanation",
    "research_style": "How they evaluate",
    "key_objections": ["Objection 1", "Objection 2"]
  },
  "language": {
    "describes_problem_as": "How they talk about the problem",
    "searches_for": ["search term 1", "search term 2"],
    "red_flag_words": ["words that trigger skepticism"],
    "trust_signals": ["what builds confidence"]
  }
}
```

### Phase 4: Save Output

Save to: `outputs/YYYY-MM-DD-icp-personas/`
- `personas.json` — machine-readable, all personas
- `personas.md` — human-readable markdown with prose descriptions
- `segments-summary.md` — quick reference table of all segments

## Output Summary

After building, present:
1. Segment overview table
2. 2-3 sentence summary of each persona
3. Coverage check (technical, business, skeptical, researcher)
4. Recommended next steps (run ICP Website Review, GTM Analysis)
