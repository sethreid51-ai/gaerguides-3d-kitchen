---
name: gaerguides-cozy-3d
description: Build cozy, realistic 3D scroll websites drawn entirely in code with Three.js (no downloaded models, no stock video): a lit little room, real chrome and glass, characters with faces, and one camera move driven by scroll. Use for landing pages, shop pages, portfolios and launch pages that should feel like a warm 3D scene instead of a stack of sections, especially when the page has to run as one self-contained HTML file.
---

# GaerGuides cozy 3D

Most 3D sites lean on downloaded models and a dark void. This skill builds a small, warm,
believable room in code, puts a character in it, and lets the visitor's scroll fly one camera
through it. Everything ships in one HTML file, so it works in a chat artifact, a static host or a
CodePen with no build step.

## 1. Write the scene in one sentence

Before any code: "Scrolling flies the camera from ___ to ___, and ___ happens on the way."
Example: "Scrolling flies the camera across a night kitchen counter, past a nervous toaster
that pops its toast, and into the goldfish bowl where the products float."

Pick three to five stops. Each stop gets one short headline. If a stop has no headline, cut it.

## 2. Build the room before the hero

The room sells the realism. In order:

1. **Ground and back wall**: a counter, desk or floor with a procedural texture (wood grain,
   tile, terrazzo) drawn on a 2D canvas and used as a map. Never a flat color.
2. **One window or light source you can see**: a night sky with a moon, a sunset, a lamp.
3. **Warm practical lights**: string lights (small emissive spheres along a curve) plus two or
   three warm point lights near them. A cool directional "moon" light for contrast.
4. **Props in balanced groups**: a plant, a mug with the brand mark as a decal, a shelf of books
   in mixed colors, a framed picture. Every object sits on something.
5. **The hero object** last, at the spot the camera lingers longest.

## 3. Materials that read as real

- Set `scene.environment` from `RoomEnvironment` through `PMREMGenerator`. Without an
  environment, metal and glass look like plastic.
- Chrome: `MeshPhysicalMaterial` metalness 1, roughness 0.1 to 0.15, clearcoat 1.
- Glass: transmission 1, thickness 0.05 to 0.1, ior 1.45, roughness under 0.05, DoubleSide.
- Water inside glass: a transparent physical material (opacity about 0.3), not a second
  transmission layer, because transmission does not see other transmission.
- Food, paper, fabric: roughness 0.7 to 0.9 with a canvas texture that has small speckles.
- `ACESFilmicToneMapping`, soft shadows from one key light only, light bloom with a high
  threshold so only bulbs and the moon glow.

## 4. Characters with feelings

A face turns a prop into a character. Eyes are flattened white spheres with glossy pupils and a
tiny white highlight. A lid is a half sphere in the body's material, rotated to show mood:
wide open is nervous, half closed is relaxed. Add brows (thin capsules), a mouth (half torus)
and one prop of emotion (a sweat drop, a blush). Let the pupils drift toward the camera and
blink every few seconds.

## 5. The scroll engine

- One tall section (about 600svh) with a sticky child that holds the canvas and the headlines.
- One `requestAnimationFrame` loop. Smooth scrolling with Lenis (`lerp` about 0.09), off under
  reduced motion.
- Progress `p` from 0 to 1 through the section. Ease the shown value toward it
  (`shown += (p - shown) * 0.12`) so the camera glides.
- Camera keyframes: a list of `{p, pos, at}`. Between two keys, interpolate both with
  smoothstep. Five to nine keys is plenty.
- Every event is a range of `p`: the toast pops between 0.30 and 0.36, the water tint fades in
  between 0.70 and 0.80. Write these as `range(p, a, b)` and never as timers.
- Headlines fade in and out on their own windows of `p`, with a small upward drift.

## 6. Phones

Wider field of view when the screen is tall (about 58 instead of 40), pixel ratio capped at
1.6, smaller shadow maps, and a different layout for anything that sits in a row (a row of
four becomes two by two). Check that nothing scrolls sideways at 390 px.

## 7. Always

- A loader that says what it is doing in the brand voice, and a scroll hint that fades.
- If WebGL or the module fails to load, show the headlines and the rest of the page anyway.
- `prefers-reduced-motion`: no smoothing, no idle animation, scroll still moves the camera.
- After the stage, normal sections: what you sell, how it was made, a footer. A 3D stage is
  the hook, not the whole site.
- Check the page at 0, 25, 50, 75 and 100 percent of the stage on a laptop and a phone before
  calling it done. If you cannot take screenshots, say so.

## Never

- Downloaded models, stock video or hotlinked images.
- Logos, characters or designs that belong to someone else.
- More than one heavy effect per screen.
- A pinned stage that fights the scroll wheel.
