---
name: "PlotLinker"
description: "A clean, minimal, static-first design system for PlotLinker, helping plotted-layout owners discover their associations on a public map."
---

## Overview

PlotLinker is a lightweight, public-first directory and map discovery site for plotted-layout owners and their neighborhood associations. The interface pairs authoritative Navy Blue (`#142B49`) with grounded Emerald Green (`#07845B`) on crisp white surfaces (`#FFFFFF`), keeping navigation, map previews, and registration steps effortless to scan on both mobile and desktop.

## Colors

Brand colors are preserved verbatim: **Navy Blue** (`#142B49`) anchors headings, navigation, and primary actions; **Emerald Green** (`#07845B`) highlights map discovery actions, verified layout pins, and association registration CTAs; **White** (`#FFFFFF`) provides a clean, open canvas with subtle neutral-tint cards and hairline borders.

```yaml
colors:
  navy-blue: "#142B49"
  on-navy: "#FFFFFF"
  navy-tint: "#EBF1FF"
  navy-hover: "#1B314F"
  emerald-green: "#07845B"
  on-emerald: "#FFFFFF"
  emerald-tint: "#F4FFF6"
  emerald-hover: "#006C49"
  surface: "#FFFFFF"
  on-surface: "#142B49"
  surface-subtle: "#F2F0F3"
  on-surface-muted: "#44474E"
  border-subtle: "#E0E2EB"
```

## Typography

**Afacad Flux** gives hero and section headlines a modern geometric clarity, while **Instrument Sans** keeps body copy, navigation links, and step descriptions crisp and readable across all viewports. **Source Code Pro** formats parcel counts and coordinates when displayed.

```yaml
typography:
  display-lg:
    fontFamily: "Afacad Flux"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 54px
    letterSpacing: -0.6px
  display-lg-mobile:
    fontFamily: "Afacad Flux"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.4px
  headline-lg:
    fontFamily: "Afacad Flux"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.3px
  headline-md:
    fontFamily: "Afacad Flux"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: -0.2px
  title-sm:
    fontFamily: "Afacad Flux"
    fontSize: 17px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Instrument Sans"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0px
  body-md:
    fontFamily: "Instrument Sans"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Instrument Sans"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Instrument Sans"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  label-sm:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.3px
  mono-sm:
    fontFamily: "Source Code Pro"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

Responsive container (`max-w-6xl mx-auto`) with generous vertical rhythm (`48px`–`64px` between sections) and a strict `4px`/`8px` spacing scale. On mobile (`< 768px`), multi-column grids collapse to a single column and navigation collapses into a clean toggleable menu.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section-sm: 48px
  section-lg: 64px
```

## Elevation & Depth

Flat, minimal surfaces separated by 1px hairline borders (`border-border-subtle`) and soft tonal backgrounds (`bg-surface-subtle`, `bg-emerald-tint`, `bg-navy-tint`). Avoid heavy drop shadows and never use `backdrop-blur`.

## Shapes

Clean, approachable geometry: `6px` (`rounded-sm`) for buttons and inputs, `12px` (`rounded-md`) for step cards and the public map preview frame, and `9999px` (`rounded-full`) for step number badges and map pins.

```yaml
rounded:
  sm: 6px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  full: 9999px
```

## Motion & Micro-interaction

Snappy, understated hover and focus transitions (`150ms` ease-out) on navigation links, CTA buttons, and map preview controls.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
```

## Voice & Content Strategy

- **Tone of voice:** Clear, trustworthy, and civic-minded. Speak directly to plot owners and association coordinators without jargon.
- **Capitalisation:** Title Case for main navigation, hero heading, and primary CTA buttons; sentence case for body copy and step descriptions.
- **Static-first simplicity:** No login, no payment flows, no dashboards—every action leads directly to the public map or association contact/registration.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
