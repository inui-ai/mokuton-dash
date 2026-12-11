# Starting values

Starting points for each pass, not a house style. If the project already has a good system, keep its values and fix how they are used. Let the Direction move them.

Adapted in part from unslop by Damir Sokolovsky (@heydamir), CC BY 4.0. Changes made.

## Contents
1. Spacing
2. App layout
3. Neutral ramps
4. Accent and status colors
5. Type
6. Radius and depth
7. Icons
8. Motion

## 1. Spacing

Scale: 4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80, 96.

- Everything sits on a 4px grid: margins, paddings, gaps, fixed heights. A 2px nudge inside a small control is fine.
- Inside a control 4 to 12. Between related rows 2 to 8. Between groups 12 to 24. Between sections 32 to 64.
- Row heights: 32 compact, 36 default, 40 to 44 for touch.
- Same thing, same size: all rows in a list share a height and gap, all cards in a row share a padding.
- Space shows grouping: space inside a group is smaller than space between groups.
- Remove one-off values (`mt-[13px]`, `py-[11px]`) and replace them with scale steps.

## 2. App layout

- Sidebar 240 to 280 wide, content fluid with page padding 24 to 32, capped around 1440 to 1600.
- Top bar or page header 56 to 64 tall.
- Navigation rows 32 to 36, gap 2 to 4, section labels 24 above and 8 below.
- A row of compact stat tiles shares one height. Three or four per row on desktop, mixed widths when importance differs.
- The main chart spans at least two thirds of the content width and is 280 to 360 tall. A second data block beside it is a list or table, narrower, not another chart of the same size.
- Keep real app proportions. The shell fills the viewport and the page is as long as its content. If a design is shown as a window on a backdrop, the window still has desktop proportions inside.

## 3. Neutral ramps

For apps and dashboards, backgrounds, surfaces, borders and text stay neutral (graphite) or very slightly tinted. People look at them for hours and the content carries the color. A surface that reads as orange, brown, blue or green has gone too far. The world shows in the accent, the charts and the moments.

Dark

| Role | Graphite | Warm | Ink |
|---|---|---|---|
| Deepest surface (sidebar) | #0f0f10 | #12110f | #07080d |
| Page background | #141415 | #161513 | #0b0d14 |
| Card | #19191b | #1c1a18 | #11141c |
| Raised (active row, input) | #232325 | #262421 | #1a1e28 |
| Hairline | text at 8% | text at 8% | text at 8% |
| Primary text | #ededed | #efe9de | #eef0f5 |
| Secondary text | #a1a1a6 | #aaa398 | #a3a9b8 |
| Muted text and icons | #85858b | #8a847a | #7a8296 |

Light

| Role | Graphite | Warm | Ink |
|---|---|---|---|
| Page background | #fafafa | #f7f4ee | #f5f7fa |
| Card | #ffffff | #fdfbf7 | #ffffff |
| Raised | #f4f4f5 | #efe9df | #eceff4 |
| Hairline | text at 8% | text at 8% | text at 8% |
| Primary text | #171717 | #1f1b16 | #111827 |
| Secondary text | #525252 | #5e554a | #4b5565 |
| Muted text and icons | #737373 | #7b7266 | #6b7487 |

Three text roles only: primary, secondary, muted. Muted is for meta and captions and stays near 4.5 to 1 on its surface.

Pick the ramp from the world: warm for paper, craft, food, anything human; ink for night, sky, water, anything technical; graphite when no world pulls strongly (and for most dashboards).

## 4. Accent and status colors

- Keep a real brand color. A hue-to-hue glow gradient is not a brand color.
- Without one, take the accent from the world: warm worlds suit amber, coral or orange; cool worlds cobalt, teal or sky blue; natural worlds moss or sage. Avoid the purple-to-blue family unless the brand really is purple.
- The accent covers a few percent of the screen: the primary action, the selection, the one key figure, the one highlighted bar.
- Text on the accent reaches 4.5 to 1 contrast. If not, darken the accent or use dark text.
- On dark themes the primary button can be an off-white from the ramp with dark text, with the accent kept for selection and a key figure.
- Status colors carry meaning only. Starting points: positive #4cc38a on dark and #16a34a on light; negative #e5484d on dark and #dc2626 on light. Warning and info toned the same way.
- Entity colors (a coin, a category, a metric) are a separate, small set. They identify things, and each is used for that thing everywhere. They never reuse status colors.
- Hairlines are the text color at 6 to 10% opacity. Depth on dark comes from surface steps and hairlines; on light from small neutral shadows.
- Gradients are allowed only as a tone shift inside one neutral (an active row going from #2b2b2b to #1f1f1f, a lit object). Not hue to hue.

## 5. Type

**House font: Geist**, with Geist Mono for IDs, timestamps and logs. Use it by default for dashboards, and keep a real brand font if the project has one. Load it from Google Fonts with a variable weight range and set it through CSS variables:

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Geist:wght@100..900&family=Geist+Mono:wght@100..900&display=swap" rel="stylesheet">
```

```css
:root { --font-ui: "Geist", system-ui, sans-serif; --font-mono: "Geist Mono", ui-monospace, monospace; }
body  { font-family: var(--font-ui); font-optical-sizing: auto; font-weight: 400; font-style: normal; }
```

Do not scatter per-element classes like `.geist-<uniquifier>`; one variable keeps the whole screen consistent. Always include the fallback stack. For a different character, pick from this table:

| Character | Interface family | Optional partner |
|---|---|---|
| Precise, technical, calm (default) | Geist, IBM Plex Sans, Inter | Geist Mono, IBM Plex Mono, JetBrains Mono for IDs, timestamps |
| Warm, friendly, human | Instrument Sans, DM Sans, Figtree | Instrument Serif or Newsreader for a large headline only |
| Editorial, crafted | Inter or Instrument Sans | Newsreader, Instrument Serif, Fraunces for headlines |
| Playful, bold | Space Grotesk, Bricolage Grotesque | a mono for small labels |

One family for the interface plus at most one partner. A display serif belongs to large headlines only.

| Use | Size | Line height | Weight |
|---|---|---|---|
| Meta, counts, axis ticks | 12 | 16 | 400 |
| Secondary text, captions | 13 to 14 | 20 | 400 |
| Body, nav, table cells | 14 | 20 to 22 | 400 to 500 |
| Card figures | 28 to 32 | 1 | 500, tabular |
| Page title | 28 to 36 | 1.15 | 400 to 500 |
| Hero figure (once per screen) | 40 to 56 | 1 | 400 to 500, tabular |

- Two weights (400 and 500), 600 at most for rare emphasis. Hierarchy comes from size and color.
- Sentence case. Letter spacing 0 under 16px; a slightly positive 0.01em is fine for small muted text; negative only on large display text.
- `font-variant-numeric: tabular-nums` on every number, one format per column.
- Show the unit small beside a large figure (`95 bpm`, `1.8 L`).
- No italic for emphasis.

Right-to-left and CJK screens need their own families, sizes and line heights; set `dir` and `lang`, use logical properties (`margin-inline-start`, `inset-inline-end`), and mirror directional icons only.

## 6. Radius and depth

| Element | Radius |
|---|---|
| Keycap, tag, small button | 4 to 6 |
| Row, input, button | 8 to 10 |
| Card | 12 to 16 |
| Panel or window | 14 to 20 |

Nested radius: inner = outer − padding, never below 4. Not everything is a pill. A radius of 0 is a valid, consistent choice.

Dark: surface steps plus a hairline; an active row can carry `inset 0 1px 0 rgb(255 255 255 / .12)`. Light: `0 1px 2px rgb(0 0 0 / .05)` for small things, `0 8px 24px rgb(0 0 0 / .06)` for floating ones.

## 7. Icons

One set (the project's, otherwise Lucide), 16 or 18px, 1.5 stroke, color of the muted or secondary text role, 8 to 10px gap to the label, same icon box width in every row. No emoji as icons.

## 8. Motion

One easing curve: `cubic-bezier(0.22, 1, 0.36, 1)`.

| Use | Duration |
|---|---|
| Hover, press, toggles | 120 to 180ms |
| Menus, popovers, tooltips | 160 to 220ms |
| Entrances, sheets, layout changes | 300 to 500ms |
| Stagger between items | 40 to 60ms, at most six items |

Rise distance on enter 6 to 12px, press scale 0.97 to 0.98. Transition color, background, border, opacity and transform by name; never `transition: all`, never width, height, top or left. At most one entrance on load. Loops (pulse, ping, shimmer) only for something actually live.
