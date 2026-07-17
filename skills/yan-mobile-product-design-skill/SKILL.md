---
name: yan-mobile-product-design-skill
description: Apply a reusable 375 px mobile visual system, layout rules, and component behavior extracted from a completed product design. Use when Codex designs, implements, audits, or restyles mobile app screens, prototypes, specifications, or frontend code involving onboarding, authentication, home dashboards, lists, detail pages, profiles, settings, forms, search, cards, navigation, alerts, empty states, and modals. Treat source scenarios as design evidence rather than as the target business domain.
---

# Yan Mobile Product Design

Create practical mobile product interfaces with compact density, Manrope typography, red brand emphasis, clear status colors, and reusable application patterns. Apply the component system without inheriting any source product's business domain.

## Start With The References

Read [references/design-system.md](references/design-system.md) for every design or implementation task.

Also read [references/component-patterns.md](references/component-patterns.md) when the task includes navigation, buttons, forms, alerts, modals, lists, cards, profiles, authentication, search, or responsive layout.

## Workflow

1. Identify the screen family, user goal, primary action, data density, and required states.
2. Select tokens from `design-system.md`; do not invent a parallel palette or type scale.
3. Build on the 375 px reference canvas while using responsive constraints for other mobile widths.
4. Compose the screen from the closest patterns in `component-patterns.md`.
5. Include the relevant default, active, loading, disabled, success, error, empty, and confirmation states.
6. Check hierarchy, touch targets, text fitting, scrolling, safe areas, contrast, and localization.
7. Report deliberate departures from the reference system and explain the product reason.

## Non-Negotiable Rules

- Use Manrope as the product font; use an appropriate CJK fallback when Manrope lacks required glyphs.
- Treat `#E74C3C` as the primary action color and `#9B59B6` as a secondary accent.
- Use white or very light neutral surfaces with dark neutral text. Reserve saturated color for actions, states, highlights, and small branded regions.
- Use 20 px as the default horizontal page inset on a 375 px canvas. Use 16 px for denser or nested regions.
- Use an 8 px spacing rhythm, with 4 px for optical or micro spacing.
- Use 8 px as the default control and card radius. Use 12-16 px only for larger sheets or featured surfaces.
- Use 24 px as the default icon box and at least 44 x 44 px for icon-only touch targets.
- Keep one obvious primary action per decision region. Use solid, outlined, soft, and ghost hierarchy deliberately.
- Include validation, disabled, loading, success, empty, and destructive confirmation states when the workflow requires them.
- Localize content instead of copying sample language.
- Do not assume the target product belongs to any business domain represented in the source design.

## Output Expectations

For design specifications, provide tokens, component states, measurements, and behavior. For code, centralize tokens and reusable components instead of scattering literal values. For audits, separate design fidelity issues from accessibility or platform improvements.
