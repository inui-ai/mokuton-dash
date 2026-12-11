# Chart selection and chart rules

Pick the chart from the question, not from the library's gallery.

## Contents
1. Question to chart
2. When a table or a number is better
3. Rules for every chart
4. Time series
5. Comparison and ranking
6. Part to whole
7. Distribution and relationship
8. Status and targets
9. Small multiples and many series
10. Interaction

## 1. Question to chart

| The viewer asks | Use | Notes |
|---|---|---|
| How has it changed over time? | Line (continuous) or columns (discrete periods) | Annotate events that explain jumps. |
| Which is biggest or smallest? | Horizontal bars, sorted | Direct value labels. Long names read well horizontally. |
| How do A and B compare across several groups? | Grouped bars, or a dot plot with two dots per row | Dot plots stay readable when bars would crowd. |
| What share does each part have? | Sorted bars of percent; a single stacked bar for 2 to 3 parts | Avoid pie and donut beyond two or three parts. |
| How does the total break down over time? | Stacked columns (few categories) or small multiples | Only the bottom series has a shared baseline; consider small multiples. |
| Are we on target? | Bullet chart, progress bar with target marker | Show actual, target and threshold bands. |
| Is this normal? | Line with band (expected range) or control chart | Mark out-of-range points. |
| How are values spread? | Histogram, box plot, strip plot | Show the median or the percentile that matters. |
| Do two measures relate? | Scatter, with labeled outliers | Add trend line only if it helps. |
| Where is it? | Map only if location is the point; otherwise sorted bars by region | Choropleth misleads when areas differ in population. |
| What flows where? | Sankey or flow table | Use sparingly; a table of top flows may beat it. |
| What happened and when (events)? | Timeline, Gantt, or event log | Do not force events into a line chart. |

## 2. When a table or a number is better

- The viewer needs exact values, many dimensions, or to look up a specific row: table.
- One value matters and nothing about its shape: a number with its reference.
- Fewer than about five data points that are not a time series: a sentence or a small table.
- Mixed units across rows: a table with units, or a list of bullet charts.

A dashboard with a great table and two charts usually beats one with six mediocre charts.

## 3. Rules for every chart

- **Title says what is measured, with unit and period**, for example "Orders per day, last 30 days". When there is a takeaway, state it: "Late deliveries doubled after 12 Nov".
- **Direct labels over legends.** Put the series name at the line end or the bar start.
- **Light, horizontal gridlines**; no vertical gridlines unless needed; no plot box.
- **Bars start at zero.** Never truncate a bar axis.
- **One highlight color** for the focus series; others neutral.
- **Order is meaningful.** Sort by value, unless categories have a natural order (time, severity, funnel step).
- **Precision matches meaning.** Round axis labels, keep tooltips precise.
- **Missing data is shown as a gap**, not zero.
- **Annotations** for the one or two events that explain the shape.
- **No 3D, no shadows, no glow.**
- **Accessible**: color is never the only encoding; give an accessible name and a way to read the data (table view, aria-label with the summary).
- **Responsive**: reduce tick density, switch to horizontal bars, or show a summary with a link to detail on narrow screens.

## 4. Time series

- Consistent intervals; show the comparison period as a muted line rather than a second color pair.
- Use the same scale when comparing panels.
- Weekly rhythm: consider a 7-day moving average line over the raw bars.
- Date axis labels in the locale's format (for Indonesia: 12 Nov, not 11/12 ambiguity).
- Avoid dual y-axes. If two measures must share a panel, use two aligned panels with a shared x-axis.

## 5. Comparison and ranking

- Top N plus "Other" with a clear label; let the viewer expand.
- Show the value and, where useful, the share, in the same row.
- Highlight the row the viewer cares about (their own team, the selected region).

## 6. Part to whole

- If the parts must sum to 100%, say so. A single stacked bar with direct labels is compact and honest.
- If there are more than five parts, group the tail into "Other" and offer a drill-down.
- Treemaps work for hierarchical size when exact comparison is not needed.

## 7. Distribution and relationship

- Say what each dot or bar represents.
- Label outliers by name.
- Log scales only with clear axis marking and for viewers who understand them.

## 8. Status and targets

- Threshold bands (acceptable, warning, critical) are drawn as soft backgrounds with labels, not as extra series.
- Show how far from target, not only whether it passed.
- A status needs three things: the state, the value and the rule ("94% — below 95% target").

## 9. Small multiples and many series

When there are more than five series:

1. Small multiples with shared axes.
2. Highlight one, mute the others in gray, and let the viewer change the highlight.
3. Filter or search, with a sensible default.

Never solve it with more colors.

## 10. Interaction

- Hover or focus reveals exact values; keyboard users can step through points.
- Click or select in a chart filters linked content, and the active filter is visible and removable.
- Brush or range selection for time series when exploring.
- Avoid animation on data update except to show what changed.
