# Controls and components

Controls are most of what a dashboard's chrome is made of. Make them a system: one height, one radius, one icon size, one accent meaning.

Adapted in part from unslop by Damir Sokolovsky (@heydamir), CC BY 4.0. Changes made. See also `refs/06-button-groups.webp` and `refs/07-contextual-toolstrips.webp`.

## Contents
1. The control system
2. Joined groups
3. Primary, secondary and destructive
4. Filters, ranges and selection
5. Keycaps, counts and tags
6. Tables and rows
7. Navigation
8. Code: a joined group

## 1. The control system

- One control height per density mode (for example 32 compact, 36 default, 44 touch).
- One radius for controls, one smaller for tags and keycaps, one larger for panels. Inner radius equals outer radius minus the padding between them, never below 4.
- One icon size and stroke (16 or 18px, 1.5 stroke). Icons take the text color of their role.
- Icon plus text label for primary actions. Icon-only controls need an accessible name and a tooltip.
- The accent means one thing: selected or primary. It does not also mean "brand" in decorative places.
- States exist for every control: default, hover, pressed, focus-visible, selected, disabled, loading. Disabled is muted, not removed.

## 2. Joined groups

Related actions share one border and one radius and read as one control.

- Segmented control: mutually exclusive views (Grid | List, Day | Week | Month).
- Split button: a primary action with a caret for alternatives (Save ▾).
- Stepper: − 1 + for small numbers.
- Input with attached action: Search … | Go.
- Pagination: « ‹ 3 / 8 › ».
- Count attached to a button: `Save | 1337`.

A selected segment is a surface step plus the accent or text color, not a glow. Keep segment labels short and equal in meaning.

## 3. Primary, secondary and destructive

- One primary action per view, filled with the accent or the primary text color. Everything else is the raised surface with a hairline.
- Destructive actions use a red-tinted group or text, and they ask for confirmation by naming what will be lost ("Delete 14 orders"), or they offer undo.
- Export, Share, Filters sit in secondary style next to the primary.

## 4. Filters, ranges and selection

- Time range as a joined group or a single button with the current value ("Range 7d ▾"). The current value is always visible.
- Active filters appear as removable chips with a clear-all.
- A contextual bar changes with the selection (bulk actions when rows are selected, with the count) while the global controls stay in place.
- Range selection with tick marks and a live value above the handle suits exploration: it shows the scale and the exact number.
- Color pickers and gradient controls are fine where color is the content being edited.

## 5. Keycaps, counts and tags

- Shortcuts are small keycaps (`⌘K`), 4 to 6px radius, muted.
- Counts are muted numbers aligned at the end of a row, not glowing pills.
- A status that needs scanning gets a tag with a dot or icon and a word. Low-importance attributes are plain text.
- Beta, New and similar tags are quiet text, and only when they are true.

## 6. Tables and rows

- Header, hover, selected and keyboard-focused rows are four visibly different states.
- Name cell: logo or avatar, name, then a muted secondary (ticker, ID, owner).
- Numbers right-aligned with tabular figures, one format per column, units in the header.
- Truncate the middle of long names and keep the extension or suffix.
- Row actions appear on hover and on focus, and are reachable by keyboard.
- Sortable headers show their sort state with an icon, not only on hover.

## 7. Navigation

- Group items under quiet group labels that sit closer to their own items than to the group above (about 24 above, 8 below).
- Rows 32 to 36 tall, gap 2 to 4, icons in one column, labels on one line, counts at the end.
- The active row is a surface step with a hairline highlight, not a gradient with a glow.
- Use the sections the product really has, in the order people use them. A collapsed rail needs tooltips.
- A workspace or account switcher at the top shows its context (name, member count).

## 8. Code: a joined group

```html
<div class="seg" role="group" aria-label="View">
  <button aria-pressed="true">Grid</button>
  <button aria-pressed="false">List</button>
</div>
<style>
.seg { display: inline-flex; border: 1px solid var(--line-strong); border-radius: 8px; overflow: hidden; }
.seg button {
  height: 32px; padding: 0 12px; font: inherit; color: var(--text);
  background: var(--surface-raised); border: 0; border-inline-start: 1px solid var(--line-strong);
}
.seg button:first-child { border-inline-start: 0; }
.seg button[aria-pressed="true"] { background: var(--accent); color: var(--on-accent); }
.seg button:hover:not([aria-pressed="true"]) { background: var(--surface-panel); }
.seg button:focus-visible { outline: 2px solid var(--accent); outline-offset: -2px; }
</style>
```
