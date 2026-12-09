<!-- Fonts: https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;700&family=Source+Sans+3:wght@400;500;700&family=Playfair+Display:wght@400;500;700&display=swap · body-sha256:de1600855fb29d3502fb56dc607a6ee2c11bea589a2c75179e418444fc873dd3 -->
---
version: alpha
name: "Parker Swearngin LLC"
description: "Design system for the Parker Swearngin LLC website rebuild."
colors:
  primary: "#3b2140"
  secondary: "#f5ece3"
  complementary: "#f6e6c4"
  action: "#1d5a4c"
  near-black: "#1f1424"
  near-white: "#fdf9f4"
  on-action: "#fdf9f4"
  on-primary: "#fdf9f4"
typography:
  h1:
    fontFamily: "DM Sans"
    fontSize: "3rem"
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: "-0.02em"
  h2:
    fontFamily: "DM Sans"
    fontSize: "2rem"
    fontWeight: 700
    lineHeight: 1.2
  body-md:
    fontFamily: "Source Sans 3"
    fontSize: "1rem"
    lineHeight: 1.6
  body-sm:
    fontFamily: "Source Sans 3"
    fontSize: "0.875rem"
  label-caps:
    fontFamily: "DM Sans"
    fontSize: "0.75rem"
    letterSpacing: "0.08em"
rounded:
  none: "0px"
  sm: "4px"
  md: "8px"
  lg: "16px"
  pill: "9999px"
spacing:
  xs: "4px"
  sm: "8px"
  md: "16px"
  lg: "24px"
  xl: "48px"
  2xl: "96px"
components:
  button-primary:
    backgroundColor: "{colors.action}"
    textColor: "{colors.on-action}"
    typography: "{typography.label-caps}"
    rounded: "{rounded.pill}"
    padding: "12px 24px"
  button-primary-hover:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.near-white}"
  button-secondary:
    backgroundColor: "{colors.near-white}"
    textColor: "{colors.primary}"
    rounded: "{rounded.pill}"
    padding: "12px 24px"
  card:
    backgroundColor: "{colors.near-white}"
    rounded: "{rounded.md}"
    padding: "{spacing.lg}"
  link:
    textColor: "{colors.action}"
  badge:
    backgroundColor: "{colors.complementary}"
    textColor: "{colors.near-white}"
    rounded: "{rounded.sm}"
    padding: "4px 8px"
  hero:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.near-white}"
    padding: "{spacing.2xl} {spacing.lg}"
  footer:
    backgroundColor: "{colors.near-black}"
    textColor: "{colors.near-white}"
---

## Overview

Parker Swearngin LLC in Lee's Summit, MO founded Unknown should feel **Friendly and professional**.

Visual direction is editorial: considered hierarchy, a comfortable measure, room for long reads.

## Voice & Tone

**Tone:** approachable, personalized, professional, reassuring, client-focused.

**Shift:** reads today as Warm, approachable, and client-focused, with a professional but conversational tone emphasizing trust, personal attention, and stress reduction.; the rebuild should move toward Friendly and professional.

**In their words:** "Our dedication to high standards, hiring of seasoned tax professionals, and work ethic is the reason our client base returns year after year."

## Colors

The palette is rooted in **primary #3b2140** as the structural primary and **action #1d5a4c** as the action color used sparingly for CTAs. Near-black (#1f1424) and near-white (#fdf9f4) provide high-contrast surface pairings. The complementary accent (#f6e6c4) is reserved for badges and visual punctuation — never large fills.

## Typography

DM Sans for headlines, Source Sans 3 for body copy, Playfair Display as the accent face (emphasis words, numerals).

## Layout

Spacing scale is **balanced**: 16px unit, 48px section gutter, 96px between major sections. Default for marketing layouts. Container max-width 1200px. Single-column on mobile, two-column at md+.

## Elevation & Depth

Use navy-tinted shadows, not pure black. At rest: `0 1px 2px rgba(0, 59, 113, 0.08)` for cards. On hover or raised state: `0 8px 24px rgba(0, 59, 113, 0.12)`. Avoid deep drop shadows; the system reads as flat-with-lift, not skeuomorphic.

## Shapes

Full pill buttons (9999px) anchor the interactive language. Cards and inputs at 8px keep the rest of the system grounded. Badges always use the smallest scale (4px) for typographic anchoring.

## Components

Button-primary is the action color with on-action text and pill (or roundness-scaled) corners. On hover it shifts to the primary color. Button-secondary inverts: white surface, primary text, same shape. Cards sit on near-white with a soft navy-tinted shadow. Links use the action color and are always underlined within body copy. Badge uses the complementary accent at the smallest radius. Hero blocks fill with the primary color and use the largest spacing scale. The Client Center (`data-block="client-center"`) is a header-triggered modal of grouped external-portal link tiles on card surfaces — style it to match cards and the primary accent.

## Do's and Don'ts

**Do**
- Use the action color for one CTA per screen
- Give long-form pages room: considered hierarchy and a comfortable measure
- Pair CTAs against high-contrast backgrounds

**Don't**
- Don't put the action color on the primary background
- Don't use generic black shadows
- Don't introduce a third heading font

## Design direction

The current look was set in the Design Studio: **Porch Light Arches** — Plum ink, gold lamplight and arched doorway frames: a friendly front door to one team and one fixed monthly fee.

- Hero: an arch-topped photo frame with a deeper gold lamplight ring and plum hairline, and a dotted arch panel behind it. On mobile the dots move down behind the photo, clear of the headline.
- Hero kicker: set in italic Playfair at sentence case with a forest-teal pill marker, so the serif accent voice shows in the fold. The navbar CTA is a plum outline, leaving the teal fill as the one…
- Service cards: 28px tinted cards with a dotted arch corner, circular icon badges ringed in gold-cream, a three-dot divider under the heading and a plum-shadowed hover lift. All buttons are pills.
- Industry band: the plum ink band carries a dot-grid texture and a gold lamp glow. Each vertical sits in a translucent rounded tile with an oversized italic numeral.
- CTA banner (layout.ctaBanner centered): concentric gold lamplight rings rise from the lower corner over dotted texture, so the closing ask feels warm and dimensional.
- Content split and texture: leaf-shaped frames with a gold ring and dotted arch behind them. Dot-grid linework on the topbar, page header and stats bar. A plum-to-teal duotone grade on photos.…
