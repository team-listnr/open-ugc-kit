# Workflow: Unboxing

From blank screen to an 8–12s unboxing clip.

## You need

- `[PRODUCT]` description or photo
- `[PACKAGING]` description or photo
- `[CREATOR]` (or let the image model invent a person)
- An image model + an image-to-video model

## Steps

1. **Still.** Pick an opening in [`prompts/unboxing.md`](../prompts/unboxing.md) or run the unboxing master in [`docs/format-masters.md`](../docs/format-masters.md). Fill brackets. Generate 9:16.
2. **Reject junk.** Poreless skin, extra fingers, invented logo, studio lighting → regenerate. Change only the still prompt, not the format.
3. **Motion.** Paste the still into your video model with the unboxing master from [`docs/animation-masters.md`](../docs/animation-masters.md). Set 8–12s, 9:16.
4. **Captions off-model.** Hook line from the opening notes, or write your own under 8 words. Burn captions in CapCut / your editor.
5. **Optional second beat.** New still: product in use (apply, sip, clip on). Animate with the face-cam motion master. Cut the two clips together. Do not ask one generation to do both rooms.

## Timing to aim for

| Time | Picture | Caption idea |
|---|---|---|
| 0–2s | Hands on closed package, glance at lens | I wasn't going to open this on camera |
| 2–6s | Tape / flap / lid | wait |
| 6–12s | Product up, label in the light | okay this is actually nice |

## Common failures

- Product appears before the box is open → still was already a hero shot. Pick an earlier moment.
- Box logo is a fake brand → describe packaging as unbranded mailer, or attach a real pack shot.
- Cuts appear in the 12s clip → your model is jumping. Add "one continuous take, no cuts."
