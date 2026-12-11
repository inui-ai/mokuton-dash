# Anti-slop catalogue for dashboards

"Slop" is not ugliness. It is the default: a choice nobody made. Each item below is legitimate in some brief. The problem is when it appears because it always appears. For every item, ask whether it is the right answer for this viewer and this data. If yes, keep it and make it specific. If no, use the alternative.

If the user's brief explicitly asks for one of these, follow the brief.

## Contents
1. Layout and structure
2. Metrics and KPIs
3. Charts
4. Color and surface
5. Type and labels
6. Icons, emoji and imagery
7. Motion
8. Content and data
9. Navigation and chrome
10. Signs seen in the reference images
11. The "would I have produced this for any dashboard?" test

## 1. Layout and structure

| Tell | Why it's slop | Instead |
|---|---|---|
| A row of four identical stat cards at the top, then two charts side by side, then a table | It is the template for every dashboard. Hierarchy is flat. | Decide the primary question. Make that element the largest. Let secondary metrics be inline or a compact strip. |
| Everything in a card with the same radius, same border, same soft shadow | Containers stop meaning anything. | Group with space, alignment and dividers. Use a container only for a distinct panel with its own controls. Vary treatment by role. |
| Equal-width columns for unequal content | Ignores importance. | Size by importance: a 2:1 or 3:1 split, a wide table beside a narrow summary. |
| Dashboard fills the screen with widgets because there was space | Density without purpose. | Remove anything that does not serve the primary question or an action. |
| Large empty hero area at the top of an app screen ("Welcome back, Sarah") | Wastes the most valuable pixels. | Start with the answer. A greeting can be a small line in the header, or nothing. |

## 2. Metrics and KPIs

| Tell | Instead |
|---|---|
| Big number + tiny grey label + green up-arrow percentage + sparkline in every card | Choose per metric: some need a target bar, some need a threshold state, some only need a number. Drop the sparkline unless the trend changes the decision. |
| Delta with no baseline ("+12.5%") | Always say against what: "vs. 4 weeks ago", "vs. target 95%". |
| Every delta green and positive | Show a believable mix, including a bad metric and how the UI flags it. |
| Metrics invented because they fit in a card ("Total Users", "Active Sessions", "Conversion") | Use the metrics a person in this domain actually uses to decide. |
| Percentages with false precision (12.4837%) | Match precision to what is meaningful and to sample size. |

## 3. Charts

| Tell | Instead |
|---|---|
| Smooth gradient-filled area chart as the hero | Plain line or bars with honest baselines. Fill only where area carries meaning (volume, stacked composition). |
| Donut or pie with 3 to 7 slices | Sorted horizontal bars with direct labels. Use a single stacked bar for part-to-whole with two or three parts. |
| Rainbow series colors | One accent for the focus series, neutrals for the rest, or small multiples. |
| Heavy gridlines, boxed plot area, a legend far from the data | Light horizontal gridlines, direct labels at line ends, no box. |
| Rounded bar tops, glow, drop shadows on marks | Flat marks. Rounding is fine only if it is a deliberate style across the system. |
| Interpolated curves that invent data between points | Straight segments for discrete data; smoothing only for continuous signals. |
| Bar axes that start above zero | Bars start at zero. For lines, a non-zero baseline is fine if labeled clearly. |
| Tooltip as the only way to read values | Label key values directly; tooltips add detail. |
| A chart that duplicates a table beside it | Pick the better form, or link them (select in the chart, filter the table). |

## 4. Color and surface

| Tell | Instead |
|---|---|
| Purple to blue gradient, glassmorphism, glow, mesh backgrounds | A flat, restrained palette chosen for the subject and the reading environment. |
| Neutral gray-50 page with white cards and an indigo accent | Derive neutrals from the brand hue (slightly tinted), or build a deliberate palette. Check against the subject. |
| Near-black UI with one neon accent as "dark mode" | Design dark mode as its own palette with softened contrast and desaturated status colors. |
| Warm cream background with serif headlines and clay accent | It is a current generic look. Use it only if the subject calls for it. |
| Status color used for decoration (red button, green header) | Reserve status colors for status. |
| Colored left border on every card | Use it only if the color encodes a category or state. |
| Pill badges for every attribute | Use text, icon, or position for low-importance attributes; badges for status that needs scanning. |

## 5. Type and labels

| Tell | Instead |
|---|---|
| Inter or system sans for everything, chosen by reflex | Choose for legibility at small sizes, number shapes and the tone of the subject. |
| Tiny tracked-out ALL CAPS label above every number and section | Sentence-case labels, one clear size, placed where they help. |
| A headline with one word in a different color or italic | Plain headlines. Put the emphasis in the data. |
| Subtitle under every section title that restates it ("Overview — A summary of your data") | Delete it. |
| Monospace used for all small data labels as a "technical" look | Use tabular figures of a normal face. Monospace only for code, IDs, logs. |
| Spaced em-dash labels and middle-dot meta strings ("Revenue — Monthly", "A · B · C") | Plain labels. Put units and periods where they belong. |
| "→" appended to every link | Only when direction matters. |

## 6. Icons, emoji and imagery

- Emoji as icons or in headings: remove. Use a consistent icon set or none.
- An icon in a tinted rounded square at the top of every card: remove unless the icon aids recognition among many similar items.
- Stock illustrations in empty states: replace with a sentence and the next action.
- Avatar circles with initials used as decoration: use them only where identity matters (assignee, owner).
- Icon-only buttons without labels or tooltips: add accessible names.

## 7. Motion

- Fade-and-slide-up on every card at load: remove.
- Hover lift and shadow growth on every card: remove unless the card is clickable, and then use a small, fast change that shows it is interactive.
- Animated count-up numbers on every load: remove. Animate only when a live value changes and the change matters.
- Skeleton shimmer is fine for loading, but match final layout.
- Respect `prefers-reduced-motion`.

## 8. Content and data

- Names and companies: John Doe, Jane Smith, Acme Corp, Globex. Use domain- and region-appropriate data.
- Round, symmetrical numbers: 1,000 / 2,500 / 10,000. Use messy ones.
- Lorem ipsum anywhere. Use real-feeling text.
- Perfectly smooth rising curves. Real data has weekly rhythm, outliers and gaps.
- Every status "Active" or "Completed". Include delayed, failed, pending, needs review.
- Dates all in the same week. Spread them, use the locale's format.
- Marketing copy in a tool ("Supercharge your workflow", "Unlock insights"). Delete it.

## 9. Navigation and chrome

- Sidebar with Dashboard, Analytics, Reports, Customers, Settings. Use the sections the product really has, in the order users use them. For a single-purpose dashboard, a sidebar may not be needed at all.
- Search bar, bell icon and avatar in a top bar when none of them does anything. Include only what works.
- A "Pro plan" upgrade card in the sidebar, unless it is a SaaS product with plans.
- Breadcrumbs on a screen with one level.
- Collapsible sidebar toggle as the only interaction demonstrated.

## 10. Signs seen in the reference images

The images in `refs/` are good in places and contain tells in others. When you borrow from them, leave these behind.

| Tell | Where | Instead |
|---|---|---|
| Blue and purple blurred glow behind the window | 01, 02, 03 | A flat or very quiet backdrop, or none |
| Glass panels with an inner highlight and a colored shadow | 01, 02, 08 | A plain raised surface with a hairline |
| Gradient fill under every area chart | 01 | A line, or a flat low-opacity fill only where area means volume |
| Price digits fading out with a gradient | 02 | Solid text; dim only the decimal part with a muted color |
| "Welcome Back, Jason" as the page title | 02 | The page or period as the title |
| Two columns with the same header (7D%, 7D%) | 02 | Distinct headers that say what each column is |
| Mixed number formats in one column | 02 | One format per column |
| Rainbow folder or category icons on every row | 04 | Neutral icons; color for one meaningful category |
| Truncated file names that lose the extension | 04 | Truncate the middle, keep the suffix |
| Low-contrast tab labels and 9 to 10px HUD text | 03 | 4.5:1 contrast, 12px minimum |
| Loud saturated gradient on every tile | 08 | One hue per metric as a flat or lightly tinted tile, plus calm areas |
| Mono on every small label and header | 09 | Mono for IDs and timestamps only |
| Zero-padded counts beside normal ones (09, 36, 3) | 09 | One format |

## 11. The test

For each major element, ask:

1. If I swapped the subject for a completely different business, would this element survive unchanged? If yes, it is probably generic.
2. Can I say what decision this element supports?
3. Did I choose this treatment, or did I reach for it?

Generic elements that fail all three should be cut or reworked. Spend boldness in one place, such as one distinctive hero element, and keep the rest quiet and disciplined.

---

Adapted in part from unslop by Damir Sokolovsky (@heydamir), CC BY 4.0. Changes made.
