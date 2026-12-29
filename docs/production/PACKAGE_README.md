# SantaMkm: Higgsfield production package

`13_rough_cut/rough_cut_2.mp4` is the structural master: 68 shots, 2955 frames, 123.125 s, 9:16, 24 fps. Keep its story, choreography, shot order and dialogue.

| Folder | Content |
| --- | --- |
| 01_screenplay | screenplay, locked dialogue in Korean and English |
| 02_shot_manifest | 68 shots: times, camera, choreography, continuity (md, csv, json) |
| 03_characters | five approved sheets |
| 04_environments | ten approved plates |
| 05_props_and_damage | three approved prop sheets; battle-worn look (provisional) |
| 06_manga_storyboard | ten pages, single panels |
| 07_keyframes | approved keyframes, latest corrections only |
| 08_P38_motion_9x16 | the clean fight, whole and in three batches; widescreen original |
| 09_fall_and_street_motion | clean mannequin references, film timing and full-body views |
| 10_approved_clips | the one approved clip |
| 11_audio | 14 recordings, film tracks, single effects, subtitles |
| 12_bibles | art direction, continuity, environment, props: read READ_FIRST.md first |
| 13_rough_cut | rough_cut_2.mp4 |
| ASSET_MANIFEST.json / .csv | every file with status and SHA-256, and the list of excluded versions |

## P38 batches for motion transfer

| Batch | P38 frames | Frames | Shots | Film frames |
| --- | --- | --- | --- | --- |
| 1 | 000-265 | 266 | 01-10 | 783-1048 |
| 2 | 266-483 | 218 | 11-18 | 1049-1266 |
| 3 | 484-663 | 180 | 19-32 | 1267-1446 |

Each batch starts and ends on a cut. They are a vertical re-render of the locked P38, frame for frame at the original speed: same motion, timing and camera direction, a taller window. The untouched widescreen master is in `original_16x9`.

## Names

"Jubz", "Hero" and "the man in teal" are the same person. The bibles and the recording files say Hero; the screenplay and the shot manifest say Jubz.

## Reading the mannequins

- P38: teal = Jubz, red = Santa. Fall and street: pale blue = Jubz, pink = Santa. The white forearm is the cloth wrap on Jubz's RIGHT hand.
- The mannequin hats have a pom-pom. The film's hat has none.
- In shots 28 and 30 to 37 the mannequin Santa always wears the hat. In shot 28 that is wrong: Jubz still wears it until the blast.
- Bodies, faces, floor and buildings of the mannequin films are placeholders. The approved sheets and plates decide the look.
- Shot 34 also has two short face close-ups, shot 35 a close-up of the fists, and shot 36 is eyes and snow. They have no mannequin film: see rough_cut_2 and manga page 9.

## How to read this package

- No finished screenplay existed. `SCREENPLAY.md` was compiled from the shot specifications, the P38 handover and the locked dialogue. Where words and a motion file disagree, **the motion file wins**.
- Manga pages and panels guide story and composition. **Never feed a full page to video generation**: it contains lettering and borders.
- "In the structural master" means: used in rough_cut_2, with no separate approval on record.
- The pictures are byte-identical to the registered originals, so most still carry their generation settings as hidden text.

## Still open

- Shot HAT (1 second, Santa gets his hat back) was added in rough_cut_2 to connect P38 with the rest of the film. It has no separate approval on record and no motion reference.
- KF-28 is only provisionally accepted. It is the only picture of the battle-worn look.
- The three P38-19 stills and the P38-22 material are 16:9. A 9:16 crop loses the foot or the face in P38-19.
- P38 frames 527-529 (end of P38-22) have no approved picture or clip.
- Santa has no approved pose sheet. The existing one was never reviewed and is left out; use his body sheet.
- There is no music yet. Where a shot's sound note mentions music, ignore it. Effects are temporary.
