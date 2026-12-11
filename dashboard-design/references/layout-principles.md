# Layout principles for dashboards

The theory of layout (grids, focal points, white space, visual movement, tension, direction) applied to screens full of data. Use it in Step 2 when you draw the wireframe, and in audits when a screen "feels off" and you need to say why. Per-type patterns are in `layout-and-density.md`.

## Contents
1. Ask three questions first
2. Grids and modules
3. Focal point and flow
4. White space
5. Repetition and connection
6. Visual movement
7. The structural net, as a check
8. Tension, used on purpose
9. Overall direction
10. Print and export
11. Quick test

## 1. Ask three questions first

Layout follows the message, the medium and the purpose. Answer these before placing anything.

| Question | For a dashboard |
|---|---|
| What is the message or mood? | Calm and steady (a finance summary) or urgent and alert (an incident board)? A busy, loud layout contradicts a message of calm; an orderly one can hide urgency. |
| Where will it be viewed? | Laptop at arm's length, a phone on the go, a wall display from three meters, a printed monthly report. Size, density and interaction all change. |
| What is it meant to do? | Inform, prompt an action, compare, or persuade (an owner's weekly summary). The purpose decides what comes first. |

Write the answers into the brief and let them settle density, direction and how much empty space the screen gets.

## 2. Grids and modules

A grid gives the screen order and lets people predict where things are. Choose the grid to suit the content; do not bend the content to a default.

- **Column grid**: vertical bands that organize content. A common app structure is a fixed sidebar plus a fluid 12-column content area.
- **Modular grid**: columns plus rows, producing modules. Each tile, chart or table occupies one or more modules. Modules can span (a main chart across eight columns and three rows) and some can stay empty on purpose.
- You do not have to fill every module. An empty module is a decision about space, not a gap to be patched with another widget.
- Align to a few strong edges and let tile sizes vary by importance, as `layout-and-density.md` describes.
- Other proportional systems (thirds, golden ratio) are tools for a main area when they fit, not rules.

## 3. Focal point and flow

- **One focal point.** The element that attracts the eye first: the hero figure, the main chart, the alert list. Without one the screen feels flat and forgettable. Make it by size, position, contrast or isolation, and keep the others quieter.
- **A visual journey.** After the focal point, people should reach the next thing they need without hunting. Plan the order: primary answer, its explanation (breakdown, trend), then detail (table), then actions.
- Ways to guide the eye on a dashboard: order of elements, alignment that leads along a row or column, a smaller point of interest that bridges two areas (a highlighted bar that matches a highlighted table row), and clear, findable placement of the information people look for most.
- Keep important information easy to locate: the same kind of thing lives in the same place from screen to screen.

## 4. White space

White space is the area around and between elements. It need not be white and it is not wasted. It separates related from unrelated groups, supports hierarchy, makes the layout easier to understand, and emphasizes the focal point.

Two scales:

- **Macro**: the open area around major sections and panels. More macro space reads as calm, modern, premium. Good for strategic summaries and anything glanced at quickly.
- **Micro**: spacing between rows, lines, labels and compact items. Tight, orderly micro spacing reads as informative and serious. Essential in data-dense tables.

When there is a lot of content (an analyst's dense view), macro space shrinks and micro spacing has to be especially careful. When there is little, use macro space to isolate the focal point.

Two roles:

- **Passive**: supports legibility and appearance without steering the order (line height, padding inside a cell, space around a paragraph).
- **Active**: separates sections and sets sequence (the gap between the summary strip and the detail table, the extra space before a new group of controls).

Practical approach: list the content first, pick a macro and micro balance that fits the message, audience and viewing distance, use space to show which things belong together, check that it is still readable and navigable, then add passive space for legibility and active space for sequence. Plan space as deliberately as you plan placement.

## 5. Repetition and connection

Repeating a visual feature links separate areas. On a dashboard the repeated feature is usually:

- A color (the accent for the selected segment in the chart, the matching row in the table and the chip in the filter bar).
- A shape or mark (the same dot style for status everywhere).
- A form (every ranked list drawn the same way).

Repeat on purpose and for meaning. Repeating identical cards to fill a grid is a different thing and reads as template.

## 6. Visual movement

Movement is how a screen leads the eye. Four sources:

- **Shape**: long bars, rows and slanted elements lead along their length. A wide row of tiles leads horizontally; a feed column leads down.
- **Subject and cues**: gestures, gazes and implied actions point somewhere. In a UI the equivalents are arrows that mean something, a highlighted row, a cursor affordance, an object whose edge points to the figure it relates to, or an avatar facing the content.
- **Movement from several elements**: a rising sequence of bars suggests upward motion; a ranked list suggests top to bottom.
- **Structure of the canvas**: see the next section.

People follow the path the layout makes feel natural. Going against it feels uncomfortable, so avoid placing the next step where the path does not lead.

## 7. The structural net, as a check

Arnheim's idea is that an empty canvas already has a structure of attention: a center of focus slightly above the exact middle, corner-to-corner diagonals, points midway between center and corners, and the horizontal and vertical lines through them. Elements placed on these points and lines tend to gain attention.

Use it as a sanity check, not a law (screens also have strong reading conventions: left to right, top to bottom, header and navigation positions). Questions to ask:

- Is the focal point near the center of attention, a little above the middle of the content area, or deliberately placed elsewhere for a reason?
- Does a diagonal from the top-left to the bottom-right pass through the things the viewer needs in order?
- Are the secondary points of interest placed so they support the focal point rather than compete with it?

## 8. Tension, used on purpose

Visual tension is the unease created when elements point in many unrelated directions, or fight the layout's natural paths. Left to chance it makes a dashboard feel disorganized.

- Reduce accidental tension: remove random directions, competing accents, and elements that break the alignment. Give the screen a unified path to its focal point.
- Use deliberate tension where it serves the message. An incident board can break its own calm to make a critical alert impossible to miss: a misaligned, higher-contrast row, an accent used nowhere else. That is tension with a job.
- Never use tension as decoration. If you cannot say what the discomfort is for, remove it.

## 9. Overall direction

A composition's dominant direction sets a feeling before details are read. It describes where the elements lead the eye, not just whether the screen is wide or tall.

| Direction | Feeling | Dashboard use |
|---|---|---|
| Horizontal | Calm, stable | Timelines, wide trend charts, rows of comparable tiles; good for steady summaries |
| Vertical | Balanced, bold, alert | Feeds, ranked lists, alert columns; good for queues and monitoring |
| Diagonal | Movement, action | Rare; a progress or funnel that steps down and across, or a deliberate emphasis on change |

Color can reinforce direction when the two agree: a warm accent running through a rising sequence strengthens the sense of growth, while status colors along an alert column strengthen urgency. When color and direction say different things, the screen feels confused.

## 10. Print and export

Strategic dashboards are often exported to PDF or printed. For those: keep important content inside margins (leave clear edges), avoid elements that depend on bleeding to the edge unless you control the output, give the page print styles, and check the grid at paper proportions.

## 11. Quick test

1. Where does the eye land first, and is that the right thing?
2. Does it then go to the second most important thing without effort?
3. Can I tell which things belong together without reading them?
4. Are empty areas intentional, and is every module that is filled worth its space?
5. Does the overall direction match the mood (calm, alert, active)?
6. Is any tension there on purpose, with a job to do?
7. Is the structure right for this medium (phone, laptop, wall display, paper)?
