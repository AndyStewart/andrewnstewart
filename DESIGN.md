---
name: Andrew Stewart
description: Personal blog for practical software lessons and notes.
colors:
  clean-canvas: "#f8faf8"
  surface-white: "#fffffb"
  ink-charcoal: "#182126"
  quiet-graphite: "#5f6970"
  header-orange: "#f05a28"
  link-teal: "#008f8a"
  topic-chartreuse: "#a6c63a"
  secondary-violet: "#6658ff"
  fine-rule: "#d9dfdc"
typography:
  display:
    fontFamily: "ui-serif, Georgia, Cambria, \"Times New Roman\", Times, serif"
    fontSize: "clamp(2.9rem, 9vw, 6.8rem)"
    lineHeight: 0.92
    letterSpacing: "-0.025em"
  headline:
    fontFamily: "ui-serif, Georgia, Cambria, \"Times New Roman\", Times, serif"
    fontSize: "clamp(1.75rem, 3.6vw, 2.8rem)"
    lineHeight: 1
    letterSpacing: "-0.018em"
  body:
    fontFamily: "ui-serif, Georgia, Cambria, \"Times New Roman\", Times, serif"
    fontSize: "1rem"
    lineHeight: 1.6
    letterSpacing: "normal"
  label:
    fontFamily: "ui-sans-serif, system-ui, sans-serif"
    fontSize: "0.78rem"
    fontWeight: 700
    lineHeight: 1.6
    letterSpacing: "0.08em"
spacing:
  xs: "4px"
  sm: "8px"
  md: "16px"
  lg: "24px"
  xl: "32px"
  section: "48px"
  hero: "96px"
rounded:
  sm: "6px"
  md: "10px"
  pill: "999px"
components:
  text-link:
    textColor: "{colors.link-teal}"
    height: "44px"
  post-preview-link:
    textColor: "{colors.ink-charcoal}"
    padding: "24px 0"
  post-preview-link-hover:
    textColor: "{colors.link-teal}"
  topic-chip:
    textColor: "{colors.ink-charcoal}"
    rounded: "{rounded.pill}"
    padding: "8px 12px"
---

# Design System: Andrew Stewart

## 1. Overview

**Creative North Star: "Signal Journal"**

This system is a modern developer journal: crisp, spacious, and article-first, with enough color to feel alive without becoming a portfolio showpiece. It keeps the original writing-led discipline, but loses the warm-paper notebook feel in favor of a cleaner light canvas, orange hierarchy, and small functional accents.

The visual language rejects generic SaaS landing pages, over-serious engineering blogs, neon developer portfolios, and corporate documentation sites. It should feel like a sharp place to publish practical software lessons, not a marketing funnel or a static docs template.

**Key Characteristics:**
- Clean light canvas with strong orange headings.
- Serif-led title and prose, crisp sans-serif and mono metadata.
- Modular editorial grid with precise rules and numbered writing rows.
- Teal links and focus states, with chartreuse/violet as rare markers.
- Minimal about/contact presence, no fake social or newsletter affordances.

## 2. Colors

The palette is clean and vibrant: cool neutrals create the reading foundation, orange carries hierarchy, and smaller accents add a modern developer-journal signal.

### Primary
- **Header Orange** (`#f05a28`): Main brand color for mastheads, large page titles, major section headings, and strong emphasis.
- **Link Teal** (`#008f8a`): Links, hover states, focus-adjacent interactions, and orientation cues.

### Secondary
- **Topic Chartreuse** (`#a6c63a`): Small topic markers, row numbers, and occasional categorization accents.
- **Secondary Violet** (`#6658ff`): Section markers and rare secondary metadata accents.

### Neutral
- **Clean Canvas** (`#f8faf8`): The primary page background. It should read clean and modern, not beige or paper-like.
- **Surface White** (`#fffffb`): Reserved for subtle inset surfaces or future raised areas.
- **Ink Charcoal** (`#182126`): Primary text and strong rules.
- **Quiet Graphite** (`#5f6970`): Supporting copy, dates, descriptions, and back links at rest.
- **Fine Rule** (`#d9dfdc`): Dividers between sections and writing rows.

### Named Rules
**The Orange Hierarchy Rule.** Header Orange owns major hierarchy. Do not dilute it by making every accent orange.

**The Small Signals Rule.** Teal, chartreuse, and violet should appear as precise signals: links, focus, markers, metadata. They are not background washes.

## 3. Typography

**Display Font:** `ui-serif, Georgia, Cambria, "Times New Roman", Times, serif`
**Body Font:** `ui-serif, Georgia, Cambria, "Times New Roman", Times, serif`
**Label Font:** `ui-sans-serif, system-ui, sans-serif`
**Code/Marker Font:** `ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", monospace`

**Character:** The type system is deliberately high contrast: large serif titles provide personality and authority, while sans and mono labels give technical precision without turning the brand into a terminal costume.

### Hierarchy
- **Display** (`clamp(2.9rem, 9vw, 6.8rem)`, `line-height: 0.92`): Homepage masthead and post title treatment. Use sparingly.
- **Headline** (`clamp(1.75rem, 3.6vw, 2.8rem)`, `line-height: 1`): Major homepage sections and feature blocks.
- **Title** (`clamp(1.25rem, 2.2vw, 1.65rem)`, `line-height: 1.15`): Writing row titles.
- **Body** (`1rem`, `line-height: 1.6`): Default copy.
- **Article Body** (`clamp(1.08rem, 1.7vw, 1.2rem)`, `line-height: 1.6`): Long-form post content, capped near `68ch`.
- **Label** (`0.78rem`, uppercase, `letter-spacing: 0.08em`): Eyebrows and structural labels. Use sparingly.

### Named Rules
**The Big Orange Title Rule.** Let the masthead be visibly branded. Avoid adding extra decorative type treatments around it.

**The Sparse Label Rule.** Uppercase tracked labels are useful as signposts, but repeated labels above every small element will make the site feel templated.

## 4. Elevation

The current system remains flat. Depth comes from a modular grid, strong typographic contrast, whitespace, and `1px` rules. There are no shadows, overlays, glass effects, or lifted cards in the shipped CSS.

### Named Rules
**The Flat Interface Rule.** Surfaces are flat at rest. Prefer rules, spacing, and alignment before shadows.

## 5. Components

### Site Shell
- **Shape:** Unframed responsive canvas, not a centered card.
- **Width:** `min(100% - 32px, 1120px)` for the homepage; `840px` max for article pages.
- **Padding:** `48px` top on desktop, `32px` top on small screens.

### Hero
- **Structure:** Top rule, split metadata line, oversized orange masthead, compact intro, and a teal text link.
- **Behavior:** On desktop, title and intro split into a two-column grid. On mobile, stack with generous rhythm.

### Featured Writing
- **Shape:** Full-width section band separated by dividers.
- **Color:** Orange title, violet marker, teal action link.
- **Rule:** Keep it text-led. Do not turn it into a feature card.

### Post Preview
- **Shape:** Full-width writing row with an optional mono row number.
- **Divider:** `1px solid #d9dfdc` between posts.
- **Padding:** `24px 0`.
- **Hover:** Title shifts to Link Teal. No shadows or background wash.

### Topic Chips
- **Shape:** Pill border chips.
- **Color:** Mostly neutral, with chartreuse/violet border variation for small signal.
- **Use:** Themes and lightweight categorization, not navigation unless real topic routes exist.

### Article Header
- **Structure:** Back link, top rule, field-note eyebrow, oversized orange title, date/author metadata, description.
- **Rhythm:** Keep the header expressive, then let article prose settle into a calmer reading column.

### Article Prose
- **Links:** Teal, bold, underlined with offset.
- **Blockquotes:** Thin orange inline-start rule with muted text.
- **Code:** Cool green-gray surface, mono font, rounded corners, horizontal overflow for blocks.
- **Focus:** Visible orange focus outline on interactive elements.

## 6. Do's and Don'ts

### Do:
- **Do** use Header Orange `#f05a28` for primary hierarchy.
- **Do** keep the base surface clean with `#f8faf8`, not beige or textured paper.
- **Do** use Link Teal `#008f8a` for links, hover, and key interaction moments.
- **Do** preserve spacious article-first hierarchy and readable measure.
- **Do** make future focus states visible and keyboard accessible.
- **Do** keep about/contact minimal unless real destinations exist.

### Don't:
- **Don't** make this look like a generic SaaS landing page.
- **Don't** make it an over-serious engineering blog.
- **Don't** use neon developer-portfolio styling.
- **Don't** turn the site into a corporate documentation surface.
- **Don't** add card grids, hero metrics, gradient text, glassmorphism, or colored side-stripe borders.
- **Don't** return to warm paper, sticky-note, spiral-notebook, or old stationery motifs.
- **Don't** use pure `#000` or `#fff` for core surfaces and text.
