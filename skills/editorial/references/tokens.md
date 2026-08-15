# Editorial tokens

The full token set for the editorial style. `style.css` is the working copy of
these; this file documents the *roles*, so the layer keeps its logic when values
change.

## Colour roles

| Role | Token | Placeholder | Purpose |
|---|---|---|---|
| Paper | `--vs-paper` | `#faf7f1` | Page background, text on primary buttons. |
| Ink | `--vs-ink` | `#1c1a17` | Primary text, display type, primary-button fill, card rule. |
| Body | `--vs-body` | `#2a2620` | Table and notification body text. |
| Muted | `--vs-muted` | `#6b635a` | Secondary text, nav links, captions, card body. |
| **Accent** | `--vs-rust` | `#8a3b25` | **The one rust accent — used sparingly.** |
| Hairline strong | `--vs-hairline-strong` | `#c9c1b4` | Borders, column rules, input underlines. |
| Hairline | `--vs-hairline` | `#ddd6ca` | Section and header rules. |
| Hairline soft | `--vs-hairline-soft` | `#e3ddd2` | Table row rules. |

Status tones: success `#3d6b35`, warning `#9a6a12`, info `#34536e`, danger
`#8a3b25` (the danger tone is the rust accent — errors are the accent's voice).

### Brand-palette substitution (the rule that must be followed)

The placeholder values are warm neutrals plus one rust accent. When applying
the layer to a delivered app:

1. **The rust accent (`#8a3b25`) is always replaced by the app's brand accent.**
   Every occurrence — kickers, current nav state, focus underlines, danger and
   error text, status tones — uses the brand accent. This is how the page stops
   being "placeholder rust" and becomes the app.
2. **Paper and ink are replaced only if the brand already defines its own warm
   neutrals.** Otherwise keep the placeholders: they are chosen to be calm and
   neutral, and forcing a cold brand grey onto warm paper reads as a bug.
3. **Never add a second accent colour.** One rust, used sparingly. A second
   hue breaks the style.

## Type

| Role | Token | Value | Notes |
|---|---|---|---|
| Display | `--vs-font-display` | Georgia, "Times New Roman", serif | Headings, brand, card titles. Weight 400. |
| UI | `--vs-font-ui` | "Avenir Next", "Segoe UI", -apple-system, Roboto, sans-serif | Everything else. |

- Display scale: H1 `clamp(40px, 6vw, 64px)`, line-height `1.02`, tracking
  `-0.02em`. Card titles `22px`, empty-state titles `24px`, brand `20px`.
- Emphasis: italics for pull-quotes and emphasised display words (`em` inside
  `h1`); **small-caps uppercase for kickers and labels**, never for body copy.
- UI scale: body `14–15px`, line-height `1.6–1.7`; labels and nav `11–12px` with
  wide tracking (`0.04em`+); table headers `11px` with `0.12em` tracking.

## Space

- Generous by default: hero margins `72px 0 80px`; blocks `26px 0`; table cells
  `16px 0`; card `20px 0 8px`.
- Asymmetry: the hero is a `1.6fr 1fr` grid; the sub is capped at `34ch`.
  Nothing is centred for its own sake.

## Radius

`--vs-radius: 2px`. Flat is the point — radii stay barely-there. No soft
rounded "pill" surfaces.

## Shape & depth

- Hairlines: 1px rules (`--vs-hairline*`); one 2px ink rule opens a card.
- Flat: no shadows, no gradients, no elevation. Depth comes from type weight
  and space, not from boxes.

## Motion

- `--vs-duration-slow: 300ms`, `--vs-ease: ease`.
- Slow fades for state changes (buttons, nav, inputs). Type is the hero:
  nothing animates more than the type itself. No slides, no parallax, no
  springy physics.