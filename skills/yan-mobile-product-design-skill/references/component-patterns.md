# Mobile Product Component Patterns

## Contents

- Buttons
- Forms and selection
- Navigation and lists
- Alerts, notifications, and modals
- Application patterns
- Screen composition checklist

## Buttons

Use four hierarchy levels: solid, outlined, soft, and ghost.

- Standard height: 56 px.
- Compact height: 44 px.
- Default horizontal padding: 32 px standard, 24 px compact.
- Icon-label gap: 12 px standard, 8 px compact.
- Default icon: 24 px standard, 20 px compact.
- Radius: 8 px unless the surrounding component requires a pill.

Support no icon, leading icon, trailing icon, and loading variants. Implement normal, pressed or hover where relevant, loading, and disabled states. For full-width mobile actions, preserve the height and stretch the width within page insets.

Use one solid primary action per decision region. Use outlined for a meaningful alternative, soft for low-risk contextual actions, and ghost for tertiary or toolbar actions.

## Forms and Selection

The source includes text, password, date, search, and textarea fields with explicit normal, focused, typing, filled, success, and error states.

- Typical visible control height: 52-56 px.
- Use a persistent label when the value or validation context matters.
- Show helper or error copy below the field; do not encode errors through border color alone.
- Use red for errors and green for success.
- Keep search fields compact and place the search icon inside the field.
- Provide password visibility control with an accessible label.
- Use appropriate native keyboard and content types in implementations.

Selection controls from the source:

- Checkbox touch area: 28 x 28 px around a compact mark.
- Radio: 20 x 20 px visual control with a larger touch target.
- Switch: 32 x 20 px visual track with a larger touch target.
- Calendar day: 40 x 40 px.

Include normal, active, error, hover or pressed, and disabled states where applicable.

## Navigation and Lists

- Bottom navigation reference height: 84 px including breathing room and safe-area treatment.
- Use an icon plus short label for primary destinations.
- Distinguish the active destination through color and icon state, not layout movement.
- List rows commonly range from 50 to 84 px; increase height when secondary text or status is present.
- Use dividers or spacing rather than wrapping every row in a card.
- Keep back, title, and contextual actions in a stable top bar.

Use tabs for sibling views such as attendance history categories. Use a compact active indicator and keep labels on one line when possible.

## Alerts, Notifications, and Modals

### Alerts

Use semantic variants for primary information, success, warning, danger, and neutral messages. Combine background tint, icon, title or concise copy, and optional action. Keep inline alerts close to the field or section they describe.

### Toasts

Reference size is approximately 289 x 74 px. Support a close control or time indicator. Keep toast copy brief and avoid stacking multiple toasts over critical navigation.

### Modals and sheets

Use modals for focused confirmation or short transactions. Use a sheet or full page for long forms.

- Add a scrim and trap focus on web implementations.
- Use a clear title, concise consequence, and ordered actions.
- Put the safe or cancel action before the destructive action in left-to-right layouts.
- Require confirmation for logout, destructive changes, irreversible submission, and other consequential actions.

## Application Patterns

Treat these as reusable structures, not source-product features. Select only patterns relevant to the product being designed.

### Onboarding and authentication

Use one clear value proposition per onboarding page, visible progress, and a single forward action. Keep login and registration forms focused; preserve labels, validation, password visibility, recovery, loading, and success states.

### Home and dashboards

Prioritize the user's next action, current status, and recent progress. Keep headers compact and use grouped lists or quiet surfaces instead of promotional card walls.

### Lists and detail pages

Use 50-84 px rows for scannable content. Show title, metadata, state, and a clear disclosure or contextual action. Maintain stable information hierarchy between list and detail views.

### Profiles and settings

Use a compact identity header followed by unframed settings groups or list rows. Separate account, preference, privacy, support, and destructive actions. Require confirmation for logout and account deletion.

### Search and filters

Place search in a 52-56 px field and expose active filters as removable chips or a compact filter sheet. Preserve query, loading, no-result, error, and clear-all states.

### Transactions and submissions

Separate key value, source, destination, date, status, and reference when relevant. Present totals or consequences near the primary confirmation action. Use a review step before irreversible submission.

### Empty and failure states

Include empty list, offline or generic failure, validation failure, and retry behavior. Give the user a recovery action rather than explanatory artwork alone.

## Screen Composition Checklist

- Establish safe area, top bar, scroll region, and bottom navigation or action region.
- Use 20 px outer insets and the 8 px spacing rhythm.
- Keep one clear page title and one primary action.
- Use section headings only when they improve scanning.
- Verify every dynamic label fits at narrow mobile widths.
- Check loading, empty, error, success, disabled, and destructive states.
- Verify interactive targets are at least 44 x 44 px even when the visual control is smaller.
- Keep status labels paired with text or icons and meet contrast requirements.
