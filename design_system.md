---
name: "몽글사우나 — Warm Wood & Pastel Peach"
description: "A cozy, tactile 3D clay and warm hinoki wood design system for a beginner-friendly Toss mini-app sauna companion."
---

## Overview

몽글사우나 (Monggeul Sauna) is a gentle, beginner-friendly healing mini-app for Apps in Toss. The interface feels like stepping into a sunlit hinoki wood sauna room: warm wood tones, soft pastel peach accents, pillowy rounded pill shapes, and tactile 3D clay character warmth. Every screen prioritizes calm breathing room, zero visual clutter, and effortless one-handed mobile interaction.

## Colors

The palette pairs **Warm Hinoki Wood** (`primary`) with **Pastel Peach** (`primary-container` and `secondary-container`) over a **Creamy Steam** (`surface`) canvas.

- **Primary:** Warm roasted wood tone for primary actions and key badges.
- **Primary Container / Secondary Container:** Soft pastel peach surfaces for pill buttons, speech bubbles, and cozy highlights.
- **Surface Hierarchy:** Warm cream-peach tonal steps (`surface` → `surface-container-low` → `surface-container`) replace heavy borders and drop shadows.

```yaml
colors:
  light:
    primary: "#8F4C30"
    on-primary: "#FFFFFF"
    primary-container: "#E08E6D"
    on-primary-container: "#4A1C08"
    secondary: "#7A5648"
    on-secondary: "#FFFFFF"
    secondary-container: "#FDCDBB"
    on-secondary-container: "#5A3B2E"
    tertiary: "#006A65"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#58B1AB"
    on-tertiary-container: "#00413E"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#FFF8F6"
    on-background: "#211A17"
    surface: "#FFF8F6"
    surface-dim: "#E5D7D3"
    surface-bright: "#FFF8F6"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#FFF1EC"
    surface-container: "#FAEBE6"
    surface-container-high: "#F4E5E0"
    surface-container-highest: "#EEDFDB"
    on-surface: "#211A17"
    surface-variant: "#F6DDD5"
    on-surface-variant: "#53433D"
    outline: "#86736C"
    outline-variant: "#D9C2BA"
    inverse-surface: "#372F2C"
    inverse-on-surface: "#FCEEE9"
    inverse-primary: "#FFB598"
    shadow: "#000000"
    scrim: "#000000"
  dark:
    primary: "#FFB598"
    on-primary: "#552007"
    primary-container: "#E08E6D"
    on-primary-container: "#4A1C08"
    secondary: "#EBBCAB"
    on-secondary: "#46291D"
    secondary-container: "#603F32"
    on-secondary-container: "#D8AB9A"
    tertiary: "#7DD5CF"
    on-tertiary: "#003734"
    tertiary-container: "#58B1AB"
    on-tertiary-container: "#00413E"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#18120F"
    on-background: "#EEDFDB"
    surface: "#18120F"
    surface-dim: "#18120F"
    surface-bright: "#403734"
    surface-container-lowest: "#130D0A"
    surface-container-low: "#211A17"
    surface-container: "#251E1B"
    surface-container-high: "#302825"
    surface-container-highest: "#3B3330"
    on-surface: "#EEDFDB"
    surface-variant: "#53433D"
    on-surface-variant: "#D9C2BA"
    outline: "#A18C85"
    outline-variant: "#53433D"
    inverse-surface: "#EEDFDB"
    inverse-on-surface: "#372F2C"
    inverse-primary: "#8F4C30"
    shadow: "#000000"
    scrim: "#000000"
```

## Typography

Clean, friendly Korean typography using **Noto Sans KR** across headlines, speech bubbles, and action pills, paired with **Spline Sans Mono** for tabular numeric readouts when needed. Generous line-height ensures effortless readability for beginners.

```yaml
typography:
  display-lg:
    fontFamily: "Noto Sans KR"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 44px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Noto Sans KR"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Noto Sans KR"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Noto Sans KR"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: -0.2px
  title-md:
    fontFamily: "Noto Sans KR"
    fontSize: 17px
    fontWeight: 700
    lineHeight: 24px
    letterSpacing: -0.1px
  body-lg:
    fontFamily: "Noto Sans KR"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Noto Sans KR"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Noto Sans KR"
    fontSize: 16px
    fontWeight: 700
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "Noto Sans KR"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 18px
    letterSpacing: 0px
  label-sm:
    fontFamily: "Noto Sans KR"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0px
  mono-md:
    fontFamily: "Spline Sans Mono"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 18px
    letterSpacing: 0px
```

## Layout & Spacing

Mobile-first single-column layout sized for a `390x844` Toss mini-app viewport. An 8px base grid (with 4px half-steps) keeps top bar pills, the 70%-height center character stage, and bottom action pills balanced with generous breathing room.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 12px
  gutter-lg: 16px
  gutter-xl: 24px
  section: 32px
  page-margin: 20px
```

## Elevation & Depth

Soft, tactile depth inspired by 3D clay and warm wood. Primary pill buttons and speech bubbles use gentle, warm-tinted ambient shadows (`0 8px 20px -4px rgba(143, 76, 48, 0.14)`) and subtle tonal surface shifts rather than harsh dark borders.

## Shapes

Pillowy, approachable corners throughout: full pills (`9999px`) for top status chips and primary action buttons, and generous rounded corners (`24px`–`28px`) for speech bubbles and bottom sheets.

```yaml
rounded:
  sm: 8px
  DEFAULT: 12px
  md: 16px
  lg: 24px
  xl: 28px
  full: 9999px
```

## Motion & Micro-interaction

Gentle, soothing motion that feels like rising sauna steam and soft clay squish. Button presses scale down slightly (`0.97`) with a snappy 120ms curve; bottom sheets glide up smoothly in 260ms.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 260ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 180ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Warm, comforting, and unhurried. Speaks in polite, friendly Korean (`해요체`) like a gentle sauna companion ("오늘도 고생 많았어요!").
- **Clarity for beginners:** Short, concrete Korean labels with zero jargon ("장작 넣기", "간식 주기", "방·소품 바꾸기").
- **Numbers:** Tabular numerals for temperature (`42°C`) and warmth score (`온기 120`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Modal** → `@components/modal.html` — `modal-standard`, `modal-alert`, `modal-drawer`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
