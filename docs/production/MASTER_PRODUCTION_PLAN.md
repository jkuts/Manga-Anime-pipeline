# Master production plan

**Version 1.3** · 2026-12-23 · status: **written on the locked dialogue; valid for paid work only after the director approves this exact file** · data from commit `984089b` · storyboard cut `ninth`, 2557 frames, 106.54 s at 24 fps

This is the only authoritative production document. If anything else disagrees with it, this document wins. It is written by `tools/master_plan.py` from the same data the animatic is built from: change the data, not this file.

**Every paid request must name this version.** The engine writes the version into each new job. It refuses a paid job when this plan is not approved, when the file has changed since approval, or when the job was planned against another version.

## 1. What is authoritative

| Question | Document |
| --- | --- |
| Timeline, IDs, clips, method, assets, continuity, choreography, dialogue, cost | this plan |
| Camera and framing of every shot | `SHOT_SPECIFICATIONS.md` and the contact sheets in `review/ninth/sheets/`; for shots 17 to 23 the storyboard in `review/eighth/sheets/` |
| Design of props, places, characters and look | `PROP_BIBLE.md`, `ENVIRONMENT_BIBLE.md`, `CONTINUITY_BIBLE.md`, `ANIME_ART_DIRECTION.md` (annexes; they carry no timeline) |
| Locked dialogue: files, hashes, lengths, voices | `asset_manifest.json`, section `dialogue`; files in `../dialogue/` |
| Music | `../music/MUSIC_CUE_SHEET.md` |
| Exact text of the next requests: C02 and KF-36 | `PRODUCTION_REVIEW_3.html` |
| What was wrong in the old documents | `DOCUMENTATION_CONFLICT_REPORT.md` |
| What is still missing | `PRODUCTION_READINESS_CHECKLIST.md` |
| History only, never for a request | `archive/`; the 92 s baseline (`review/third`), the 98 s cut (`review/fourth`), the 102 s cuts (`review/fifth`, `review/sixth`, `review/seventh`), the 93 s cut on the OpenAI voices (`review/eighth`); `FIRST_ASSET_REQUESTS.md`, `VOICE_RECORDING_REPORT.md` |
| Read by the engine, still in the old numbering | `timeline.json`, `KEYFRAME_MANIFEST.json`, `reference_plans.json`, `MANGA_REFERENCE_MANIFEST.json`. They keep old dashboard pages and locked specs working. They are not a shot list |

## 2. One numbering

Shots are **01 to 46**. Clips are **C01 to C14**, in the order they should be made; C04 is split into **C04A** and **C04B**. Older labels are retired: SH01–SH42, takes G01–G14, clips CL1–CL10. Manga panels keep their P-numbers. Movements are M1–M8 (the library), X1 and X3 (roof exchanges), X5–X7 (final battle).

| Clip | Shots | Film time | Movement references | Old clip | Old takes |
| --- | --- | --- | --- | --- | --- |
| C01 | 17–23 | 32.6–41.4 s | M1, M2, M3, M4, M5, M6 | CL4 | G06–G07 |
| C02 | 24–28 | 41.4–46.0 s | M7, M8, X3 | CL5 | G07–G08 |
| C03 | 10–16 | 24.5–32.6 s | X1 | CL3 | G04–G06 |
| C04A | 34 | 57.1–64.5 s | X6, X7 | CL7 | G10–G11 and stills |
| C04B | 35–37 | 64.5–69.2 s | X7 | CL7 | G10–G11 and stills |
| C05 | 30–33 | 52.0–57.1 s | X5, X6 | CL6 | G09–G10 |
| C06 | 29 | 46.0–52.0 s | – | CL5 | G09 |
| C07 | 06 | 11.7–17.5 s | – | CL2 | G02 |
| C08 | 07–09 | 17.5–24.5 s | – | CL2 | G03 |
| C09 | 01–05 | 0.0–11.7 s | – | CL1 | G01 |
| C10 | 43 | 92.6–97.2 s | – | CL9 | G12–G14 |
| C11 | 44–46 | 97.2–106.5 s | – | CL10 | G12–G14 |
| C12 | 38–39 | 69.2–78.0 s | – | CL8 | G12–G14 |
| C13 | 40–41 | 78.0–85.2 s | – | CL8 | G12–G14 |
| C14 | 42 | 85.2–92.6 s | – | CL9 | G12–G14 |

## 3. Timeline

| Shot | Start | Frames | Clip | What happens |
| --- | --- | --- | --- | --- |
| 01 | 0.00 s | 72 | C09 | Hero sips makgeolli. |
| 02 | 3.00 s | 10 | C09 | A black boot drops into frame and stamps the snow flat. |
| 03 | 3.42 s | 12 | C09 | The bowl stops at his lips. |
| 04 | 3.92 s | 36 | C09 | Santa: sack on the right shoulder, plain white box with its two dark cords under the left arm. |
| 05 | 5.42 s | 150 | C09 | He sits relaxed, shoulders a little lowered, and looks into his brass bowl. |
| 06 | 11.67 s | 141 | C07 | Santa has listened; he looks down at the man, breathes in and answers. |
| 07 | 17.54 s | 86 | C08 | He shoots up off the crate and shouts, free arm swinging. |
| 08 | 21.12 s | 36 | C08 | The shout goes on off-screen. |
| 09 | 22.62 s | 44 | C08 | Hero runs out of breath, looks up at Santa, then down at the bowl still in his hand. |
| 10 | 24.46 s | 22 | C03 | He drains the bowl in one tilt. |
| 11 | 25.38 s | 19 | C03 | He flicks the empty bowl to screen-right. |
| 12 | 26.17 s | 22 | C03 | He sprints away from us toward Santa, who sets the box down behind him and coils the sack. |
| 13 | 27.08 s | 29 | C03 | The sack comes round flat like a wrecking ball. |
| 14 | 28.29 s | 33 | C03 | Because Santa is turned, his belly is open. |
| 15 | 29.67 s | 56 | C03 | Fist still against the coat, he shouts up at him: I believed in you. |
| 16 | 32.00 s | 15 | C03 | Santa closes his eyes, breathes out and draws back his left fist. |
| 17 | 32.62 s | 62 | C01 | Hero lets go of his anger: hips circle, knees soften, both hands curl as if holding small wine cups. |
| 18 | 35.21 s | 12 | C01 | The fist tears over his nose. |
| 19 | 35.71 s | 53 | C01 | The lean goes past the point of no return and becomes the attack: Hero sits into it, plants the wrapped right hand and sweeps TWICE round it. |
| 20 | 37.92 s | 14 | C01 | The roll carries him up on crossed feet, wine-cup hands leading. |
| 21 | 38.50 s | 19 | C01 | Both palms land just above the buckle. |
| 22 | 39.29 s | 29 | C01 | The force moves through him: belly, chest, shoulders. |
| 23 | 40.50 s | 22 | C01 | Santa shoves off the bent railing and strides forward, snow sliding off his shoulders, hand reaching. |
| 24 | 41.42 s | 14 | C02 | Hero left, Santa right, both drop into crouches. |
| 25 | 42.00 s | 24 | C02 | Santa dives with both hands. |
| 26 | 43.00 s | 15 | C02 | Without stopping, the roll comes up through one hand and one foot into a rising shoulder strike. |
| 27 | 43.62 s | 26 | C02 | Hero stops resisting and falls INTO the pull: Santa's own strength turns him upside down and out of the grip. |
| 28 | 44.71 s | 31 | C02 | Both punch. |
| 29 | 46.00 s | 145 | C06 | Dust clears. |
| 30 | 52.04 s | 17 | C05 | They lock together and Hero drives him to the street side of the roof in two low steps, shoulder in the belly, wrapped hand on the belt. |
| 31 | 52.75 s | 52 | C05 | The parapet bursts. |
| 32 | 54.92 s | 37 | C05 | Santa lands FIRST, on both feet and both hands, and the road breaks. |
| 33 | 56.46 s | 15 | C05 | The box turns slowly high in the snow, breach and rooftop above it. |
| 34 | 57.08 s | 178 | C04A | Santa rises straight up; Hero spirals up, overshoots, and the overshoot is his stance. |
| 35 | 64.50 s | 31 | C04B | Both are fully wound up. |
| 36 | 65.79 s | 17 | C04B | Time has stopped. |
| 37 | 66.50 s | 66 | C04B | Neither gives way. |
| 38 | 69.25 s | 117 | C12 | The white becomes snow. |
| 39 | 74.12 s | 92 | C12 | He sips, nods and gives his verdict on the drink and the fighter. |
| 40 | 77.96 s | 89 | C13 | Looking at the box, not at Santa, he asks. |
| 41 | 81.67 s | 84 | C13 | Seven. |
| 42 | 85.17 s | 179 | C14 | He hears 기다렸지: since last year, the same as him. |
| 43 | 92.62 s | 110 | C10 | Santa laughs with his whole body, then makes the promise. |
| 44 | 97.21 s | 100 | C11 | Smiling, eyes shut, he accepts, then opens one eye on 아시죠?. |
| 45 | 101.38 s | 33 | C11 | The bowls meet at the same point in frame as the fists did in shot 35. |
| 46 | 102.75 s | 91 | C11 | Both drink, looking over Seoul, kettle between them, tower above. |

The length is **measured on the 14 locked recordings**. No predetermined running time: the film is 106.54 s, 2557 frames (plan 1.2: 93.29 s). Nothing is sped up and no pause inside a line is shortened. 15.2 s of silence are added between the lines for reactions (section 10). Every shot of the fight without speech keeps its approved frames (833 frames, 34.7 s, shots 12, 13, 14, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 30, 31, 32, 33, 34, 35, 36, 37).

**Shots 17 to 23 are the working clip C01** (`review/clips/C01/edit_3.mp4`, provisional): 211 frames, as approved. Its own cuts fall at film frames 826, 839, 891, 906, 925, 954, not at the starts in the table, which are the approved allocation of each shot.

**Approved material and placeholders in the animatic:**

| Shots | What the animatic shows | Status |
| --- | --- | --- |
| 01–12, 15, 16, 24, 29, 36, 38–46 | manga panels, approved plates and props | **placeholder** (story and framing only) |
| 13, 14, 25–28, 30–35, 37 | mannequins on the approved plates; some manga panels | **placeholder**; the movement and its frames are approved |
| 17–23 | clip C01/004-draft, edit 3, with Kling's own sound | **provisional working clip**; final visual approval is open |
| all | 14 dialogue recordings | **approved, locked** |
| all except 17–23 | impacts, steps, breath, wind | **placeholder**, made on this computer |
| all | music | **does not exist yet** |

## 4. How a clip is made

The method is the ITOKIRI one, proven on T02 to T04. The first plan's continuous takes between a first and a last frame are retired.

1. Build one **numbered reference sheet** per clip: at most ten panels, each with a printed number and one job (body, face, place, prop, pose). Everything unwanted in a panel is cropped or patched first.
2. Write one **multi-shot prompt**: the style, who is on which panel, then each shot with its time, framing, action, contact and cut. Say what must be visible and where the gap is when a blow misses.
3. The storyboard pictures and mannequin boards are the **check**, and the source of the wording. They are not sent to the model unless a sheet that contains one is approved.
4. Model: Kling 4.5, 9:16, 24 fps, whole seconds. Draft at 480p. Ask for production sound only, no music. **Kling's native fight sound is kept** and delivered as its own track.
5. **The hold is measured, never assumed.** The model shows the sheet first; the tests held it for 19, 2 and 3 frames, C01 for 3. The engine counts the hold in every finished clip, and the trim starts at that clip's own first real frame. Every clip is ordered long enough for its shots **plus the longest hold measured so far, 19 frames**. If a finished clip still has too little footage left after its own hold, the engine does not let the next clip build on it. Every join is a change of angle on a movement.
6. Judge the clip in motion: choreography 25, drunken-fist authenticity 20, entertainment 15, animation fluidity 15, cinematography 10, character acting 10, effects 5. Anatomy, character, prop and spatial consistency are pass or fail.
7. **Clip length:** the tests ran to 8–9 s. C04 was 13 s and is split after shot 34. C09, the opening, is now the longest at 13 s, because the quiet first line has room; it may have to be split when its sheet is made. C01 was 10 s.
8. **Every sheet is shown to the director and approved by itself** before its clip can be paid for. If a sheet is rebuilt differently, that approval ends.
9. Sheets use approved plates only. The storyboard's mirrored rooftop skyline, its mannequins and its painted street set never go on a sheet: one tower, one skyline.

**Look:** a 1990s hand-drawn anime feature: thin dark ink lines, hard-edged two-tone shadows, solid blacks, painted backgrounds, real weight. Not glossy, not 3D.

**What the tests taught:**

| Test | Keep | Avoid | Rule |
| --- | --- | --- | --- |
| T02 | The numbered sheet works: clean cut, nine shots near their prompted times. The contact and recoil read clearly. | Held the sheet for 19 frames; Santa's strap vanished in the recoil; stiff second shot; weak last shot. | Ask for a 3-frame hold; write the strap into every Santa shot; every shot ends on a movement. |
| T03 | Best animation so far: strong faces, varied angles, high energy. | Fist rested on his stomach; head cut off in the dash; joke ending. | Every miss states the gap; the dash says whole body in frame; no comic endings in the fight. |
| T04 | The jump into a falling punch; the hit-stop, then the shockwave; a tense ending. | Leg arrived before the jump; frozen for about 0.6 s; one boot landed before the fist; strap floated; Hero left the frame; worried face leaked from the sheet. | Two-pass sweep; hang of 3 frames at most; Hero rolls toward the lens; only faces wanted in the clip go on its sheet. |
| Power Rangers clip | The benchmark: about 0.7 to 1.1 s per shot, every hit causes the next move, big scale changes between cuts. |  | Fight shots here average about the same; neighbouring shots change size, angle or direction. |

## 5. Clips and their reference sheets

**C01, shots 17–23, 10 s, draft $0.9438 (made).** The heart of the film: stumble, lean, cup hand, sweep, jump, falling punch, roll and palm strike.

- `IN-you_sheet_final`: body
- `IN-santa_sheet_final`: body
- `IN-you_expressions_final`: calm face, lower middle; never the worried or flushed ones
- `IN-santa_expressions_final`: gritted face
- `GEN-ENV-03-003-keyframe`: open roof
- `GEN-KF-16-003-keyframe`: opening distance
- `SKETCH-sweep_jump`: your sweep and jump sketch, patched to show the leg under the boots
- `IN-you_poses_final`: one-hand sweep, lower middle
- `GEN-KF-20-004-keyframe`: the palm strike
- `GEN-PROP-02-001-keyframe`: the corded white box on the snow behind Santa

**C02, shots 24–28, 6 s, draft $0.56628.** The second drunken-fist exchange and the roof clash. Must match the fighters and the broken roof of the clip above.

- `IN-you_sheet_final`: body
- `IN-santa_sheet_final`: body
- `IN-you_expressions_final`: gritted face, lower right
- `IN-santa_expressions_final`: gritted face, lower left
- `GEN-ENV-05-003-keyframe`: broken roof
- `NEW KF-28`: battle-worn standoff
- `MANGA-P05_04`: Santa's dive
- `MANGA-P06_13`: the clash
- **last accepted frame of C01**, as an extra panel: positions, damage and costume are matched to it

**C03, shots 10–16, 9 s, draft $0.84942.** Leads into the fight: last bowl, dent, run, the sack, two useless punches.

- `IN-you_sheet_final`: body
- `IN-santa_sheet_final`: body
- `IN-you_expressions_final`: shouting face
- `IN-you_poses_final`: bowl throw, top middle
- `IN-santa_poses_plain`: sack swing, lower left (**unreviewed**: needs your approval as a source)
- `GEN-ENV-03-003-keyframe`: open roof
- `GEN-PROP-02-001-keyframe`: the corded white box behind Santa
- `MANGA-P03_04`: the duck, as on the T02 sheet
- **first accepted frame of C01**, as an extra panel: positions, damage and costume are matched to it

**C04A, shots 34, 9 s, draft $0.84942.** The two ways of getting up, the charge, the exchange, the stillness.

- `IN-you_sheet_final`: body
- `IN-santa_sheet_final`: body
- `NEW KF-28`: dirt and bruises
- `GEN-ENV-08-002-keyframe`: street before
- `GEN-PROP-02-001-keyframe`: tied box

**C04B, shots 35–37, 6 s, draft $0.56628.** The last punch, the still moment, the blast. Starts from the accepted end of C04A.

- `IN-you_sheet_final`: body
- `IN-santa_sheet_final`: body
- `NEW KF-28`: dirt and bruises
- `GEN-ENV-08-002-keyframe`: street before
- `GEN-ENV-09-003-keyframe`: street after
- `GEN-PROP-02-001-keyframe`: tied box
- `MANGA-P09_08`: the shockwave
- **last accepted frame of C04A**, as an extra panel: face, breath and light are matched to it. Plus **its last frame with both whole bodies**, for positions, fists, box, costume and road damage

**C05, shots 30–33, 6 s, draft $0.56628.** Through the parapet and down to the street.

- `IN-you_sheet_final`: body
- `IN-santa_sheet_final`: body
- `NEW KF-28`: dirt and bruises
- `GEN-ENV-07-003-keyframe`: the breach
- `GEN-ENV-08-002-keyframe`: the street
- `GEN-PROP-02-001-keyframe`: tied box
- `MANGA-P08_02`: burst; patch the sack
- `MANGA-P08_04`: Hero's landing
- **first accepted frame of C04A**, as an extra panel: positions, damage and costume are matched to it

**C06, shots 29, 7 s, draft $0.66066.** The honest line between the blows. Needs the final voice.

- `IN-you_sheet_final`: body
- `IN-santa_sheet_final`: body
- `IN-you_expressions_final`: gritted face, lower right
- `IN-santa_expressions_final`: gritted face, lower left
- `GEN-ENV-05-003-keyframe`: broken roof
- `NEW KF-28`: battle-worn standoff
- `MANGA-P05_04`: Santa's dive
- `MANGA-P06_13`: the clash
- **last accepted frame of C02**, as an extra panel: positions, damage and costume are matched to it
- **first accepted frame of C05**, as an extra panel: positions, damage and costume are matched to it

**C07, shots 06, 7 s, draft $0.66066.** Santa's refusal. Needs the final voice.

- `IN-you_sheet_final`: body
- `IN-santa_sheet_final`: body
- `IN-you_expressions_final`: shouting face, top right
- `IN-santa_expressions_final`: stern face
- `GEN-ENV-04-004-keyframe`: behind Hero
- `GEN-ENV-03-003-keyframe`: behind Santa
- `GEN-PROP-02-001-keyframe`: the corded white box
- `MANGA-P01_06`: Santa's chin-up framing; patch the speech bubble (**approval_candidate**: needs your approval as a source)

**C08, shots 07–09, 8 s, draft $0.75504.** Hero explodes. Needs the final voice.

- `IN-you_sheet_final`: body
- `IN-santa_sheet_final`: body
- `IN-you_expressions_final`: shouting face, top right
- `IN-santa_expressions_final`: stern face
- `GEN-ENV-04-004-keyframe`: behind Hero
- `GEN-ENV-03-003-keyframe`: behind Santa
- `GEN-PROP-02-001-keyframe`: the corded white box
- `MANGA-P01_06`: Santa's chin-up framing; patch the speech bubble (**approval_candidate**: needs your approval as a source)
- **last accepted frame of C07**, as an extra panel: positions, damage and costume are matched to it
- **first accepted frame of C03**, as an extra panel: positions, damage and costume are matched to it

**C09, shots 01–05, 13 s, draft $1.22694.** Opening: Santa arrives, the quiet first line.

- `IN-you_sheet_final`: body, front
- `IN-santa_sheet_final`: body, front
- `IN-you_expressions_final`: wary face, lower middle
- `GEN-ENV-01-004-keyframe`: main location
- `GEN-PROP-02-001-keyframe`: the corded white box
- `GEN-PROP-03-002-keyframe`: kettle, bowl, sack
- `MANGA-P01_01`: seated pose; crop out the vapour wisp
- `MANGA-P01_04`: Santa's carry pose; patch the drawing on the box; the cords come from PROP-02
- **first accepted frame of C07**, as an extra panel: positions, damage and costume are matched to it

**C10, shots 43, 6 s, draft $0.56628.** Santa's laugh and promise.

- `IN-you_sheet_final`: body; overrides every manga panel for face and clothes
- `IN-santa_sheet_final`: body; overrides every manga panel, no pom-pom
- `NEW KF-36`: both seated
- `GEN-ENV-06-003-keyframe`: seating corner
- `GEN-PROP-02-001-keyframe`: tied box
- `MANGA-P10_05`: Hero over his bowl; patch the left-hand wrap if it shows; patch the speech bubble (**approval_candidate**: needs your approval as a source)
- `MANGA-P10_06`: Santa's laugh; crop out the pom-pom; patch the speech bubble (**approval_candidate**: needs your approval as a source)

**C11, shots 44–46, 11 s, draft $1.03818.** The warning, the toast and the last picture.

- `IN-you_sheet_final`: body; overrides every manga panel for face and clothes
- `IN-santa_sheet_final`: body; overrides every manga panel, no pom-pom
- `NEW KF-36`: both seated
- `GEN-ENV-06-003-keyframe`: seating corner
- `GEN-PROP-03-002-keyframe`: kettle and bowls
- `MANGA-P10_07`: Hero's smile; patch the speech bubble (**approval_candidate**: needs your approval as a source)
- `MANGA-P10_08`: the toast; patch the speech bubble
- `MANGA-P10_09`: last picture
- **last accepted frame of C10**, as an extra panel: positions, damage and costume are matched to it

**C12, shots 38–39, 10 s, draft $0.9438.** Out of the white: two people drinking.

- `IN-you_sheet_final`: body; overrides every manga panel for face and clothes
- `IN-santa_sheet_final`: body; overrides every manga panel, no pom-pom
- `NEW KF-36`: both seated: scale, bruises, bowls, box
- `IN-you_expressions_final`: calm face
- `IN-santa_expressions_final`: soft face, top left
- `GEN-ENV-06-003-keyframe`: seating corner
- `GEN-PROP-03-002-keyframe`: kettle and bowls
- `MANGA-P10_01`: seated two-shot; patch the speech bubble
- `MANGA-P10_02`: Santa with the bowl; patch the speech bubble (**approval_candidate**: needs your approval as a source)
- **last accepted frame of C04B**, as an extra panel: positions, damage and costume are matched to it

**C13, shots 40–41, 8 s, draft $0.75504.** Asking about Timmy.

- `IN-you_sheet_final`: body; overrides every manga panel for face and clothes
- `IN-santa_sheet_final`: body; overrides every manga panel, no pom-pom
- `NEW KF-36`: both seated: scale, bruises, bowls, box
- `IN-you_expressions_final`: calm face
- `IN-santa_expressions_final`: soft face, top left
- `GEN-ENV-06-003-keyframe`: seating corner
- `GEN-PROP-03-002-keyframe`: kettle and bowls
- `MANGA-P10_01`: seated two-shot; patch the speech bubble
- `MANGA-P10_02`: Santa with the bowl; patch the speech bubble (**approval_candidate**: needs your approval as a source)
- **last accepted frame of C12**, as an extra panel: positions, damage and costume are matched to it

**C14, shots 42, 9 s, draft $0.84942.** The sigh, and the box slides over.

- `IN-you_sheet_final`: body; overrides every manga panel for face and clothes
- `IN-santa_sheet_final`: body; overrides every manga panel, no pom-pom
- `NEW KF-36`: both seated
- `GEN-ENV-06-003-keyframe`: seating corner
- `GEN-PROP-02-001-keyframe`: tied box
- `MANGA-P10_05`: Hero over his bowl; patch the left-hand wrap if it shows; patch the speech bubble (**approval_candidate**: needs your approval as a source)
- `MANGA-P10_06`: Santa's laugh; crop out the pom-pom; patch the speech bubble (**approval_candidate**: needs your approval as a source)
- **last accepted frame of C13**, as an extra panel: positions, damage and costume are matched to it
- **first accepted frame of C10**, as an extra panel: positions, damage and costume are matched to it

Two clips can share one old sheet; each new sheet uses only the panels its own shots need, ten at most.

## 5b. Joins and dependencies

The clips are not made in story order, so every join is fixed here. **Waits for** = must exist and be approved before the clip can be sent; the engine enforces it.

| Clip | Shots | Needed footage | Generated | Story before → after | Waits for | What the wait protects |
| --- | --- | --- | --- | --- | --- | --- |
| C01 | 17–23 | 211 frames, 8.79 s | 10 s | C03 → C02 | nothing | free to start |
| C02 | 24–28 | 110 frames, 4.58 s | 6 s | C01 → C06 | C01, KF-28 | it begins where C01 ends; dirt, bruises and torn cloth |
| C03 | 10–16 | 196 frames, 8.17 s | 9 s | C08 → C01 | C01, VOICE-ELEVEN | it must end where the already made C01 begins; mouth and length follow the locked recording |
| C04A | 34 | 178 frames, 7.42 s | 9 s | C05 → C04B | KF-28 | dirt, bruises and torn cloth |
| C04B | 35–37 | 114 frames, 4.75 s | 6 s | C04A → C12 | C04A, KF-28 | it begins where C04A ends; dirt, bruises and torn cloth |
| C05 | 30–33 | 121 frames, 5.04 s | 6 s | C06 → C04A | C04A, KF-28 | it must end where the already made C04A begins; dirt, bruises and torn cloth |
| C06 | 29 | 145 frames, 6.04 s | 7 s | C02 → C05 | C02, C05, KF-28, VOICE-ELEVEN | it begins where C02 ends; it must end where the already made C05 begins; dirt, bruises and torn cloth; mouth and length follow the locked recording |
| C07 | 06 | 141 frames, 5.88 s | 7 s | C09 → C08 | VOICE-ELEVEN | mouth and length follow the locked recording |
| C08 | 07–09 | 166 frames, 6.92 s | 8 s | C07 → C03 | C07, C03, VOICE-ELEVEN | it begins where C07 ends; it must end where the already made C03 begins; mouth and length follow the locked recording |
| C09 | 01–05 | 280 frames, 11.67 s | 13 s | start → C07 | C07, VOICE-ELEVEN | it must end where the already made C07 begins; mouth and length follow the locked recording |
| C10 | 43 | 110 frames, 4.58 s | 6 s | C14 → C11 | KF-36, VOICE-ELEVEN | seats, bruises, bowls and box; mouth and length follow the locked recording |
| C11 | 44–46 | 224 frames, 9.33 s | 11 s | C10 → end | C10, KF-36, VOICE-ELEVEN | it begins where C10 ends; seats, bruises, bowls and box; mouth and length follow the locked recording |
| C12 | 38–39 | 209 frames, 8.71 s | 10 s | C04B → C13 | C04B, KF-36, VOICE-ELEVEN | it begins where C04B ends; seats, bruises, bowls and box; mouth and length follow the locked recording |
| C13 | 40–41 | 173 frames, 7.21 s | 8 s | C12 → C14 | C12, KF-36, VOICE-ELEVEN | it begins where C12 ends; seats, bruises, bowls and box; mouth and length follow the locked recording |
| C14 | 42 | 179 frames, 7.46 s | 9 s | C13 → C10 | C13, C10, KF-36, VOICE-ELEVEN | it begins where C13 ends; it must end where the already made C10 begins; seats, bruises, bowls and box; mouth and length follow the locked recording |

**No circles.** Checked by `tools.production_plan`: every clip waits only for clips that stand before it in the order of section 11, so no two clips wait for each other. The two images wait in a line as well: KF-28 first; once it is accepted, a permanent character damage reference is cut from it; then KF-36, which copies the bruises.

**State at every join, in story order.** Both clips must show it.

| Join | State on both sides of the cut |
| --- | --- |
| C09 → C07 | Hero left, on his crate, bowl in the right hand. Santa standing right, box under his left arm, calm, about to answer. Silence after line 1. No damage. |
| C07 → C08 | Hero seated, bowl in the right hand, face hardening. Santa right, box under his left arm. |
| C08 → C03 | Hero up from the crate, full bowl in the right hand, his eyes dropping to it. Box still under Santa's left arm. |
| C03 → C01 | Santa right, eyes shut, bare left fist fully drawn back. Hero left, close to the coat, body going loose. Box on the snow behind Santa. Bowl lying dented on the roof. Roof whole. |
| C01 → C02 | Santa right, in front of the bent railing, snow on his shoulders, one hand out, red sparks begun. Hero left, low, wine-cup hands. Snow on both, costumes whole, no injuries yet. Box behind Santa. |
| C02 → C06 | Both thrown apart by the clash. Broken slabs between them. Box and sack in the rubble between them. KF-28 sets dirt and bruises. |
| C06 → C05 | Hero left, Santa right, nose to nose on broken slabs. Same dirt and bruises. Santa picks the box up in his trailing hand on the cut. |
| C05 → C04A | On the road. Hero left, crouched out of his slide, wrapped right hand on the snow. Santa right, on feet and hands in a broken patch of road. Breach above left. Box high in the air, turning. |
| C04A → C04B | C04A ends close on Hero's face, C04B opens wide, so the face alone is not enough: everything else is matched to C04A's last frame with both whole bodies. About 4.6 m apart, fully wound up. Hero left, facing right: low, left foot forward, chest turned away, WRAPPED RIGHT fist drawn back behind him at shoulder height, thumb outside, left hand open and reaching forward. Santa right, facing left: left foot forward, chest turned away, BARE RIGHT fist drawn back behind him at shoulder height, left hand open in front. Breath just gone out. Jacket and coat snowy and dusty, wrap frayed, watch on Hero's left wrist, one strap and one belt on Santa. Bruises as KF-28. Road: Santa's landing patch behind him, the hammer patch between them, four grooves. Facades, windows and lamps still whole. Box over the middle of the gap, about 4 m up, slowly falling, cords tied. |
| C04B → C12 | Pure white and silence; then wind, one clink of a brass bowl, and only then Santa's voice. |
| C12 → C13 | Both seated. Hero left with the dented bowl, Santa right with the whole one. Box on the deck on Hero's side. Bruises as KF-36. |
| C13 → C14 | Hero listening, bowl low, eyes on the box beside him. |
| C14 → C10 | The box now lies on Santa's side. Hero's hands are back on his bowl. |
| C10 → C11 | Santa settling after the laugh. Bowls in right hands, box beside Santa. |

## 6. Approved assets

| Asset | Status |
| --- | --- |
| `GEN-ENV-01-004-keyframe` | approved |
| `GEN-ENV-02-002-keyframe` | approved |
| `GEN-ENV-03-003-keyframe` | approved |
| `GEN-ENV-04-004-keyframe` | approved |
| `GEN-ENV-05-003-keyframe` | approved |
| `GEN-ENV-06-003-keyframe` | approved |
| `GEN-ENV-07-003-keyframe` | approved |
| `GEN-ENV-08-002-keyframe` | approved |
| `GEN-ENV-09-003-keyframe` | approved |
| `GEN-ENV-10-002-keyframe` | approved |
| `GEN-KF-16-003-keyframe` | approved |
| `GEN-KF-20-004-keyframe` | approved |
| `GEN-PROP-01-002-keyframe` | approved |
| `GEN-PROP-02-001-keyframe` | approved |
| `GEN-PROP-03-002-keyframe` | approved |
| `IN-santa_expressions_final` | approved |
| `IN-santa_sheet_final` | approved |
| `IN-you_expressions_final` | approved |
| `IN-you_poses_final` | approved |
| `IN-you_sheet_final` | approved |
| `SKETCH-sweep_jump` | approved |

Locked, never regenerated without your approval: ENV-01, ENV-02, ENV-03, ENV-04, ENV-05, ENV-06, ENV-07, ENV-08, ENV-09, ENV-10, PROP-01, PROP-02, PROP-03, KF-20, KF-16. Tests T01 to T04 are references for method and quality, not footage.

**Not finally approved:** KF-28 (`GEN-KF-28-002-keyframe`, made, provisionally accepted) and C01 (edit 3, provisional working clip). C01's known faults: wrap on the wrong hand around clip frames 107 to 114; Santa jumps twice; his cuff overlaps the man's locs at frame 110; his strap is mostly missing in shots 19 and 22; the box and the sack are never drawn; wide shots at eye level with much empty snow and sky. Still to be made: **KF-36**, which waits for KF-28.

## 7. Gift box

One design from first frame to last: plain white, two dark crossed cords, simple knot (PROP-02). No printing, no logo, no other tying.

| Shots | Where the box is |
| --- | --- |
| 01–03 | not in the picture |
| 04–11 | under Santa's left arm |
| 12–28 | on the snow behind Santa, who sets it down before the sack swing |
| 28 | the blast throws it forward between the two |
| 29 | on the rubble between them, beside the sack |
| 30 | dragged in Santa's trailing hand |
| 31–33 | knocked upward, turning in the air |
| 34–37 | still in the air; drops between the two fists as they meet, then lost in the white |
| 38–41 | on the deck on Hero's side: snowy, whole, same cords |
| 42 | Hero slides it to Santa |
| 43–46 | beside Santa |

## 8. Brass bowls

Two bowls exist. Both are brass: they ring, bounce, wobble and dent. They never break. The makgeolli is cold and milky: never steam.

| Shots | Hero's bowl | The other bowl |
| --- | --- | --- |
| 01–10 | in his right hand, undamaged | spare, by the kettle |
| 11 | thrown: strikes the snow-covered concrete before Santa's boots, bounces twice, wobbles, lies still **with a dent in the rim** | by the kettle |
| 12–37 | not in the picture | not in the picture |
| 38–46 | back in his hand, **the same dent visible whenever the rim is** | Santa's, undamaged |

## 9. The fight

**Hero:** his body looks as if it is losing, and every loss of balance puts him where he needs to be. Between moves he never returns to an upright guard: hips off centre, one shoulder low, one wrist hanging and one cup high, head arriving last, no two steps of equal length. His eyes never leave Santa. Before shot 17 he fights straight, and it fails. In shot 34 he stops swaying once, on purpose.

**Santa:** grounded, direct, imposing. Both feet planted, square shoulders, one big blow at a time. He never sways.

No further techniques are added at this stage. The library is eight moves of six phases; frame counts and poses are in `review/boards/` and on the review page.


| Move | How the body does it | What it is for | Shots |
| --- | --- | --- | --- |
| Wine-cup hands | Thumb and first two fingers curved round a small invisible cup, wrists loose and leading the arms | Hides guard and grip: the same hand deflects, hooks or strikes | 17, 20 |
| False stumble | One foot crosses behind the other and lands late, head trailing the hips | Changes distance without looking like a step | 17, 20 |
| Swaying lean | Hips forward, spine back, weight over one straight leg, eyes on the opponent | Slips a high punch and loads the hips | 17, 18 |
| Collapse to sweep | The supporting knee gives way, one hand plants, the free leg circles | Turns a fall into an attack on the ankles | 19 |
| Shoulder roll to feet | Chin tucked, over one shoulder, up through one hand and one foot | Leaves the strike and arrives inside it | 19, 25 |
| Falling knee | One knee folds as if it had failed; the head drops under the attack | Goes under a grab | 25 |
| Riding the pull | Goes soft and follows the grip instead of fighting it | Uses Santa's strength to escape | 27 |
| Sudden root | Everything loose locks at once: heel stamps, hips drop, spine straightens | Turns looseness into force | 20, 21 |

**Final battle, shots 30 to 37 (X5, X6, X7):**

1. Two low steps drive Santa to the street side; his back breaks the parapet. Seen from outside, never the full height.
2. The roof is **16 m** up: five storeys, one height for all three approved views. In the air Santa hammers down and misses. Both of Hero's feet land on the belly: one push sends Santa over the road and Hero back at the wall, already turning.
3. Hero's one backward turn ends with both soles on the bricks (14 frames after the kick, 9 m/s). The knees swallow the blow, then the heels brake for 19 frames, from 9 to 5 m/s, past the lit windows.
4. **Santa lands first**, 2.0 s after the breach at 18 m/s, on feet and hands, and the road breaks. **Hero lands second**, 22 frames later: he pushes off the wall when he chooses to and turns once forward. Santa's weight has nothing to do with it.
5. Hero's slide becomes his stance. Santa rises straight up like a wall.
6. One exchange: straight right, Hero sits under it, hooks the wrist, turns round the arm, elbow; hammer into the road; roll; two palms on two forearms. Both are thrown back and neither falls.
7. Stillness. Hero closes the cup into a fist, breathes in, breathes out.
8. One step each, one straight punch each, on the ground. Drawn impact pictures, the longest stop in the film, then the blast and white.
9. Muffled silence, snow, winter air, one clink of a brass bowl. Then Santa's soft appreciation is the first voice, and the music returns under it.


## 10. Dialogue

Thirteen manga lines, word for word, 14 recordings (the last line is said by both). Voices are one separate track over the cut. **Locked by the director on 23 December 2026:** Jubz is Chris (`iP95p4xoKVk53GoZ742B`), Santa is Brian (`nPczCjzI2devNBz1zQrb`), model `eleven_v4`. No further dialogue is generated. Files, hashes and kept alternatives are in `asset_manifest.json`.

**The line of feeling:** 1 quiet disappointment, 2 calm dismissal, 3 explosive disbelief, 4 genuine betrayal, 5 exhausted determination. The contrast between lines 1 and 3 is intended: picture, camera and mix must keep it.

| # | Who | Line | Shot | Start | Length in the film |
| --- | --- | --- | --- | --- | --- |
| 1 | Hero | 작년에 플스 파이브 달라고 했잖아요! 근데 안 주셨잖아요! | 05 | 6.17 s | 4.45 s |
| 2 | Santa | 넌 이제 필요 없잖니. 다 큰 어른이잖아. 이건 티미 거란다. | 06 | 12.02 s | 5.23 s |
| 3 | Hero | 그게 무슨 소리예요?! 지티에이 식스 해야 된단 말이에요! 위쳐 포도 곧 나온다고요! | 07 | 17.84 s | 5.97 s |
| 4 | Hero | 믿었단 말이에요! | 15 | 29.87 s | 1.45 s |
| 5 | Hero | 나... 그 플스 파이브 꼭 필요하다고요! | 29 | 46.70 s | 4.44 s |
| 6 | Santa | 이 막걸리... 참 맛있구나. | 38 | 70.95 s | 2.68 s |
| 7 | Santa | 싸움도 잘하고 막걸리 맛도 아는구먼. | 39 | 74.37 s | 3.20 s |
| 8 | Hero | 근데... 티미는 몇 살이에요? | 40 | 78.36 s | 2.97 s |
| 9 | Santa | 일곱 살이란다. 작년부터 기다렸지. | 41 | 82.02 s | 3.66 s |
| 10 | Hero | 하... 알겠어요. 이번엔 티미한테 주세요. | 42 | 86.79 s | 4.84 s |
| 11 | Santa | 허허허! 그럼 내년엔 네 것도 꼭 챙겨 주마. | 43 | 92.62 s | 3.89 s |
| 12 | Hero | 약속하셨어요. 내년에도 안 주시면... 아시죠? | 44 | 97.21 s | 4.16 s |
| 13 | Both | 메리 크리스마스! | 45 | 102.08 s | 1.46 s |

Lengths run from the first to the last sound of a recording; its own pauses and breaths stay. **Gain on the film tracks:** L01 Hero +3 dB; every other line 0 dB. Line 1 stays about 6 dB under line 3. The files themselves are untouched.

**Silence added for acting:**

| Shot | Seconds | What it is for |
| --- | --- | --- |
| 01 | 1.70 | a quiet look at the roof before anything happens |
| 04 | 0.95 | Santa is seen before anyone speaks |
| 05 | 0.70 | he looks into the bowl before he speaks |
| 05 | 1.20 | line 1 is left hanging; Santa has listened |
| 06 | 0.50 | the refusal lands |
| 09 | 0.60 | stand-off after the outburst |
| 15 | 0.40 | the shout hangs in the air |
| 29 | 0.50 | both fight for breath |
| 29 | 0.60 | Santa takes it in |
| 38 | 1.60 | silence, wind, one clink of a bowl |
| 38 | 0.60 | they drink |
| 39 | 0.60 | he takes the compliment |
| 40 | 0.50 | Santa thinks |
| 42 | 0.80 | he looks at the box |
| 42 | 0.80 | the box slides over |
| 43 | 0.50 | he takes the promise in |
| 45 | 0.50 | Santa understands the threat |
| 46 | 2.20 | they drink; the city; the music ends |

## 11. Budget

| Item | Cost | Running total |
| --- | --- | --- |
| Counted so far: all voices, KF-28 and C01 included | $6.518389 | $6.518389 |
| KF-36, at most | $0.1838 | $6.702189 |
| First 480p draft of the other 14 clips, 115 s | $10.8537 | $17.555889 |
| One retake of each of these clips (allowance, my assumption) | $10.85 | $28.41 |
| Then either: upscale the 107 s film (list price, untested) | $3.05 | $31.46 |
| Or: true 1080p versions of these clips | $40.45 | $68.86 |

**The $10 cap stays.** $3.481611 is left. After KF-36 that pays for one draft each of C02 to C04B (30 s of clips) with no retakes. The film cannot be finished under the cap; that needs a later decision by the director. The per-run cap is $2.00: every draft fits, but a true 1080p version is possible only up to 5 s per clip. Suno music is paid outside this budget. Lip re-sync and final effects are not priced in: the engine cannot run them yet.

| Clip | Shots | Seconds | 480p draft | Running total with KF-36 |
| --- | --- | --- | --- | --- |
| C01 | 17–23 | 10 | $0.9438 | made |
| C02 | 24–28 | 6 | $0.56628 | $7.268469 |
| C03 | 10–16 | 9 | $0.84942 | $8.117889 |
| C04A | 34 | 9 | $0.84942 | $8.967309 |
| C04B | 35–37 | 6 | $0.56628 | $9.533589 |
| C05 | 30–33 | 6 | $0.56628 | $10.099869 **over the cap** |
| C06 | 29 | 7 | $0.66066 | $10.760529 **over the cap** |
| C07 | 06 | 7 | $0.66066 | $11.421189 **over the cap** |
| C08 | 07–09 | 8 | $0.75504 | $12.176229 **over the cap** |
| C09 | 01–05 | 13 | $1.22694 | $13.403169 **over the cap** |
| C10 | 43 | 6 | $0.56628 | $13.969449 **over the cap** |
| C11 | 44–46 | 11 | $1.03818 | $15.007629 **over the cap** |
| C12 | 38–39 | 10 | $0.9438 | $15.951429 **over the cap** |
| C13 | 40–41 | 8 | $0.75504 | $16.706469 **over the cap** |
| C14 | 42 | 9 | $0.84942 | $17.555889 **over the cap** |

## 12. Rules for every paid step

- One request at a time, with its exact content and price, and only after an explicit yes to that request. Runs once.
- No automatic retries, no finalizing, no extra takes. A failed run is reported, not repeated.
- $10.00 total cap and $2.00 per run stay until the director changes them.
- Locked environments, props and keyframes stay locked.
- Old timelines, takes and image specs cannot be sent: the engine accepts only the clips, images and voice requests listed at the end of this file, with prompts written for this version. The texts of C02 and KF-36 are in `PRODUCTION_REVIEW_3.html`.
- No voice request is permitted any more: the dialogue is locked.
- Music is made by the director in Suno, outside this budget, and never goes into a generated clip.
- A clip waits until the clips it joins, its new images, its voice and its own sheet are approved.
- Manga pages and personal photos stay on this computer unless a listed panel is part of an approved sheet.

## Version history

| Version | Date | Change |
| --- | --- | --- |
| 1.0 | 2026-12-23 | First master plan. Replaces STORYBOARD_60S, GENERATION_PLAN, DIALOGUE_TIMING, FIGHT_CHOREOGRAPHY and PRODUCTION_PLAN_60S. |
| 1.1 | 2026-12-23 | Director's corrections: C04 split into C04A and C04B; five-storey fall (16 m, 9 frames longer); joins and dependencies; measured sheet hold; only listed work can be paid for. Version 1.0 is in archive/2026-12-23_plan-1.0. |
| 1.2 | 2026-12-23 | Built on the recorded OpenAI dialogue: 93.3 s; the fight keeps every frame. Every clip has room for the longest sheet hold measured so far (19 frames). New specs for KF-28 and KF-36, sheet and prompt for C01. The order of the clips is checked for circles. Version 1.1 is in archive/2026-12-23_plan-1.1. Revised before approval: OpenAI dialogue rejected and kept as fallback, voice auditions added, final C01 and KF-28 requests. |
| 1.3 | 2026-12-23 | Built on the 14 locked ElevenLabs recordings: 106.54 s, no speed changes, room for reactions. Opening rewritten for the quiet first line. C01 edit 3 is the provisional working clip. After the white: silence, wind, a bowl, then Santa's voice. C02 has 3 + 110 + 31 frames. No voice request is permitted any more. The fight keeps every approved frame. Version 1.2 is unchanged in archive/2026-12-23_plan-1.2. |

## For the engine

The list of permitted work. The engine reads it from this approved file, so nothing older can replace it.

```json
{
 "clips": {
  "C01": {
   "shots": "17\u201323",
   "seconds": 10,
   "frames": 211,
   "needs": []
  },
  "C02": {
   "shots": "24\u201328",
   "seconds": 6,
   "frames": 110,
   "needs": [
    "C01",
    "KF-28"
   ]
  },
  "C03": {
   "shots": "10\u201316",
   "seconds": 9,
   "frames": 196,
   "needs": [
    "C01",
    "VOICE-ELEVEN"
   ]
  },
  "C04A": {
   "shots": "34",
   "seconds": 9,
   "frames": 178,
   "needs": [
    "KF-28"
   ]
  },
  "C04B": {
   "shots": "35\u201337",
   "seconds": 6,
   "frames": 114,
   "needs": [
    "C04A",
    "KF-28"
   ]
  },
  "C05": {
   "shots": "30\u201333",
   "seconds": 6,
   "frames": 121,
   "needs": [
    "C04A",
    "KF-28"
   ]
  },
  "C06": {
   "shots": "29",
   "seconds": 7,
   "frames": 145,
   "needs": [
    "C02",
    "C05",
    "KF-28",
    "VOICE-ELEVEN"
   ]
  },
  "C07": {
   "shots": "06",
   "seconds": 7,
   "frames": 141,
   "needs": [
    "VOICE-ELEVEN"
   ]
  },
  "C08": {
   "shots": "07\u201309",
   "seconds": 8,
   "frames": 166,
   "needs": [
    "C07",
    "C03",
    "VOICE-ELEVEN"
   ]
  },
  "C09": {
   "shots": "01\u201305",
   "seconds": 13,
   "frames": 280,
   "needs": [
    "C07",
    "VOICE-ELEVEN"
   ]
  },
  "C10": {
   "shots": "43",
   "seconds": 6,
   "frames": 110,
   "needs": [
    "KF-36",
    "VOICE-ELEVEN"
   ]
  },
  "C11": {
   "shots": "44\u201346",
   "seconds": 11,
   "frames": 224,
   "needs": [
    "C10",
    "KF-36",
    "VOICE-ELEVEN"
   ]
  },
  "C12": {
   "shots": "38\u201339",
   "seconds": 10,
   "frames": 209,
   "needs": [
    "C04B",
    "KF-36",
    "VOICE-ELEVEN"
   ]
  },
  "C13": {
   "shots": "40\u201341",
   "seconds": 8,
   "frames": 173,
   "needs": [
    "C12",
    "KF-36",
    "VOICE-ELEVEN"
   ]
  },
  "C14": {
   "shots": "42",
   "seconds": 9,
   "frames": 179,
   "needs": [
    "C13",
    "C10",
    "KF-36",
    "VOICE-ELEVEN"
   ]
  }
 },
 "images": [
  "KF-28",
  "KF-36"
 ],
 "voices": []
}
```
