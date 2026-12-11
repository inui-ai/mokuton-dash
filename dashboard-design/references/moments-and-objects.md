# Moments and objects

A dashboard stays quiet by putting its richness in one or two places. Those places are moments: a rendered or illustrated object, a chart drawn with care, a figure set beautifully. Everything else is neutral chrome.

Adapted in part from unslop by Damir Sokolovsky (@heydamir), CC BY 4.0. Changes made.

## Contents
1. What counts as a moment
2. Choosing the moment for this product
3. Build it in code
4. Generated images
5. Form follows data
6. Placing a moment
7. Check

## 1. What counts as a moment

- A real-looking object that the number or list is about: a payment card next to spend, a folder next to files, a document stack next to contracts, a creature next to a catch.
- One chart drawn with care, where each color means a series.
- A hero figure with its unit and comparison, set at a size that gives it weight.
- A status that feels alive: a live dot, a ticking timer, a ticker that scrolls on its own.

Not moments: glowing blobs, orbs, abstract mesh, stock robots, 3D cubes, decorative gradients.

## 2. Choosing the moment for this product

1. Name the physical or visual thing the product deals with. Money has cards and notes, logistics has parcels and trucks, a clinic has charts and instruments, a school has notebooks.
2. Pick the one place on screen where that thing helps the viewer understand the number next to it.
3. Say what it shows in one sentence. If you cannot, it is decoration.
4. Use one or two per screen. If every tile has an illustration, none of them is a moment.

## 3. Build it in code

For dashboards, objects are usually better built in code than generated: they stay sharp, match the palette, can carry live data, and cost nothing to change.

A card object with a real chip, masked number and soft light, in plain CSS:

```html
<div class="pay-card" aria-hidden="true">
  <span class="chip"></span>
  <span class="pan">•••• •••• •••• 4821</span>
</div>
<style>
.pay-card {
  --w: 220px;
  width: var(--w); aspect-ratio: 1.586; border-radius: 14px; padding: 16px;
  position: relative;
  background:
    linear-gradient(135deg, rgb(255 255 255 / .10), rgb(255 255 255 / 0) 40%),
    #1c1c1f;
  border: 1px solid rgb(255 255 255 / .10);
  box-shadow: 0 12px 24px rgb(0 0 0 / .35);
  transform: rotate(-8deg);
}
.pay-card .chip {
  display: block; width: 34px; height: 26px; border-radius: 5px;
  background: linear-gradient(135deg, #d9d9dc, #8f8f95);
}
.pay-card .pan {
  position: absolute; left: 16px; bottom: 14px;
  font: 12px/1 ui-monospace, monospace; letter-spacing: .08em; color: #a1a1a6;
}
</style>
```

The gradient here is a neutral tone shift on a physical object, which is allowed. A hue-to-hue gradient is not.

A dot-grid progress tile (month or year elapsed) with a few lines of JS:

```html
<div class="dots" role="img" aria-label="June 2026, 60% elapsed"></div>
<style>
.dots { display: grid; grid-template-columns: repeat(10, 6px); gap: 4px; }
.dots i { width: 6px; height: 6px; border-radius: 50%; background: var(--line-strong); }
.dots i.on { background: var(--text-strong); }
</style>
<script>
const total = 30, done = 18, box = document.querySelector('.dots');
for (let n = 0; n < total; n++) {
  const d = document.createElement('i');
  if (n < done) d.className = 'on';
  box.appendChild(d);
}
</script>
```

A ring for a remaining budget (60% shown):

```html
<svg width="72" height="72" viewBox="0 0 72 72" role="img" aria-label="60% of daily budget used">
  <circle cx="36" cy="36" r="28" fill="none" stroke="var(--line-strong)" stroke-width="6"/>
  <circle cx="36" cy="36" r="28" fill="none" stroke="var(--accent)" stroke-width="6"
          stroke-linecap="round" stroke-dasharray="105.6 175.9" transform="rotate(-90 36 36)"/>
  <text x="36" y="40" text-anchor="middle" font-size="14" fill="var(--text-strong)">60%</text>
</svg>
```

Circumference is 2πr. For r = 28 it is about 175.9, so the filled length is 175.9 × the fraction.

Other objects that read well in plain CSS and SVG: a stack of documents with offset layers, a folder with a tab and a chip, a ticket, a parcel with a label, a keycap, an avatar stack. Keep them flat or lightly lit, with one neutral shadow, in the page's own palette.

## 4. Generated images

Dashboards rarely need generated images. Use one for an empty state, onboarding, a marketing moment, or when the user asks. If an image tool is connected:

- Show the prompt, model and size, and ask before running, since generation can cost money.
- One object, studio lit, on a plain background in the exact page color, soft contact shadow, no text, no logos, no UI.
- Name the angle you need ("tilted 20 degrees, seen slightly from above") and the aspect ratio at twice the display size.
- Remove the background or blend the edges into the page color with a soft mask. A hard rectangle of a different black is a tell.
- Save the file into the project's assets. Give it a real `alt`.

If there is no tool, build the object in code, or leave an empty slot as a plain surface step with the right radius and no text, and put the prompt in your reply, not on the page.

## 5. Form follows data

Pick the form from the shape of the data.

| Data | Form |
|---|---|
| Elapsed share of a fixed period | Dot grid or progress bar |
| Share of a budget or goal | Ring or bullet bar |
| Trend over time | Line or columns |
| Ranked list | Rows with thin bars |
| A live price list | Ticker rows |
| Direction and magnitude | Compass or gauge, only if direction is the point |
| One number | The number, its unit, its period and a reference |

Vary tile sizes with importance. A tile for the primary question is larger than a tile for a side metric. Do not fill a tile with a sparkline, mini bars and an icon just because there is room.

## 6. Placing a moment

- Let an object overlap the edge of its card by 10 to 20 percent, slightly rotated, with a soft shadow in the darkest color of the ramp, so it sits in the same space as the UI.
- Ghost illustrations (very low contrast, in a card corner) work only when each one shows what that tile counts.
- Everything inside one visual tells the same story: if the list shows invoice INV-0142 for a client, the card next to it shows the same client and amount.
- Keep objects out of the tab order and give decorative ones `aria-hidden="true"`.

## 7. Check

- Can I say in one sentence what the moment shows and why it belongs to this product?
- Is there only one or two of them?
- If I remove it, does the screen still work? It should.
- Are the surfaces around it quiet enough that it reads at once?
