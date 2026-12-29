# Motion Model Capability Audit

Date: 2026-12-23. Read-only: nothing was generated, installed, updated, queued or paid for, and no production asset was changed.

Full inputs, price formulas and source code for the nodes below: `MOTION_NODE_EXCERPTS.md`. Live node list: `Desktop\comfyui_nodes.json`.

## 1. Answer

1. **Motion guidance for a two-person fight is available now, but only through paid cloud nodes.** The best documented is **Kling 4.0 Reference to Video**. Kling's own prompt guide shows this use: "Reference the fighting moves and attack timing in @Video1. Use @Image1 and @Image2 as the character design references."
2. **Kling Motion Control (2.6 and v3) does not fit two-person shots.** Kling states that with two or more people it uses the motion of the one who fills most of the frame. It also advises against camera movement, occlusion and very fast motion.
3. **Kling 4.5, the current production model, has no motion, pose or video input.** Only a first frame, a last frame and text can steer it.
4. **The free local mannequin animatic already exists in this project.** It has frame-exact timing, adjustable spacing and both fighters moving at once. One existing take, `fight_takes/A`, is a clean 6.0 s two-fighter exchange, stored as 144 JPEG frames that still need encoding to MP4. See section 6.
5. **No model has been shown to turn a grey mannequin fight into flat hand-drawn anime.** I found no vendor claim or test of exactly that. It needs a small paid test, which this audit does not authorize.

**Two things stand between this and production.** Master plan 1.3 says mannequin boards "are not sent to the model unless a sheet that contains one is approved", so using one as a motion reference needs the director's approval. The engine also has no builder for these nodes, and `engine/cost.py` refuses Kling 4.0 with reference videos.

## 2. How to read the evidence

| Mark | Meaning |
|---|---|
| **V** | Verified in the installed node source or the live `/object_info` |
| **D** | Stated in official documentation that was opened and read |
| **M** | Marketing or a vendor example prompt. It shows intended use, not a measured result |
| **A** | My assumption or inference. Not tested |

Costs are the node's own price formula in USD. ComfyUI calls them estimates, so the actual charge can differ. No node was run, so **output quality is an assumption for every model here** except Kling 4.5, which this project has already used.

## 3. Installation facts (all V)

| Item | Finding |
|---|---|
| ComfyUI | 0.49.3, commit `a75193d3`, 1,251 node classes. The Kling, Seedance, Wan and LTX nodes ship inside it and have no version of their own; the model identifier is the version |
| Custom nodes | `comfyui_controlnet_aux` 1.1.6, `comfyui_ipadapter_plus` 2.0.0 |
| GPU / RAM | RTX 2070, 8 GB / 16 GB |
| Local video weights | **None.** `diffusion_models` is empty. Every local Wan, SCAIL, VACE and Animate node is present but cannot run |
| ToonCrafter, AniSora | **Not installed**: no node and no weights |
| Cloud ("partner") nodes | No local GPU needed. They need a Comfy account, credits and internet, and upload the references to Comfy and the vendor |

## 4. Ranked recommendation for motion-guided anime combat

Ranked on: two fighters at once, timing control, documented evidence, fit with a 2D look, cost. Order is my judgement (A); the facts in each row are marked.

| # | Option | Why | Main doubt | Price for a 6 s shot |
|---|---|---|---|---|
| 1 | **Kling 4.0 Reference to Video**, mannequin as motion reference, one sheet per fighter | Fight choreography with two character images is a documented use (D/M). Also accepts plates and first/last frames (V) | "Reference" is looser than frame-exact. Mannequin look may leak in (A) | Flash 720p $1.08–2.34; 720p $1.61–4.84; 1080p $2.42–7.26 |
| 2 | **Kling 4.0 Edit Video**, mannequin as the video to edit | Keeps the source length (V). Replacing several characters and changing style while keeping actions are documented (D). Probably the tighter timing (A) | Must repaint both bodies, clothes and hair over smooth mannequins (A) | Exact for a 6 s clip: Flash $1.08; 720p $1.61; 1080p $2.42 |
| 3 | **LTX Layout to Render** | The only node made for this input: clay render or playblast in, finished look out. The node says it keeps frame count, frame rate and size (V); LTX's docs for the open version differ, see 5.11 | Docs cover camera, object placement and simple shapes, never people or anime (D). Takes one look image, not two character sheets (V) | $1.29–2.57 |
| 4 | **Seedance 2.6 / 2.5 Reference** | Motion and camera reference appears in official example prompts (M). Up to 30 images and 10 videos (V) | No documented fight or mannequin use. Costs more at 720p and above | 2.5 Flash 480p $0.36–2.13; 2.5 720p $1.19–7.12; 2.6 720p $1.27–7.57 |
| 5 | **Viggle Remake, planner mode** | Cheapest explicit multi-person swap, one line per person. Keeps motion, camera and timing (V/D) | Built to replace *people*. Mannequin input, anime output and close contact are all undocumented | $0.43 |
| 6 | **Wan 3.0 Reference** | Docs say a reference video can "replicate its camera movement or action choreography" (D) | No first/last frame on this node. References limited to 15 s (V) | 480P $0.43–1.50; 720P $0.86–3.00 |
| 7 | **Kling 3.0 Omni Video to Video** | One 3–10 s motion reference, up to 4 images (V) | Older than Kling 4.0 | 720p $0.76; 1080p $1.01 |
| 8 | **Kling Motion Control** | Good for a **solo** move: a stance, a kick, a reaction | Not for two-person shots (D) | 2.6 $0.42–0.67; v3 $0.76–1.01 |
| – | *Baseline: Kling 4.5, mannequin as check only* | Already approved and proven in this project | Timing and spacing depend on the prompt | 480p $0.57; 1080p $2.11 |
| – | Local Wan / SCAIL-2, ToonCrafter, AniSora | Free per clip | Not runnable here: no weights, and 14B-class models on 8 GB | – |

**Why ranges:** when a reference video is connected, these nodes show a minimum and a maximum, not one price **V**. If the reference is also 6 s and is charged by the second (A), expect Kling 4.0 at its minimum, Seedance 2.5 Flash 480p about $0.71, 2.5 720p about $2.38, 2.6 720p about $2.53, and Wan 3.0 720P about $1.72.

**Suggested first test, if approved later.** Encode the 6 s take `fight_takes/A` to MP4 and use it in four runs: Kling 4.0 Flash reference ($1.08–2.34), Kling 4.0 Flash edit ($1.08), LTX Layout to Render ($1.29–2.57) and Viggle planner ($0.43). **Total $3.88–6.43.** LTX also needs one finished still made from the clip's first frame, which is not in that price. Judge each on hit frame against the animatic, contact, both designs holding, and flat ink-and-cel look.

**Keep Kling 4.5** for shots that need no exact choreography.

## 5. Models

### 5.1 Kling Motion Control 2.6 (and v3)

| # | Item | Finding |
|---|---|---|
| 1 | Node, model | `KlingMotionControl`; `kling-v2-6`, `kling-v3` **V** |
| 2 | Version | Bundled with ComfyUI 0.49.3. **Trap:** the menu lists v3 first, but if `model` is omitted in an API call the code uses v2-6 **V** |
| 3 | Inputs | Required: `prompt` (≤2,500 characters), `reference_image`, `reference_video`, `keep_original_sound`, `character_orientation`, `mode` (std/pro). Optional: `model` **V** |
| 4 | References | One image and one motion video. No pose or skeleton input **V** |
| 5 | Motion transfer documented? | **Yes**, it is the node's purpose **V/D** |
| 6 | Characters | **One.** Kling recommends a one-person video; with two or more, the largest in frame drives the motion **D** |
| 7 | Camera | `video` orientation follows the clip's camera **V**. Yet Kling advises against cuts and camera moves, which may trim the clip **D** |
| 8 | Start / end frame | None **V** |
| 9 | Size, ratio, length | No resolution or ratio input. Video 340–3,850 px a side; 3–10 s (`image`) or 3–30 s (`video`) **V**. Fast motion can make the output shorter than the source **D** |
| 10 | Cost | 2.6: std $0.07/s, pro $0.112/s. v3: std $0.126/s, pro $0.168/s **V**. Charged on output seconds **D** |
| 11 | Hardware | Cloud |
| 12 | Docs | [2.6](https://kling.ai/document-api/api/video/motion-control/2-6), [3.0](https://kling.ai/document-api/api/video/motion-control), [legacy API, the one the node calls](https://kling.ai/document-api/api/video/motion-control/legacy), [Comfy](https://docs.comfy.org/built-in-nodes/KlingMotionControl) |
| 13 | Fit for anime combat | **Low for exchanges, fair for solo moves.** Stylized characters are supported, but real-person motion is recommended, occlusion, lying or upside-down poses are discouraged, and proportions should match the source **D**. That rules out rolls, falls and grapples. Santa's build would need its own source clip **A** |

### 5.2 Kling 4.0 Reference to Video

| # | Item | Finding |
|---|---|---|
| 1 | Node, model | `Kling4ReferenceToVideoNode`; `kling-4.0`, `kling-4.0-flash` **V** |
| 2 | Version | Bundled with 0.49.3 **V** |
| 3 | Inputs | Model, prompt (≤26,000 characters), resolution, ratio, duration, seed. Optional: reference images, reference videos, first frame, last frame (Flash: first frame only) **V** |
| 4 | References | Up to 10 images including first/last frame; up to 5 videos, 3–30 s in total (Flash 20 s). Sent as `feature_video` **V**. No pose or skeleton input |
| 5 | Motion transfer documented? | **Yes, as reference.** "Extract the action choreography and pacing from a reference video; character appearance comes from a designated image" **D** |
| 6 | Characters | Several: "Specify which images correspond to which characters" **D**. No maximum stated |
| 7 | Camera | Camera path and pacing can be taken from a video, or written in the prompt **D** |
| 8 | Start / end frame | Both, together with reference videos (4.0 only) **V/D** |
| 9 | Size, ratio, length | 720p, 1080p, 4K, 1080p/4K HDR; Flash 720p. 9:16 supported. 3–30 s; Flash 3–20 s **V**. Output 24 fps **D**. Reference video ≥700 px a side, about 24 fps or more **V** |
| 10 | Cost | No reference video, per second: 720p $0.2245, 1080p $0.3361, 4K $0.7851, Flash $0.1344. **With a reference video the node shows a range:** minimum rate × 2 × output seconds, maximum rate × (30 + output seconds), or 20 for Flash. Rate: 720p $0.1344, 1080p $0.2016, 4K $0.4705, Flash $0.0901. HDR adds $0.0672 (1080p) or $0.1115 (4K) per output second **V**. So reference seconds are charged at the same rate as output seconds **A** |
| 11 | Hardware | Cloud |
| 12 | Docs | [User manual](https://kling.ai/document-api/api/usage-guide/kling-4-0), [prompt guide](https://kling.ai/document-api/api/usage-guide/kling-4-0-prompt-guide), [API](https://kling.ai/document-api/api/video/4-0/video-omni) |
| 13 | Fit | **Best documented match.** The fight example is Kling's own **M**. Audio is always generated, with no off switch **V**; the manual says to write "no background music" if none is wanted **D**. Grey mannequins as the reference are untested **A** |

### 5.3 Kling 4.0 Edit Video

| # | Item | Finding |
|---|---|---|
| 1 | Node, model | `Kling4EditVideoNode`; `kling-4.0`, `kling-4.0-flash` **V** |
| 2 | Version | Bundled with 0.49.3 **V** |
| 3 | Inputs | `video_1` to edit, prompt, resolution, audio `native`/`original`, seed. Optional: up to 4 more videos, up to 10 images **V** |
| 4 | References | The clip itself (sent as `base_video`), images, extra videos **V** |
| 5 | Motion transfer documented? | **As editing.** Kling's example prompt asks to "Keep the original video's actions, composition, and camera movements unchanged" **D/M** |
| 6 | Characters | Replacing three people in one clip is a documented example **D/M** |
| 7 | Camera | Kept from the source clip |
| 8 | Start / end frame | None **V** |
| 9 | Size, ratio, length | Same resolutions. Output keeps the input length; 3–30 s, Flash 20 s **V** |
| 10 | Cost | Per second of input video: 720p $0.2688, 1080p $0.4033, 4K $0.9409, Flash $0.1802. Extra reference videos turn it into a range **V** |
| 11 | Hardware | Cloud |
| 12 | Docs | As 5.2 |
| 13 | Fit | **Strong candidate where the hit frame matters.** Style change is documented **D**; turning a mannequin into a dressed 2D character is a large edit and untested **A**. Write "Edit" in the prompt: Kling warns that "Reference" alone may switch to looser generation **D** |

### 5.4 Kling 4.5 Image to Video

| # | Item | Finding |
|---|---|---|
| 1 | Node, model | `Kling45ImageToVideoNode`, `kling-4.5-preview`; finals through `Kling45DraftToFinalNode` **V** |
| 2 | Version | Bundled with 0.49.3; a preview model **V** |
| 3 | Inputs | First frame and/or last frame, prompt, resolution, duration, seed **V** |
| 4 | References | First and last frame only. **No reference images, video, pose or motion** **V/D** |
| 5 | Motion transfer documented? | **No** |
| 6 | Characters | No limit stated. This project's drafts hold two |
| 7 | Camera | Prompt only |
| 8 | Start / end frame | Yes, either or both **V/D** |
| 9 | Size, ratio, length | 480p draft or 1080p; ratio follows the frame; 3–45 s **V** |
| 10 | Cost | 480p $0.09438/s, 1080p $0.35178/s. Draft to final is charged again at the 1080p rate **V** |
| 11 | Hardware | Cloud |
| 12 | Docs | [Image to Video](https://kling.ai/document-api/api/video/4-5-preview/image-to-video) |
| 13 | Fit | **Look is proven here; timing is not controllable.** Earlier tests held the sheet for 19 frames, froze for 0.6 s, and landed a boot before the fist |

Related: `Kling4ImageToVideoNode` takes a first frame, up to 8 middle frames and a last frame, but **spaces the middle frames evenly** **V**. It can pin poses, not uneven anime timing.

### 5.5 Kling Omni (3.0 Omni and O1)

| # | Item | Finding |
|---|---|---|
| 1 | Node, model | `KlingOmniProVideoToVideoNode`, `KlingOmniProEditVideoNode`; `kling-v3-omni`, `kling-video-o1`. Also `KlingOmniProImageToVideoNode` and `KlingOmniProFirstLastFrameNode`, which take no video **V** |
| 2 | Version | Bundled with 0.49.3 **V** |
| 3 | Inputs | Prompt, ratio, duration, one reference video, keep sound. Optional: images, resolution **V** |
| 4 | References | One video, sent as `feature` (reference) or `base` (edit); up to 4 images with it **V/D** |
| 5 | Motion transfer documented? | The API accepts a feature reference video **D**. I found no fight or choreography example for it |
| 6 | Characters | No limit stated |
| 7 | Camera | From the video or the prompt |
| 8 | Start / end frame | Separate node, without video. An end frame cannot be combined with reference images **V** |
| 9 | Size, ratio, length | 720p/1080p; 16:9, 9:16, 1:1; 3–10 s. Video 720–2,160 px **V** |
| 10 | Cost | 720p $0.126/s, 1080p $0.168/s of output. The formula shows no separate charge for the reference **V** |
| 11 | Hardware | Cloud |
| 12 | Docs | [O1 Omni](https://kling.ai/document-api/api/video/o1/video-omni). The 3.0 Omni page was not opened |
| 13 | Fit | **Cheaper fallback to Kling 4.0** at 1080p. Untested **A** |

### 5.6 Seedance 2.6 / 2.5 / 2.0

| # | Item | Finding |
|---|---|---|
| 1 | Node, model | `ByteDance2ReferenceNodeV2`; `dreamina-seedance-2-6-261215`, `-2-5-260628` (also as 480p Draft), `-2-5-flash-261115`, `-2-0-260128`, `-2-0-fast-260128`, `-2-0-mini` **V** |
| 2 | Version | Bundled with 0.49.3. The older `ByteDance2ReferenceNode` is deprecated **V** |
| 3 | Inputs | Model, prompt, resolution, ratio, duration, audio on/off, task type (auto/reference/edit/extend). Optional: images, videos, audio **V** |
| 4 | References | 2.6 and 2.5: 30 images, 10 videos, 10 audio, 30 s of video. Flash: 10/5/5, 30 s. 2.0: 9/3/3, 15 s **V**. No pose, depth or grey-model input documented |
| 5 | Motion transfer documented? | **By example prompts only**: "referring to the motion and camera movement of @Video2" **M** |
| 6 | Characters | No limit stated |
| 7 | Camera | From a reference video or the prompt **M** |
| 8 | Start / end frame | Separate node, `ByteDance2FirstLastFrameNode`, which takes no video **V** |
| 9 | Size, ratio, length | 2.6: 720p–4K. 2.5: 480p–4K. Flash: 480p/720p. 9:16 supported. 4–30 s; 2.0 4–15 s **V**. Output 24 fps **D** |
| 10 | Cost | 2.5/2.6: ⌊tokens per frame × (24 × seconds + 1)⌋ ÷ 1,000 × price. With a video connected the node shows a range, from output seconds only to output + 30 s **V**, so **reference seconds appear to be charged** **A**. 9:16 tokens per frame: 480p 400.3, 720p 900, 1080p 2,025. Price with video: 2.6 $0.009724 (1080p $0.010582), 2.5 $0.009152 (1080p $0.01001), Flash $0.006149 **V** |
| 11 | Hardware | Cloud |
| 12 | Docs | [Seedance 2.5 and 2.6](https://ai.byteplus.com/ark/region:ap-southeast-1/docs/seedance-2-5-and-2-6) |
| 13 | Fit | **Good second vendor.** Audio can be turned off **V**. References with real human faces are refused **D**, so use the drawn sheets, never photos. Anime is not mentioned in the docs |

### 5.7 Wan, cloud nodes

| # | Item | Finding |
|---|---|---|
| 1 | Node, model | `Wan3ReferenceToVideoApi` (`wan3.0-video`, `wan3.0-video-prime`), `Wan3ImageToVideoApi`, `Wan2ReferenceVideoApi` (`wan2.7-r2v`), `Wan2VideoEditApi` (`wan2.7-videoedit`), `HappyWanReferenceToVideoApi`, `HappyWanVideoEditApi` **V** |
| 2 | Version | Bundled with 0.49.3; Alibaba calls Wan 3.0 a preview **V/D** |
| 3 | Inputs | Prompt, resolution, ratio, duration, audio, prompt extension. Optional: images, videos, audio **V**. Turn prompt extension off for control |
| 4 | References | 3.0: up to 10 images and 5 videos, 15 s in total. HappyWan: 50 images, 10 videos, 45 s **V** |
| 5 | Motion transfer documented? | **Yes for 3.0:** "replicate its camera movement or action choreography" **D**. For 2.7 r2v the reference supplies a character's look and voice, not motion |
| 6 | Characters | Several named in examples; no limit stated **D** |
| 7 | Camera | From a reference video or the prompt **D** |
| 8 | Start / end frame | On the image-to-video node only. Alibaba says frames and references **cannot be combined** **D** |
| 9 | Size, ratio, length | 480P/720P/1080P, 9:16 supported; reference plus output ≤30 s **V**. The API default is **30 fps**, against this project's 24 **D** |
| 10 | Cost | 3.0: $0.0715 / $0.143 / $0.286 per second (480/720/1080P); prime $0.0972 / $0.2002 / $0.4004. The node shows a range, from output seconds to output + 15 s (30 s at most) **V**, so reference seconds appear to be charged **A** |
| 11 | Hardware | Cloud |
| 12 | Docs | [Guide](https://www.alibabacloud.com/help/en/model-studio/wan3-video-generation-guide), [API](https://www.alibabacloud.com/help/en/model-studio/wan3-video-generation-api-reference) |
| 13 | Fit | **Reasonable budget option.** Anime is not mentioned in the docs |

### 5.8 Wan, local nodes (installed, cannot run)

| # | Item | Finding |
|---|---|---|
| 1 | Nodes | `WanSCAILToVideo` with `SCAIL2ColoredMask`, `WanAnimateToVideo`, `WanAnimate2ToVideo`, `WanVaceToVideo`, `WanFunControlToVideo`, `Wan22FunControlToVideo`, `WanTrackToVideo`, `WanMoveTrackToVideo`, `WanCameraImageToVideo`, `WanFirstLastFrameToVideo` **V** |
| 2 | Version | Core nodes of 0.49.3; no model weights installed **V** |
| 3 | Inputs | See excerpts, part B |
| 4 | References | SCAIL: pose video, identity masks, reference images. Animate: pose and face video. VACE and Fun Control: a control video. Track nodes: point paths **V** |
| 5 | Motion transfer documented? | **Yes** for SCAIL-2 and Animate **V/D** |
| 6 | Characters | **SCAIL-2 explicitly handles several**; six identity slots **V/D**. `WanAnimate2ToVideo` takes one reference character **V** |
| 7 | Camera | `WanCameraImageToVideo` with preset moves **V** |
| 8 | Start / end frame | `WanFirstLastFrameToVideo` **V** |
| 9 | Size, length | SCAIL-2: 512p and 704p **D**; the node works in 81-frame pieces with 5 frames of overlap **V** |
| 10 | Cost | Free per clip |
| 11 | Hardware | SCAIL-2 is a 14B model and its repository is 82.5 GB **D**. No official VRAM figure found. **Impractical on 8 GB VRAM and 16 GB RAM** **A** |
| 12 | Docs | [SCAIL-2](https://github.com/zai-org/SCAIL-2), [paper](https://arxiv.org/html/2606.10804v2) |
| 13 | Fit | **Best technical match among open models, wrong computer.** It accepts body-mesh renders without extra training **D**, close to a mannequin. The authors say it suits neither close-ups nor slow motion **D** |

### 5.9 ToonCrafter: not installed

| # | Item | Finding |
|---|---|---|
| 1–2 | Node, version | None **V** |
| 3–5 | Inputs, motion | Start frame, end frame, optional sketch guidance. **No pose or motion input documented** **D** |
| 6–8 | Characters, camera, frames | No character limit or camera control stated. Start and end frame are the core input **D** |
| 9 | Size, length | 512×320, up to **16 frames** **D** |
| 10–11 | Cost, hardware | Free; about 24 GB VRAM officially, 10–12 GB in community versions **D** |
| 12 | Docs | [GitHub](https://github.com/ToonCrafter/ToonCrafter) |
| 13 | Fit | Made for cartoon in-betweens, but too small, short and landscape for this film |

### 5.10 AniSora: not installed

| # | Item | Finding |
|---|---|---|
| 1–2 | Node, version | None **V** |
| 3–5 | Inputs, motion | V3 lists "Pose, depth, line art, and audio guidance" **M**. The published V3 folder has no script for it, so whether that part is released is **unconfirmed** |
| 6–8 | Characters, camera, frames | Two people only in a demo prompt; first/last-frame guidance is described **D/M** |
| 9 | Size, length | The V3 README's commands use 1280×720 and 81 frames, about 5 s at 16 fps. Its main page also quotes 360p **D** |
| 10–11 | Cost, hardware | Free; a 12 GB VRAM version of V3.1 exists **D**, above this card's 8 GB |
| 12 | Docs | [GitHub](https://github.com/bilibili/Index-anisora) |
| 13 | Fit | **The only one built for anime.** Worth another look if a 24 GB card or rented GPU becomes available |

### 5.11 LTX Layout to Render

| # | Item | Finding |
|---|---|---|
| 1 | Node, model | `LtxApiVideoLayoutToRender`; route `ltx/ltx-video-layout-to-render` **V** |
| 2 | Version | Bundled with 0.49.3; LTX-2.5 family **V/D** |
| 3 | Inputs | Layout video, `look` image, prompt, 0–3 extra pinned keyframes, seed **V** |
| 4 | References | The layout clip, one look image and pinned rendered frames **V** |
| 5 | Motion transfer documented? | **Yes for camera and object placement; not stated for people** **D**. LTX adds that the result "remains generative" |
| 6 | Characters | Not mentioned |
| 7 | Camera | Follows the layout **V/D** |
| 8 | Start / end frame | `look` becomes the first frame; a keyframe can be pinned at any frame, including the last **V** |
| 9 | Size, length | Keeps the input: 20–60 fps, up to 385 frames (16 s at 24 fps), long side ≤1,920, short side ≥512 **V**. **Conflict:** LTX's own docs for the open version trim the clip to 8k+1 frames (72 becomes 65) and drop the source audio **D**. If the cloud version does the same, use 145 frames, not 144 **A** |
| 10 | Cost | About $0.2145–0.429 per second **V** |
| 11 | Hardware | Cloud. The 22B open version is impractical on 8 GB **A** |
| 12 | Docs | [LTX](https://docs.ltx.io/open-source-model/vfx-post-production/layout-to-render), [model card](https://huggingface.co/Lightricks/LTX-2.5-22b-IC-LoRA-Layout-To-Render) |
| 13 | Fit | **The most direct route from animatic to picture, with the biggest unknown.** Official examples are photoreal **D**. The two costumes come from the look image, so a pinned frame at each big pose change should help **A** |

### 5.12 Other installed video models with motion input

| Node (model) | Takes | People | Limits | Price per second | Note |
|---|---|---|---|---|---|
| `ViggleRemakeNode` | Clip + one image per person | Planner and agent up to 10; normal 1 **V** | 5–16 s; agent 60 s | planner $0.0715, normal $0.0143, agent $0.143 | About 736p, 24 fps. Viggle's own site says 5 images for planner, Comfy says 10. [Docs](https://docs.comfy.org/tutorials/partner-nodes/viggle/viggle-remake) |
| `HiggsfieldMotionTransferNode` (`genjutsu-v1.0`) | Clip + 1–8 images of people, places or styles | Not stated | ≥4 s; first 30 s used | 480p $0.4547, 720p $0.9738, 1080p $2.3338 | Offers a "hand-painted cel animation" style **M**. Too expensive to iterate. [Docs](https://higgsfield.ai/blog/higgsfield-genjutsu) |
| `RecastProNode` | Clip + 1–10 photos | One or two **V/D** | 5–45 s | 480p $0.1716, 720p $0.3432, 1080p $0.6864 | Aimed at photos of people or animals. [Docs](https://docs.comfy.org/built-in-nodes/RecastProNode) |
| `MinimaxHailuo03MaxRecastNode` | Clip + 1–4 photos | 1–4, left to right **V/D** | 5–30 s | 768P $0.429, 1080P $0.6435 | Left-to-right mapping is risky when fighters cross **A**. [Docs](https://docs.comfy.org/built-in-nodes/MinimaxHailuo03MaxRecastNode) |
| `MinimaxHailuo03ReferenceNode` | ≤3 motion clips, ≤9 images | Not stated | clips 2–15 s | H3: 768P $0.1287, 2K $0.1859, input charged | |
| `Flux31ReferenceToVideoNode` | Up to 8 references | Not stated | 5–20 s | 720p $0.1394 now, **$0.1859 from 6 Jan 2027** | "a clip lends its motion or is edited in place" **V** |
| `PixverseV7ReferenceToVideoNode` | Clips for motion or camera | Not stated | 3–60 s | 720p $0.1017, input charged | |
| `RunwayAleph2VideoToVideoNode`, `LumaRay32VideoEditNode`, `GrokVideoEditNode`, `FluxVideoEditNode`, `BeebleSwitchXVideoEdit` | Clip to edit | Not stated | 0.7–30 s, by node | See node | Editors, not motion transfer |

**Local option that works today:** the installed SDXL checkpoints with the Union ControlNet can make pose-guided **still** keyframes from mannequin frames, free. They could feed the LTX `look` and keyframes, or Kling 4.0 middle frames. The weights are present **V**; quality on these fighters was not tested **A**.

## 6. Free local mannequin animatic

**Yes, and it is already built.** `tools/mannequin/` and `tools/animatic.py` render it in the installed browser with a bundled three.js, at no cost.

| Requirement | Status |
|---|---|
| Controlled timing | **Yes.** Every phase of every move has a frame count at 24 fps |
| Controlled spacing | **Yes.** Smooth curves between poses, with extra poses wherever a hit needs to snap. Anime "on twos" would mean holding each frame twice at export; not built |
| Two fighters at once | **Yes.** Each phase holds a pose for both, on one shared clock. Santa is larger, with his own proportions |
| Camera | **Yes.** Keyed position, height, lens and roll |
| Size | 720×1280 at 24 fps, which meets the size limits of all eight ranked options |

**What exists now** (`productions/santa_fight/adaptation/review/`). The takes are folders of 720×1280 JPEG frames, not video files; each needs a quick local encode, not done here:

| Source | Length | Usable as a motion reference? |
|---|---|---|
| `fight_takes/A` (moves M1–M6) | 144 frames, 6.0 s | **Yes.** Two fighters, fixed camera, no cuts, no labels. Has snow and short coloured motion streaks |
| `fight_takes/F2` (final exchange) | 205 frames, 8.5 s | Mostly. Fighters are small in frame, and a white flash covers the last hit |
| `fight_takes/F1` | 94 frames, 3.9 s | Kling 4.0 yes; too short for Viggle and Recast |
| `fight_takes/B` | 81 frames, 3.4 s | As F1 |
| `fight_takes/X1` | 46 frames, 1.9 s | No, under the 3 s minimum |
| `fight_full_body.mp4`, `final_battle_full_body.mp4` | 40–44 s | No. Burned-in labels, and a repeat at 40% speed |
| `ninth/clean.mp4` | 106.5 s | No. Cuts between mannequins, finished art and manga panels |

**What would still be needed, not implemented:** a reference export with streaks, snow, debris and flashes switched off, one continuous take per clip, 5–10 s long, and optionally a version on twos. This is a small addition to the existing tool. `animatic.py fight` deletes and rebuilds `fight_takes`, so any export should write to a new folder.

**Not needed:** Blender, or the SAM3D pose nodes, whose weights are missing.

## 7. Risks

- **Smooth 3D motion.** A model may copy the mannequin's even glide, the opposite of the snappy 1990s look. **A**
- **Look leaking.** Bald blue and pink bodies may show through. The prompt should say the video supplies movement only. **A**
- **Contact.** No vendor page I read promises correct hits, grips or overlaps between two bodies.
- **Reference seconds appear to cost money** on Kling 4.0, Seedance, Wan, HappyWan and Pixverse. Trim references to the shot.
- **Content filters** may refuse combat. Not checked.
- **Spend gate.** Running these nodes from the ComfyUI window bypasses the project's spending limits.

## 8. Not verified

- Output quality, real charges, queue times and moderation: these need a paid run.
- Not opened: the Kling 3.0 Omni page, Kling's billing page, Alibaba's price page and the LTX licence. The second half of the Wan 3.0 guide was read only as a summary.
- For the section 5.12 nodes without a documentation link, only the installed node text was checked.
