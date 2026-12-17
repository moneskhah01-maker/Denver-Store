# Denver

A clothing store you shop on a live model.

Denver opens on a landing page, then hands you to a fitting studio: you pick a
female or male figure, set the height, build and size, and every look in the
collection is shown on that body. You can add a whole outfit to the cart, or
just the jacket.

## What is in here

One file. `index.html` is the entire shop: markup, styles, script and all of the
model photography, with no build step, no framework and no network requests at
runtime. Open it in a browser and it runs.

## The landing page

- A hero carousel of ten looks arranged on a ring, men and women alternating.
  One model holds the front for three seconds, then the ring turns left and the
  next one arrives from the right. Distance from the front drives the horizontal
  position, the scale and the blur, so the ring reads as depth rather than as a
  slideshow.
- Four featured looks, each standing on its own lit plate. Opening one loads
  that exact look on the right model, skipping the chooser.
- Four rails (Everyday, Office, Occasion, Outerwear) shown as the garments
  alone, with no body. The featured place is wider and taller than the other
  three, and every three seconds the rails step round the four places with a
  soft crossfade. Each rail holds several garments and shows the next one on
  each full turn, so the whole window refreshes every twelve seconds. Hovering
  the section holds it still. Opening one filters the studio to that rail.
- A small view of the studio itself, built in CSS rather than screenshotted, so
  it scales with the page and costs nothing to download.
- The page alternates paper and graphite: white hero, dark marquee, white
  looks, graphite rails, white explainer, graphite close.

## The studio

- **Model chooser** — female or male, as the first screen.
- **Looks grid** — 21 women's and 8 men's looks, filterable by rail.
- **Fit** — height and build sliders plus an XS–XXL size chart. Changing the
  size visibly changes the figure, so the fit is something you see.
- **Pieces** — every look breaks into tops, bottoms, full body and shoes, each
  with its own price, colourway and close-up crop taken from the figure itself.
- **Cart** — add a whole look or a single piece; items fly into the bag and keep
  their colourway.
- **Colourways** — outerwear carries real colour swatches that swap the figure.

## Notes on the build

- A fixed 1600x900 design canvas, scaled to the viewport with a single CSS
  custom property, so the studio composition never reflows.
- Outfit changes use a top-to-bottom clip-path wipe led by a scan line.
- Every model image is a registered cut-out embedded as a base64 WebP: heads and
  feet land on the same grid in all 29 looks, so the wipe never shifts the body.
- Figtree for the interface, Bodoni Moda for display type.
- Every cut-out is defringed: one pixel off the matte, and transparent pixels
  take the colour of the nearest opaque one, so downscaling cannot drag the
  old white backdrop into a garment edge on a dark ground.

## Licence

All rights reserved. The photography and the brand are not for reuse.
