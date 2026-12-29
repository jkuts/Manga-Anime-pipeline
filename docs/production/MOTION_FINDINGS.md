# Motion guidance: findings

2026-12-23. Short version of `MOTION_MODEL_CAPABILITY_AUDIT.md`, which holds the evidence, limits and sources. Node code and inputs are in `MOTION_NODE_EXCERPTS.md`.

ComfyUI already has nodes that can guide a two-fighter shot from a motion clip, but every one that runs on this PC is a paid cloud node. Nothing was generated, installed, updated or paid for, and no production asset changed.

## Findings

- **Best option: Kling 4.0 Reference to Video.** [Kling's prompt guide](https://kling.ai/document-api/api/usage-guide/kling-4-0-prompt-guide) shows it copying "fighting moves and attack timing" from a video onto two character images.
- **Kling Motion Control (2.6 and v3): solo moves only.** [Kling says](https://kling.ai/document-api/api/video/motion-control/2-6) that with two or more people in the clip, it follows whoever fills most of the frame.
- **Kling 4.5, the current model,** takes no motion, pose or video input.
- **Wan and other local video nodes** are installed but cannot run: there are no video weights, and the 8 GB card is too small. ToonCrafter and AniSora are not installed.
- **The free mannequin animatic already exists,** with frame-level timing and both fighters moving at once. The take `fight_takes/A` is a clean 6-second exchange, stored as 144 image frames that still need encoding to video.

## Ranking for two-fighter anime combat

| Rank | Option | Price for a 6 s shot | Main doubt |
|---|---|---|---|
| 1 | Kling 4.0 Reference (Flash 720p) | $1.08–2.34 | Timing may be loose |
| 2 | Kling 4.0 Edit (Flash 720p) | $1.08 | Must repaint both bodies |
| 3 | [LTX Layout to Render](https://docs.ltx.io/open-source-model/vfx-post-production/layout-to-render) | $1.29–2.57 | Docs never mention people or anime |
| 4 | [Seedance 2.5 Flash](https://ai.byteplus.com/ark/region:ap-southeast-1/docs/seedance-2-5-and-2-6) (480p) | $0.36–2.13 | No documented fight use |
| 5 | [Viggle Remake](https://docs.comfy.org/tutorials/partner-nodes/viggle/viggle-remake) (planner mode) | $0.43 | Made for swapping real people |

The order is a judgement, not a test result. Prices are ComfyUI's own estimates; the ranges appear to depend on the length of the reference clip. The audit ranks three more options.

## Before using any of this

- **No proof yet.** No evidence was found that any model turns a mannequin fight into flat hand-drawn anime. A first test of ranks 1, 2, 3 and 5 on the same take would cost about $3.88–6.43, plus one finished still for LTX. It is not authorized.
- **Plan change.** Master plan 1.3 keeps mannequin boards as a check and does not send them to a model. The director would need to approve this.
- **Engine work.** The production engine cannot run these nodes yet. Running them from the ComfyUI window bypasses the project's spending limits.

## Not checked

Output quality, real charges and content filters on combat need a paid run. Some vendor pages were not read; the audit lists them.
