# Hermes Lemon UI — DESIGN.md (Sprint 01)

This document is the single source of truth for all token usage. Any value not defined here is a magic number and must be rejected in code review.

## Token Usage Rules (Non-Negotiable)

### Colors
- Use only `--color-*` variables.
- Never hardcode hex values outside :root.
- Accent color (#f9bd2b) is reserved for primary CTAs and Finjan.

### Spacing
- Every spacing value must be `var(--spacing-N)` where N is an even integer from the scale: 1, 2, 3, 4, 5, 6, 8.
- 4px grid is sacred. No 3px, 5px, 7px, 10px, 14px, 18px, 22px, etc.

### Typography
- Base font size is 15px.
- Use system font stack only.

### Borders & Shadows
- Border: always `var(--border)` (2px solid #151515) or `var(--border-thin)`.
- Shadow: always `var(--shadow-card)`, `var(--shadow-card-sm)`, or `var(--shadow-hover)`.
- Radius: `var(--radius)` or `var(--radius-sm)`.

### Mascot (Finjan & Matcha)
- Finjan primary color: `--mascot-finjan-primary`
- Finjan must always render with large expressive eyes (via emoji or SVG), subtle blush, and playful steam when in success state.
- Placement rules:
  - TopBar status indicator (32–48px)
  - Empty states (64px+)
  - Agent health card (48px)
- Matcha is secondary and only used when two mascots are required.

### Component Rules
- Button: always uses `.btn` + modifier classes. Never inline padding or colors.
- Card: always `.card`. No custom box-shadow or border.
- All components must pass the visual regression checklist defined in the sprint file.

## PostHog Lemon References Used
- LemonButton patterns: github.com/PostHog/posthog PR #11093, #26821
- LemonInput / LemonTag / LemonCallout: frontend/src/lib/lemon-ui/
- Color & accent decisions cross-checked against PapaHTMLSpec :root (lines 9-40)

Any deviation from these rules requires an update to this DESIGN.md and re-execution of the token audit gate.