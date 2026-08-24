# The Open UGC Kit

A free, open prompt system for turning any product into a realistic AI UGC video.

This is a complete workflow, not a pile of prompts. You pick a format, fill in a few brackets, generate a still, then animate it. Same path every time.

**License:** [CC BY 4.0](LICENSE) — use it, remix it, sell client work with it. Credit the kit.

---

## What you get

| # | Piece | What it does |
|---|---|---|
| 01 | [Clone any viral scene](docs/clone-viral-scene.md) | Screenshot an opening you like. Get a remake prompt with your product in it. |
| 02 | [100 opening scenes](prompts/) | Ready stills across unboxing, street interview, face-cam review, and Q&A. |
| 03 | [4 format masters](docs/format-masters.md) | Generate unlimited new scenes in those four formats. |
| 04 | [4 animation masters](docs/animation-masters.md) | Turn any still into a short UGC clip. |
| 05 | [3 copy-paste workflows](workflows/) | Unboxing, street interview, and Q&A, start to finish. |
| 06 | [How to use](docs/how-to-use.md) | The full path from blank screen to finished clip. |

Works with Seedance, Kling, Veo, and other image-to-video models. The prompts describe a phone video, not a specific vendor.

---

## The four formats

**Unboxing** — package lands, hands go in, product comes out. Instant hook.

**Street interview** — a stranger reacts on the sidewalk. Social proof without a testimonial.

**Face-cam review** — talking to the front camera like a story. Trust.

**Q&A / who sells more** — two people, one question, comments.

---

## Quick start

1. Read [How to use](docs/how-to-use.md) once.
2. Fill the [brackets](docs/how-to-use.md#brackets) for your product.
3. Pick an opening from [`prompts/`](prompts/) **or** run a [format master](docs/format-masters.md).
4. Generate the still (any image model).
5. Animate it with the matching [animation master](docs/animation-masters.md).

If you already have a viral clip you want to remake, start at [clone any viral scene](docs/clone-viral-scene.md).

---

## Who this is for

- Creators making UGC for brands
- Operators who need ads without a shoot
- Anyone whose AI video still looks like AI

---

## Design rules

Every prompt in this kit is built around the same constraints:

- Phone camera, 9:16, handheld micro-shake
- Real skin, real rooms, real light — no beauty filter, no studio grade
- Product is physically in the frame, not floating in a prompt
- No on-screen text, logos, or watermarks (add captions later in-app)
- Brackets for `[PRODUCT]`, `[PACKAGING]`, `[CREATOR]` so you can reuse the same scene

---

## Agent skill

If you work in Claude Code, Cursor, or another skill host, drop [`SKILL.md`](SKILL.md) into your skills folder. The agent will fill brackets, pick a format, and emit still + motion prompts.

---

## FAQ

**Do I need to edit?** No. Generate a still, animate it, caption in-app.

**What tools?** Any photoreal image model plus any image-to-video model. Seedance, Kling, Veo, and similar all take the same kind of prompt.

**Will this work for my product?** If it can sit in a hand, a box, or a sink, yes. Services and software still work in face-cam and Q&A; skip unboxing or fake a laptop on the table.

**Is this a subscription?** No. Clone it. It is CC BY 4.0.

**How fast?** One still + one clip is usually two generations. Budget 10 minutes the first time.

**Does it only work with Seedance?** No. The prompts describe a phone video, not a vendor.

**Is there a video walkthrough?** Not yet. [How to use](docs/how-to-use.md) is the walkthrough.

## Contributing

New scenes, tighter masters, and real before/after examples are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

Original work. Not affiliated with any paid prompt pack, model vendor, or UGC agency.
