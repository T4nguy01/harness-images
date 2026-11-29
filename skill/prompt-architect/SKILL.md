---
name: prompt-architect
description: Complete method to understand, rebuild and invent image prompts (posters, portraits, miniatures, products, flat graphics, scenes, food) for genimage/FLUX. Use when asked to analyse an example prompt, to create a new visual concept or style from the same principles, to improve a weak image, or to teach a prompt structure. It teaches how prompts work; it ships no ready-made prompt.
---

# prompt-architect

Goal: understand HOW an image prompt produces its effect, then build new ones on the same principles. Never copy a source prompt, its text, logos or named characters. Output of this skill = a prompt written for the user's subject, not a stock template.

## Workflow

1. **Frame** the request: subject, destination (feed, poster, cover, product page), ratio, constraints (text? likeness?). Missing a subject? Ask one question.
2. **Analyse** (only if an example is given): fill the worksheet in `references/diagnose.md` part A. Output: the *device* in one line, the layers used, what is fixed and what varies.
3. **Choose the genre method** in `references/genres.md` (checklist per kind of image) and **one device** (two at most) in `references/devices.md`.
4. **Write** with the 8 layers of `references/anatomy.md`: fluent English, 40-70 words, one idea per clause, ordered, concrete, no negations.
5. **Render 2 tests** with 2 very different subjects (`genimage "..." --ratio R -o /abs/path.jpg`). A prompt that works for only one subject has not captured the device.
6. **Diagnose** with `references/diagnose.md` part B (symptom -> cause -> fix). Change ONE thing per round, 2-3 rounds max.
7. **Deliver** the final prompt, the device named, the limits seen. Offer variations (other palette, ratio, material).

Principle behind everything: a model renders what is *specified and visible*. Vague words ("beautiful", "colorful", "epic") are averaged away; named materials, named colors, named light, stated sizes and positions survive.

## Done =

- Device named in one line; each layer present or consciously skipped.
- No negation, no brand, no character name, no long text.
- 2 renders with different subjects seen; gaps and limits written down.
- If a reusable pattern emerged, note it in `references/devices.md` (method), not as a ready prompt.

## Files

- `references/anatomy.md`: the 8 layers, how to write each, vocabulary banks.
- `references/devices.md`: the visual devices (mechanism, why it works, how to transfer, failure modes).
- `references/genres.md`: method and checklist per kind of image.
- `references/diagnose.md`: worksheet to dissect a prompt + symptom/fix table.
- `references/worked-examples.md`: two full applications of the method (analysis -> rebuild -> test -> fix).
