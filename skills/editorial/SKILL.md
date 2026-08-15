---
name: editorial
description: Use when building or reviewing the surface of a delivered web app whose chosen visual language is the editorial style — the magazine look. Type-led and art-directed: warm paper and ink with one rust accent, serif display type over a clean sans UI, italic pull-quotes, small-caps kickers, asymmetric generous margins, hairlines and flat surfaces with no shadows, and slow fades in motion. Applied as a pure CSS/token layer over the app's design system, never as a rebuild of its components. Best for marketing, portfolio, publishing, and premium services.
metadata:
  capability: visual-language
---

# Editorial visual language

Make the app read as a calm, authored magazine page. The editorial style is
**type-led and art-directed**: typography carries the hierarchy, whitespace
structures the page, and one rust accent is used sparingly. It is applied as a
**pure CSS/token layer** over the app's existing design system — the design
system's components keep their structure and semantics; only their surface
changes.

## The six rules

| Axis | Editorial |
|---|---|
| Personality | Confident, authored, editorial calm. |
| Type voice | Serif display + clean sans UI; italic pull-quotes; small-caps kickers. |
| Colour | Warm paper + ink; one rust accent, used sparingly. |
| Layout | Asymmetric, generous margins; hierarchy by type & space, not boxes. |
| Shape & depth | Hairlines, flat, no shadows. |
| Motion | Slow fades; type is the hero. |

## The done-criterion (the thing that must be true)

> **A reader can tell at a glance it is a magazine page, not a boxed SaaS
> screen: serif display headings, generous whitespace, hairlines, flat
> surfaces — and the only decoration is the one rust accent.**

If the finished page still reads as the default boxed design system, the visual
language has not been applied, no matter how many tokens were renamed. Apply the
layer from `references/style.css`, then check the page against
`references/guidelines.md`.

## How to apply it (the workflow)

1. **Build the design system's components first, untouched.** Do not re-implement
   the app's buttons, inputs, tables or cards. The editorial layer restyles the
   surface of the components that already exist.
2. **Load the token layer.** Bring in the CSS custom properties from
   `references/style.css` (paper, ink, rust, hairline colours, type stacks).
3. **Swap the brand palette in.** The token layer uses placeholder accents
   (`#8a3b25` rust, `#faf7f1` paper, `#1c1a17` ink). Replace the rust accent with
   the app's own brand accent; the paper and ink are neutral warm tones and stay
   unless the brand has its own warm neutrals (see `references/tokens.md`).
4. **Apply the surface rules.** Serif display headings, small-caps kickers,
   hairlines under headers and between rows, underline-only inputs, flat
   buttons. Full list in `references/style.css`.
5. **Check the motion.** Slow fades (300ms+) for any state change; type is the
   hero, so nothing animates more than the type itself.

## What the style forbids

- Boxing everything: don't put every section, card and row inside a visible
  container with a background and border. Prefer type and whitespace to separate
  content.
- Hiding weak copy behind imagery: the type does the work; don't rely on hero
  images to carry the page.
- Shadows, gradients, or rounded "soft" surfaces: shape and depth is **hairlines,
  flat, no shadows**.
- A loud accent: the rust is used sparingly — kickers, current nav state,
  error text — never as a fill across the page.

## The references

- `references/style.css` — the concrete layer: tokens plus component-agnostic
  surface rules.
- `references/tokens.md` — the full token set and the brand-palette substitution
  rule.
- `references/guidelines.md` — do/don't composition rules and how the layer
  lands on each of the four shipped design systems.