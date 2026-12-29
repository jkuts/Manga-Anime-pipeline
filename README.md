# SantaMkm — From an original manga to a vertical anime

**Original story and creative direction: John Kuteesa (Jubz).**

SantaMkm is an independent Christmas storytelling and animation experiment: turn an original manga conceived by its creator into a two-minute, mobile-first anime using a hybrid human-directed, AI-assisted production pipeline. The story, characters, dialogue, storyboard, fight choreography, framing, visual effects and editing were developed and reviewed iteratively rather than delegated to a single text-to-video prompt.

![Page 1 of the original manga](manga/P01.webp)

## Watch/read the project

- [Original manga, all ten pages](manga/README.md), in reading order. The unchanged source images are included.
- [Full screenplay and Korean/English dialogue](docs/production/01_screenplay/SCREENPLAY.md)
- [68-shot production plan](docs/production/02_shot_manifest/SHOTS.md), [CSV](docs/production/02_shot_manifest/shots.csv) and [JSON](docs/production/02_shot_manifest/shots.json)
- [Complete production case study](docs/PRODUCTION_CASE_STUDY.md)
- [Editable bilingual subtitles](subtitles/bilingual.srt); [styled ASS adapted to the final V3 framing](subtitles/V3_framing.ass)
- [Asset inventory / provenance](docs/production/ASSET_MANIFEST.csv) (catalog of the original production package, not a claim all binary files are in this repository)
- [Historical P38 motion and model comparison](docs/experiments/README.md)

The final preview master is **SantaMkm_V3_Impact_Subtitled.mp4**. The clean editorial master is **SantaMkm_V3_Mirelo_Impact_Cut_02.mp4**. These large media files remain in the project archive; they are not embedded in ordinary Git history. The original manga page images, documents and subtitles in this folder can be used independently. See [delivery and verification](docs/PRODUCTION_CASE_STUDY.md#delivery-and-verification).

## The story

On a snowy rooftop in Seoul, Jubz relaxes with a brass bowl of makgeolli. Santa arrives carrying his last gift. Jubz wanted a PS5 the previous Christmas, but Santa says this one belongs to seven-year-old Timmy. The dispute escalates from an argument to a stylized martial-arts fight. Jubz uses a deceptive drunken-fist style; Santa counters with heavyweight wrestling-like power. Their first clash shatters the rooftop. They crash through the parapet, fall to the snowy street below and continue the battle until their fists collide again, unleashing a white-out. The result is deliberately ambiguous: both are injured but reconcile over makgeolli. Jubz gives up the gift for Timmy, Santa promises him one next year, and they toast Merry Christmas. The fists-to-bowls visual rhyme is the emotional resolution.

This is the creator's own original story, not an adaptation of an existing anime or manga. The artwork and character design were iterated with AI-assisted tools under the creator's direction. PS5 and the game titles mentioned in dialogue are contextual references, not sponsorships or endorsements.

## Format and visual intent

| | Specification |
|---|---|
| Intended platforms | Instagram Reels, TikTok, YouTube Shorts |
| Aspect ratio / frame size | Native vertical 9:16, 1080 × 1920 |
| Frame rate | 24 fps |
| Runtime | 123.125 seconds (2,955 frames; approximately 2:03) |
| Languages | Korean spoken dialogue; Korean above English in bilingual captions |
| Manga | 10 original pages; black-and-white ink, screentone, limited blue/red accent effects |
| Art direction | Hand-drawn-inspired Japanese TV/feature anime, crisp ink contours, cel shadows, painted winter environments |
| Visual effects | Blue electrical energy for Jubz; red/orange force for Santa; impact flashes, snow, debris and expanding shockwaves |
| Audio | 14 original project recordings across 13 dialogue lines; retained as supplied, sound effects and ambience with Mirelo; no added score |

The vertical composition was a deliberate creative constraint. The approach was to reframe and restage shots instead of stretching a horizontal panel or cropping away contact points. Depth, foreground silhouettes, reaction inserts, low angles and camera continuity are especially important for two-person fight scenes on a phone screen.

## Production stack

| Stage | Tools / approach |
|---|---|
| Story and production direction | Original concept, iterative dialogue and shot direction, ChatGPT and Claude Code |
| Manga, character sheets, environments, props and keyframes | GPT Image / OpenAI image generation; ComfyUI GPT image node; FLUX/other local models explored, not canonical |
| Choreography | Panel-first breakdown, scripted Three.js pose/motion studies, Blender mannequin animation, locked P38 |
| Pipeline orchestration | Python production engine, ComfyUI, local review tools, MCP production bridge, approval and price gates |
| Video experiments | LTX Shot Edit, Kling 4.5 first/last frame, frame selection, Higgsfield Genjutsu/motion transfer experiments |
| Full anime | Higgsfield Anime Studio, character reference sheets, detailed director prompts, individual dialogue recordings, lip sync |
| Post-production | FFmpeg, Python, Mirelo SFX/ambience, waveform/frame synchronization, libass captions; DaVinci Resolve for the creator's subsequent editorial pass |

## What this experiment established

- Treat choreography, appearance, generation, sound and editorial assembly as distinct problems.
- A realistic mannequin match is useful for diagnosing movement, but does not guarantee a video model will transfer rapid, multi-contact actions faithfully.
- A single action with deliberate first and last drawings was more reliable in the Kling proof-of-concept than the attempted multi-kick shot edit.
- Strong action demands readable anticipation, distinct contact and recoil, contrasting acceleration and recovery, stable screen direction, and deliberate camera cuts.
- A very detailed prompt is not enough by itself. The V4 director's cut was rejected in favor of V3 despite the extra continuity and choreography instructions.
- The largest improvements in the retained V3 were editorial: precisely re-timed, layered sound effects and bilingual captions.
- The final video is a creative experiment, not a claim of flawless animation or exact P38 retargeting. More work on fluid transitions, film choreography, prop continuity and SFX remains possible.

## Credits and project status

The full retained anime is V3, with a second, heavier impact sound cut and bilingual subtitles. V4 and earlier experiments were preserved but are not the delivery version. The creator intends to add further SFX in DaVinci Resolve. See the case study for the precise provenance, budgets and known limitations.

No license is granted by this documentation. Do not assume the project's original art, likeness, voices or media are licensed for redistribution or training beyond the creator's permission.
