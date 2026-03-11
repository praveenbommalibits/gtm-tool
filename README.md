# 🚀 B2B GTM Toolkit — Kiro-Powered

**Run a complete B2B Go-To-Market research stack using [Kiro CLI](https://kiro.dev) — no paid APIs required.**

Adapted from [goose-skills](https://github.com/athina-ai/goose-skills) (by Athina AI) for use with Kiro CLI. Each skill is a structured markdown prompt that Kiro executes using its built-in `web_search`, `web_fetch`, and `bash` tools.

> 💡 **What this means:** You paste a command into Kiro, and it runs a full GTM research workflow — building buyer personas, auditing your website, profiling competitors, finding leads — and saves structured output to files. No coding required.

---

## What's Inside

| # | Skill | What It Does | Paid APIs? |
|---|-------|-------------|-----------|
| 01 | **ICP Persona Builder** | Builds 4-6 detailed buyer personas with demographics, pain points, objections, and language patterns | No |
| 01 | **ICP Website Review** | Scores your website through each persona's eyes (10 dimensions, 1-10 scale) | No |
| 02 | **Company GTM Analysis** | Audits your current GTM across 15 dimensions with A-F grades and white space map | No |
| 03 | **Competitor Intelligence** | Deep competitor profiles + recurring monitoring reports | Optional (Apify) |
| 04 | **Brand Voice Extractor** | Analyzes your content to codify writing style and tone guidelines | No |
| 04 | **Visual Brand Extractor** | Extracts colors, fonts, layout patterns from your website | No |
| 05 | **SEO Content Audit** | Content inventory + keyword gaps + content calendar recommendations | Optional (Semrush) |
| 06 | **Lead Generation** | Finds companies showing buying intent through hiring signals and market moves | Optional (Crustdata) |
| 07 | **Industry Scanner** | Daily/weekly intelligence briefing with prioritized signals and GTM opportunities | Optional (Apify) |

**9 skills. All work with just Kiro — no subscriptions, no API keys, no setup.**

---

## Quick Start

### 1. Clone this repo
```bash
git clone https://github.com/MedhaLink/gtm-tool.git
cd gtm-tool
```

### 2. Clone the original goose-skills (for optional Python scripts)
```bash
git clone https://github.com/athina-ai/goose-skills.git
```

### 3. Edit your company context
```bash
# Open and fill in your company details
# This is the foundation every skill reads from
nano kiro-gtm-skills/medhalink-context.md
```

> **Rename `medhalink-context.md` to `your-company-context.md`** and update the file references in each skill if you're using this for your own company.

### 4. Run any skill in Kiro CLI
```bash
kiro-cli chat
```

Then paste:
```
Build ICP personas for [Your Company]. Read kiro-gtm-skills/medhalink-context.md and follow kiro-gtm-skills/01-icp-research/icp-persona-builder.md
```

---

## How to Run Each Skill

| Skill | Kiro Command |
|-------|-------------|
| ICP Personas | `Build ICP personas for [Company]. Read kiro-gtm-skills/medhalink-context.md and follow kiro-gtm-skills/01-icp-research/icp-persona-builder.md` |
| Website Review | `Review [Company] website through ICP eyes. Use personas from outputs/YYYY-MM-DD-icp-personas/personas.json and follow kiro-gtm-skills/01-icp-research/icp-website-review.md` |
| GTM Analysis | `Run GTM analysis for [Company]. Read kiro-gtm-skills/medhalink-context.md and follow kiro-gtm-skills/02-gtm-analysis/company-gtm-analysis.md` |
| Competitor Intel | `Research competitor [Name] for [Company]. Follow kiro-gtm-skills/03-competitor-intel/competitor-intel.md` |
| Brand Voice | `Extract brand voice for [Company]. Follow kiro-gtm-skills/04-brand-positioning/brand-voice-extractor.md` |
| Visual Brand | `Extract visual brand for [Company]. Follow kiro-gtm-skills/04-brand-positioning/visual-brand-extractor.md` |
| SEO Audit | `Run SEO content audit for [Company]. Follow kiro-gtm-skills/05-content-seo/seo-content-audit.md` |
| Lead Gen | `Find companies showing buying intent for [Company]. Follow kiro-gtm-skills/06-lead-gen/lead-generation.md` |
| Industry Scan | `Run daily industry scan for [Company]. Follow kiro-gtm-skills/07-industry-monitor/industry-scanner.md` |

---

## Recommended Execution Order

```
Step 1: Fill in your company context file
Step 2: ICP Persona Builder → Know your buyers
Step 3: Company GTM Analysis → Know your current state
Step 4: ICP Website Review → Score your site through buyer eyes
Step 5: Competitor Intelligence → Know your competition
Step 6: Lead Generation → Find companies ready to buy
Step 7: SEO Content Audit → Find content gaps
Step 8: Brand Voice Extractor → Codify your writing style
Step 9: Industry Scanner → Set up ongoing monitoring
```

---

## Sample Output

Here's what the ICP Website Review produces — a 10-dimension scorecard for each buyer persona:

```
| Dimension          | Score | Notes                                          |
|--------------------|-------|------------------------------------------------|
| First Impression   | 8/10  | Headline speaks directly to data sovereignty   |
| Problem Recognition| 7/10  | Shadow AI concern addressed, but no banking... |
| Solution Clarity   | 8/10  | Three-layer architecture well explained        |
| Trust Signals      | 4/10  | ❌ No SOC2 badge, no compliance docs           |
| Social Proof       | 2/10  | ❌ Zero customer logos or case studies          |
| ...                |       |                                                |
```

Plus a **Focus Group Simulation** where each persona narrates their experience:

> *"I landed on the homepage and my first thought was: Finally, someone who gets it. The headline — 'Your organization's AI. Built by your team. Owned by you.' — that's exactly what I need to hear..."*

---

## Output Structure

All outputs are saved to `outputs/` organized by date:

```
outputs/
├── 2026-03-10-icp-personas/
│   ├── personas.json          # Machine-readable personas
│   ├── personas.md            # Human-readable narratives
│   └── segments-summary.md    # Quick reference table
├── 2026-03-11-website-review/
│   ├── scorecard.md           # 10-dimension scoring per persona
│   ├── focus-group.md         # First-person narratives
│   └── recommendations.md     # Prioritized fix list
├── 2026-03-11-lead-gen/
│   └── job-intent-signals.md  # Companies showing buying intent
└── ...
```

---

## Optional: Enhanced Mode with APIs

Some skills have enhanced capabilities with paid APIs. Set environment variables to unlock:

```bash
export APIFY_API_TOKEN="..."      # Reddit, Twitter, LinkedIn scraping
export CRUSTDATA_API_KEY="..."    # LinkedIn contact finding
export SEMRUSH_API_KEY="..."      # Deep SEO metrics
```

Without these, everything still works using Kiro's built-in web_search and web_fetch.

---

## Why This Exists

Most B2B founders know they need GTM research — buyer personas, competitive intel, SEO audits — but either:
- Can't afford agencies ($5K-$20K per deliverable)
- Don't have time to do it manually
- Get generic output from ChatGPT that isn't structured or actionable

This toolkit gives you **agency-quality GTM research** by combining structured research methodologies (from Athina AI's goose-skills) with Kiro's ability to execute web research, analyze results, and produce formatted deliverables.

---

## Credits

- **Original skills:** [goose-skills](https://github.com/athina-ai/goose-skills) by [Athina AI](https://athina.ai) (MIT License)
- **Kiro adaptation:** Adapted for [Kiro CLI](https://kiro.dev) by MedhaLink AI
- **Kiro CLI:** AI coding assistant by Amazon

---

## License

MIT — use it, fork it, adapt it for your company.
