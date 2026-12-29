# SantaMkm — Production case study and complete project record

**Creator and director:** John Kuteesa (Jubz).  
**Project:** original manga story adapted into a vertical anime for Reels, TikTok and Shorts.  
**Delivery:** retained V3, Mirelo heavy-impact cut 02, bilingual subtitles.  
**Record:** December 2026. Historical prices and capabilities are recorded as observations at the time, not current provider guarantees.

## 1. Creative origin and scope

This project began with an original story conceived by its creator, rather than generating a plot from a stock AI template. The humor comes from the absurd stakes of a Christmas gift dispute, a grown man wanting a console and an unexpectedly serious fight. The setting makes the story personal: a snowy Seoul rooftop, warm lanterns, a brass kettle and makgeolli. The fight escalates from a comic misunderstanding to a shōnen-style spectacle and ultimately to empathy for a seven-year-old child.

The manga was produced first, iterating on panel composition, faces, body mechanics, tone of dialogue, the brass kettle (not steam from the drink), and the Christmas reconciliation. The ten-page storyboard is included in this repository. The final anime was designed natively for 9:16 — Instagram Reels, TikTok and YouTube Shorts — not a conventional 16:9 film awkwardly cropped at the end. This drove decisions about foreground depth, legibility, silhouettes, camera angle, action and placement of bilingual subtitles.

The creator controlled story, art direction, approval and budget; the assistants helped research and compile approaches, generate reference artwork, build workflows, review outputs, and prepare assets. Individual images and generated sequences were not all drawn or animated manually.

## 2. Original story and dialogue

The film begins with Jubz drinking makgeolli on the rooftop. Santa arrives with a sack and a final gift (a console, intended to be a plain unbranded box). Jubz asks why Santa failed to bring his requested PS5 last year. Santa says this gift is for Timmy. Jubz protests that he wants to play GTA VI and The Witcher 4. A final sip and a tossed bowl lead to the confrontation.

Jubz uses an unpredictable, apparently off-balance drunken-fist technique. Santa's style is broad, heavy and committed. An exchange of strikes, parries, kicks and dodges culminates in the theft of Santa's hat and a belly punch. A shoulder impact turns into an accidental backfist. Their rooftop fist clash cracks the floor. They drive through the parapet, fall to the street, recover, and fight again. A final shockwave-whiteout with no declared winner transitions to the two sitting together drinking makgeolli. Santa praises Jubz's fighting skill and taste. On learning Timmy is seven and has waited since last year, Jubz gives the console to Timmy; Santa promises him one next year. The last bowls meet where the fighters' fists met. Both say Merry Christmas.

The locked [dialogue list](production/01_screenplay/DIALOGUE.md) contains all thirteen spoken exchanges and both translations, start times, and recording identifiers. Fourteen recordings exist because both characters say the last line. The [screenplay](production/01_screenplay/SCREENPLAY.md) describes every beat, and the [68-shot manifest](production/02_shot_manifest/SHOTS.md) specifies shot-by-shot timing, acting, camera, movement, transition, prop and environment continuity. These source documents are preserved rather than creatively rewritten here. The final GenAI footage is not identical to every planned beat.

## 3. Characters and visual rules

- **Jubz:** original character based on the creator's likeness: deep brown skin, shoulder-length locs with silver cuffs, light stubble, dark teal puffer jacket over a cream hoodie, black joggers, white sneakers. Pale-blue cloth wrap on anatomical right hand only, black watch on left wrist only. Blue electrical energy. A seemingly unsteady guard disguises precise evasions and counters.
- **Santa:** heavy, broad, older man, roughly twice Jubz's width, a head taller; weathered face, white hair and full white beard, red coat with cream fur, single cross-body brown strap, black belt with square gold buckle, brown bracers, black boots. Bare hands. Red/orange energy. Red hat has no mannequin pompom. No blood; bruising, tears and dust after the rooftop clash.
- **Five approved character references:** both bodies, both expression sheets, Jubz poses. Santa pose sheet was not separately approved.
- **Environment:** deep blue winter Seoul night; snow and amber rooftop lantern; recognizable city skyline and illuminated tower. Roof railing, parapet and seating corner remain spatially legible.
- **Prop continuity:** white plain console box; cord, sack, kettle and brass bowls; no logo in the intended anime art. The box must not obstruct fight choreography. The same box should carry through its states; original manga sometimes retains lettering/branding as drawn. The hat starts on Santa, is stolen mid-vault, stays with Jubz and returns during the rooftop blast. The bowl is dented when dropped.
- **Art direction:** hand-drawn-inspired anime, variable ink weight, hard-edged two-tone cels, painted backgrounds, purposeful animation on ones and twos, strong silhouette and practical composition. Manga screentone and panel borders do not transfer into animation. Blue and warm energy should illuminate edges but not obscure contact or faces. No energy effects during reconciliation.
- **Visual continuity:** D1 roof floor fractures and lifted slabs after the first clash; D2 breach on the street-side parapet; geography and direction preserved through falling shots; damaged street with crater, cracked asphalt, pushed snow, rubble, leaning lamps and a wrecked car as an obstacle. Review environment, character accessories, damage and screen direction at every cut.

The locked references and their stable IDs are cataloged in the [production asset inventory](production/ASSET_MANIFEST.csv). Ten approved environments and three approved prop assets are recorded. The battle-worn asset KF-28 was provisional; do not describe it as fully approved. The full [art direction](production/12_bibles/ANIME_ART_DIRECTION.md), [continuity](production/12_bibles/CONTINUITY_BIBLE.md), [environment](production/12_bibles/ENVIRONMENT_BIBLE.md) and [prop](production/12_bibles/PROP_BIBLE.md) bibles are included; the [precedence note](production/12_bibles/READ_FIRST.md) resolves contradictions introduced when P38 replaced the original fight.

## 4. Research and choreography

The research combined traditional animation timing and sakuga principles, film staging, AI-specific prompting, combat movement studies and fighting game frame analysis. The underlying research notes are preserved as historical references: [animation reference](production/anime_animation_reference.md), [AI references](production/anime-fight-animation-ai-references.md), [research index](production/anime_fight_scene_animation_research_documentation.md). Not every bibliography entry was independently validated. Existing movies were movement studies only; their footage was not fed into the generator and their distinctive routines were not copied.

Production decisions:

1. Define anticipation, path, contact, reaction, recoil and recovery separately. Let spacing and silhouette express acceleration. Hold selected reactions.
2. Use physical comedy: an apparently accidental stumble can be a deliberate evasive action, and a real hit can supply the next rotation.
3. Preserve anatomy, support, momentum, foot locks, weight transfer, occlusion and character identity; inspect a second angle to diagnose depth errors.
4. Design the choreography in a clean proxy independent of visual appearance. Review motion at normal speed, slowed speed and around individual contacts.
5. Avoid uniform interpolation/12 fps blanket effects. Use ones, twos, threes and holds for specific actions.
6. Use a wide to establish geography, inserts to emphasize decisive contact, reaction shots to preserve narrative. Camera motion should aid action rather than hide it. Avoid morphing props and backgrounds.
7. Compose vertically by restaging instead of cropping off a hand or a shoe. Near foreground and midground depth are useful for scaling the fighters.

### P38 choreography

Initial Three.js motion studies compared comic drunken technique, rapid action and a hybrid. Blender exposed false contact, leg/arm stretching, sliding feet and camera overlap. Breaking action into panel-first extreme poses improved clarity. An ankle-grip launch idea was superseded by hammer-dodge/backflip and an independent vault. R02/R03 illustrated 42 guide drawings across six shots; their procedural appearance was not acceptable as finished artwork.

The locked clean P38 master is 1280×720, 24 fps, 664 frames (0–663), 32 cuts; 27.667 seconds. It contains:

| P38 shots | Beat |
|---|---|
| 01–06 | Santa drives forward, catches/redirections, hammer misses, Jubz escapes and vaults, steals hat with left hand while supporting with wrapped right palm, lands and stumbles |
| 07–14 | Santa discovers missing hat; Jubz tips it into place, grins, Santa gets angry, steps, both guard, finger beckon |
| 15–17 | Santa charges; last-instant dodge changes screen sides |
| 18–23 | Santa turns, kicks, punches, hook; Jubz hangs back and inverts for three kicks, opens guard, springs into a belly punch; late defense |
| 24–32 | Santa folds, looks up, Jubz winks; shoulder hit spins Jubz into accidental backfist; Santa staggers and rubs cheek |

**Pilot shot timings (P38 frame numbering, 24 fps):** shot 18 frames 375–483 (plant 406; kicks 416,425; covers 438,445,452; hook 465; dodge 469; arch 476; palms 480; legs whip up 483); shot 19 frames 484–506 (blocks 486,494,499; recoils 488,496; guard opens 503–506); shot 20 frames 507–513 (panic 510); shot 21 frames 514–521 (hips lead 518, uncoil 519, load 521); shot 22 frames 522–529 (contact 525, press 526, withdrawal through 527, late defense 529); shot 23 frames 530–542 (disbelief 536, fold 542). Shoulder contact is at 604 and left backfist at 612. The [shot list](experiments/P38_SHOT_LIST.csv) is authoritative for these cuts; P38 is separate from film timecodes.

The production package contains a vertical re-render at original speed and a separate landscape master. Vertical batches: frames 0–265 (cuts 1–10; 266 frames), 266–483 (cuts 11–18; 218 frames), 484–663 (cuts 19–32; 180 frames). The vertical re-render preserved motion, timing and camera directions, changing framing. The final V3 prompt-based film is not a verified exact transfer of those poses.

## 5. Pipeline architecture, production controls and asset creation

The original Windows-based local prototype used ComfyUI with a Python production engine, job manifests, registered asset hashes, plan and budget gating, scoped director approvals, and an animation review bridge. The engine distinguishes planning/validation from spending. An approved drawing does not authorize a paid job. The local MCP production bridge allowed an assistant to retrieve project status, budget, pending approvals, artifacts, exact video frames/contact sheets, quality reports, and Claude Code task output, but could not approve paid actions by itself. Its desired design used a local Python process, not an internet-exposed port. Session-level MCP availability was inconsistent; copying a prompt to Claude remained a practical fallback.

The initial $10 counted budget and $2 per-run limit were conservative. The director approved specific image/env/prop work and individual tests. The GPT image node (gpt-image-2.6-sunburst, high quality; earlier FLUX 3.1 fallback) was selected for keyframes and design consistency. Paid tests had input and workflow content hashes, separate file-serialization hashes, exact model and dimensions, and review-only contact sheets; no auto-retry by engine. ComfyUI's transport could independently resend; quote was not a guaranteed billing cap. Unknown paid nodes were subsequently blocked instead of incorrectly counted as zero. A narrow single-test approval was developed without approving unrelated plan work, with mocked concurrency, change-of-input, duplicate-use, wrong-approver and budget protection tests. Claude reported 131 passing tests by the shot-19 stage. Direct OpenAI route exploration confirmed model availability but no reliable maximum token-based price for five references; no request was sent via that direct route.

Illustration workflow:
- Canonical motion frame provides silhouette, framing, body contact and joint positions; character costume/face sheets and approved environmental view provide only appearance.
- Use individual references, not labeled contact sheets as generation inputs. Keep exact aspect ratio, hat state, hands, costume, props and background. Regenerate only the failing feature where possible.
- Review side-by-side, alignment overlay, key point offsets, anatomy and depth ordering before approval. Preserve old versions. Register hashes and intended scope.
- For short motion: generate start/contact drawings and compare actual movement, not only stills.
- Local ComfyUI dry run successfully decoded/resized and assembled the pilot without diffusion or a cloud request; it did not demonstrate local anime video synthesis. Local GPU was reported as RTX 2070 8 GB; local video generation hardware/model availability was limited. No proof of a successful local full-film render.

## 6. Model experiments: failures, successes, and decisions

### GPT Image stills for the three-kick sequence

Frame 494 was the starting test, using five sources: P38 frame 494, Santa costume turnaround, bareheaded face, Jubz joggers/sneakers and rooftop environment. Frame 503 and the shot 22 impact F525 followed. The stills were reviewed before animation. F494 preserved pose but was larger and higher than P38; F503 initially had large displacement and wrong overlap. F484 was added as a first-frame restyle reference. The F484 V3 edit shifted the leg toward the center (sneaker errors improved from about 200 px to 26 px); F503 V3 placed the shoe sole in front of the fingertips. Some Santa scale and background pull-back mismatches remained. F494 and both V3 stills were approved for the test.

### LTX Video Shot Edit: rejected

Used the original 23-frame P38 shot 19 at 24 fps with the approved artwork pinned at zero-based frames 0, 10 and 19 (F484 V3, F494, F503 V3). This was a video-to-video/restyling attempt with actual motion guidance, unlike a first/last image model.

The result ran 23 frames at 1280×720, 24 fps, roughly 48 seconds processing. None of the three kick blocks read, recoils disappeared, the leg stayed against Santa's arm, arms/hands/sneaker tore or merged, the camera pull-back disappeared and later artwork pins were weakly matched. Guard opening partially worked. The shot failed motion transfer and was rejected. [Full frame review](experiments/LTX_SHOT_19_REVIEW.md). Listed maximum counted $0.2431; actual charge not verified. No resend observed. Repeating the same setup was not recommended.

### Kling 4.5: one-action proof of concept

The installed Kling 4.5 node accepted a first and last image, not the P38 video or intermediate keyframes. It generated a three-second 480p clip with audio (removed in review copies). Clip A: loaded pose F522 → contact F525. F522 V2 retracted the punch and removed premature coat folds; it mistakenly duplicated a raised left arm and a watch and changed the skyline. F522 V3 corrected the extra anatomy and replaced the skyline with the apartment-block background. Remaining camera/pose mismatch was accepted for testing, not final quality. The prompt specified one straight punch, no extra attack, continuous side view, Santa stationary and guard open, consistent artwork.

Kling produced one clean punch, held the start, accelerated into the hit, maintained anatomy and the last frame nearly matched F525. Raw contact started at frame 52 of 72 rather than at the end; camera push-in was only ~3% instead of the intended ~14%; lower coat swelled. The director accepted early contact and weak camera push-in as motion-test waivers. Listed price $0.28314; counted total $7.044629 of $10. Actual bill not independently verified. [Full review](experiments/KLING_SHOT_22A_REVIEW.md).

Recommended Version B editorial map: P38 522→clip A 0; 523→30; 524→48; 525→54 first dent; 526→72 full compression. Whole source frames, no interpolation or uniform speed-up. Clip B would start at F525, terminate at new F529 with delayed guard and withdrawal, using chosen frames for 527–529. F529 and clip B were prepared conceptually; the record does not establish an approved finished Clip B result. 1080p was not commissioned for this test. [Technique](experiments/KLING_FRAME_SELECTION.md).

### Other approaches

Motion model capability research and routing compared LTX, Runway Aleph 2, Kling and local methods at that time. Direct conversion was not reliable for dense two-person choreography. A local fallback proposed drawing completed frames and compositing layers against exact P38 positions; this was feasible for a short impact sequence but costly across the entire motion study. See [historical model audit](production/MOTION_MODEL_CAPABILITY_AUDIT.md) and [findings](production/MOTION_FINDINGS.md). ComfyUI remained useful for controlled image creation but the full film shifted to Higgsfield.

## 7. Story structure and pivot to a complete vertical film

The initial master plan 1.3 was 46 shots, and its ninth storyboard cut was 2,557 frames / 106.54 seconds. A first 79.6-second rough cut omitted the street sequence, used stacked landscape strips and too many held drawings; it was rejected as incomplete. A second master rough cut restored the whole story and inserted all 32 P38 cuts at original speed. It became a 68-shot, 2,955-frame, 123.125-second native vertical structural master. Historic estimated ComfyUI full-production cost grew from $19.41 to $57.12 as the story and animation scope were restored; those were proposals, not actual charges. The earlier cropped picture batch was withdrawn.

| Time (approx.) | Section |
|---|---|
| 0:00–0:26 | Rooftop arrival and argument, sip/toss bowl |
| 0:26–0:32 | First rush, sack swing and initial ineffective punches |
| 0:32–1:00 | P38 drunken-fist choreography, hat theft, kicks and counters |
| 1:00–1:08 | First fist clash, roof fractures, argument on damaged rooftop |
| 1:08–1:13 | Parapet breach, fall and street landing |
| 1:13–1:25 | Street fighting, final fist clash and white-out |
| 1:25–2:03 | Reconciliation, Timmy, promise and Christmas toast |

Full source files are [screenplay](production/01_screenplay/SCREENPLAY.md), [shot details](production/02_shot_manifest/SHOTS.md), [machine-readable schedule](production/02_shot_manifest/shots.json), [older master](production/MASTER_PRODUCTION_PLAN.md) and [older shot specifications](production/SHOT_SPECIFICATIONS.md). The latter two are historical, superseded in structure by rough cut 2 and the 68-shot manifest. The one-second hat-return shot was added editorially; separate approval was not recorded in the package.

## 8. Higgsfield Anime Studio: full production and V3/V4 selection

A 209-file package (~399 MB) assembled original manga, five approved character sheets, environments, props, keyframes, motion batches, fall/street references, dialogue recordings, rough cut, screenplay, subtitle tracks and asset hashes. The first Genjutsu three-kick attempt failed; parallel P38 batches produced unsuitable results and the creator rejected them. The creator then chose a prompt-driven full film strategy: **only the approved character sheets and individual audio recordings as generation assets**, with story, scene design, choreography, camera, expressions, breathing, VFX and sound intent spelled out in a detailed director prompt. Do not confuse this with uploading the whole production archive to the final generator.

V1/V2/V3 prompts progressively included detailed scene direction, energy VFX, individual audio file mapping, and Korean lip-sync. The full 123-second 1080p first pass was authorized with up to 650 credits and no automatic paid retakes. Subsequent V4 director's-cut planning emphasized smoother scene transitions, continuity of position and motion, stronger fights and removing the gift box from fights instead of spending action time on it. The V4 production approval was raised to 1,000 credits. The creator judged V4 worse and selected **V3** as the retained picture. These were authorized caps, not proof of actual total charges. Exact final video generation costs are not reconciled here. V3 is a practical preferred edit, not an assertion that its continuity or every planned action is correct.

Known V3 weaknesses: some transitions feel abrupt; fights can lack fluidity and explosive movement; the gift box remains visually distracting; face and limb consistency and exact choreography are not guaranteed. The decisions to revise V4 and then return to V3 are part of the experiment's learning, not hidden failures.

## 9. Sound design and effects synchronization

The creator requested Mirelo via Higgsfield rather than a separate Sound-model soundtrack. Anime Studio did not offer a direct audio-only operation in the investigated route, so five Mirelo tracks were generated and composited against the retained V3 picture. No new music, no new dialogue, no visual regeneration. The tracks amount to 123.1 seconds of generated material divided into rooftop introduction (25.5 s), rooftop combat (36 s), aftermath (7.3 s), breach/fall/street (17 s), reconciliation (37.3 s). Quoted and charged credits were 12.1 + 17.1 + 3.5 + 8.1 + 17.8 = **58.6**, with no paid retakes; balance recorded after generation 1,979.11 credits.

Mirelo was text-prompted, so it did not automatically guarantee contact sync. The first manual pass extracted waveform transients from the five tracks and aligned 55 cues. Low-level winter ambience was ducked beneath voice; impacts had sharper peaks; soundtrack remained dialogue plus effects. The original V3 H.264 picture stream was copied bit-for-bit.

The user found the impacts too weak and requested stronger fist clashes, snapping/crashing wall, ground destruction and VFX sync. A second, no-additional-credit pass used actual Mirelo material, transient alignment, selective filtering, resampling/lower pitch body layers, compression and separate debris tails. It contained 81 cue layers including retained smaller effects. The attack crack, bass body, shockwave and subsequent rubble were placed independently on actual animation frames; not merely made louder as one clip. Particular cue windows:

| Event | Actual V3 time (seconds) | Change in 250 ms mean RMS window vs initial mix |
|---|---:|---:|
| Rooftop first contact flash | 60.417 | +12.7 dB |
| Wall first fragments | 69.125 | +30.8 dB |
| Street landing | 70.708 | +14.3 dB |
| Ground punch | 76.542 | +16.9 dB |
| Final fist contact flash | 80.833 | +22.2 dB |
| Expanding shockwave | 82.500 | +17.7 dB |
| Terrain rupture | 83.417 | +26.7 dB |

The second rendered audio had integrated -18.3 LUFS, measured true peak -0.8 dBFS; the earlier mix was -22.2 LUFS and -2.1 dBFS true peak. These are waveform measurements, not a subjective listening quality claim. The assistant could not directly audition the completed mix; the director accepted it as sufficient for now and elected to add further effects in DaVinci Resolve. V3 video stream SHA-256 remained:

`92ff51d22132d626bb27f8f30e1c835727958c7ec01863572878b6db3d976e36`

## 10. Subtitles and delivery

Approved bilingual subtitles originate from the production package's 26 cues. All 14 dialogue recordings were compared by waveform correlation to the original V3 audio; start times matched the planned dialogue (e.g. 6.172, 12.047, 17.880, 29.880, 64.380, 87.672, 91.047, 95.047, 98.630, 103.463, 109.255, 113.880, 118.713 seconds). The original cue text/timing did not need retiming.

Retained typography: Noto Sans SemiBold and Noto Sans KR Medium, Korean above English, white with black outlines, caption position adjusted for mobile framing. Four captions (3–5 and 14) were moved from top to the existing lower placement to avoid covering Santa's face. All 26 cue midpoints were visually reviewed. Source artwork and full sound mix were preserved; burn-in requires re-encoding video but not audio. The final output used 1080×1920 H.264 at 24 fps, 2,955 frames, 123.125 seconds, AAC audio copied without changes. Verified audio hash matched before and after caption burn-in:

`844572519e2c512d0d28b2ba1d9de82698bc5a729f607d1db7b5d3a096a59697`

### Delivery and verification

| Deliverable | Status / location |
|---|---|
| SantaMkm_Manga.pdf | 10-page assembled reading copy, project archive |
| Original manga P01–P10 | Included in repository, byte-identical to original production package |
| SantaMkm_V3_Mirelo_Sound_Cut.mp4 | First SFX mix, archived |
| SantaMkm_V3_Mirelo_Impact_Cut_02.mp4 | Retained clean picture, heavy-impact sound, Anime Studio Deliverables |
| SantaMkm_V3_Impact_Subtitled.mp4 | Retained subtitled viewing master, project archive |
| bilingual.srt, ko.srt, en.srt | Included, editable import into Resolve |
| V3_framing.ass | Included, exact final styling and placement |
| Package README / manifest | Included as historical inventory; many raw assets not included |
| DaVinci Resolve final edit | Creator's future/manual SFX work; no claim of completed Resolve project |

Final video media exceed the usual 100 MB single-file limit for ordinary GitHub repositories. Keep media in private storage or publish intentionally as a release/LFS asset if required. The source production archive includes raw voice files, personal likeness/material and prompt metadata; those are not included here. No service credentials, private download URLs, machine-specific secrets, or unapproved paid-generation permissions are included. This documentation is not an executable engine checkout and cannot by itself rerun a full production; the original engine, models, approved sheets, media and accounts must be provided separately.

## 11. Lessons learned and future production improvements

- The creator's original manga is the narrative source; generative tools support, not replace authorship.
- A detailed shot-level plan is necessary but stage models still differ in actual control. Validate frame pins, model inputs, camera and billing before paying.
- Begin motion transfer with one expressive action and compare against exact pose/contact rather than judging only still-image quality. Character sheets stabilize appearance; they do not enforce choreography.
- Explicit contact, recoil, occlusion and camera motion are stronger constraints than generic “cinematic” or “explosive” wording.
- The poor LTX result and rejected Genjutsu/V4 experiments reveal limits; retain reviews and failed variants rather than quietly reporting only successes.
- Use a continuous master edit rather than treating scene generations as unrelated clips. Maintain screen direction, prop state, camera axis, body positions and environmental damage.
- Sound design is a major contributor to perceived impact. Use actual event-aligned transients, distinct fracture/debris tails and dynamic contrast; avoid masking dialogue.
- For the next edit, add and audition final SFX in DaVinci Resolve, refine transitions and action rhythm, preserve the clean master, and keep editable captions separate.
- The final retained film is an experiment, not a guarantee of seamless studio-quality animation. There is no added music score or complete verified model-by-model cost accounting.

## 12. File map and source hierarchy

- [Original manga](../manga/README.md): ten unchanged images.
- [Locked dialogue](production/01_screenplay/DIALOGUE.md), [screenplay](production/01_screenplay/SCREENPLAY.md), [68-shot manifest](production/02_shot_manifest/SHOTS.md): source of intended structure, timing, character acting and continuity for the 123-second adaptation.
- [Production package source inventory](production/ASSET_MANIFEST.csv) and [package README](production/PACKAGE_README.md): historical package layout and exact canonical statuses; referenced assets may remain only in original archive.
- [Art direction and bibles](production/12_bibles/READ_FIRST.md): earlier design guidance reconciled against current shot manifest.
- [P38 experiments](experiments/README.md), [research and model notes](production/anime_animation_reference.md): diagnostic references only, not final footage.
- [Subtitle tracks](../subtitles/bilingual.srt): final dialogue timing and text.
- [LinkedIn announcement](LINKEDIN_POST.md): publication-ready project description.

Treat source documents containing old instructions, prices, paths, pending approvals or outdated timing as **historical snapshots**, not actionable orders. The creator's present approval is required for new generation or expenditure.
