# GaerGuides 3D kitchen

A scroll-driven 3D landing page for **GaerGuides**, a shop of oddly specific digital stuff, and the
Claude skill we use to build pages like it.

- `site/index.html`: the whole site in one file. Three.js and Lenis load from a CDN. Every object,
  texture and light is drawn in code: the chrome toaster with feelings, the glass fishbowl, the
  goldfish, the wood counter, the string lights. No 3D models, no stock video.
- `skills/gaerguides-cozy-3d/`: a Claude skill that teaches the method. Zip the folder and upload it
  in Claude's settings under Skills.

## The scroll moment

Scrolling flies the camera across a cozy night kitchen counter, past a nervous toaster that pops
its toast, and dives into the goldfish bowl where the shop's products float.

## Run it

Open `site/index.html` in a browser, or serve the folder with any static server.

## Starter prompt

> Build me a one-page 3D website for my shop with Three.js, all made in code with no downloaded
> models. One scroll moment: the camera starts wide on a cozy night kitchen counter, pushes in on a
> nervous chrome toaster until the toast pops, then dives into the goldfish bowl where my products
> float like bubbles. Warm string lights, teal tile, real chrome and glass reflections, my logo on
> the mug. Smooth on a phone, and everything stays still for people who turn off motion.

Shop: https://www.etsy.com/shop/GaerGuides

## License

The code and the skill are MIT licensed. The GaerGuides name, goldfish logo and characters are not.
