# Layout and density by dashboard type

Patterns per dashboard type. For the underlying theory (grids and modules, focal point, white space, movement, tension, direction), see `layout-principles.md`.

## Contents
1. Choosing the type
2. Operational (live status, alerts)
3. Analytical (explore and compare)
4. Strategic (summary against targets)
5. Reference (lookup and manage)
6. Grid and spacing
7. Navigation and filters
8. Responsive behavior
9. Density controls

## 1. Choosing the type

| Type | Viewer | Time per visit | Refresh | The page is good when |
|---|---|---|---|---|
| Operational | On-call, dispatcher, nurse in charge | Seconds, glanced often | Live or every minute | Problems are visible from across the room |
| Analytical | Analyst, product or finance person | Minutes to hours | On demand | Filters, comparison and drill-down are fast |
| Strategic | Owner, director, board | A minute, weekly or monthly | Periodic | It states if the business is on track and why |
| Reference | Admin, support agent, back-office | Task-by-task | On demand | Finding and acting on a row is fast |

A real product often mixes types. Choose one as the landing view and make the others one click away.

## 2. Operational

- Lead with status: what needs attention now, sorted by severity and age.
- Alerts are rows with the what, where, since when, who owns it and the next action. Not a toast stack and not a red number in a card.
- Everything normal should be visually quiet. Use color and weight only for exceptions, so exceptions stand out.
- Show freshness: "Updated 12 seconds ago", and what the viewer sees if the feed stops.
- Large type and high contrast for wall displays; avoid hover-only content.
- Keep the layout stable. Elements that jump when data updates make the viewer lose their place.

```
+--------------------------------------------------------------+
| Status strip: 3 critical | 7 warning | 41 normal   updated 14:02|
+----------------------------------+---------------------------+
| Needs attention (sorted table)   | Map or topology           |
| severity | item | since | owner  | highlight selected item   |
|                                  |                           |
+----------------------------------+---------------------------+
| Recent changes / timeline                                    |
+--------------------------------------------------------------+
```

## 3. Analytical

- Filters and time range at the top, always visible, with the current state readable at a glance.
- One main chart or table that responds to the filters, with supporting views that explain it (breakdowns, segments).
- Comparison is the core feature: previous period, segment against segment, actual against forecast.
- Make drill-down obvious: clickable marks have a visible affordance and a way back.
- Offer export and a way to share the current state (a link).

```
+--------------------------------------------------------------+
| Filters: period | segment | region | compare to     [Export]  |
+--------------------------------------------------------------+
| Headline measure, with comparison, in a sentence + small chart |
+-------------------------------+------------------------------+
| Breakdown by dimension A      | Breakdown by dimension B     |
+-------------------------------+------------------------------+
| Detail table (sortable, pageable, linked to charts above)     |
+--------------------------------------------------------------+
```

## 4. Strategic

- Fewer elements, larger, with context written in words: "Revenue is 4% under target, mostly from the Surabaya branch".
- Targets and forecasts are visible next to actuals.
- Highlight the two or three things that changed most since the last review.
- Print or PDF export is often needed; design for a static page.

```
+--------------------------------------------------------------+
| Summary sentence: on track / at risk and why                  |
+------------------------+-------------------------------------+
| Key measure vs target  | Trend with target line and forecast  |
+------------------------+-------------------------------------+
| What changed since last period (3 to 5 items, ranked)         |
+--------------------------------------------------------------+
```

## 5. Reference

- The table is the screen. Search, filters and saved views sit above it.
- Row click opens a detail panel or page; keep the list position when the viewer comes back.
- Bulk actions appear when rows are selected, and say how many are selected.
- Show counts: "1–50 of 2,318", with the active filters listed and removable.

## 6. Grid and spacing

- Choose a base unit (4px or 8px) and use a small spacing scale. Group related things closer than unrelated things; the gap between groups is the main structural signal.
- 12-column grid is fine, but resist filling it with equal tiles. Let the primary element span more.
- Align to a few strong edges. Number columns right-align on the decimal point. Text left-aligns. Avoid centered body content in data views.
- Use consistent gutters, but vary panel size by importance.
- Keep radii to one or two values with a reason (for example, controls slightly rounder than panels), or use none. Do not apply a single large radius to everything.

## 7. Navigation and filters

- Navigation reflects the user's tasks and vocabulary, not a generic admin template. If the product has three areas, show three.
- A left sidebar suits many sections; a top bar suits few. A single-purpose dashboard might need neither.
- Global filters (period, location, team) sit in one place and apply visibly to every element they affect. Mark elements that ignore a filter.
- Save the viewer's last filters; put them in the URL where possible.

## 8. Responsive behavior

- Phones: stack in priority order. The primary answer first, then alerts, then charts, then the table.
- Do not shrink a desktop dashboard to fit. Remove secondary content, simplify charts (fewer ticks, horizontal bars), and let tables scroll horizontally inside their container, with the first column sticky.
- Filters collapse into a single control showing the number of active filters.
- Touch targets at least 40px; no hover-only affordances on touch.
- Check 360, 768, 1280 and 1920 widths. Wall displays may need a separate large-type mode.

## 9. Density controls

- Provide at least two row heights (comfortable, compact) when the audience includes analysts or back-office staff.
- Compact still keeps 12px minimum text and clear row separation.
- Use progressive disclosure: summary row, expand to detail; don't show everything at once.
- Whitespace is not wasted space, but it must not push the primary element below the fold. Check the first 700px of height.
