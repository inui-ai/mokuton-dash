# Visual references

Nine reference screens live in `refs/`. Look at the two or three closest to the brief with the `view` tool before you design the moments, controls and density of a screen. Take qualities (how a number is set, how color is rationed, how an object is placed), never the subject, palette or layout. Every product still gets its own screen.

The references share a taste, which is the default when the brief leaves the look open:

- Dark graphite surfaces with hairline borders, one accent, status colors kept small.
- Compact and modular: tiles and rows in several sizes, each shaped to its data.
- Richness in one or two moments: a rendered or illustrated object that belongs to the data (a payment card, a folder, a creature, a document stack), not in the chrome.
- Quiet metadata: counts, tickers, timestamps and shortcuts as muted text or keycaps, not glowing pills.
- Recognizable entities: logos, avatars and thumbnails in rows, so people scan by identity.

Some references also contain the tells this skill removes (glow backdrops, glass, gradient text, "Welcome Back"). Each entry below says what to take and what to leave. Do not copy a reference wholesale.

These nine screens are mock screens made for this skill: the data is invented, the products are fictional, and the images ship under this repo's CC BY 4.0 license. A few of them keep a deliberate flaw so the notes can point at it. If you swap in a real screenshot later, note its source and its license beside it, because it keeps its own rights.

## Contents
1. 01 Bank, glass cards
2. 02 Crypto, sidebar and table
3. 03 Game HUD and profile
4. 04 Knowledge base, folders
5. 05 Widget sheet
6. 06 Button groups
7. 07 Contextual tool strips
8. 08 Fitness tiles
9. 09 Contracts dashboard
10. Which reference for which job

## 1. `refs/01-bank-glass-cards.webp`

A banking dashboard in a window frame: balance, a weekly spending chart, two rendered payment cards, recent transactions, quick actions.

Take
- The payment cards are the moment: real-looking objects (chip, network mark, masked number) tied to the money they represent.
- Transactions carry the merchant's logo, a muted date, and a right-aligned signed amount in red or green.
- Quick actions: one filled primary (Send Money) among neutral secondary buttons.
- The balance is the largest figure, with its change and its period ("today").

Leave
- The blue and purple glow backdrop, the glass panels and the gradient-filled area chart.
- The chart has no values or unit on its axes, and the date appears twice in each transaction row.

## 2. `refs/02-crypto-sidebar-table.webp`

A trading dashboard: grouped sidebar, price ticker, large price cards with a sparkline, a market table with rank, coin, price and 7-day change.

Take
- Navigation grouped under quiet group labels, with counts and a "Beta" tag as small text.
- "Last update: 2 min ago" next to a live feed: freshness is shown.
- A thin colored edge on each price card keyed to the coin's own brand color, so identity is encoded once, consistently.
- Table rows: rank, logo, name with the ticker muted beside it, sortable headers, change as a signed percent.
- A dimmed decimal part on a price is a good detail, if done with a solid muted color.

Leave
- "Welcome Back, Jason", the glow behind the sidebar, the fading gradient on the price digits.
- Two columns both headed "7D%", and prices that switch between `$102,648.00` and `1.01`: one number format per column.

## 3. `refs/03-game-hud-profile.webp`

A game dashboard: top HUD with level, timers and currencies, an icon rail, a profile header with tabs, an equipped-item strip, and a feed of recent catches with creature art.

Take
- The vocabulary and objects of the world (bait, traps, creatures) instead of generic admin labels.
- One illustrated creature per card is the moment; everything else stays quiet.
- State by dimming: an uncaught entry is muted, a caught one is full strength.
- Reward chips (+1 MTH, +56 COIN) as small data tokens; one cyan accent for the primary action.
- Underline tabs for sections of one object.

Leave
- The icon-only rail. It looks calm, but with no labels or tooltips it costs discoverability; keep labels on hover at least.
- A HUD of timers and currencies that competes with the page title. Keep it one line and muted.

## 4. `refs/04-knowledge-base-folders.webp`

A knowledge base: workspace switcher, search with a shortcut keycap, a folder tree with counts, folder cards with illustrated folders, a files table with owners.

Take
- The `⌘K` keycap in search; counts at the right of tree rows as muted numbers.
- Folder cards whose illustration carries data (an "Updated 2h" chip, a version label, a ZIP size).
- A breadcrumb and a files table with avatars for who added what.
- Neutral graphite chrome with the colored objects confined to the cards.

Leave
- Four equal folder cards. When one folder leads, give it a wider cell; equal cells say the four are equal.
- A colored marker on every tree row. Keep the hue on the space, not on everything inside it.
- File names truncated so the extension is lost (`.pc`, `.xl`); truncate the middle, keep the extension.

## 5. `refs/05-widget-sheet.webp`

A sheet of small widgets: unread mail, year progress as dot grids, task list with an overdue flag, CPU line, rings, network speed, wind compass, stock rows, revenue and visitors counters.

Take
- Form follows data. Progress through a month is a dot grid, a percentage is a ring, wind is a compass, a list of prices is rows. No two data shapes are forced into the same card.
- Every figure says its period in the label: "net revenue · last 30 days", "visitors · last 7d".
- One consistent tile surface, hairline, and radius, with a small set of accent colors.
- Overdue is shown as a word in the warning color, not as a red card.

Leave
- This is a catalogue, not a screen. On a real dashboard, rank the tiles and make one of them clearly larger.

## 6. `refs/06-button-groups.webp`

A catalogue of joined controls: pagination, segmented toggles, split buttons, stepper, input with attached action, toolbar groups, counts attached to buttons.

Take
- Joined groups that share one border and one radius reduce clutter. Related actions read as one control.
- One accent (green) means "selected or primary" everywhere it appears. Destructive actions use a red-tinted group.
- Same height, same radius, same icon size, text labels beside icons.
- A count attached to its button (`Save | 1337`) instead of a floating badge.
- Disabled is visibly muted, not hidden.

Leave
- Do not use several different colored fills in one toolbar. Pick one accent and keep it for selection and the primary action.

## 7. `refs/07-contextual-toolstrips.webp`

A set of contextual control strips: the same frame on the left and right, the center changes with the selected tool. Swatches, gradient sliders, tick-mark sliders (Rotate 360°, Scale 100%), alignment and transform groups.

Take
- A stable frame with a variable center: filter and tool bars that change with what is selected, while close and global controls stay put.
- Tick-mark sliders with the live value above the handle, for direct manipulation of a range.
- Group labels at the left of a group ("Transform:", "Align:").
- Color appears only where color is the content (swatches, gradient editors).

Leave
- Rainbow gradients as chrome. They are fine as the thing being edited.
- This is a tool surface. Borrow the contextual-bar idea for analytical dashboards with selection filters; do not borrow the density wholesale.

## 8. `refs/08-fitness-tiles.webp`

Fitness tiles: step count, heart rate, distance, calories ring, hiking, workout time, water, progress ticks, heart-rate zone slider.

Take
- A huge figure with a small unit (`13.450 Steps`, `95 bpm`, `1.8 Liters`).
- Each metric always gets the same form and the same hue, so hue means "this metric" everywhere.
- Rings for remaining budget, tick bars for progress, a slider for a zone.

Leave
- A saturated gradient on every tile with glow. When every tile is loud, none leads. Use one hue per tile as a flat fill or a quiet tint, and keep at least one calm area.
- Small text on saturated backgrounds; check contrast.

## 9. `refs/09-contracts-dashboard.webp`

A contracts dashboard: three stat tiles with ghosted illustrations of the thing counted, a weekly bar chart with a dashed target line and one highlighted bar, a recent projects table, filters, Export and New Contract.

Take
- The bar chart: neutral bars, one accent bar for the selected day, a dashed reference line labeled on the axis.
- Deltas with a baseline ("+6 vs last month").
- "Last updated at 14:25" in muted text in the header.
- Action hierarchy: Export is secondary and New Contract is the single accent button.
- Ghosted corner illustrations that match what each count is (checks for pending signatures, a folder for total, crossed documents for cancelled).

Leave
- Three equal tiles in a row is still the template shape; vary widths or merge the stats into a strip when they are not equally important.
- Zero-padded `09` next to `36` and `3`: one number format per column.

## 10. Which reference for which job

| Building | Look at |
|---|---|
| Finance, payments, balances | 01, 09 |
| Live market or monitoring feeds, tables with deltas | 02, 05 |
| Gamified or consumer app with identity and progress | 03, 08 |
| Content or file management, workspace tools | 04 |
| Many small metrics, glanceable tiles | 05, 08 |
| Toolbars, filters, segmented and split controls | 06, 07 |
| Operational admin with tables, charts and actions | 09, 02 |
