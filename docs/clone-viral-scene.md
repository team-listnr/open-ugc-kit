# Clone any viral scene

Use this when you have a reference opening (screenshot or screen recording of the first 1–2 seconds) and you want the same *shape* with your product.

This is a reverse-engineering prompt. You run it in a text model (Claude, ChatGPT, Gemini) with the screenshot attached. It writes a still prompt **and** a Seedance 2.5 I2V prompt. Animate with Seedance 2.5 (`bytedance:seedance@2.5`), 8s, 720×1280, audio on. See [seedance-2.5.md](seedance-2.5.md).

## What to attach

1. Screenshot of the opening you want to remake
2. A photo of `[PRODUCT]` (packaging + the item out of the box if you have both)
3. Optional: a photo of `[CREATOR]` if you need a consistent person

## Master prompt

Copy everything below the line.

---

You are rewriting a UGC opening so it can be regenerated as a photoreal still, then animated.

I will attach:
- A reference screenshot of a viral UGC opening
- A product photo for `[PRODUCT]`
- Optional: a creator reference

Extract from the reference, in this order:

1. Camera: front-facing / rear-facing, distance, height, tilt, how much of the body is in frame
2. Lens feel: phone wide, slight distortion, or tighter crop
3. Lighting: source, color temperature, hardness, time of day
4. Environment: room type, mess level, what sits in the background
5. Body: posture, which hand holds what, where the eyes look
6. Expression and energy: bored, hyped, skeptical, mid-sentence
7. Product placement in the original (ignore the original brand)
8. The first 2 seconds of implied motion (reach, unwrap, turn to camera, walk)

Then write TWO prompts. Do not write a script. Do not write a shot list with more than one frame.

### A) Still prompt (first frame)

Constraints you must obey:

- Photoreal UGC photo, 9:16, shot on a recent iPhone, not a cinema camera
- Real skin texture, visible pores, flyaway hair, no beauty filter
- Natural mixed light, not studio, not HDR
- `[PRODUCT]` physically in the scene, matching the attached product photo
- Same camera height, distance, and body crop as the reference
- Same room *type* and mess level. Do not copy unique wall art, tattoos, or a recognizable face
- No on-screen text, no watermark, no sticker, no logo except what is already printed on `[PRODUCT]`
- No extra fingers, no warped packaging

Fill these if I provided them, otherwise invent plausible UGC defaults:
- Product: `[PRODUCT]`
- Packaging: `[PACKAGING]`
- Creator: `[CREATOR]`

### B) Seedance 2.5 motion prompt (image-to-video)

Write an 8-second I2V prompt in this exact order: shot, subject continuity, timed action, light, audio.

Rules:
- Do not re-describe the still. The first frame already is the picture.
- Shot first: handheld phone UGC, organic micro-shake. No dolly, orbit, anamorphic, or cinematic grade unless the reference clearly uses that (almost never).
- Subject: one continuity sentence (same people, wardrobe, room, product as frame 1).
- Action: continuous `[0-2s] [2-6s] [6-8s]` windows, one dominant arc, copied from the reference's first 8 seconds of implied motion, with `[PRODUCT]` swapped in.
- Put spoken words in quotes: They say: "[HOOK_LINE]".
- Light: keep the existing lighting and composition.
- Audio: `Audio:` plus diegetic sounds that match the room. Then `No BGM, only ambient and action sounds.`
- End: `No subtitles. No on-screen text. No watermark. One continuous take, no cuts.`
- Settings line after the prompt: duration 8, 720×1280, first frame = still A, audio on.

After the two prompts, add a 4-line "what you copied" note: camera, light, energy, first motion. If the reference depends on a celebrity face or a trademarked set, say so and swap those for a generic stand-in.

---

## After you have the two prompts

1. Generate still A at 9:16.
2. Check the realism checklist in [how-to-use](how-to-use.md).
3. Run still A + prompt B in Seedance 2.5 I2V (8s, 720×1280, audio on). Draft at 480×854.
4. Caption off-model.

## Guardrails

- Copy craft, not people. New face every time unless you supplied a creator reference you have the right to use.
- Do not reproduce trademarked packaging from the reference.
- If the original is a stitched multi-shot, clone **only the opening still**. Other shots get their own generations.
