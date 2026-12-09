<!-- Fonts: https://fonts.googleapis.com/css2?family=Manrope:wght@400;500;700&family=Public+Sans:wght@400;500;700&family=Libre+Caslon+Text:wght@400;500;700&display=swap · body-sha256:0510fd0a3b9416e1df16076b9f374053faa9f82641beead4f11b3bbdd6640bc5 -->
---
version: alpha
name: "Parker Swearngin LLC"
description: "Design system for the Parker Swearngin LLC website rebuild."
colors:
  primary: "#14294a"
  secondary: "#e6ecf4"
  complementary: "#f1e4cf"
  action: "#b23f14"
  near-black: "#0f1a2b"
  near-white: "#fbf9f4"
  on-action: "#fbf9f4"
  on-primary: "#fbf9f4"
typography:
  h1:
    fontFamily: "Manrope"
    fontSize: "3rem"
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: "-0.02em"
  h2:
    fontFamily: "Manrope"
    fontSize: "2rem"
    fontWeight: 700
    lineHeight: 1.2
  body-md:
    fontFamily: "Public Sans"
    fontSize: "1rem"
    lineHeight: 1.6
  body-sm:
    fontFamily: "Public Sans"
    fontSize: "0.875rem"
  label-caps:
    fontFamily: "Manrope"
    fontSize: "0.75rem"
    letterSpacing: "0.08em"
rounded:
  none: "0px"
  sm: "4px"
  md: "8px"
  lg: "16px"
  pill: "4px"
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

The palette is rooted in **primary #14294a** as the structural primary and **action #b23f14** as the action color used sparingly for CTAs. Near-black (#0f1a2b) and near-white (#fbf9f4) provide high-contrast surface pairings. The complementary accent (#f1e4cf) is reserved for badges and visual punctuation — never large fills.

## Typography

Manrope for headlines, Public Sans for body copy, Libre Caslon Text as the accent face (emphasis words, numerals).

## Layout

Spacing scale is **balanced**: 16px unit, 48px section gutter, 96px between major sections. Default for marketing layouts. Container max-width 1200px. Single-column on mobile, two-column at md+.

## Elevation & Depth

Use navy-tinted shadows, not pure black. At rest: `0 1px 2px rgba(0, 59, 113, 0.08)` for cards. On hover or raised state: `0 8px 24px rgba(0, 59, 113, 0.12)`. Avoid deep drop shadows; the system reads as flat-with-lift, not skeuomorphic.

## Shapes

Sharp 4px corners throughout signal precision and tradition. Buttons share the same 4px radius — no pill shapes. Badges always use the smallest scale (4px) for typographic anchoring.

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

The current look was set in the Design Studio: **Ledger & Linen** — Ruled ledger paper, navy ink and a copper stamp: a fixed monthly fee you can read line by line.

- Hero: the statement block becomes a ruled ledger sheet. Faint horizontal rules and corner ripple arcs sit behind the type, the accent word gets a sand highlighter band, and the image frame sits on…
- Service cards (layout.cards list): each service is a ledger row with a navy spine, a faint ruled-paper fill, a copper corner tab and a hover lift that turns the spine copper.
- Industry band: the ink band carries a fine graph-paper grid and a soft sand glow. Dividers and numerals are enlarged so the six niches read like indexed ledger entries.
- Texture system: the CTA banner gets concentric corner arcs plus diagonal pinstripes. The stats bar, page header and footer share the pinstripe, and the footer and nav get double-rule edges.
- Imagery: mono image treatment with a re-tinted navy-to-copper duotone grade, so mixed stock photos read as one navy-ink set, plus offset sand-shadow frames on split images.
- Type and structure: Manrope + Libre Caslon italic accent, mono small-cap eyebrows, sharp corners, bold uppercase buttons, inverted navy nav, and the split FAQ layout.
