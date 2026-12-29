# Continuity bible

> Annex to `MASTER_PRODUCTION_PLAN.md`, which wins if the two disagree. Shot numbers are 01–46. The version before 23 December 2026 is in `archive/2026-12-23_pre-master/`.

## Characters (approved sheets win over the manga)
- **Hero (the man in teal).**
  - Fixed traits: deep dark brown skin; black locs past the shoulders with silver cuffs; light stubble; dark teal quilted jacket open over a cream hoodie; black joggers; white sneakers; black watch on the **left** wrist.
  - Hand wrap: pale blue, **right hand only** (sheet). The manga wraps both hands (C-03).
  - Breath vapour in the cold is allowed (C-07).
- **Santa.**
  - Size: twice the hero's width and a head taller.
  - Costume: red coat with off-white fur; exactly one black waist belt with a square gold buckle and exactly one diagonal brown strap from his left shoulder to his right hip, no other straps (KF-20/004 has a small extra strap segment, accepted by the user for that frame only); leather bracers; black boots.
  - Hat: **no pom-pom** (sheet). The manga draws one (C-04).
- **Injuries:** clean to shot 23; dusty from shot 24; small bruises and scuffs from shot 28 to the end; **no blood** (C-08), also where a manga panel shows some.
- **Energy:** blue for the hero (from shot 11), red/orange for Santa (from shot 23); none after the white (shot 38 on).

## Screen direction
- The hero is screen-left and Santa screen-right in every two-shot.
- They never cross. In the storyboard Hero stays left and Santa right (in shot 26 the bodies overlap for one frame). The turn round Santa's arm in shot 34 ends back on Hero's side.
- Eyelines in close-ups: the hero looks screen-right, Santa looks screen-left.

## Props
- **Box:** tied with two dark crossed cords (PROP-02) in every shot (user decision, 2026-12-23).

Positions shot by shot: sections 7 and 8 of the master plan. The key points:
- the hero's brass bowl is thrown, bounces, wobbles and dents; brass never shatters (user decision, 2026-12-23), and he drinks from it again, dented, in the last scene;
- the spare bowl is present from shot 01 (C-06);
- the box is set down before the sack swing, lies between them at the standoff (29), is dragged in 30, flies from 31 to 37, and is on the deck from 38;
- the kettle stays on the deck of the seating corner.

## Environment
See the damage progression in `ENVIRONMENT_BIBLE.md`.
- The seating corner is never damaged.
- Snowfall is steady and constant in direction.
- N Seoul Tower never moves relative to the rooftop.

## Timeline continuity checks (per keyframe, in `KEYFRAME_MANIFEST.json`)
These belong to the first plan and keep its numbering. They still describe KF-16 and KF-20 correctly. Every keyframe lists:
- its source panel or panels;
- the shots that use it;
- its environment and prop references;
- its blocking;
- its continuity requirement.

The dashboard's **Manga adaptation → Keyframe continuity** table shows each manga panel beside its generated keyframe. A generated keyframe is traceable through:
- its spec ID (`GEN-KF-07-...`);
- its spec's `source_panels`;
- the job's `settings.source_panels`.

## Superseded (kept, never deleted)
- Old rooftop designs: `IN-rooftop_final`, `IN-rooftop_wide_final`, `OUT-09_rooftop`, `OUT-11_rooftop_eye_level`.
- Old street designs: `IN-street_final`, `OUT-11_street`.
- Old keyframes: `OUT-17_frame2_last_drink`, `OUT-18_S005`, `OUT-18_S022`, `OUT-18_S054`.
- Old prop designs: `IN-props_final`, `IN-props_plain`, `IN-props_v3`, `OUT-11_props`.
- Old plans: `runs/S03_P01/003-keyframe` and `004-draft` (cancelled).
- The old prop canon.
