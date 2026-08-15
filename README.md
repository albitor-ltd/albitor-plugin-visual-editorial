# Albitor editorial visual language plugin

A visual-language plugin for delivered Albitor web apps. It applies the
**editorial** style — a type-led, art-directed magazine look — as a pure CSS
and token layer over whatever design system the app already ships, so the app's
existing components keep their structure and semantics and only their surface
changes.

## What the editorial style is

> The magazine — type-led, art-directed, calm authority.

| Axis | Editorial |
|---|---|
| Personality | Confident, authored, editorial calm. |
| Type voice | Serif display + clean sans UI; italic pull-quotes; small-caps kickers. |
| Colour | Warm paper + ink; one rust accent, used sparingly. |
| Layout | Asymmetric, generous margins; hierarchy by type & space, not boxes. |
| Shape & depth | Hairlines, flat, no shadows. |
| Motion | Slow fades; type is the hero. |

Best for: marketing, portfolio, publishing, premium services.

## Contents

- `skills/editorial/SKILL.md` — the skill. An agent applies this when an app has
  adopted the `visual-language` capability and picked the editorial style.
- `skills/editorial/references/style.css` — the concrete CSS layer: tokens plus
  the component-agnostic rules that restyle a design system's components.
- `skills/editorial/references/tokens.md` — the full token set (colour, type,
  space, radius, motion), with the brand-palette substitution rule.
- `skills/editorial/references/guidelines.md` — the do/don't composition rules
  and how the layer lands on each of the four shipped design systems.

## How the layer is applied

The design system's own components are built first — untouched. The editorial
layer then overrides surface only:

1. Load the token set from `style.css`.
2. Swap the placeholder rust accent (`#8a3b25`) for the app's brand accent.
3. Apply the component-agnostic rules (serif display headings, small-caps
   kickers, hairlines, underline inputs, flat buttons).
4. Never add boxes, borders around everything, or shadows — the style forbids
   them.

The plugin carries **no preview page**: `plugin.json` declares `category:
general`, and the style is self-describing in `SKILL.md`. Pickers in the Albitor
UI therefore show the short description, not a rendered preview.

## Licence

MIT.