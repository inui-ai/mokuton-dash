# Review checklist

Use for Review mode, Redesign audits and your own pre-delivery critique. Report by severity: **Blocker** (the viewer will make a wrong decision or cannot use it), **Major** (slows or confuses the viewer), **Minor** (polish).

## Contents
1. Purpose and hierarchy
2. Data and numbers
3. Charts
4. Tables
5. Color and type
6. States
7. Interaction and accessibility
8. Responsive
9. Moments and craft
10. Slop scan
11. Report format

## 1. Purpose and hierarchy

- [ ] The primary question is stated or obvious, and the answer is visible in five seconds.
- [ ] One primary element is clearly the largest or most prominent.
- [ ] Every element supports a decision or action; decorative-only elements are removed.
- [ ] Related things are grouped by space and alignment; unrelated things are separated.
- [ ] Nothing important is below the fold on common laptop heights.
- [ ] The eye lands on the focal point first and then follows a clear path to the next thing.
- [ ] Empty modules are intentional; no widget exists only to fill a gap.
- [ ] Macro and micro white space are balanced for the content, and the overall direction matches the mood (calm, alert, active).
- [ ] Any visual tension has a job (for example, a critical alert); there is no accidental tension from competing directions or accents.

## 2. Data and numbers

- [ ] Every metric has a unit, a period and a reference (target, prior, threshold).
- [ ] Deltas state their baseline.
- [ ] Totals reconcile across panels.
- [ ] Number formatting is consistent and locale-correct; tabular figures; right-aligned.
- [ ] Sample data is domain-specific, messy and includes at least one bad case.
- [ ] Partial periods and data lag are labeled.

## 3. Charts

- [ ] Chart type matches the question.
- [ ] Titles state measure and unit, or the takeaway.
- [ ] Bars start at zero; no dual axes; no 3D.
- [ ] Direct labels instead of legends where possible; gridlines light.
- [ ] No more than five hues; highlight and mute used for focus.
- [ ] Color is never the only encoding.
- [ ] Each chart has an accessible name or data table.

## 4. Tables

- [ ] Default sort is meaningful.
- [ ] Sticky header; sortable where useful; column widths fit content.
- [ ] Status has text or icon plus color.
- [ ] Row actions are reachable by keyboard and touch.
- [ ] Counts and active filters are visible.
- [ ] Long text truncates with a way to read it.

## 5. Color and type

- [ ] Palette is deliberate: neutrals, one accent, reserved status colors.
- [ ] Text contrast at least 4.5:1 (3:1 for large text and meaningful chart marks).
- [ ] Status colors are not used for decoration or as series colors.
- [ ] Type scale is small and consistent; nothing under 12px.
- [ ] Labels are sentence case; no all-caps eyebrow on everything.
- [ ] Dark mode, if present, is designed rather than inverted.

## 6. States

- [ ] Loading, empty (three kinds), error, stale/partial and no-permission states exist.
- [ ] Error messages state what, scope and next step.
- [ ] Freshness is visible near the data.

## 7. Interaction and accessibility

- [ ] Visible focus on every interactive element; logical tab order.
- [ ] Inputs and icon buttons have labels.
- [ ] Filters show current state and can be reset; state is reflected in the URL where possible.
- [ ] Hover content is also reachable by focus and tap.
- [ ] `prefers-reduced-motion` respected; motion only answers actions or real changes.
- [ ] Works at 200% zoom.

## 8. Responsive

- [ ] 360px: primary answer first, secondary collapsed, tables scroll inside their container.
- [ ] 768px and 1280px layouts are intentional, not just stretched.
- [ ] Touch targets at least 40px where touch is used.

## 9. Moments and craft

- [ ] There is one bright element (an object, a chart, a hero figure) and the chrome around it is quiet.
- [ ] The moment can be explained in one sentence and belongs to this product.
- [ ] No more than one or two moments; no illustration on every tile.
- [ ] Tile forms fit their data (ring, dot grid, rows, bars), not one card shape for everything.
- [ ] Spacing sits on a 4px scale; equal things have equal sizes; icons, labels and numbers align in columns.
- [ ] One control height and radius per density; nested radii add up.
- [ ] Template check: swap the product name for another product's. If the screen still fits, push the direction harder.

## 10. Slop scan

Look for these in the first glance:

- [ ] Four identical stat cards at the top
- [ ] Same radius and shadow on everything
- [ ] Gradient hero chart or gradient decoration
- [ ] Donut with a few slices
- [ ] Eyebrow labels in tracked caps above everything
- [ ] Emoji or tinted icon squares as decoration
- [ ] "Welcome back" greeting
- [ ] Generic sidebar (Dashboard, Analytics, Reports, Settings)
- [ ] John Doe, Acme, Lorem ipsum, round numbers
- [ ] Hover-lift and fade-in on every card

Each tick is a prompt to ask "did I choose this for this subject?" — see `anti-slop.md`.

## 11. Report format

For Review mode, answer in this shape:

1. **What I think this dashboard is for** (two lines; flag assumptions).
2. **Top issues** (3 to 7), each with severity, what the viewer experiences, and the fix.
3. **What's working** (keep these).
4. **Suggested order of changes** (structure first, then surface).

Offer to implement the changes.
