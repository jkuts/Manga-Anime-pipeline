# Anime art direction

> Annex to `MASTER_PRODUCTION_PLAN.md`, which wins if the two disagree. Shot numbers are 01–46. The version before 23 December 2026 is in `archive/2026-12-23_pre-master/`.

## Reference hierarchy
1. **Manga pages:** story, locations, props, dialogue, action and composition.
2. **Approved character sheets:** faces, clothing, anatomy, accessories and proportions. Approved by you: `IN-you_sheet_final`, `IN-santa_sheet_final`, `IN-you_expressions_final`, `IN-santa_expressions_final` and `IN-you_poses_final`.
3. **Movement and quality references:** the Power Rangers clip (speed, cause and effect, scale changes), the ITOKIRI guide (numbered sheet, multi-shot prompt) and the Drunken Master 2 fight (movement study only: no frame is sent, no routine copied). This closes C-10. T03 is the quality benchmark, T02 and T04 are proofs of concept.
4. **Existing anime assets:** secondary only. The old rooftop, street, keyframe and prop designs are superseded.

## Output
Native 9:16 at 1080×1920, 24 fps, Korean dialogue, cinematic Japanese anime, high-quality sakuga combat.

Character keyframes are generated at 1152x2048 (9:16) with OpenAI `gpt-image-2.6-sunburst`; FLUX 3.1 is the fallback. KF-20/004 is the style benchmark for combat keyframes, not a character design reference. Video drafts are Kling 4.5 at 480p; finals are 1080p.

Keep faces, hands and contact points within x 10–80% and y 15–75% of the frame.

## Look: a 1990s hand-drawn anime feature
- Drawn by hand and painted on cels: slight line variation, held drawings, action on ones and twos. Never glossy, never 3D, no modern digital glow.
- Detailed cel animation: clean variable-width ink lines, crisp two-tone hard-edged shadows, solid blacks.
- Hand-painted gouache backgrounds with perspective matching the manga.
- Deep-blue snowy night, warm amber lantern and string lights on the seating structure only, never on the arena railing.
- Converting the manga to colour:
  - screentone becomes flat colour; no dots, no grain;
  - the manga's speed lines become animated motion, not drawn lines on still frames;
  - the manga's white impact bursts become 1–2-frame white impact frames.
- Energy, hand-drawn:
  - **blue** for the hero;
  - **red/orange** for Santa;
  - **none** in the reconciliation scenes.
  - Energy lights nearby edges but never covers faces.

## Recomposing manga panels for 9:16
- Never crop or stretch a horizontal panel. Restage it vertically, keeping its dramatic intent.
- Two-shots (P03_07, P04_01, P07_03) become stacked depth: one fighter low in the foreground, the other higher in the midground, so the size difference reads vertically.
- Pairs of facing close-ups (P04_02/P04_03, P09_05/P09_07) become depth, one face in front of the other. Shot 36 alone uses three stacked bands.
- Wide action panels (P04_04, P06_13, P09_08) become low-angle frames with the tower and sky using the upper third.
- Speech bubbles, captions, panel borders and drawn sound effects are always removed. Optional Korean subtitles are added in post only.

## Cinematography notes
Camera per shot: `SHOT_SPECIFICATIONS.md`.
- low three-quarter views that stack the fighters in depth: side-on, two people cannot fill a tall frame;
- whole bodies during an exchange, hips-up at the contact, a face when it matters;
- the camera stands still for a contact, a line and Hero's stillness before the last punch;
- no more than about a fifth of the picture under the fighters' feet;
- hold the reaction shots;
- use ground-level tracking for charges and overhead views for impacts;
- white impact flashes, decaying shake, energy trails, and snow or dust in post;
- avoid constant camera motion.

## Quality review
**Video** is judged in motion with the weights in the master plan, section 4.

**Images** only: each generated image is scored against **both the manga panel and the character sheets** on 10 checks:

| Check | Weight |
|---|---|
| Identity | 15 |
| Costume | 10 |
| Manga composition fidelity | 15 |
| Environment accuracy | 10 |
| Spatial continuity | 10 |
| Props | 10 |
| Anatomy | 10 |
| Lighting | 5 |
| Style | 10 |
| AI artifacts | 5 |

| Score | Tier |
|---|---|
| 90–100 | eligible for human approval |
| 80–89 | manual review |
| below 80 | regeneration candidate |
| any critical identity, anatomy or continuity error | reject |

All tiers are advisory: only you approve. The source manga panel is sent as the last reference image of each review.
