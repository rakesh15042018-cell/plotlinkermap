---
name: "Riverfront Cadastre"
description: "A crisp, utilitarian cartographic design system for business improvement districts and associations to draw, measure, and manage multi-zone layout boundaries."
---

## Overview

Riverfront Cadastre is built for district coordinators, HOA boards, and municipal stewards who need precision spatial tools without visual clutter. The aesthetic pairs high-legibility slate surfaces with authoritative cadastre crimson for active boundaries and cobalt blue for map pins and vertex controls. Surfaces are flat, structured by 1px hairline borders and tonal contrast rather than heavy shadows or frosted glass.

## Colors

The palette uses a cool slate surface (`#F9F9FB`) paired with Cadastre Crimson (`#93000B` / `#B91C1C`) for primary actions and active boundary perimeters, and Cobalt Pin (`#006398` / `#0284C7`) for secondary accents, map vertices, and coordinate selection.

- **Primary:** Cadastre Crimson signals active drawing states, primary boundary polygons, and save/publish actions.
- **Secondary:** Cobalt Pin highlights selected map vertices, snap guides, and secondary zone overlays.
- **Success / Warning:** Reserved strictly for polygon closure status, validation warnings, and saved-state confirmations.

```yaml
colors:
  cobalt-pin: "#0284C7"
  crimson-boundary: "#B91C1C"
  emerald-zone: "#15803D"
  amber-zone: "#D97706"
  success: "#15803D"
  on-success: "#FFFFFF"
  warning: "#B45309"
  on-warning: "#FFFFFF"
  border-hairline: "#E2E2E4"
  light:
    primary: "#93000B"
    on-primary: "#FFFFFF"
    primary-container: "#B91C1C"
    on-primary-container: "#FFCDC7"
    secondary: "#006398"
    on-secondary: "#FFFFFF"
    secondary-container: "#5BB8FE"
    on-secondary-container: "#00476E"
    tertiary: "#00497F"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#0061A6"
    on-tertiary-container: "#C1DBFF"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#F9F9FB"
    on-background: "#1A1C1D"
    surface: "#F9F9FB"
    surface-dim: "#D9DADC"
    surface-bright: "#F9F9FB"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F3F3F5"
    surface-container: "#EDEEF0"
    surface-container-high: "#E8E8EA"
    surface-container-highest: "#E2E2E4"
    on-surface: "#1A1C1D"
    surface-variant: "#FFDAD6"
    on-surface-variant: "#5B403D"
    outline: "#767779"
    outline-variant: "#C6C6C8"
    inverse-surface: "#2F3132"
    inverse-on-surface: "#F0F0F2"
    inverse-primary: "#FFB4AB"
    shadow: "#000000"
    scrim: "#000000"
  dark:
    primary: "#FFB4AB"
    on-primary: "#690005"
    primary-container: "#B91C1C"
    on-primary-container: "#FFCDC7"
    secondary: "#93CCFF"
    on-secondary: "#003351"
    secondary-container: "#3198DC"
    on-secondary-container: "#001221"
    tertiary: "#A0CAFF"
    on-tertiary: "#003259"
    tertiary-container: "#0061A6"
    on-tertiary-container: "#C1DBFF"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#111415"
    on-background: "#E2E2E4"
    surface: "#111415"
    surface-dim: "#111415"
    surface-bright: "#37393B"
    surface-container-lowest: "#0C0E10"
    surface-container-low: "#1A1C1D"
    surface-container: "#1E2021"
    surface-container-high: "#282A2C"
    surface-container-highest: "#333537"
    on-surface: "#E2E2E4"
    surface-variant: "#5B403D"
    on-surface-variant: "#E4BEB9"
    outline: "#909193"
    outline-variant: "#454749"
    inverse-surface: "#E2E2E4"
    inverse-on-surface: "#2F3132"
    inverse-primary: "#B91C1C"
    shadow: "#000000"
    scrim: "#000000"
```

## Typography

A crisp utilitarian pairing: **Manrope** provides geometric clarity for workspace titles and section headers, **Source Sans 3** ensures effortless scanning in zone lists and form controls, and **Roboto Mono** renders latitude/longitude coordinates, acreage, and perimeter measurements with tabular alignment.

```yaml
typography:
  headline-lg:
    fontFamily: "Manrope"
    fontSize: 22px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: -0.3px
  headline-md:
    fontFamily: "Manrope"
    fontSize: 17px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: -0.2px
  title-sm:
    fontFamily: "Manrope"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  body-md:
    fontFamily: "Source Sans 3"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Source Sans 3"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0.1px
  label-lg:
    fontFamily: "Source Sans 3"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  label-sm:
    fontFamily: "Source Sans 3"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 14px
    letterSpacing: 0.4px
  mono-md:
    fontFamily: "Roboto Mono"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
  mono-sm:
    fontFamily: "Roboto Mono"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

The workspace uses a **Split Cadastre Grid**: a compact 56px top utility header, a 360px left zone & vertex inspector panel on desktop (collapsing above/below on narrow viewports), and a `1fr` interactive Google Maps canvas with floating bottom drawing controls. Built on a strict 4px base unit.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 12px
  gutter-lg: 16px
  gutter-xl: 24px
  panel-pad: 16px
  section: 24px
```

## Elevation & Depth

Sharp Cadastre relies on **tonal layering and 1px hairline borders** (`border-light-outline-variant`) rather than heavy drop shadows. Floating map toolbars and search bars use a crisp 1px border over `bg-light-surface-container-lowest` with a subtle, tight shadow (`shadow-sm`) to separate from satellite or street map imagery. Never use `backdrop-blur` or glassmorphism.

## Shapes

Sharp, technical geometry with 4px (`rounded-sm`) for buttons, inputs, and map toolbar controls, 6px (`rounded`) for zone cards and floating map panels, and `9999px` (`rounded-full`) strictly for circular map vertex handles and zone color swatches.

```yaml
rounded:
  none: 0px
  sm: 4px
  DEFAULT: 6px
  md: 8px
  lg: 12px
  full: 9999px
```

## Motion & Micro-interaction

Interactions are immediate and mechanical. Button hover states and vertex highlights resolve in 100ms; floating panel transitions resolve in 180ms with an ease-out curve. Nothing loops or pulses decoratively.

```yaml
motion:
  state-change:
    duration: 100ms
    delay: 0ms
    timingFunction: ease-out
  panel-enter:
    duration: 180ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Direct, factual, and spatial—like a surveyor's field tool. Avoid marketing fluff or conversational filler.
- **Capitalisation:** Sentence case for all labels, buttons, and headings (`Draw boundary`, `Snap to street`, `Save layout`).
- **Terminology:** Use *Zone*, *Boundary*, *Vertex*, *Perimeter*, and *Area* consistently.
- **Button and action labels:** Verb-first outcomes (`Add vertex`, `Close polygon`, `Export GeoJSON`, `Save boundary`).
- **Numbers and units:** Always use `tabular-nums` (`Roboto Mono`) for coordinates (`45.5231, -122.6765`), area (`4.28 ac`), and perimeter (`1,840 ft`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
