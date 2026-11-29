# The 8 layers

Source prompts are often written as numbered sections (identity, concept, setting, art direction, composition, restrictions). That discipline is the point: every decision the model would otherwise guess is made explicit. For FLUX, compress it into 1-2 fluent sentences, same order.

| # | Layer | Question it answers | How to write it |
|---|---|---|---|
| 1 | Subject + pose | Who/what, doing what, how big? | Precise noun + visible action + scale in frame ("full-body", "shown large, two thirds of the frame"). One main subject. |
| 2 | Device | What single idea makes it striking? | One clause, see devices.md. It is the thing a viewer would describe in five words. |
| 3 | Setting | Where, with which elements? | 3-5 listed concrete elements. A list beats "a rich world". Time of day goes here. |
| 4 | Material / medium | What is it physically made of? | Name the stuff and its tell-tales: "cardstock layers with cut edges and drop shadows", "screen-print grain", "chalk dust on blackboard", "cel shading with crisp linework". |
| 5 | Palette | Which colors, how many? | 3-4 named colors, or one dominant color glow + a neutral. Say where the accent is used. |
| 6 | Light | Where does light come from, what does it do? | One main source, named: rim light, golden backlight, soft overcast daylight, single light on the face, volumetric rays. |
| 7 | Framing + hierarchy | Camera, crop, what is largest/sharpest, where is empty space? | Angle (low, eye level, top-down, macro), crop (knees-up, bust, wide), depth ("sharp subject, soft background"), negative space location. |
| 8 | Mood | What should it feel like? | 2-3 words, last. Mood is a tie-breaker, not a substitute for the layers above. |

## Order matters
Models weight early words most. Put the subject and the device first, mood last. Ratio goes in the command (`--ratio`), not in the prompt.

## Turning restrictions into affirmations
Source prompts list bans ("no 3D, no gradients, no text"). Negations often plant the unwanted thing. Convert:
- "no gradients, no 3D" -> "flat color blocking, solid fills".
- "no people" -> "empty street", "deserted".
- "no clutter" -> "generous empty space around the subject".
- "no text" -> simply omit text; or "clean surface".

## Vocabulary banks (pick, do not stack)
- **Light**: rim light, backlight, golden hour, soft diffused daylight, single hard side light, volumetric rays, neon glow, candle glow, overcast.
- **Camera**: extreme low angle, eye level, top-down flat lay, three-quarter view, macro close-up, wide establishing shot, knees-up, centered symmetrical.
- **Depth**: shallow depth of field, tilt-shift miniature look, everything sharp, foreground blur.
- **Materials**: paper-cut cardstock, felt, clay, brushed metal, wet reflective floor, frosted glass, wood grain, chalk, ink wash, embroidery thread, screen-print, risograph grain, cel shading, oil paint impasto.
- **Palette shapes**: closed palette (4 flat colors), monochrome + one accent, complementary pair (teal/orange), analogue (peach/pink/coral), neutral + neon.
- **Hierarchy phrases**: "the hero sharper and larger than the creature", "subject on the lower third", "small figure dwarfed by a huge structure", "central subject largest, others smaller around it".

## Length and style
40-70 words. Comma-separated phrases inside one or two sentences. No quality-tag lists ("8k, masterpiece"). Each phrase must change the picture; delete any that does not.
