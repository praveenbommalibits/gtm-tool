# Visual Brand Extractor (Kiro-Adapted)

> Adapted from [goose-skills/visual-brand-extractor](https://github.com/athina-ai/goose-skills)
> **No paid APIs required.**

## What This Does

Extracts visual brand identity from a company's website — colors, fonts, layout patterns, imagery style. Produces a visual brand guide for consistent content creation.

## How to Run

```
Extract visual brand for MedhaLink AI. Follow kiro-gtm-skills/04-brand-positioning/visual-brand-extractor.md
```

## Process

### Phase 1: Fetch Key Pages

web_fetch these pages and analyze the HTML/CSS:
1. Homepage
2. Product/features page
3. Pricing page
4. Blog (a few posts)
5. About page

### Phase 2: Extract Visual Elements

#### Colors
- Primary brand color (hex)
- Secondary colors
- Accent/CTA colors
- Background colors (light/dark modes)
- Text colors

#### Typography
- Heading font family
- Body font family
- Font sizes (H1, H2, body, small)
- Font weights used
- Line height / letter spacing

#### Layout Patterns
- Max content width
- Grid system (columns, spacing)
- Section padding patterns
- Card/component styles
- Navigation style

#### Imagery
- Photography style (stock vs custom, people vs abstract)
- Illustration style (if any)
- Icon style (outlined, filled, custom)
- Screenshot/product image treatment

#### UI Components
- Button styles (shape, color, hover states)
- Form styles
- Card designs
- Badge/tag styles

### Phase 3: Save Output

Save to: `outputs/YYYY-MM-DD-visual-brand/visual-brand-guide.md`

```markdown
# Visual Brand Guide: MedhaLink AI

**Extracted:** YYYY-MM-DD

## Color Palette
| Role | Color | Hex | Usage |
|------|-------|-----|-------|

## Typography
| Element | Font | Size | Weight |
|---------|------|------|--------|

## Layout
- Max width: [px]
- Grid: [columns]
- Section spacing: [px]

## Component Styles
### Buttons
### Cards
### Navigation

## Imagery Style
[Description of photography/illustration approach]

## CSS Variables (Ready to Use)
```css
:root {
  --color-primary: #xxx;
  --color-secondary: #xxx;
  --font-heading: 'xxx';
  --font-body: 'xxx';
}
```
```
