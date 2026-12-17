# 07 — Design System

## 7.1 Design direction

WORKNEST uses a restrained, professional visual language intended to feel clear, dependable and contemporary. The system balances dark structural colours with muted teal and light neutral surfaces.

## 7.2 Colour palette

| Token | Hex | Intended use |
|---|---|---|
| Deep Slate | `#202B35` | Primary dark surfaces, strong text |
| Blue Grey | `#405C62` | Secondary emphasis and supporting UI |
| Soft Teal | `#77A69B` | Accent and interactive emphasis |
| Mist Green | `#E7EDE8` | Soft backgrounds and subtle grouping |
| Off White | `#FAFAF7` | Main light surface |

Use colour with sufficient contrast. Exact text/background pairings must be checked against WCAG contrast requirements before implementation.

## 7.3 Typography

| Typeface | Role |
|---|---|
| Manrope | Headings and prominent display text |
| Inter | Body text, labels and interface controls |
| Source Serif 4 | Editorial emphasis and selected long-form content |

Use a consistent type scale and avoid using decorative styles for functional labels.

## 7.4 Component principles

- Establish consistent button hierarchy for primary, secondary and text actions.
- Provide visible hover, focus, pressed and disabled states where applicable.
- Keep form labels persistent and clearly associated with their fields.
- Use consistent spacing, radius and alignment across cards and sections.
- Reuse navigation, status, table and modal patterns.
- Ensure focus indicators are not dependent on colour alone.

## 7.5 Interaction states

| Component | States to design |
|---|---|
| Buttons | Default, hover, pressed, focus, disabled |
| Inputs | Default, hover, focus, error, disabled |
| Navigation | Default, hover, active |
| Status labels | Distinct status styles with readable text |
| Cards | Default and interactive hover where clickable |
| Dialogs | Open, close and validation/confirmation states |

## 7.6 Accessibility considerations

- Check colour contrast for text, icons and control boundaries.
- Do not communicate status by colour alone.
- Provide keyboard focus indicators.
- Use readable text sizes and adequate touch targets.
- Ensure form errors are described in text.
- Validate screen-reader names and semantic structure in implementation.

## 7.7 Source

[WORKNEST Figma file](https://www.figma.com/design/OFBbhgv9awLglWVtZvPpnf/WORKNEST) — see Design System and Brand Identity pages.
