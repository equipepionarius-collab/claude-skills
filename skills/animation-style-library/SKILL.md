---
name: animation-style-library
description: "Choose and describe an animation style (hologram, neon, paper cutout, isometric, blueprint, thermal, cel, ASCII, watercolor, clay) and turn it into a reusable brief for code animation or a video generator. Use when animated posts all look alike."
---

# Animation style library

A style must help understand the message. If the viewer remembers only the effect, change it.

## Start: the interview

Ask, then wait. If the user says "go", continue with assumptions written at the top.

1. Which message, in one sentence? What must the viewer do?
2. Which format, length and platform? With or without sound?
3. Which colours and fonts are fixed?
4. Made with code (SVG, CSS, canvas) or with a video generator?

## 1. Choose

| Style | Good for | Avoid when |
|---|---|---|
| Hologram | A product or system seen in 3D | The tone is warm or artisanal |
| Neon | Night, music, launch | Long texts |
| Paper cutout | Simple stories, teaching | A precise technical diagram |
| Isometric | Processes, factories, offices | One single idea |
| Blueprint | Construction, method, "how it works" | Emotion |
| Thermal camera | Showing hot spots, loss, attention | Real measurements are absent |
| Cel animation | Characters, humour | A very formal audience |
| ASCII terminal | Code, automation | People who do not know the codes |
| Watercolor | Care, nature, culture | Figures and tables |
| Clay | Warmth, everyday life | A tight deadline |

Propose 2 styles with one reason each, then 1 final choice.

**Style kept for Pionarius: isometric.** Use it by default for its animated posts, without asking about the style again: offices, files and process steps seen from above, which is what the firm shows most. Colours: navy #162660, cobalt #0062FC, warm white #FAFAF8, 3 tones per volume. Use another style only if the request names it. For any other brand, choose from the table.

**Visual cues**, to copy into the brief so that the style is recognisable:

| Style | What makes it recognisable |
|---|---|
| Hologram | Dark background, one translucent colour, thin horizontal lines, slight rotation |
| Neon | Almost black background, bright line with a halo, gradual switch-on, no flicker |
| Paper cutout | Flat colours, short drop shadow, slightly uneven edges, sliding layers |
| Isometric | 30° angles, no perspective, 3 shades per volume (top, left, right) |
| Blueprint | Plain blue background, grid, thin lines that draw themselves, dimension lines without figures (unless truly measured) |
| Thermal camera | Cold to hot gradient, blurred outlines, visible scale |
| Cel animation | Clean outline, 2 tones per colour, slightly exaggerated gestures |
| ASCII terminal | Fixed-width font, one colour, text that types itself |
| Watercolor | Bleeding edges, transparency, paper grain, spreading colour |
| Clay | Round volumes, small finger marks, 12 frames per second |

## 2. Write the brief

- **Scene**: place, main object, what changes.
- **Look**: material, light, outline, colours of the brand.
- **Movement**: 3 families of movement at most, with their duration. Ten falling leaves count as one. Movement starts and ends gently.
- **Text**: a 6-word title per screen, not counting the brand name or the labels in the drawing, readable for at least 2 seconds, with strong contrast (ratio of at least 4.5). If the brand colours do not allow it, place the text on a plain band.
- **Sound**: or a version that works in silence.
- **Ending**: 1 second still, with the name. Export this last picture as the cover: the first one is often almost empty.

For code, add size, frame rate, reduced-motion version and no flashing. To get a video: write a `render(t)` function that draws the picture at time t, capture frame by frame, then assemble an H.264 MP4 at 30 frames per second, with the fonts embedded in the file. For a generator, describe one action per shot and keep the same character sheet for every shot.

## 3. Test

Make 3 seconds first: one scene, the title in place at about 0.6 seconds and kept to the end, all movement finished at 2 seconds, then 1 second still. Watch on a phone, at normal size, without sound. Can someone say the message? If not, simplify the scene before improving the look.

## 4. Save

Name the style, keep the brief, the settings and one still image. Use it at least 5 times before inventing another.

## Rules

- A style is free to use; a studio's characters, a named artist's work or a brand's mascot are not.
- No more than 3 flashes per second.
- Decorative data must not look like real measurements.
