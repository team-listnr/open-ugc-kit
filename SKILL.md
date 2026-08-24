---
name: open-ugc-kit
description: Build realistic AI UGC video prompts (unboxing, street interview, face-cam review, Q&A) from product details. Use when the user wants UGC prompts, Seedance/Kling openings, to clone a viral UGC scene, or a still-then-animate workflow.
---

# Open UGC Kit

Turn a product into a photoreal UGC still prompt plus an 8–12s image-to-video prompt. Follow the repo docs. Do not invent a cinematic commercial.

## Read in this order if needed

- `docs/how-to-use.md` — brackets and pipeline
- `docs/clone-viral-scene.md` — user has a reference screenshot
- `docs/format-masters.md` — need a new scene in a known format
- `docs/animation-masters.md` — always used for motion
- `prompts/*.md` — 100 ready openings
- `workflows/*.md` — unboxing, street interview, Q&A

## Collect

Require `[PRODUCT]` (name + visual). Ask for `[PACKAGING]`, `[CREATOR]`, one benefit, and format if missing. Do not stall for a full brief.

If they attach a viral screenshot, run the clone-viral-scene master first.

## Produce

1. One **still prompt** (9:16, phone, messy-real, no on-screen text).
2. One **motion prompt** (8–12s, one take, matching format master).
3. A **hook line** under 8 words for captions later.
4. Name the format you used.

Prefer copying a numbered opening from `prompts/` and filling brackets over writing a new scene. Use a format master only when none of the 100 fit.

## Hard rules

- Phone UGC, not cinema. No anamorphic, drone, or "cinematic lighting."
- Real skin, real rooms. No beauty filter.
- No baked-in captions, watermarks, or fake logos.
- Do not copy a paid prompt pack. This repo is the source.
- Do not generate videos yourself unless the user has a connected video tool and asked to render.
