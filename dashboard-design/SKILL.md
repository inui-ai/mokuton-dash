---
name: dashboard-design
description: Design, build, redesign or critique dashboard and admin-panel UIs so they look intentional and usable instead of AI-generated. Covers information hierarchy, a design direction taken from the product, quiet chrome with one or two rich moments, KPI and chart choices, tables, controls, density, color, typography, states, and microcopy, with a set of visual reference screens. Use this skill whenever the user mentions dashboard, admin panel, analytics page, KPI cards, monitoring screen, back-office, internal tool, widgets, data visualization UI, "bikin dashboard", "desain dashboard", "rapikan UI dashboard", "unslop", or asks to make a dashboard look better, less generic, less "AI slop", or more professional. Use it even when they only paste screenshots or code of a dashboard and ask for improvements, and even if they never say "dashboard" but describe a screen full of metrics, charts, tiles and tables.
---

# Dashboard Design

A dashboard exists so one specific person can answer a specific question and decide what to do next, quickly. Most AI-generated dashboards fail this test while looking polished: four identical stat cards, a glowing gradient chart, a donut with three slices, a generic sidebar, and numbers that mean nothing. This skill replaces that default with decisions made for the actual subject, viewer and data.

Slop is not ugliness. It is a choice nobody made. Removing it is half the job; a clean screen that could belong to any product is simply the next template. Every run should end with a screen that only this product could have.

Several ideas here (the Direction block, quiet chrome with moments, the ordered passes, the token values) are adapted from unslop by Damir Sokolovsky (@heydamir), CC BY 4.0. Keep that credit in copies and adaptations.

Reply in the user's language (Indonesian if they write Indonesian), but keep code identifiers and tokens in English.

## Step 0: Pick the mode

- **Build**: a new dashboard from a brief. Run Steps 1 to 4.
- **Redesign**: the user supplies a screenshot, code or URL. Audit first, set the direction, then fix in passes (see "Redesign mode").
- **Review**: critique only. Use `references/review-checklist.md`, report by severity, and do not rewrite unless asked.

If the screen is already well designed, say so, suggest at most two or three small refinements with exact values, and stop. Never change a good screen just to make it different.

## Step 1: Ground it in a real viewer and decision

Settle these five things before any layout. Use the brief's answers; where it is silent, state concrete assumptions in two or three lines and continue. Ask only when a wrong guess would waste the whole build (for example, the domain is completely unknown).

1. **Subject**: the business or system (a clinic's bed occupancy, a delivery fleet, school attendance, billing). Specific nouns drive specific design.
2. **Viewer**: who opens it, how often, on what device, under what pressure.
3. **Primary question**: what they must know within five seconds.
4. **Actions**: what they do afterward (drill down, assign, approve, export). A dashboard with no action is a poster.
5. **Type**: operational, analytical, strategic or reference. It sets density, refresh and interaction. See `references/layout-and-density.md`.

Open your reply with a short "brief" block containing these answers.

## Step 2: Set the direction, then plan

Write five short lines, derived from the product and its viewer, not from what is trending:

- **Product**: what it does and for whom, in one plain sentence.
- **Character**: two or three concrete words ("calm, exact, a little warm"; "fast, technical, playful"). Not allowed: clean, modern, sleek, minimal, premium. They describe every template.
- **World**: the place or material the product naturally belongs to (instruments and night shifts, paper and ink, maps and window light). It sets the tint of neutrals, the accent, and the moments.
- **Moments**: one or two places where the screen gets rich color, material or detail, chosen from what the product shows: a rendered object, a chart whose colors each mean a series, a hero figure. Write what they are. See `references/moments-and-objects.md`.
- **Signature**: one small detail only this product would have, used consistently (a live status dot, keycaps, a route line). One, not five.

If the product has a real brand (logo, color, typeface), keep it and build the direction around it. A violet-to-blue gradient, sparkles and glow are slop even in a logo, unless the user says they are the brand.

Then make a compact plan:

- **Hierarchy**: one primary element, two or three secondary, the rest supporting. If everything is the same size, nothing is important.
- **Layout**: one-sentence concept plus an ASCII wireframe. Compare two if the first looks like a template. Name the focal point, the path the eye takes from it, the grid and which modules stay empty, the macro and micro space balance, and the overall direction (horizontal calm, vertical alert, diagonal action). See `references/layout-principles.md`.
- **Color**: neutral ramp, one accent, status colors reserved. See `references/tokens.md`.
- **Type**: Geist by default (or the brand font), with roles, a scale, the number treatment.
- **Data**: realistic sample data for the subject (see "Sample data").
- **Charts and tile forms**: for each, the question it answers and why that form. See `references/chart-selection.md`.

Look at the visual references (`references/refs.md`, then `view` the two or three closest images in `references/refs/`) before deciding moments, controls and density. Take qualities, never layouts.

Review the plan against `references/anti-slop.md`. If any part is what you would produce for any dashboard, change it and say what you changed and why. Only then write code.

In Redesign mode, show the audit and the direction and wait for the user's reaction before editing, because changing direction later means redoing everything. Skip the wait only if they said to just do it.

## What good looks like

- **One bright element.** Each screen has one polished thing that carries the color and craft: a rendered object, a rich chart, a hero figure. Everything around it is quiet, so it reads instantly.
- **Quiet chrome.** Navigation, buttons and text use tinted neutrals and one accent. Nothing glows or competes with the bright element.
- **A clear idea.** You can say in one sentence what the moment shows and why it belongs to this product.
- **Form follows data.** A ring, a dot grid, ranked rows, a line, a ticker: each tile takes the shape of its data. Sizes vary with importance.
- **Recognizable entities.** Logos, avatars and thumbnails in rows, so people scan by identity.
- **Quiet metadata.** Counts, timestamps, tickers and shortcuts as muted text or keycaps.
- **Real material.** Plausible data, objects with weight and light, copy in the product's own nouns.

## Step 3: Build

Follow the user's stack (React, Vue, Tailwind, shadcn, a chart library) and reuse its components and tokens. With no stack, produce one self-contained HTML file with CSS custom properties (start from `assets/tokens.css`) and inline SVG, or one chart library from a CDN.

Rules that matter most:

- **Hierarchy through size, weight and position, not boxes.** Group with space, alignment and dividers. Wrap content in a container only when the container means something.
- **Vary scale by importance.** The primary chart or table is large. Supporting metrics can be a compact strip or inline.
- **Every number has a reference.** Target, prior period, threshold or distribution, and say which. A delta without a baseline ("vs. last week") is decoration. Every metric label includes its period ("Net revenue · last 30 days").
- **Numbers are typeset as numbers.** Tabular figures, right-aligned in columns, one format per column, units visible, compact notation with the exact value one hover away.
- **Tables are first-class.** Sticky header, sortable columns with a clear default sort, density control, status as text plus shape, row actions on hover and keyboard focus. Name cells carry a logo or avatar and a muted secondary.
- **Controls are a system.** One height, radius and icon size; the accent means selected or primary; related actions are joined groups. See `references/controls.md`.
- **Show freshness.** "Updated 14:02" near live data; label partial periods.
- **Design the other states**: loading (skeletons that match the layout), empty (three kinds), error, stale or partial data, no permission. See `references/states-and-copy.md`.
- **Motion** only when it answers an action or shows a real change. No staggered fade-ins on every card, no hover-lift on every tile, no looping pulse on things that are not live. Respect `prefers-reduced-motion`.

## Redesign mode

When the user gives an existing dashboard:

1. **Look at it.** Run the app or open the file and take a screenshot if you can, so you judge what people see and not only the code. With only a screenshot, rebuild it as one static HTML file first and treat that as the original. With only a URL, fetch the page and work on a saved copy; say that the result is code the owner can hand to whoever owns the real site.
2. **Describe what it is for** in two lines (subject, viewer, primary question), flagging assumptions.
3. **Audit** against `references/anti-slop.md` and `references/review-checklist.md`. One line per sign, with where it lives. Separate structure problems (hierarchy, missing context, wrong chart) from surface problems (spacing, color, type).
4. **Decide how much to change.** Heavy slop: run the full process. Light slop: polish mode, fix only what the audit found, keep the palette, type and layout, and put bigger ideas in the report as suggestions. No slop: say so.
5. **Keep** what works, including brand colors, naming and the component library, unless they are the problem. Say what you are keeping.
6. **Fix in order**, finishing each pass across the whole screen before the next:
   1. **Spacing**: 4px scale, equal things equal, groups tighter inside than between.
   2. **Color**: one tinted neutral ramp, three text roles, one accent, reserved status colors; remove hue gradients, glows, blobs, neon borders.
   3. **Icons**: emoji out; one set, one size and stroke; one aligned icon column.
   4. **Copy**: no greeting headline, no hype, no exclamation marks; changes say what they compare to; mock data looks real.
   5. **Type**: chosen for the character; two weights; sentence case; tabular numbers.
   6. **Layout**: hierarchy, varied tile sizes, real app proportions.
   7. **Details**: nested radius, chart hierarchy and one accent per chart, quiet counts, visible focus, hover states.
   8. **Moments**: add or refine the one or two bright elements.
   9. **Motion**: remove loops and bounce, keep motion that explains.

   Spacing comes first because everything reads differently once the rhythm is right. Copy comes before type and layout because the length of a headline decides its size and place. Moments and motion come last because they should sit on a screen that already works without them.
7. **Check** with the self-critique below, render again if you can, and compare with the audit list.
8. **Report**: the direction, a few lines per pass, and anything the user must confirm or replace.

Exact values for every pass are in `references/tokens.md`.

## Color rules

- Backgrounds, surfaces, borders and text stay neutral (graphite) or very slightly tinted. The world shows in the accent, the charts and the moments, not in the surfaces. Dark graphite is a good default for dense monitoring screens, and the visual references lean that way; what makes a dark UI slop is the neon, the glow and the gradient, not the darkness. Light themes are equally valid when the brief or the reading environment calls for them.
- One accent for interaction and the primary data series. It covers a few percent of the screen.
- Status colors (good, warning, critical, info) carry status only. Never reuse critical red as a series color, and never rely on red versus green alone; add an icon, label or pattern.
- Entity colors (a coin, a category, a metric) are a small separate set; each means one thing everywhere.
- Categorical charts use at most five hues that stay apart for color-blind viewers. More series means small multiples, highlight-and-mute, or filtering.
- Text contrast 4.5:1 (3:1 for large text and meaningful marks). Dark mode is its own palette, not an inversion.

## Typography rules

- The house font is **Geist** (with **Geist Mono** for IDs, logs and timestamps), loaded from Google Fonts and set through `--font-ui` and `--font-mono` (see `references/tokens.md`). Keep a real brand font if the project has one; pick another family from `references/tokens.md` only when the direction's character clearly calls for it. Always include a fallback stack.
- Choose sizes and weights for small-size legibility with tabular figures.
- A narrow scale with clear roles; two weights; sentence-case labels; no tracked all-caps eyebrow on everything; no italic emphasis.
- Monospace for IDs, logs and timestamps, not for every small label.
- Running text under about 70 characters per line.

## Sample data

Data that looks fake makes the design look fake. Use names, places, codes and statuses that fit the domain and region (for Indonesia: Rupiah, local names and cities, WIB/WITA/WIT, BPJS vs umum). Avoid John Doe, Acme, Lorem ipsum, `$123,456`, and perfectly round numbers. Include a bad metric, an outlier, a gap, and a mix of statuses. Totals must reconcile across panels. Keep the data in one clearly named object so it is easy to replace.

## Copy

Name things by what users understand, in sentence case with plain verbs. Buttons say what happens ("Export CSV", "Assign to me"). No "Welcome back 👋", no marketing taglines, no emoji as icons, no subtitles that restate the title, no unverifiable claims ("Loved by 10,000+ teams"). Details in `references/states-and-copy.md`.

## Quality floor (without announcing it)

- Works from 360px wide up; priorities reorder on narrow screens; tables scroll inside their container.
- Visible keyboard focus, logical tab order, labels on inputs and icon buttons, text alternative or data table for charts.
- No color-only meaning; no text under 12px; touch targets at least 40px where touch is used.
- Chart titles state the measure and unit or the takeaway; direct labels over legends; light gridlines.

## Self-critique before replying

Look at it as the viewer. Can they get the primary answer in five seconds? Does the eye land on the focal point first and move on without hunting? Is any number without a reference? Is there a box that exists only because "dashboards have cards"? Is anything repeated four times identically? Is there a moment, and only one or two? Swap the product name for another product's: would the screen still fit? If yes, push the direction harder in the copy, the data and the moment. Remove one accessory, then deliver. Render and screenshot when you can, and fix what you see.

## Do not

- Do not rename the product or invent features, claims or data.
- Do not replace removed decoration with new decoration, or swap one trend for another (glass, grain, noise, neon, bento grids).
- Do not give every product the same look. The direction decides the tint, type and moment, not habit.

## Reply format

Keep it short: the brief (with assumptions), the one or two key design decisions and why, the code or file, and what the user must replace with real data. Do not narrate the checklist.

## Reference files

- `references/refs.md`: notes on the nine visual references in `references/refs/` (what to take, what to leave). Read in Step 2, then `view` the closest images.
- `references/anti-slop.md`: catalogue of generic dashboard tells and alternatives. Read in Step 2 and in audits.
- `references/tokens.md`: spacing, layout, neutral ramps, accent and status rules, type, radius, motion. Read when choosing values.
- `references/moments-and-objects.md`: choosing and building the rich moments, with code for objects, dot grids and rings. Read when designing moments or tile forms.
- `references/controls.md`: buttons, joined groups, filters, keycaps, tables, navigation. Read when building chrome.
- `references/chart-selection.md`: which chart answers which question, and chart rules. Read when choosing or styling any chart.
- `references/layout-principles.md`: grids and modules, focal point and flow, white space, visual movement, tension, direction. Read in Step 2 when drawing the wireframe and when a screen feels off.
- `references/layout-and-density.md`: layout per dashboard type, grid, responsive behavior.
- `references/states-and-copy.md`: loading, empty, error, stale states and microcopy.
- `references/review-checklist.md`: audit and self-review list and report format. Read in Review and Redesign modes.
- `assets/tokens.css`: starter design tokens to adapt, not copy blindly.
