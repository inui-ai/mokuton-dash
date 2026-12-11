# States and microcopy

Words and states are part of the design. Each one should help the viewer understand what they are looking at, or what to do next.

## Contents
1. Loading
2. Empty
3. Error
4. Stale and partial data
5. No permission
6. Success and confirmation
7. Naming and labels
8. Numbers, dates and units
9. Voice
10. Before and after examples

## 1. Loading

- Use skeletons that match the final layout so nothing jumps.
- Load the primary element first. Show filter controls immediately.
- For slow queries, say what is happening: "Calculating for 14 branches…". Show progress if known.
- Never use a full-page spinner for partial updates; refresh the affected panel only and keep the old values visible but marked as updating.

## 2. Empty

Distinguish between three situations and treat each differently:

| Situation | What to show |
|---|---|
| Nothing exists yet (first use) | What this view will show, and the one action that creates data. "No orders yet. Orders from your shop appear here once a customer checks out." + [Connect a shop] |
| Filters hide everything | Say that filters caused it, list them, offer to clear. "No orders match Surabaya, Nov 2026, Refunded. [Clear filters]" |
| Nothing is wrong, and that is good | Say so plainly. "No late deliveries today." Do not celebrate with confetti or emoji. |

Avoid stock illustrations. A sentence and an action are enough.

## 3. Error

An error message states what happened, what is affected, and what to do. It does not apologize, joke or blame the viewer.

- Say what failed: "Couldn't load stock levels."
- Say the scope: "Other panels are up to date."
- Give a next step: [Retry], or "Check the warehouse connection in Settings", or who to contact.
- Include a reference or time for support when relevant.
- Validation errors appear next to the field, explain the rule ("Enter a date after 1 Nov 2026"), and keep the input.

## 4. Stale and partial data

Dashboards that hide staleness are dangerous.

- Show when each data source was last updated, near the data it affects: "Updated 14:02".
- If one source is down: "Payments data is from 13:40; the feed is offline." Mark affected numbers visually, not only in a footer.
- Partial periods ("Nov 1–11") are labeled as partial so they are not compared as complete with previous months. Show a projection separately and label it.
- Show data lag where it exists: "Figures settle after 24 hours."

## 5. No permission

- Say what the viewer cannot see and who can grant access. "You don't have access to payroll. Ask an admin to add you to Finance."
- Do not show blurred fake data.

## 6. Success and confirmation

- Name the result with the same verb as the action: button "Publish" → "Published". "Assign to me" → "Assigned to you".
- Confirm destructive actions by naming what will be lost: "Delete 14 orders? This can't be undone." Buttons: [Delete 14 orders] [Cancel].
- Offer undo for reversible actions instead of confirmation dialogs.

## 7. Naming and labels

- Use the vocabulary of the people who use the screen, not the database. "Unpaid invoices", not "AR_open_items".
- One name per concept across the whole product.
- Metric labels say what is counted and the unit: "Orders shipped", "Average handling time (min)".
- A metric with a special definition has the definition one hover or tap away. "Active user: signed in at least once in 28 days".
- Buttons say what happens: "Export CSV", "Save changes", "Add branch", not "Submit", "OK", "Go".
- Sentence case everywhere. Short labels first, detail in secondary text only when it adds information.

## 8. Numbers, dates and units

- Format for the locale. Indonesian: dot as thousands separator and comma as decimal (1.284,5), Rp prefix, 12 Nov 2026. English: comma thousands, point decimal. Do not mix.
- Compact large numbers where space is tight (Rp 4,2 M), with the exact value on hover and in tables.
- Show units on every number or in the column header, once.
- Use tabular figures and right-align columns of numbers.
- Time zones: show them when viewers span more than one. WIB, WITA and WIT for Indonesia.
- Relative time ("5 min ago") for live feeds; absolute time for records and logs.
- Percent changes state the base: "+8% vs. Oct".

## 9. Voice

- Plain, direct, active. The interface does not have a personality that jokes during errors.
- Remove filler: "Here's an overview of your…", "Easily manage your…", "Welcome back!".
- No exclamation marks, no emoji, no marketing adjectives (powerful, seamless, insights).
- Each text element does one job. If a subtitle repeats the title, delete it.

## 10. Before and after examples

| Before | After |
|---|---|
| Welcome back, Sarah! 👋 Here's your overview | (remove) or "Kamis, 11 Des 2026" |
| Oops! Something went wrong | Couldn't load shipments. Other panels are up to date. [Retry] |
| No data available | No shipments match Surabaya and "Delayed". [Clear filters] |
| Submit | Save changes |
| Revenue — Monthly | Monthly revenue (Rp juta) |
| +12.5% | +12,5% vs. Okt |
| Insights | Biggest changes this week |
| Total Users | Active clinics (signed in in the last 28 days) |
