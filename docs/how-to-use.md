# How to use The Open UGC Kit

You need two generations: a still, then a clip. That is the whole system.

```
product facts → still prompt → image model → animation prompt → video model → captions in-app
```

Do not ask a video model to invent the first frame from a vague paragraph. Lock the opening as a still first. Then animate that still.

## Tools

Anything that can make a photoreal still and anything that can do image-to-video.

Typical stack:

1. **Still** — Nano Banana, Seedream, Flux, or whatever you already use
2. **Motion** — Seedance, Kling, Veo, Wan, or similar
3. **Captions** — CapCut, your editor, or your UGC tool. Never bake text into the generation.

You do not need editing skill. You do need a product photo (or a clear description) and 10 minutes.

## Brackets

Replace every `[BRACKET]` before you generate. Leave nothing in square brackets.

| Bracket | What to put | Example |
|---|---|---|
| `[PRODUCT]` | Name + one visual fact | matte sage 50ml serum bottle with a pump |
| `[PACKAGING]` | How it arrives | brown mailer with a white tissue wrap |
| `[CREATOR]` | Age range, presentation, outfit | woman, late 20s, gold hoops, grey hoodie |
| `[SETTING]` | Only if you override the scene | skip this if the opening already names a room |
| `[HOOK_LINE]` | First thing they say, under 8 words | wait I actually like this |
| `[BENEFIT]` | One concrete claim you can stand behind | it doesn't pill under makeup |
| `[CTA]` | One ask | link in bio / waitlist is open / I bought the bundle |

Rules for claims: if you did not measure it, do not write it. "My makeup lasts longer" is fine if it is your experience. "Dermatologist tested, 97% agree" is not, unless it is a real claim from the brand.

## Path A — use a ready opening

1. Open `prompts/unboxing.md`, `street-interview.md`, `face-cam-review.md`, or `qa-who-sells-more.md`.
2. Pick a scene. Copy the still prompt. Fill brackets.
3. Generate the still at **9:16**.
4. Open `docs/animation-masters.md`. Use the master that matches the format.
5. Feed the still + animation prompt into image-to-video. Target **8–12 seconds**.
6. Add captions in your editor. Do not regenerate to add text.

## Path B — invent a new scene in a format

1. Open `docs/format-masters.md`.
2. Paste the master into Claude, ChatGPT, or Cursor.
3. Give it the brackets plus any extra (audience, price, one objection).
4. It returns a still prompt. Generate that still.
5. Animate with the matching animation master.

## Path C — clone a viral opening

1. Screenshot the first 1–2 seconds of a clip you like.
2. Open `docs/clone-viral-scene.md`.
3. Attach the screenshot and your product photo.
4. Generate the remake still, then animate.

Do not copy a creator's face, voice, or on-screen identity. Copy camera, room, and timing.

## Realism checklist

Reject a still and regenerate if any of these are true:

- Skin is poreless or plastic
- Hands have extra fingers or melted product
- Room looks like a showroom
- Lighting is three-point studio
- Product logo is invented or misspelled
- There is already a caption, sticker, or watermark in the frame

A good UGC still looks slightly messy: a mug in the background, a wrinkle in the duvet, a window highlight that is a little too hot.

## Timing

| Length | Use |
|---|---|
| 5–8s | Hook only. Pair with a second clip or a talking-head. |
| 8–12s | Default. Opening + one beat of handling. |
| 12–15s | Only if the model holds identity. Most UGC does not need this. |

## What this kit does not do

- It does not write a 60-second script. Openings and short clips only.
- It does not add paid media targeting.
- It does not replace a real testimonial when the brief requires one.
