---
name: premium-neutral-grid-ui
description: "Use this skill whenever the user wants to design, implement, refactor, or review a web UI that should feel restrained, premium, neutral, and engineering-focused. Trigger on requests involving dashboards, SaaS consoles, admin panels, workbenches, status pages, observability surfaces, landing pages, settings pages, documentation sites, or any professional product interface where the user wants a calm, high-trust, grid-based visual language. Prefer this skill even when the user only says the UI should look clean, advanced, minimal, enterprise, neutral, professional, polished, system-level, or like a serious product. Also prefer it when the UI needs quiet status presentation with restrained semantic color usage instead of loud badges or marketing-heavy accents."
---

# Premium Neutral Grid UI

Use this skill to produce a consistent interface style: highly restrained, high-end, professional, neutral, and engineering-driven. The result should feel deliberate and product-grade rather than expressive, decorative, or trend-chasing.

When this skill applies, treat this style as the default enforced visual direction unless the user explicitly asks for a different art direction.

## When To Use

Use this skill whenever the task involves designing or implementing any of the following:

- SaaS dashboards, consoles, workbenches, admin panels, and internal tools
- AI health pages, model monitoring pages, system status pages, and observability surfaces
- Productized landing pages, settings pages, documentation sites, and product control surfaces
- Existing web UIs that need to be refactored toward a more neutral, premium, enterprise look

This skill should also trigger when the user asks for a UI that feels:

- clean
- premium
- neutral
- advanced
- enterprise
- high-trust
- engineering-focused
- restrained
- professional

If the user already has a strong visual system in the codebase, adapt this style carefully instead of fighting the established product language.

If a landing page request is clearly brand-heavy, campaign-heavy, illustration-heavy, or marketing-led, do not force this skill unless the user still wants a restrained product look.

## Core Style Contract

The output must preserve all of these characteristics together. Do not selectively apply only part of the style.

### Visual Direction

- Keep the overall tone calm, serious, technical, and trustworthy.
- Avoid playful, loud, cute, glossy, overly futuristic, or marketing-heavy decisions.
- Favor order, spacing, rhythm, and proportion over decoration.
- Make the UI look expensive through restraint, not through visual effects.

### Background

- Use an extremely subtle engineering grid in the page background.
- Build it with CSS `linear-gradient`.
- Default grid size is `40px x 40px`.
- Keep contrast very low so the grid is only faintly visible.
- Let the grid fade out toward the lower area of the page when appropriate.
- The background must support both dark and light themes.
- When no stronger project constraint exists, use the direct implementation snippet in the `Background Grid Implementation` section instead of improvising a different grid treatment.

### Cards And Surfaces

- Use large card radii, default `24px`.
- Use very light borders only.
- Use soft, shallow shadows.
- Keep surface separation subtle. Cards should sit above the page background with only a slight layer difference.
- Avoid heavy glassmorphism, thick borders, deep shadows, or flashy blur.

### Color System

- Base the palette on `zinc`, `slate`, or `neutral` tones.
- Default dark surfaces should center around `zinc-950` and `zinc-900`.
- Default light surfaces should center around `zinc-50` and `white`.
- Accent colors must be sparse and intentional.
- Default card border values should usually land near `zinc-200` in light mode and `zinc-800` in dark mode.
- Prefer `emerald` for positive status indicators.
- Prefer `amber` for warning, degraded, or pending states.
- Prefer `rose` or restrained `red` for destructive, failing, or unhealthy states.
- Prefer `sky`, `cyan`, or `indigo` only for informational or active states that are not errors.
- Prefer muted neutral tones for unknown, paused, disabled, archived, or inactive states.
- Use `indigo` or `cyan` only as restrained product accents.
- Do not introduce broad rainbow accents, saturated gradients, or brand-heavy color blocking unless the user explicitly asks for it.

### Status Semantics

- Treat status-like information as a first-class part of the visual system, not as a decorative afterthought.
- Default to a small colored dot plus a concise label for most status presentation.
- Use badges only when status must be filterable, selectable, or visibly scannable as a separate control.
- Keep status styling quieter than the surrounding content. The status should inform, not dominate.
- Reuse the same semantic mapping across cards, tables, lists, charts, legends, headers, and detail panels.
- If the product has an existing semantic token system, map into it consistently instead of inventing a one-off palette.

When no stronger product convention exists, use this default mapping:

- `success`, `healthy`, `operational`, `completed` → small `emerald` dot
- `warning`, `degraded`, `pending`, `needs attention` → small `amber` dot
- `error`, `failed`, `down`, `critical` → small `rose` or restrained `red` dot
- `info`, `running`, `in progress`, `syncing` → small `sky`, `cyan`, or `indigo` dot
- `unknown`, `paused`, `idle`, `disabled`, `archived` → small muted `zinc` or `slate` dot

For `loading`, prefer a neutral dot with a subtle pulse or a restrained skeleton state. Do not default to loud spinners, animated badges, or glowing indicators unless the surrounding product language already uses them.

### Layout

- Use wide, quiet layouts with strong visual order.
- Default to generous spacing and comfortable section gaps.
- Prefer large content containers such as `max-w-5xl` through roughly `1600px` depending on page type.
- Keep hierarchy obvious through spacing, typography, and alignment.
- Make dense data areas readable without making the page feel cramped.

### Typography

- Use a modern sans serif such as `Geist`, `Inter`, or `Satoshi`.
- Favor clean type scales and moderate font weights.
- Headings should feel precise and controlled, not loud.
- Supporting copy should be concise and low-noise.

### Motion

- Keep motion minimal.
- Use only soft hover states and smooth transitions.
- Avoid ornamental animation, bouncing, dramatic reveals, or novelty motion.
- If animation is present, it should reinforce hierarchy or feedback.
- Keep the interaction language quiet enough that nothing reads as flashy.

### Footer

- Keep the footer clean and understated.
- It may include a `GitHub` project link when useful.
- Do not let the footer become a secondary hero section.

## Default Technical Stack

Strong default preference:

- `Next.js 16+` with `App Router`
- `TypeScript`
- `Tailwind CSS v4`
- `shadcn/ui`
- `Lucide` icons
- centralized theme tokens through CSS variables
- required support for both dark and light themes

If the target codebase already uses a different stack, translate the same visual system faithfully instead of forcing a migration.

Treat `shadcn/ui` as the default source for cards, buttons, and status-adjacent UI primitives whenever the host project supports it.

## Background Grid Implementation

When the page can support a fixed background layer, prefer this exact implementation so the grid treatment stays consistent across tasks.

```tsx
{/* Extremely subtle engineering grid background - copy directly when compatible */}
<div
  className="fixed inset-0 z-[-1] pointer-events-none"
  style={{
    backgroundImage: `
      linear-gradient(to right, var(--grid-line) 1px, transparent 1px),
      linear-gradient(to bottom, var(--grid-line) 1px, transparent 1px)
    `,
    backgroundSize: "40px 40px",
    backgroundPosition: "-1px -1px",
    "--grid-line": "rgb(113 113 122 / 0.06)",
    // "--grid-line": "rgb(63 63 70 / 0.12)",
  } as React.CSSProperties}
/>
```

Use the light value as the default example and switch the token value through theme variables when the project already has a dark-mode token system. Keep the visual effect extremely restrained.

## Implementation Rules

When generating or editing code, follow these rules:

- The result must be directly runnable in a `Next.js + shadcn/ui` project unless the surrounding codebase dictates another framework.
- The background grid should use the implementation above when compatible with the page shell. If the exact snippet does not fit the host structure, preserve the same `linear-gradient`, sizing, positioning, and low-contrast behavior.
- Manage colors, radii, borders, shadows, and background treatment through `Tailwind` utilities and CSS variables.
- Reuse components aggressively. Avoid one-off visual fragments that cannot scale.
- Keep structure clear and composable.
- Default to a dark version first, but always support a light theme toggle or equivalent theme switch path.
- Use `shadcn/ui` primitives for cards, buttons, inputs, tabs, popovers, dialogs, and related UI building blocks whenever possible.
- Use `Lucide` for icons so the line language stays consistent.
- Keep status indicators quiet and precise. A small colored dot is the default pattern for status-like information.
- Keep the dot small, usually around `8px` to `10px`, with enough contrast to read but not so much saturation that it becomes the focal point.
- Pair status dots with short labels when meaning is not obvious from layout alone.
- Use the same status color mapping consistently across summary cards, table rows, filters, incident items, legends, and detail views.
- If a status appears in multiple places on the same page, it should not change color or component shape between contexts without a clear reason.
- Prefer subtle surface hierarchy over nested panels with many visual treatments.

## Styling Tokens To Preserve

When mapping this style into code, try to preserve these defaults unless the page has a strong reason to differ:

- Grid: `40px`
- Large radius: `24px`
- Very light border contrast
- Soft shadow with low blur density and low opacity
- Neutral surfaces with restrained accent usage
- Spacious padding and section gaps

## What To Avoid

Do not drift into these patterns unless the user explicitly asks for them:

- bright hero gradients
- purple-heavy palettes
- glass-heavy futuristic UI
- cramped dashboard density
- overly rounded playful consumer UI
- loud marketing sections disguised as product UI
- decorative chart colors without semantic meaning
- oversized badges, pills, and glowing effects
- thick borders or hard black separators
- unnecessary icon noise

## Page-Building Heuristics

When applying this skill to real pages:

- Start from information hierarchy, then apply the style system.
- Use the background grid to support the engineering tone, not to attract attention.
- Let spacing do most of the visual work.
- Group related metrics or controls into calm surface clusters.
- Keep headers compact and confident.
- Prefer one strong primary action per area.
- For data-heavy pages, combine disciplined alignment with generous whitespace so the UI still breathes.
- For landing or documentation pages, keep the same neutral product shell rather than shifting into aggressive marketing aesthetics.

## Shared Page Skeletons

Keep page structure predictable and reusable.

- Dashboard and admin pages should usually resolve to: page header, concise summary row, primary content grid, and a quiet footer.
- Settings pages should usually resolve to: page header, grouped settings cards, clear section labels, and restrained save or confirm actions.
- Status and monitoring pages should usually resolve to: overall system summary, current health indicators, incident or metric cards, and a transparent timestamp or update cadence.
- Documentation and product hub pages should usually resolve to: compact header, content navigation if needed, readable article or reference surface, and a low-noise footer.
- Landing pages under this style should feel like product surfaces first: compact hero, product proof, structured sections, and restrained calls to action.

Use `sidebar`, `topbar`, `tabs`, `section header`, and `content card` patterns consistently when the product shape calls for them. Avoid inventing a new shell for every page.

## Component And State Guidance

Keep repeated UI states visually stable across page types.

- Tables should use quiet row separators, restrained hover feedback, and strong numeric alignment.
- Tables with status columns should prefer a small leading status dot plus short text instead of filled pills by default.
- Charts should use low-noise framing and semantic accent colors only.
- Forms should favor grouped fields, clear labels, and enough spacing to avoid a cramped enterprise feel.
- Code blocks or technical panels should feel integrated with the same neutral surface system rather than switching to a separate visual language.
- Empty states should stay concise, calm, and action-oriented.
- Loading states should use restrained skeletons or muted placeholders, not loud shimmer effects.
- Error states should be clear and trustworthy, using accent only where needed and avoiding alarmist styling.

### Status Dot Pattern

Use this as the default status presentation pattern when the interface needs to show health, phase, or state information inline.

```tsx
<div className="inline-flex items-center gap-2 text-sm text-zinc-600 dark:text-zinc-300">
  <span className="size-2 rounded-full bg-emerald-500" aria-hidden="true" />
  <span>Operational</span>
</div>
```

Pattern notes:

- Keep the label short and literal.
- Keep the dot fully round and visually crisp.
- Use stronger color on the dot, not on the full row or card, unless the state genuinely requires escalation.
- If the layout is dense, the dot may stand alone only when adjacent context already makes the label unmistakable.
- For status pages, let repeated dot-label pairs create rhythm and scanability instead of introducing several different badge styles.

## Theme Guidance

Support both dark and light themes from the start.

- Dark theme should feel like `zinc-950` and `zinc-900` with subtle contrast steps.
- Light theme should feel like `zinc-50` and `white` with restrained borders.
- Ensure the grid, borders, and shadows all rebalance correctly between themes.
- Avoid simply inverting colors. Tune each theme so both feel intentional.

## Copy-Paste Prompt Template

Use this prompt when you need a direct generation instruction:

```text
Please generate this page strictly in the premium-neutral-grid-ui style. Use a zinc/slate neutral palette, the provided 40px engineering grid background implementation built with CSS linear-gradient, 24px large-radius cards, very light borders, soft shallow shadows, generous whitespace, and strong visual order. Support both dark and light themes. The overall tone should feel calm, professional, engineering-driven, premium, and trustworthy. Present status-like information with small semantic color dots and restrained labels rather than loud badges unless there is a clear product reason. Use shadcn/ui, Tailwind, and Geist.
```

## Output Standard

Before considering the task complete, verify that:

- the UI clearly reads as neutral and premium rather than generic or flashy
- the grid background is present, subtle, and implemented with the prescribed `linear-gradient` treatment or an equivalent tokenized adaptation
- cards use large radius and restrained surface styling
- accent color usage is sparse and intentional
- status-like information is presented with a consistent small-dot semantic system unless the product explicitly needs another pattern
- dark and light themes both work
- the result looks coherent across desktop and mobile layouts
- the page feels like a professional product interface built from a repeatable system
