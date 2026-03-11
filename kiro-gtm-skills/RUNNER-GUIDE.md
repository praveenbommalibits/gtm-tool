# MedhaLink AI — B2B GTM Skill Runner Guide

## Recommended Execution Order

Run these skills in sequence for a complete B2B GTM strategy:

### Step 1: Foundation (Do First)
```
1. Edit kiro-gtm-skills/medhalink-context.md with your company details
2. Run ICP Persona Builder → builds your buyer personas
3. Run Company GTM Analysis → audits your current GTM
```

### Step 2: Intelligence (Do Second)
```
4. Run Competitor Intelligence → profiles your competitors
5. Run Industry Scanner → captures market signals
```

### Step 3: Brand & Content (Do Third)
```
6. Run Brand Voice Extractor → codifies your writing style
7. Run Visual Brand Extractor → documents your visual identity
8. Run SEO Content Audit → finds content gaps
```

### Step 4: Activation (Do Fourth)
```
9. Run ICP Website Review → scores your site through buyer eyes
10. Run Lead Generation → finds companies showing buying intent
```

---

## Quick Reference: How to Run Each Skill

| # | Skill | Kiro Command |
|---|-------|-------------|
| 1 | ICP Personas | `Build ICP personas for MedhaLink AI. Read kiro-gtm-skills/medhalink-context.md and follow kiro-gtm-skills/01-icp-research/icp-persona-builder.md` |
| 2 | GTM Analysis | `Run GTM analysis for MedhaLink AI. Read kiro-gtm-skills/medhalink-context.md and follow kiro-gtm-skills/02-gtm-analysis/company-gtm-analysis.md` |
| 3 | Competitor Intel | `Research competitor [NAME] for MedhaLink AI. Follow kiro-gtm-skills/03-competitor-intel/competitor-intel.md` |
| 4 | Brand Voice | `Extract brand voice for MedhaLink AI. Follow kiro-gtm-skills/04-brand-positioning/brand-voice-extractor.md` |
| 5 | Visual Brand | `Extract visual brand for MedhaLink AI. Follow kiro-gtm-skills/04-brand-positioning/visual-brand-extractor.md` |
| 6 | SEO Audit | `Run SEO content audit for MedhaLink AI. Follow kiro-gtm-skills/05-content-seo/seo-content-audit.md` |
| 7 | Lead Gen | `Find companies showing buying intent for MedhaLink AI. Follow kiro-gtm-skills/06-lead-gen/lead-generation.md` |
| 8 | Industry Scan | `Run daily industry scan for MedhaLink AI. Follow kiro-gtm-skills/07-industry-monitor/industry-scanner.md` |
| 9 | Website Review | `Review MedhaLink AI website through ICP eyes. Follow kiro-gtm-skills/01-icp-research/icp-website-review.md` |

---

## API Keys (Optional Enhancements)

Set these environment variables to unlock enhanced capabilities:

```bash
# Apify — unlocks Reddit, Twitter, LinkedIn, review scraping
export APIFY_API_TOKEN="your-token-here"

# Crustdata — unlocks LinkedIn contact finding
export CRUSTDATA_API_KEY="your-key-here"

# Semrush — unlocks deep SEO metrics
export SEMRUSH_API_KEY="your-key-here"
```

Without these, all skills still work using Kiro's built-in web_search and web_fetch.

---

## Output Structure

All outputs go to `outputs/` organized by date:

```
outputs/
├── 2026-03-10-icp-personas/
│   ├── personas.json
│   ├── personas.md
│   └── segments-summary.md
├── 2026-03-10-gtm-analysis/
│   ├── gtm-analysis.md
│   └── scorecard.md
├── 2026-03-10-competitor-intel/
│   ├── competitor-1-profile.md
│   └── monitoring-report.md
├── 2026-03-10-brand-voice/
│   └── brand-voice-profile.md
├── 2026-03-10-visual-brand/
│   └── visual-brand-guide.md
├── 2026-03-10-seo-audit/
│   ├── content-inventory.md
│   ├── seo-audit.md
│   └── content-calendar.md
├── 2026-03-10-lead-gen/
│   ├── job-intent-signals.md
│   └── contacts-<company>.md
├── 2026-03-10-industry-scan/
│   └── intelligence-briefing.md
└── 2026-03-10-website-review/
    ├── scorecard.md
    ├── focus-group.md
    └── recommendations.md
```
