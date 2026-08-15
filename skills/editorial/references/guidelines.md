# Editorial guidelines

How to make a page read as the editorial style, and how the layer lands on each
of the four shipped design systems. Read this alongside `style.css` (the rules)
and `tokens.md` (the values).

## The composition rules

**Do — lead with typography; let whitespace structure the page.** Hierarchy is
carried by type size, weight, and space — not by boxes. If two sections need a
rule to separate them, a hairline will do; they usually just need more space.

**Do — compose asymmetrically and art-directed.** A `1.6fr 1fr` hero, an offset
kicker above a serif headline, a sub capped at `34ch`. Symmetry and centred
everything reads as "default template".

**Do — keep the accent scarce.** Kickers, current nav state, focus underlines,
danger/error text. Never a fill across a page, never a gradient, never two
hues.

**Do — use italics and small-caps deliberately.** Italics for pull-quotes and an
emphasised word in a display headline; uppercase small-caps for kickers and
labels. Both are the editorial voice — but sparingly, and never in body copy.

**Don't — box everything.** No visible container with background and border
around every card, row, and section. `style.css` keeps `.card` as a 2px ink
rule opening into whitespace, not a filled panel.

**Don't — hide weak copy behind imagery.** The type does the work. If a page
needs a hero image to carry it, the copy is not doing its job.

**Don't — soften it.** No shadows, no gradients, no rounded pills, no frosted
panels. Shape and depth is hairlines, flat.

## How the layer lands on each shipped design system

The workflow is the same everywhere — build the design system's components
first, then apply `style.css` as the surface layer — but each system takes the
override slightly differently. In all cases the design-system components keep
their structure and semantics; only their surface changes.

### Material UI (Svelte → SMUI)

- SMUI themes via the `_smui-theme.scss` Sass partial. The brand accent goes in
  as `$primary` (the `@material/theme` with-config `$mdc-theme-primary`), so
  `--vs-rust` already resolves to the brand when the app's tokens are loaded.
- Map the editorial paper/ink onto the theme's surface and on-primary colours
  in the same partial.
- The layer overrides SMUI's component classes (`.mdc-button`, `.mdc-text-field`
  underline, `.mdc-data-table` rows) — hairlines replace the elevation
  `@include`'d shadows SMUI adds by default.

### shadcn/ui

- shadcn stores tokens as CSS variables in `globals.css` `:root` (space-
  separated HSL channels). Convert `--vs-rust` to HSL and set it as `--primary`;
  set `--background` to paper HSL and `--foreground` to ink HSL.
- shadcn's default 8px radii and soft 1px shadows are the two values most at
  odds with the style: force `--radius: 2px` and drop the shadow tokens.
- The layer then only has to restyle the semantic component classes — shadcn
  already exports them as variables, which makes the override small.

### IBM Carbon

- Carbon themes via the `$interactive-01` / Carbon v11 `$button-primary` theme
  tokens in the Sass theme. Set those to the brand accent.
- Carbon ships elevation via `$shadow-*` tokens and 8px radii by default — set
  the shadow tokens to none and the radius token to 2px in the theme.
- Carbon's structure tokens (spacing scale, `$spacing-*`) are generous already;
  keep them. The layer overrides Carbon's border and type surfaces to hairlines
  and the serif display.

### GOV.UK Design System

- GOV.UK themes via `$govuk-brand-colour`, set before the `govuk-frontend`
  `@import` so the brand cascades to links, buttons, and the header.
- GOV.UK is the most "boxed" of the four — panels, borders, and the classic
  blue. The layer's job here is the largest: kill the panel backgrounds, swap
  the section hairlines in, and set the serif display on headings while keeping
  the sans on UI.
- GOV.UK's strong focus styles are a compliance feature; keep the outline, but
  recolour it to the brand accent.

## Checking your work

A page has landed the editorial style when:

1. It reads as a magazine page at a glance — serif display, whitespace, no
   visible boxes around everything.
2. The only non-neutral colour is the brand accent, and it appears in kickers,
   current state, and errors — not as fills.
3. The design-system components are recognisably the same components: same
   structure, same classes, same semantics, only the surface changed.
4. Nothing casts a shadow, and no surface is rounded beyond 2px.

If any check fails, fix the layer, not the components.