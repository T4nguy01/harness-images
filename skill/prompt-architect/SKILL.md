---
name: prompt-architect
description: Design new image prompts and genimage recipes from a method, not from copied text. Use when asked to invent a poster/scene/style recipe, to analyse an example prompt, or to turn an idea into a reusable `recipes.json` entry.
---

# prompt-architect

A strong image prompt is a short specification built from a few layers and ONE visual device. Learn the device, then rebuild it with a new subject. Never copy a source prompt, its text, its logos or its named characters.

## 1. Anatomy (the layers, always in this order)

1. **Subject + pose**: who or what, doing what, how large in the frame.
2. **Device**: the one idea that makes the image work (see section 2).
3. **Setting**: place and 3-5 listed elements (an inventory beats "a rich world").
4. **Material / medium**: name the physical thing (cardstock with cut edges, screen-print grain, chalk on blackboard, cel shading).
5. **Palette**: 3-4 named colors, or one dominant color glow plus a neutral. Never "colorful".
6. **Light**: one source, named (rim light, golden backlight, volumetric rays, soft daylight).
7. **Framing + hierarchy**: angle, crop, which element is largest and sharpest, where the empty space is.
8. **Mood**: 2-3 words, last.

Source prompts come as numbered sections (identity, concept, setting, art direction, composition, restrictions). Keep that discipline but write it as 1-2 fluent sentences of 40-70 words for FLUX. Turn each restriction into an affirmation ("flat color blocking", not "no gradients").

## 2. Devices (the reusable skills)

| Device | Mechanism | Slots to vary | Seen in |
|---|---|---|---|
| Double scale | same subject twice: giant, dim, behind + small, sharp, in front | subject, dominant color | (exemple local) |
| Emanation | energy leaves the body and becomes a giant creature; hero sharper than the creature | creature, element, world | (exemple local) |
| Dissolution | one material turns into another at an edge (cloak into smoke) | material A, material B | (exemple local) |
| Named material | the medium is described physically, with its shadows and edges | material, palette | (exemple local) |
| Closed palette + void | 4 flat colors on off-white, large empty area | 4 colors, subject | (exemple local) |
| One accent on white | neutral background, one saturated accent as splashes, diagonal | accent color, subject | `accent-on-white` |
| Support as canvas | the image sits on a real object (palm, blackboard) that frames it | support, doodle theme | (exemple local) |
| Dissolution (variant) | body turns into a flock of small units (petals, birds, sand) toward one edge | unit, sky palette | `petal-dissolve` |
| Inventory + low angle | extreme low angle, 5 listed set elements, 4-5 named neon colors | elements, colors | game-poster idea (no recipe, brand) |
| Hero + variants | one central subject, N variants around it, size ranks them | N, variant list | movie-poster idea (FLUX weak at 6 faces) |
| Frame in frame | a glowing rectangle or border around the subject | frame color | (exemple local) |

Devices combine (double scale + frame in frame). Prefer one device per image; two at most.

## 3. Build a new recipe (loop)

1. **Decompose** the example: list which layer each phrase serves. Name its device in one line.
2. **Abstract**: replace every specific (character, brand, place) with a slot. Only `{subject}` stays a variable in `recipes.json`; everything else is fixed text.
3. **Rebuild in another domain** (different subject, palette and material than the example). If it only works with the original subject, the device was not understood.
4. **Write** the template in layer order, 40-70 words, `{subject}` once, ratio chosen for the destination (3:4 poster, 1:1 cover, 16:9 banner).
5. **Test** 2 renders with 2 very different subjects: `genimage --ratio R "<template filled>"`. Judge: is the device visible? does the hierarchy hold? Is any text unreadable?
6. **Fix the largest gap** (one change at a time, 2-3 rounds), then add the entry to `recipes.json`: `id` (kebab-case), `title.fr`, `title.en`, `ratio`, `template`.
7. **Record** limits found (text, faces, counts) in the README or the topic memory.

## 4. Known limits (FLUX, text only)

- Faces: no identity from a photo. Say "a character like...", never promise likeness.
- Text: one short word max; long titles and kanji come out as gibberish. Leave space and add text afterwards.
- Counts above 3-4 (variants, faces, fingers) drift. Hide hands unless asked.
- An object (sneaker, bottle) renders small and lost: state its scale in the template ("shown large, dominating two thirds of the frame"). Learned on `accent-on-white`.
- A listed small object may vanish (figurine); make it the subject or drop it.

## 5. Done =

- Device named, one-line. Template has all layers, no negations, no brand or character name.
- 2 renders seen with different subjects, gaps noted.
- JSON valid, ids unique, `genimage --recipes` lists it.
