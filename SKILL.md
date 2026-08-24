---
name: open-ugc-kit
description: Build realistic AI UGC video prompts for Seedance 2.5 (unboxing, street interview, face-cam review, Q&A). Use when the user wants UGC prompts, Seedance 2.5 openings, to clone a viral UGC scene, or a still-then-I2V workflow.
---

# Open UGC Kit

Turn a product into a photoreal UGC still prompt plus an 8-second Seedance 2.5 image-to-video prompt. Follow the repo docs. Do not invent a cinematic commercial.

## Read if needed

- `docs/seedance-2.5.md` — five-layer brief, 8s / 720×1280 / audio on
- `docs/how-to-use.md` — brackets and pipeline
- `docs/clone-viral-scene.md` — user has a reference screenshot
- `docs/format-masters.md` — new scene in a known format
- `docs/animation-masters.md` — Seedance 2.5 I2V masters
- `prompts/*.md` — 100 stills + 100 Seedance prompts
- `workflows/*.md` — unboxing, street interview, Q&A

## Collect

Require `[PRODUCT]` (name + visual). Ask for `[PACKAGING]`, `[CREATOR]`, one benefit, and format if missing. Do not stall for a full brief.

If they attach a viral screenshot, run the clone-viral-scene master first.

## Produce

1. One **still prompt** (9:16, phone, messy-real, no on-screen text, motion room around hands/product).
2. One **Seedance 2.5 I2V prompt** (8s, shot first, continuity, `[0-2s][2-6s][6-8s]`, `Audio:`, `No BGM`, `No subtitles`).
3. Settings: duration 8, 720×1280, audio on, first frame = still. Draft 480×854.
4. A **hook line** under 8 words, in quotes inside the I2V prompt, also used for captions later.
5. Name the format you used.

Prefer a numbered opening from `prompts/` over writing a new scene. Use a format master only when none of the 100 fit.

## Hard rules

- Phone UGC, not cinema. No anamorphic, drone, or "cinematic lighting."
- I2V prompts must not re-describe the still.
- Real skin, real rooms. No beauty filter.
- No baked-in captions, watermarks, or fake logos.
- Do not copy a paid prompt pack. This repo is the source.
- Do not generate videos yourself unless the user has a connected video tool and asked to render.
