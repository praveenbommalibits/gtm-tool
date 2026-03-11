# Brand Voice Extractor (Kiro-Adapted)

> Adapted from [goose-skills/brand-voice-extractor](https://github.com/athina-ai/goose-skills)
> **No paid APIs required.**

## What This Does

Analyzes MedhaLink AI's published content to extract brand voice, writing style, and tone guidelines. Produces actionable guidelines for consistent content creation.

## How to Run

```
Extract brand voice for MedhaLink AI. Read context from kiro-gtm-skills/medhalink-context.md and follow kiro-gtm-skills/04-brand-positioning/brand-voice-extractor.md
```

## Process

### Phase 1: Select Content (10-15 pages)

Use web_fetch and web_search to gather content:
- 8-10 blog posts (mix of how-to, opinion, product updates)
- 2-3 landing pages (homepage, product, solutions)
- 2-3 case studies or customer stories
- 1-2 comparison/vs pages (if available)

### Phase 2: Fetch and Extract Text

For each URL: web_fetch the page, extract main content body, note title and word count.

### Phase 3: Analyze Voice Dimensions

#### A) Tone
- Formality: Casual ↔ Professional ↔ Academic
- Emotional register: Excited ↔ Measured ↔ Dry
- Authority: Peer/friend ↔ Expert/teacher ↔ Institution
- Humor: Frequent ↔ Occasional ↔ None
- Directness: Bold ↔ Hedged/diplomatic

#### B) Vocabulary & Language
- Reading level, jargon usage, technical depth
- Power words they favor, words they avoid
- Unique/signature phrases

#### C) Sentence Structure
- Average sentence/paragraph length
- Opening patterns, transition style, use of fragments

#### D) Formatting Patterns
- Headers, lists, bold/italic, CTAs, images

#### E) Content Structure
- Typical article length, intro/conclusion style, use of data/examples

#### F) Audience
- Target reader role/seniority, assumed knowledge level, POV (I/we/you)

### Phase 4: Save Output

Save to: `outputs/YYYY-MM-DD-brand-voice/brand-voice-profile.md`

```markdown
# Brand Voice Profile: MedhaLink AI

**Analyzed:** YYYY-MM-DD | **Content pieces:** N

## Voice Summary
[2-3 sentences capturing the overall voice]

## Tone Profile
| Dimension | Position | Evidence |
|-----------|----------|----------|

## Language & Vocabulary
### Signature Phrases
### Words They Love
### Words They Avoid

## Structure & Formatting
### Typical Article Structure
### Sentence & Paragraph Style

## Writing Guidelines
### Do
### Don't

### Voice Samples
> [Representative quotes from content]
```
