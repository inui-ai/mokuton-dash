# Mokuton-dash

Is Agent skill that helps you build, rework, and critique dashboard UI so it looks designed on purpose, not like AI template output.

## Preview

A cold-chain monitoring dashboard, in dark and light theme.

| Dark | Light |
|---|---|
| ![Cold-chain dashboard, dark theme](docs/preview-dark.webp) | ![Cold-chain dashboard, light theme](docs/preview-light.webp) |

## The problem it solves

AI-built dashboards all look the same: four equal stat cards at the top, an area chart with a gradient and glow, a three-slice donut, a "Dashboard / Analytics / Reports / Settings" sidebar, sample data like "John Doe" with round numbers, and a "Welcome back 👋" greeting. Tidy, but it does not help anyone make a decision.

This skill changes how Claude works:

1. **Start from the user and the decision**, not from components: who opens it, what their main question is, what they do next.
2. **Direction from the product**: character, world, moments, and one signature detail, then check it against the anti-slop list before writing code.
3. **Calm chrome, one or two rich moments**: a payment card, folders, an illustration, a carefully drawn chart. Everything else stays neutral.
4. **Shape follows data**: rings, dot grids, tickers, ranked rows, not one card shape for everything.
5. **Numbers always have a comparison and a period**, and charts are chosen from the question.
6. **Sample data that makes sense** for the domain, including the ugly cases.
7. **Complete states**: loading, empty, error, stale data, no access.
8. **Redesign in order**: audit, then 9 stages (spacing, color, icons, copy, type, layout, detail, moments, motion).
9. **9 reference images** inside the skill, each with a note on what to take and what to leave.

## Repo contents

```
dashboard-design-skill/
├── README.md
├── LICENSE                      # CC BY 4.0
├── NOTICE.md                    # unslop attribution and reference image notes
├── examples/
│   └── prompts.md               # prompts to test the skill
├── docs/
│   ├── preview-dark.webp        # README preview, dark theme
│   └── preview-light.webp       # README preview, light theme
└── dashboard-design/            # <- the skill folder
    ├── SKILL.md                 # main instructions
    ├── references/
    │   ├── refs.md              # notes on the 9 reference images
    │   ├── refs/*.webp          # reference images
    │   ├── anti-slop.md         # catalog of "AI-made" tells and alternatives
    │   ├── tokens.md            # spacing, neutral ramp, accent, type, radius, motion
    │   ├── moments-and-objects.md # moments, objects from code, shape follows data
    │   ├── controls.md          # buttons, grouped controls, filters, tables, navigation
    │   ├── chart-selection.md   # question -> chart type, chart rules
    │   ├── layout-principles.md # grid, focal point, white space, eye flow, tension, direction
    │   ├── layout-and-density.md# layout per dashboard type, responsive
    │   ├── states-and-copy.md   # empty/error/stale states, UI writing
    │   └── review-checklist.md  # audit list and report format
    └── assets/
        └── tokens.css           # starter design tokens (dark graphite default, light available)
```

## How to install

**Claude Code**

```bash
# for all projects
cp -r dashboard-design ~/.claude/skills/

# or one project only
mkdir -p .claude/skills && cp -r dashboard-design .claude/skills/
```

**Claude.ai / Claude app**

Upload `dashboard-design.skill` (or a zip of the `dashboard-design` folder, with `SKILL.md` inside that folder) through the Skills settings. The exact menu can differ by app version and organization policy.

```bash
zip -r dashboard-design.zip dashboard-design
```

## How to use it

You do not need to call the skill by name. Just ask as usual:

- "Build a monitoring dashboard for a dental clinic with 3 branches."
- "This dashboard looks generic, please unslop it."
- "Audit this dashboard UI and order the fixes."

More examples are in `examples/prompts.md`.

For sharper results, say what the business or system is, who uses it and on which device, the most important question it must answer, and the stack you use. If you leave these out, Claude writes its assumptions at the start of the answer.

## Built-in taste from the reference images

If the brief does not set the look, the skill leans toward: dark graphite surfaces with hairlines, one accent, compact tiles in varied sizes, objects rendered or illustrated as moments, and quiet metadata (counts, timestamps, keycaps). The light theme is still supported. Change this lean in the "Color rules" section of `SKILL.md` and in `references/refs.md`.

## Fonts

The default font is **Geist** (and **Geist Mono** for IDs, logs, and timestamps) from Google Fonts, set through the CSS variables `--font-ui` and `--font-mono` in `assets/tokens.css`. If your project has its own brand font, the skill uses that.

## Customizing

- **Your own style**: change `assets/tokens.css` and `references/tokens.md`.
- **Reference images**: replace the files in `references/refs/` and update `references/refs.md`. See the copyright note below.
- **A specific domain**: add a file in `references/` (for example `healthcare.md`, `logistics.md`) with common metrics, terms, and patterns, then link it from the "Reference files" section of `SKILL.md`.
- **Language**: the instructions are written in English because that is the most reliable for models; Claude replies in the user's language.

## License and attribution

This repo adapts ideas and values from [unslop](https://github.com/heydamir/unslop) by Damir Sokolovsky ([@heydamir](https://x.com/heydamir)), CC BY 4.0, so this repo also uses **CC BY 4.0**. Keep that credit in copies and adaptations. Details are in `NOTICE.md`.

**The images are not covered by this license.** The screens in `references/refs/` and in `docs/` are visual references from other designers, and their authors are not identified here. Before you keep the repo public, replace them with images you own or have permission to share, or add credit and ask for permission.
