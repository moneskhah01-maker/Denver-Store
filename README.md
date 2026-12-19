![Denver](presentation/cover.png)

# Denver

A clothing store you shop on a live model.

Product photography shows you the garment. It does not show you the garment on
a body anything like yours. Denver turns that around: you pick a figure, set its
height, build and size, and the whole collection is shown on that body. Buy the
outfit, or just the coat.

The whole shop is one HTML file. No framework, no build step, no network calls
at runtime. Open it and it runs.

![The studio](presentation/denver-cart.gif)

Swapping a look, adding a single piece to the bag, and the bag filling up.
The full 43 second walkthrough is at
[presentation/denver-motion.mp4](presentation/denver-motion.mp4).

## The shop front

![Hero](presentation/01-hero.jpg)

Ten looks sit on a ring, men and women alternating. One holds the front for
three seconds, then the ring turns left and the next arrives from the right.
Distance from the front drives the horizontal position, the scale and the blur,
so it reads as depth rather than as a slideshow.

![Worn this season](presentation/02-looks.jpg)

Four looks from the season, each on its own lit plate. Opening one loads that
exact look on the right model and skips the chooser.

![Where are you going](presentation/03-rails.jpg)

The four rails are shown as the garments alone, with no body. The featured
place is larger than the other three, and every three seconds the rails step
round the four places with a soft crossfade. Each rail holds several garments
and brings out a new one on every full turn, so the window refreshes every
twelve seconds. Hovering holds it still.

![How it works](presentation/04-explainer.jpg)

The small studio on the left is not a screenshot. It is built in CSS from the
same images the page already carries, so it scales with the viewport, stays
sharp on any display and costs nothing extra to download.

## The studio

![Model chooser](presentation/06-chooser.jpg)

Female or male, as the first screen. Everything after this is shown on the body
you picked.

![Studio](presentation/07-studio.jpg)

Twenty-one women's looks and eight men's, filterable by rail. The left panel
breaks the look into tops, bottoms, full body and shoes, each with its own
price, colourway and a close-up crop taken from the figure itself. Add the whole
outfit or a single piece, and the piece carries its colourway into the bag.

![A look loaded](presentation/08-studio-look.jpg)

Outfit changes run a top-to-bottom clip-path wipe led by a scan line. The same
wipe is reused across the site, so the motion belongs to the brand rather than
to one screen.

![Fit controls](presentation/09-studio-body.jpg)

Height and build sliders plus an XS to XXL chart. Picking a size moves the
sliders and visibly changes the figure, which is the point of the whole thing:
the fit is something you look at, not something you guess.

## How it is built

A fixed 1600x900 design canvas, scaled to the viewport through a single CSS
custom property, so the studio composition never reflows. The landing page is
fluid instead, and collapses to one column on a phone.

Every model and garment is a registered cut-out embedded as a base64 WebP. Heads
and feet land on the same grid across all 29 looks, so the wipe never shifts the
body between outfits.

The cut-outs were shot on white, which leaves a pale ring in the matte that is
invisible on paper and obvious on a dark ground. Each image is defringed before
embedding: one pixel comes off the alpha, and every transparent pixel takes the
colour of the nearest opaque one, so downscaling cannot drag the old backdrop
into a garment edge.

Figtree for the interface, Bodoni Moda for display type. The page alternates
paper and graphite as you scroll: white hero, dark marquee, white looks,
graphite rails, white explainer, graphite close.

## Running it

Clone the repo and open `index.html` in a browser. That is the whole procedure.

```
git clone https://github.com/moneskhah01-maker/Denver-Store.git
cd Denver-Store
open index.html
```

## Credits

Design and art direction by [Abolfazl Mouneskhah](https://github.com/moneskhah01-maker),
Mouneskhah Studio, Istanbul.

All rights reserved. The photography and the brand are not for reuse.
