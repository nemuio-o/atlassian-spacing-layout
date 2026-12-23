---
name: atlassian-spacing-layout
description: Design and implement spacing, grids, and page layouts using Atlassian Design System (ADS). Use when applying Atlassian's 8px base space tokens (space.0 to space.1000 and space.negative.*), Stack and Inline primitives, Bleed, Foundations Grid (xxs to xl, fixed-wide 1296px, fixed-narrow 864px, fluid), or @atlaskit/navigation-system/layout page regions.
license: MIT
metadata:
  author: nemuio-o
  version: "1.0.0"
  source: "https://atlassian.design/foundations/spacing"
---

# atlassian-spacing-layout

Apply Atlassian Design System (ADS) 8px percentage-based space tokens, layout primitives, responsive grid rules, and navigation-system page architecture.

## When to Use

- Designing or coding Atlassian-style web apps with `@atlaskit/tokens`, `@atlaskit/primitives` (`Stack`, `Inline`, `Bleed`), or `@atlaskit/navigation-system/layout`
- Selecting exact `space.*` tokens (`--ds-space-*`) and negative space tokens across Small, Medium, and Large UI tiers
- Setting up Atlassian responsive breakpoints (`xxs` through `xl`), gutters, margins, and max-widths (`1296px` / `864px` / Fluid)
- Avoiding mismatches between Foundations Grid and deprecated `@atlaskit/grid`

## Core Principles

1. **8px base unit (`space.100`) named by percentage**: Token suffixes express percentage of the 8px base unit (`space.025` = 25% = 2px, `space.200` = 200% = 16px, `space.1000` = 1000% = 80px).
2. **Proximity and consistency drive hierarchy**: Use identical spacing for sibling items, tighter spacing for related elements, and larger tokens to separate distinct sections.
3. **Viewport-driven breakpoints**: Breakpoints evaluate full viewport width, not the remaining main-content width after sidebars or panels open.
4. **Apply grid only to main content**: Never apply the page grid to navigation bars or side panels, and use `space` tokens (not grid columns) to space small controls like buttons or icons.

## Complete Spacing Scale (`space.*`)

| Token | CSS Variable | Multiplier | rem | px | Official Tier & Usage |
| --- | --- | --- | --- | --- | --- |
| `space.0` | `--ds-space-0` | `0x` | `0rem` | `0px` | Small (0-8px): Compact UI, zero gap |
| `space.025` | `--ds-space-025` | `0.25x` | `0.125rem` | `2px` | Small: Micro adjustments, compact badges |
| `space.050` | `--ds-space-050` | `0.5x` | `0.25rem` | `4px` | Small: Icon-to-text gap, tight inputs |
| `space.075` | `--ds-space-075` | `0.75x` | `0.375rem` | `6px` | Small: Compact controls, table cells |
| `space.100` | `--ds-space-100` | `1x` | `0.5rem` | `8px` | Small: Base unit, button groups, dropdown offset |
| `space.150` | `--ds-space-150` | `1.5x` | `0.75rem` | `12px` | Medium (12-24px): Mobile/tablet grid gutter, button padding |
| `space.200` | `--ds-space-200` | `2x` | `1rem` | `16px` | Medium: Desktop gutter, mobile margin, card padding |
| `space.250` | `--ds-space-250` | `2.5x` | `1.25rem` | `20px` | Medium: Spacious component spacing |
| `space.300` | `--ds-space-300` | `3x` | `1.5rem` | `24px` | Medium: Vertical card spacing, section gap |
| `space.400` | `--ds-space-400` | `4x` | `2rem` | `32px` | Large (32-80px): Desktop outer margin, section gap |
| `space.500` | `--ds-space-500` | `5x` | `2.5rem` | `40px` | Large: Page-level vertical rhythm |
| `space.600` | `--ds-space-600` | `6x` | `3rem` | `48px` | Large: Major layout separation |
| `space.800` | `--ds-space-800` | `8x` | `4rem` | `64px` | Large: Hero / header separation |
| `space.1000` | `--ds-space-1000` | `10x` | `5rem` | `80px` | Large: Maximum layout spacing |

- **Negative tokens (code only, 9 tokens)**: `space.negative.025` (`-2px`) through `space.negative.400` (`-32px`) (`025`, `050`, `075`, `100`, `150`, `200`, `250`, `300`, `400`). Prefer the `Bleed` primitive before reaching for negative space tokens.

## Foundations Grid and Page Layout

### Responsive Grid Breakpoints

| Breakpoint | Device | Viewport Width | Columns | Gutter | Margin |
| --- | --- | --- | --- | --- | --- |
| `xxs` | Mobile | `320 - 479 px` | `2` | `space.150` (`12px`) | `space.200` (`16px`) |
| `xs` | Tablet | `480 - 767 px` | `6` | `space.150` (`12px`) | `space.200` (`16px`) |
| `s` | Tablet | `768 - 1023 px` | `6` | `space.150` (`12px`) | `space.200` (`16px`) |
| `m` | Desktop | `1024 - 1439 px` | `12` | `space.200` (`16px`) | `space.400` (`32px`) |
| `l` | Desktop | `1440 - 1767 px` | `12` | `space.200` (`16px`) | `space.400` (`32px`) |
| `xl` | Desktop | `1768+ px` | `12` | `space.200` (`16px`) | `space.400` (`32px`) |

- **Max-width modes**: **Fixed-wide (default)** = `1296px` (including margins), **Fixed-narrow** = `864px` (including margins; required for long-form articles/blogs), **Fluid** = uncapped (for Kanban boards and whiteboards, never structured dashboards).
- **Page Regions (`@atlaskit/navigation-system/layout`)**:
  - `<Root>` contains `<Banner>`, `<TopNav>` (default height `56px`), `<SideNav>` (default `320px`, min `240px`; overlays on `xxs`-`s`, inline on `m`-`xl`), `<Main>` (min `320px`, hosts `<PanelLayout>`), and `<ChatPanel>`.
  - `<PanelLayout>` default widths: `xxs-s: 320px`, `m-l: 400px`, `xl: 500px` (min `320px`, falls back to overlay when space is tight).
  - Shrink priority on window resize: `Main` -> `Panel` -> `ChatPanel` -> `SideNav`.

## Implementation Pattern (Primitives & Tokens)

```tsx
import { Stack, Inline } from '@atlaskit/primitives';
import { token } from '@atlaskit/tokens';

<Stack space="space.300">
  <Inline space="space.100" alignBlock="center" shouldWrap>
    <span>Status</span>
    <span>Active</span>
  </Inline>
</Stack>
```

## Verification Checklist

- [ ] Spacing uses `space.*` tokens or `--ds-space-*` CSS variables, never raw pixel numbers
- [ ] `Stack` (vertical) and `Inline` (horizontal) primitives handle component spacing; `Bleed` is evaluated before negative tokens
- [ ] Long-form reading layouts use `fixed-narrow` (`864px`), not `fixed-wide` (`1296px`)
- [ ] Grid is applied only inside `<Main>`, not to `<TopNav>`, `<SideNav>`, or panels
- [ ] Content containers stay inside columns and never spill into gutters or margins

## Gotchas

- **Foundations Grid vs. Deprecated `@atlaskit/grid`**: Legacy `@atlaskit/grid` uses 12 fixed columns across all breakpoints with `wide = 1128px` and `narrow = 744px`, whereas current Foundations Grid uses 2/6/12 columns with `1296px` and `864px`. Do not mix values from both specs.
- **Safari + VoiceOver list bug on `<Inline as="ul">`**: Setting `list-style-type: none` removes list semantics in Safari/VoiceOver. Pair with `role="list"` or `&::marker { fontSize: '0' }`.
- **Do not unmount `<PanelLayout>` panels on close**: Unmounting resets the user's custom resized panel width.
- **`SideNavFooter` requires `SideNavBody`**: Omit `SideNavBody` and `SideNavFooter` will not stick to the bottom of the sidebar.

## Primary Sources

- [Spacing - Atlassian Design System](https://atlassian.design/foundations/spacing)
- [Grid Foundations - Atlassian Design System](https://atlassian.design/foundations/grid)
- [Navigation System Layout - Atlassian Design System](https://atlassian.design/components/navigation-system/layout/examples)
- [Stack & Inline Primitives - Atlassian Design System](https://atlassian.design/components/primitives/stack/usage)
- [All Tokens - Atlassian Design System](https://atlassian.design/components/tokens/all-tokens)
