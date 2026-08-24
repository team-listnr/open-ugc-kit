# The Open UGC Kit

A free, open prompt system for turning any product into a realistic AI UGC video. Written for **Seedance 2.5**.

Still first. Then an 8-second image-to-video clip. Same path every time.

**License:** [CC BY 4.0](LICENSE) — use it, remix it, sell client work with it. Credit the kit.

---

## Prompt count

**209 copy-paste prompts**

| Count | What |
|---:|---|
| 100 | First-frame stills (25 × 4 formats) |
| 100 | Matching Seedance 2.5 I2V prompts (one per still) |
| 4 | Format masters (invent a new still in a format) |
| 4 | Seedance 2.5 animation masters |
| 1 | Clone-any-viral-scene master |

Plus 3 start-to-finish workflows and 100 hook lines for captions (not generation prompts).

---

## What you get

| # | Piece | What it does |
|---|---|---|
| 01 | [Seedance 2.5](docs/seedance-2.5.md) | Settings, five-layer brief, I2V vs T2V |
| 02 | [Clone any viral scene](docs/clone-viral-scene.md) | Screenshot an opening. Get a remake still + Seedance prompt with your product. |
| 03 | [100 openings](prompts/) | Still + Seedance 2.5 prompt across unboxing, street interview, face-cam, Q&A |
| 04 | [4 format masters](docs/format-masters.md) | Unlimited new stills in those four formats |
| 05 | [4 animation masters](docs/animation-masters.md) | Seedance 2.5 I2V for each format |
| 06 | [3 workflows](workflows/) | Unboxing, street interview, and Q&A, start to finish |
| 07 | [How to use](docs/how-to-use.md) | Blank screen to finished clip |

Optimized for Seedance 2.5 (`bytedance:seedance@2.5`): 8s, 720×1280 (9:16), native audio, first frame = still. Stills still work as first frames for other I2V models if you need them.

---

## The four formats

**Unboxing** — package lands, hands go in, product comes out.

**Street interview** — a stranger reacts on the sidewalk.

**Face-cam review** — talking to the front camera.

**Q&A / who sells more** — two people, one question, comments.

---

## Quick start

1. Read [How to use](docs/how-to-use.md) and [Seedance 2.5](docs/seedance-2.5.md) once.
2. Fill the [brackets](docs/how-to-use.md#brackets).
3. Pick an opening from [`prompts/`](prompts/) **or** run a [format master](docs/format-masters.md).
4. Generate the still at 9:16.
5. Run Seedance 2.5 I2V with that scene's Seedance prompt (or the matching [animation master](docs/animation-masters.md)): **8s · 720×1280 · audio on · first frame = still**.

If you already have a viral clip to remake, start at [clone any viral scene](docs/clone-viral-scene.md).

---

## Who this is for

- Creators making UGC for brands
- Operators who need ads without a shoot
- Anyone whose AI video still looks like AI

---

## Design rules

- Phone camera, 9:16, handheld micro-shake
- Real skin, real rooms, real light — no beauty filter, no studio grade
- Product is physically in the frame
- No on-screen text (caption later)
- Brackets for `[PRODUCT]`, `[PACKAGING]`, `[CREATOR]`
- Seedance motion prompts: shot first, then continuity, timed action, light, `Audio:` — do not re-describe the still

---

## Agent skill

Drop [`SKILL.md`](SKILL.md) into a skills folder. The agent fills brackets, picks a format, and emits a still prompt plus a Seedance 2.5 I2V prompt.

---

## FAQ

**Do I need to edit?** No. Generate a still, run Seedance 2.5, caption in-app.

**What tools?** A photoreal image model + Seedance 2.5. Other I2V models can take the stills; motion prompts are Seedance-shaped.

**Will this work for my product?** If it can sit in a hand, a box, or a sink, yes. Services and software still work in face-cam and Q&A.

**Is this a subscription?** No. Clone it. It is CC BY 4.0.

**How fast?** One still + one 8s clip. About 10 minutes the first time.

**Does it only work with Seedance 2.5?** Motion prompts are written for Seedance 2.5. The stills are model-agnostic first frames.

**Is there a video walkthrough?** Not yet. [How to use](docs/how-to-use.md) is the walkthrough.

## Contributing

New scenes, tighter masters, and real before/after examples are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

Original work. Not affiliated with any paid prompt pack, model vendor, or UGC agency.
