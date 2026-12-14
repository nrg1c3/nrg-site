---
version: 1
name: NRG (nrg-egypt.com)
description: NRG's company site, apps and technology. Dark night-navy canvas with off-white text, one bright orange accent and amber highlights. Confident and simple, static HTML with no framework.
colors:
  bg: "#0B1B2B"
  surface: "#13283D"
  border: "#22394F"
  line-strong: "#7D8D9C"
  text: "#F7F5F0"
  text-2: "#B4BFCA"
  slate: "#5B6B7A"
  accent: "#F26B1D"
  on-accent: "#0B1B2B"
  amber: "#FFB347"
typography:
  heading: "'Cairo', system-ui, sans-serif (700, 800)"
  body: "'IBM Plex Sans Arabic', system-ui, sans-serif (400, 600)"
  sizes: { sm: 0.875rem, base: 1rem, lg: 1.125rem, xl: 1.375rem, 2xl: "clamp(1.625rem, 1.2rem + 2vw, 2.25rem)", 3xl: "clamp(2rem, 1.3rem + 3.6vw, 3.5rem)" }
radius: { sm: 12px, md: 22px, lg: 24px, pill: 999px }
layout: { container: 72rem, gutter: "1rem phone / 1.5rem wide" }
---

# NRG site design system

Source of truth for tokens: `assets/css/tokens.css` (`--c-*`, `--f-*`, `--fs-*`, `--radius*`, `--s-*`). Fonts are self-hosted in `assets/fonts` (see `assets/css/fonts.css`). Static site: plain HTML + CSS + light JS, no build step and no frameworks (see CLAUDE.md). Structure or design changes need Mohamed's approval on a proposal first (`docs/PROPOSAL.md`).

## Overview
NRG presents apps and technology (Sayvo, Badalak, Lumo Tag, عمارتنا, Shoghlana, micro-business bots). C3 is a separate brand with its own site; do not mix C3 operations content here.

## Colors
- **Accent (`--c-accent` #F26B1D)** for the main call to action and key highlights only; text on accent uses `--c-on-accent` (dark navy).
- **Amber (`--c-amber`)** for secondary highlights and small labels, never for body text blocks.
- Text: `--c-text` for body, `--c-text-2` for secondary lines; never put `--c-slate` text on `--c-bg` for content (low contrast).

## Typography
- Cairo for headings, IBM Plex Sans Arabic for body. Use the `--fs-*` scale; do not hard-code sizes.

## Components
- Product cards on `--c-surface` with `--c-border`, radius `--radius` (22px), one link each.
- Buttons: pill radius, accent fill for the primary action, outline (`--c-line-strong`) for the secondary one, 48px+ tall.

## Arabic and RTL rules (all NRG products)
- Arabic is the first language. Pages set `dir="rtl"` and `lang="ar"`; English pages set `dir="ltr"`.
- Use logical layout only: start/end, `margin-inline`, `padding-inline`, `inset-inline`. Never left/right for layout, so the same code mirrors in English.
- Icons that show direction (back, next, arrows, progress) mirror in RTL. Logos, play buttons, clocks and charts do not.
- Numbers, phone numbers, prices, codes and dates stay left-to-right inside Arabic text (`dir="ltr"` or `<bdi>` on the value). Phone and code fields use `dir="ltr"` and `inputmode="numeric"` or `tel`.
- Arabic text never uses letter-spacing and never all-caps styling. Line height 1.5 or more for Arabic body text.
- Short Egyptian Arabic sentences, one instruction per screen. Buttons say the action ("ابعت", "احفظ"), not "OK".
- Fonts must have Arabic and good digits, with a system fallback (Tahoma or system-ui) so text shows on slow networks.

## Accessibility and phones (from NRG's UI checklist)
- Contrast 4.5:1 for body text, 3:1 only for large bold text, in light and dark.
- Never an icon alone: every icon button has a visible word. Never color alone for good/bad: add a word or symbol.
- Tap targets 44x44 px minimum, main actions 56 px, 8 px apart. Every tap shows feedback within 100 ms.
- Mobile first: test at 375x667 and 390x844, no horizontal scroll, zoom never disabled. Main action reachable at the bottom on a small phone.
- Motion only to show a change of state; respect `prefers-reduced-motion`.
- Forms: label above the field, error next to the field in plain Arabic saying how to fix it.

## Video and motion assets
- Promo and demo videos (Remotion or ffmpeg) use the same colors and fonts as this file.
- Arabic captions: right-aligned, the product's Arabic font, at least 6% of frame height, with a dark or light plate behind them for contrast. Vertical reels are 1080x1920 with captions kept out of the bottom 20% (platform buttons).

## How agents should use this file
- Read this file before any screen, page, component, image or video work in this repo.
- Use the tokens above by name (CSS variables, Tailwind names or theme fields as the code already does). Do not invent new colors, fonts or radii; if one is really needed, add it here in the same change.
- When this file and the code disagree, the code's tokens win; fix this file in the same pull request.
