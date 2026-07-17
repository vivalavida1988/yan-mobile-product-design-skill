# Extracted Mobile Product Design System

## Contents

- Source and interpretation
- Foundations
- Color
- Typography
- Spacing and layout
- Shape, elevation, and icons
- Accessibility and adaptation

## Source and Interpretation

This system was extracted from a completed community mobile product design in Sketch format version 168. The archive contains 3 pages, 41,573 traversed layers, 2,505 symbol masters, and 159 detected mobile screens. The primary product canvas is 375 px wide, commonly 812, 857, 869, or 951 px tall.

The source has no registered shared color or text styles. Values are embedded in layers and symbols. Therefore:

- Treat explicit product usage and the named typography specimen as strong evidence.
- Treat isolated legacy values and third-party showcase fragments as weak evidence.
- The component page includes a generic sample palette (`#0010F7`, `#C903FF`) that conflicts with the completed Absensi screens. Use it only as evidence for semantic color structure, not brand identity.

## Foundations

The visual character is compact, friendly, operational, and status-driven. Screens prioritize repeated actions, forms, lists, dashboards, status changes, and confirmations over decorative presentation.

Use these principles:

- Keep information scannable and actions close to the relevant data.
- Use clean white surfaces and modest borders or shadows.
- Use color to communicate state and action, not as a full-screen wash.
- Keep headers and section titles compact; this is an application, not a marketing page.

## Color

### Product palette

| Token | Value | Use |
| --- | --- | --- |
| `brand-primary` | `#E74C3C` | Primary actions, active state, key highlights |
| `brand-primary-hover` | `#F38276` | Pressed, hover, or lighter branded emphasis |
| `brand-primary-soft` | `#FDE5E3` | Tinted backgrounds, selected rows, status containers |
| `brand-secondary` | `#9B59B6` | Secondary product family or accent |
| `success` | `#8AC53E` | Completion and positive state |
| `warning` | `#F0B559` | Pending or caution state |
| `danger` | `#E74C3C` | Errors and destructive actions; distinguish by copy and icon |
| `info` | `#3085FE` | Informational state; use soft tint for backgrounds |
| `surface` | `#FFFFFF` | Main screen, cards, fields, sheets |
| `surface-subtle` | `#F3F5F9` | Grouped sections and quiet backgrounds |
| `border` | `#DFE6E9` | Dividers and default field borders |
| `border-strong` | `#B2BEC3` | Emphasized neutral outline |
| `text-primary` | `#313638` | Main text |
| `text-secondary` | `#636E72` | Secondary text and metadata |
| `text-muted` | `#B2BEC3` | Placeholders and disabled metadata |
| `ink` | `#111314` | Highest-contrast labels and icons |

Use white text on saturated action colors. Do not rely on color alone for status; pair it with a label and, where useful, an icon.

## Typography

Use Manrope. The source typography specimen explicitly defines these mobile roles:

| Role | Size / line height | Weight | Typical use |
| --- | --- | --- | --- |
| `display` | 48 / 64 | 800 | Rare campaign or onboarding emphasis |
| `heading-1` | 32 / 48 | 700 | Major page moment, not routine headers |
| `heading-2` | 24 / 40 | 700 | Prominent section or modal title |
| `heading-3` | 20 / 32 | 700 | Page title and key value |
| `body-large` | 16 / 24 | 400 or 700 | Primary body, button labels, important rows |
| `body-medium` | 14 / 20 | 400 or 700 | Default interface copy |
| `body-small` | 12 / 16 | 400 or 700 | Metadata, helper and status text |
| `caption` | 10 / 16 | 400 or 700 | Dense labels and secondary annotations |

Use regular for reading, medium or bold for emphasis, and bold for headings and key values. Avoid oversized type in routine app chrome. Do not use negative letter spacing.

## Spacing and Layout

- Reference canvas: 375 px wide.
- Default horizontal inset: 20 px; dense or nested inset: 16 px.
- Base rhythm: 8 px.
- Micro spacing: 4 px.
- Common gaps: 8, 12, 16, 20, 24, and 32 px.
- Full-width content region at 20 px insets: 335 px.
- Keep bottom actions above the platform safe area; allow content to scroll beneath fixed action regions only when visually separated.
- Favor one-column mobile flow. Use two columns only for compact, comparable cards such as products or status tiles.

Scale horizontal insets responsively on wider devices, but do not scale font sizes with viewport width.

## Shape, Elevation, and Icons

### Radius

- 8 px: default field, button, alert, card, and compact container.
- 4-6 px: tiny chips or dense controls.
- 12-16 px: modal, bottom sheet, large card, or featured surface.
- Full radius: avatar, dot, circular icon control, or pill status.

### Elevation

Use elevation sparingly. Preferred patterns from the source include:

- Quiet card: `0 2px 16px rgba(0,0,0,0.05)`.
- Floating or focused action: `0 0 8px rgba(231,76,60,0.24)`.
- Modal: `0 8px 20px rgba(0,0,0,0.15)` plus a scrim.

Avoid decorative shadows on every container.

### Icons

- Default visual box: 24 x 24 px.
- Compact icons: 16-20 px.
- Icon-only touch target: at least 44 x 44 px.
- Use Remix-style outline icons consistently; use filled variants to signal selected navigation only when the pair exists.
- Do not mix multiple icon families in one flow.

## Accessibility and Adaptation

- Maintain at least 4.5:1 contrast for normal text and 3:1 for large text and essential UI graphics.
- Do not set disabled controls by opacity alone; retain readable labels and remove misleading affordance.
- Support text expansion without clipping button labels or overlapping adjacent content.
- Use native safe areas and input behavior for the target platform.
- Preserve the design language while improving any inaccessible source value; document the deviation.
