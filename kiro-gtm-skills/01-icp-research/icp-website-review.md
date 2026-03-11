# ICP Website Review (Kiro-Adapted)

> Adapted from [goose-skills/icp-website-review](https://github.com/athina-ai/goose-skills)
> **No paid APIs required.**

## What This Does

Evaluates MedhaLink AI's website through the eyes of your ICP personas. Scores messaging, UX, trust signals, and conversion paths. Three modes: Scorecard, Focus Group, Head-to-Head.

## How to Run

```
Review MedhaLink AI's website through ICP eyes. Use personas from outputs/YYYY-MM-DD-icp-personas/personas.json and follow kiro-gtm-skills/01-icp-research/icp-website-review.md
```

## Prerequisites

Run `icp-persona-builder` first to generate personas.

## Process

### Mode 1: Scorecard Review

For each persona, web_fetch the website and score:

| Dimension | Score (1-10) | Notes |
|-----------|-------------|-------|
| First Impression | | Does the headline speak to this persona? |
| Problem Recognition | | Does the persona see their pain point reflected? |
| Solution Clarity | | Is it clear what the product does? |
| Trust Signals | | Logos, testimonials, security badges |
| Social Proof | | Case studies from similar companies |
| Pricing Clarity | | Can they understand cost without a sales call? |
| CTA Relevance | | Does the primary CTA match their buying stage? |
| Technical Depth | | Enough detail for technical evaluators? |
| Objection Handling | | Are common objections addressed? |
| Mobile Experience | | (Note: limited via web_fetch) |

### Mode 2: Focus Group Simulation

For each persona, write a first-person narrative:
- "I landed on the homepage and my first thought was..."
- "I clicked to pricing because..."
- "I almost left when..."
- "What would make me sign up is..."

### Mode 3: Head-to-Head Comparison

Compare MedhaLink AI's website against 2-3 competitor websites through each persona's eyes:

| Dimension | MedhaLink AI | Competitor 1 | Competitor 2 |
|-----------|-------------|-------------|-------------|
| First Impression | | | |
| Problem-Solution Fit | | | |
| Trust & Social Proof | | | |
| Pricing Transparency | | | |

### Save Output

Save to: `outputs/YYYY-MM-DD-website-review/`
- `scorecard.md` — scores per persona per dimension
- `focus-group.md` — narrative feedback from each persona
- `competitive-comparison.md` — head-to-head (if run)
- `recommendations.md` — prioritized list of website improvements
