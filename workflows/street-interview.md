# Workflow: Street interview

From blank screen to an 8–12s sidewalk reaction.

## You need

- `[PRODUCT]` in a form you could actually hand to a stranger (bottle, pouch, box, device)
- A still that already includes two people (or an interviewer hand + subject)
- Image model + image-to-video model

## Steps

1. **Still.** Pick [`prompts/street-interview.md`](../prompts/street-interview.md) or the street interview format master. The still must look like a phone held by the interviewer.
2. **Check the background.** If it is a empty grey void, regenerate with "busy sidewalk, out-of-focus pedestrians, storefronts."
3. **Motion.** Use the street interview animation master. The product should be turned or weighed in the hands. That is the proof, not the dialogue.
4. **Captions.** Interviewer question on screen first, then the reply. Two lines max.
5. **Do not** generate a filmed "crew." No boom mics, no second camera in frame.

## Caption pattern

```
you: would you pay $X for this?
them: wait that's it?
```

Swap `$X` for a real price. Invented discounts look like ads.

## Common failures

- Both faces become the same person mid-clip → add "two distinct people, same as frame 1."
- Product melts while they turn it → add the rigid-object line from the animation doc.
- Background extras duplicate → shorten to 8s.
