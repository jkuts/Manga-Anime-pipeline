# Anime Fight Animation: Reference List for Instructing an AI

Compiled 23 December 2026. Intended for system prompts, RAG and video-generation prompting.

**Link status**

- **[opened]**: the page, PDF or video was loaded and its title and content checked while compiling this list.
- **[index only]**: the entry and abstract appeared in search results, but the site showed a bot or access check, so the page itself was not opened. Click through before relying on it.

For long pages and videos, summaries cover the portion read, not always the full work.

---

## 1. AI-Specific Anime Fight Scene & Video Generation Guides

### Official model documentation

**Dreamina Seedance 2.0 Series Prompt Guide** (BytePlus / ByteDance) [opened]
https://docs.byteplus.com/docs/en/modelark/seedance-2-0-prompt-guide.md
- Define each fighter by 2–3 stable features and one fixed label bound to its image. Use about 4–5 assets in total, "Shot 1 / Shot 2 / Shot 3" ordering, and one camera move per shot. Name the body part, range, speed and force of each action. Use a reference video for effects and complex motion. Advises against exact second-by-second timing and multi-view character sheets.

**Kling AI Prompt Guide: The Secret to Cinematic Video Prompts** (Kling AI, 2026) [opened]
https://kling.ai/blog/kling-ai-prompt-guide
- Structure: subject, action, scene, camera, lighting and mood. Describe only visible motion, name the framing and camera move in plain language, and use multi-shot mode with element references for consistency across angles.

**Video Generation Prompt Guide (Wan models)** (Alibaba Cloud Model Studio, 2026) [opened]
https://help.aliyun.com/en/model-studio/text-to-video-prompt
- Gives separate formulas for basic, advanced, image-to-video, multi-shot and reference-to-video prompts, with timestamps per shot and "Image n / Video n" identifiers. Explicitly suggests using its formulas as a system message for an LLM that writes prompts.

**Camera Terms, Prompts, & Examples** (Runway) [opened]
https://help.runwayml.com/hc/en-us/articles/46749315925395-Camera-Terms-Prompts-Examples
- Lookup table of shot sizes, angles, composition, camera moves and focus techniques, each paired with a prompt and its output. Good as a controlled camera vocabulary in RAG.

### Fight-specific practitioner workflows

These are vendor or creator posts, not independent tests. Treat their claims as heuristics.

**How to Do Fighting Scenes in Seedance 2.0: Action Choreography, Camera Motion, and Anime Battles** (seeddance2.app, third-party site) [opened]
https://seeddance2.app/blog/seedance-2-fight-scene-guide
- Plan one action beat per clip. Split an exchange into attack, impact reaction and response, then build the fight in editing. A single fighter attacking an implied opponent is more reliable than two-body contact. State the impact moment explicitly.

**From Prompt to Anime: How Half-Second Choreography Transforms AI Fight Animation** (CURSED PHYSIQUE, Higgsfield blog, 2026) [opened]
https://higgsfield.ai/@cursed_physique/blogs/from-prompt-to-anime-how-half-second-choreography-transforms-ai-fight-animation
- Write the fight as connected 0.5-second beats (attack, redirect, counter, evade). Give each fighter a distinct style, keep left/right limbs and environmental damage consistent, and reserve wide shots for positioning and close-ups for decisive moments.

### Research papers

**ANIMACT: What Breaks When Characters Meet? A Capability Taxonomy for Multi-Reference Animated Video Generation** (Bhardwaj et al., 2026) [opened]
https://arxiv.org/abs/2612.13992
- Human evaluation of 1,902 clips from six systems. About 40% of scripted character-to-character interactions never happen, longer prompts correlate with more omitted actions, and appearance consistency falls from 0.983 with one reference to 0.858 with four. Tested in a stylized 3D CGI look, not 2D anime, and fights are not scored separately.

**MagicFight: Personalized Martial Arts Combat Video Generation** (Huang et al., ACM MM 2024; arXiv 2026) [opened]
https://arxiv.org/abs/2601.02107
- Treats two-person combat as its own generation task. Names the core failure modes (identity confusion, anomalous limbs, mismatched actions) and builds a Unity-rendered martial arts dataset to address them.

**Motion In-Betweening for Densely Interacting Characters** (Zhang et al., 2025) [opened]
https://arxiv.org/abs/2510.00314
- Generates two-character motion between fixed key poses, demonstrated on boxing and dancing. Supports a keyframe-first approach in which both fighters reach their key poses in sync and respond to each other.

**AniSora: Exploring the Frontiers of Animation Video Generation in the Sora Era** (Jiang et al., Bilibili, IJCAI 2025) [opened]
Paper: https://arxiv.org/abs/2412.10255
Code and weights: https://github.com/bilibili/Index-anisora
- Open anime video model trained on over 10M clips, with masking for image-to-video, frame interpolation and localized guidance, plus a 948-clip benchmark. For V3.1 weights the repo recommends a motion score of 2.0–4.0.

**AnimationBench: Are Video Models Good at Character-Centric Animation?** (Wu et al., 2026) [opened]
https://arxiv.org/abs/2604.15299
- Turns the Twelve Principles of Animation and character/IP preservation into measurable criteria, alongside motion rationality and camera consistency. Useful as the basis for an automated critique rubric.

**AnimeShooter: A Multi-Shot Animation Dataset for Reference-Guided Video Generation** (Qiu et al., 2025) [opened]
https://arxiv.org/abs/2506.03126
- Provides a two-level annotation scheme: story level (storyline, key scenes, character profiles with reference images) and shot level (scene, characters, narrative and visual captions). A good template for structuring fight-scene data.

**DrawVideo: Grounded and Faithful Multi-Shot Video Generation from Storyboard Keyframe Sketches** (Xu et al., 2026) [opened]
https://arxiv.org/abs/2605.23508
- Specifies each shot with a sketch, an appearance prompt and a motion prompt, expands the motion into ordered keyframes, then generates clips between them. Close to the storyboard-to-genga workflow.

---

## 2. Traditional Japanese Animation (Sakuga) Pipeline Documentation

**アニメーター・演出を中心としたアニメ制作のワークフローと職種** (*Anime Production Workflow and Roles, Centered on Animators and Directors*; Daisuke Okeda, JAniCA, published by Japan's Ministry of Health, Labour and Welfare, 2023, Japanese) [opened]
https://www.mhlw.go.jp/content/11901000/001152417.pdf
- Best single authority for the pipeline: script and design, storyboard (ekonte), layout, first and second genga, douga, paint, compositing. Defines each role and checking stage. A 23-minute TV episode runs about 200–400 cuts and 3,000–10,000+ douga drawings.

**Anime(tion) Timesheets and Camerawork, Part 1** (Dong Chang, animator working in Japan; English video) [opened]
https://www.youtube.com/watch?v=cob2P5UJ5B4
- How to fill in a timesheet: one row per frame, 24-frame second blocks, circled key numbers, marked in-betweens, X for an empty cel. Covers notation for pans, follow pans, slides and track-up/back. The description links blank layout and timesheet templates.

**RR作画マニュアル② LO〜原画編1 各記載方法について** (*REVOROOT Animation Manual 2: Layout to Genga, Notation*; Studio REVOROOT, Japanese) [opened]
https://tips.clip-studio.com/ja-jp/articles/6835
- An actual studio handbook for digital key animation. Covers cel and folder naming, layout versus genga numbering, slides and camera frames, timesheet entries, screen shake (画面動) and flicker instructions.

**東映アニメーション デジタルタイムシートの使い方 #1** (*Using the Toei Animation Digital Timesheet*; Clip Studio Official, Japanese) [opened]
https://tips.clip-studio.com/ja-jp/articles/1371
- Documents the fields of a standard digital timesheet: Action (genga numbers), Cell (douga numbers), CAM, Direction and Sound. A practical schema for structured timing data.

**Fundamentals of Digital Animation Work (Japanese Animation Style) #6: Creating a Timeline** (Clip Studio Official, based on Nippon Animation's methods; machine-translated English) [opened]
https://tips.clip-studio.com/en-us/articles/1370
- Shows how a paper timesheet maps to a software timeline: held drawings, empty cels, and batch assignment on 2s or 3s.

**Key Animator Training Program ⑤: Layout and Storyboard Check** (Animator Dormitory Channel, Japanese audio) [opened]
https://www.youtube.com/watch?v=3FFFxz4PClA
- A working episode director corrects a trainee's layout. Covers *nakanashi* (no in-betweens, for sharp stops and fast moves), when to hand motion to douga for even spacing, and how reference in-betweens should be drawn.

**The Pre-Production of Anime #3: Design Work** (Megax / Sakuga Blog, 2017) [opened]
https://blog.sakugabooru.com/2017/07/21/the-pre-production-of-anime-3-design-work/
- Explains settei: designs must be redrawn for animators so they hold up from any camera angle and in motion, with economical detail and clear guidance for different situations.

**Sakuga Blog Glossary** (Sakuga Blog) [opened]
All terms: https://blog.sakugabooru.com/glossary/
Storyboard entry: https://blog.sakugabooru.com/glossary/storyboard/
- Short definitions of ekonte, layout, second key animation, impact frames, color design and staff roles. Already chunked for RAG.

**Animation Fundamentals: A Short History of Layout** (Matteo Watzky, Full Frontal, 2020) [opened]
https://fullfrontal.moe/animation-fundamentals-a-short-history-of-layout/
- Traces layout from Toei's storyboard-centered practice to the standardized layout system of the 1970s. Explains layout as the step where movement is planned before animation begins.

**The Layout Crisis: The Collapse of Anime's Traditional Immersion, and the Attempts to Build It Anew** (kViN, Sakuga Blog, 2022) [opened]
https://blog.sakugabooru.com/2022/08/05/the-layout-crisis-the-collapse-of-animes-traditional-immersion-and-the-attemps-to-build-it-anew/
- Argues that flashy movement has improved while spatial composition has weakened. A useful counterweight to effects-heavy prompting: establish believable space first.

**Your Ultimate Guide to Anime Ending Credits: Part I** (Kevin Cirugeda, Anime News Network, 2016) [opened]
https://www.animenewsnetwork.com/feature/2016-03-16/your-ultimate-guide-to-anime-ending-credits-part-i/.99852
- Maps Japanese credits to responsibilities, including the action animation director and effects animation director. Helpful for defining agent roles in a multi-step AI pipeline.

**Japanese Animation Template** (Krita Manual) [opened]
https://docs.krita.org/en/user_manual/japanese_animation_template.html
- Free template with layers for layout, key drafts, keys, in-betweens and timesheet. Documents the red (highlight), blue (shadow) and green (darker shadow) line conventions.

---

## 3. Industry-Standard Combat Choreography & Fight Animation Guides

### Timing, spacing and hit-stop

**Powerful and Effective Animation for 2D/3D Games** (Mariel Cartwright, Lab Zero Games, GDC China 2014 slides) [opened]
https://media.gdcvault.com/gdcchina14/presentations/833784_MarielCartwright_PowerfulAndEffective_EN.pdf
- Core structure: anticipation, smear, main key, return to idle. Even one frame of anticipation or overshoot adds power. Emphasize keys over in-betweens, hold frames unevenly, and fill gaps with smears or follow-through. Trims one punch from 45 to about 29 frames.

**Animation Bootcamp: Fluid and Powerful Animation within Frame Restrictions** (Mariel Cartwright, GDC 2014) [opened]
https://www.gdcvault.com/play/1020017/Animation-Bootcamp-Fluid-and-Powerful
- Companion talk on delivering a readable punch in only six frames, using examples from Skullgirls, Darkstalkers and Street Fighter III: 3rd Strike.

**Eight Hit Stop Techniques [Design Specifics]** (Masahiro Sakurai) [opened]
https://www.youtube.com/watch?v=tycbMSjDDLg
- Hit-stop rules from Smash Bros. Ultimate: shake the victim more than the attacker; shake sideways only on the ground and in all directions in the air; decay the shake over time; scale duration with attack strength; blend the victim into the damage pose over about 4 frames; let the blade creep forward slightly during the stop.

**Stop for Big Moments! [Design Specifics]** (Masahiro Sakurai) [opened]
https://www.youtube.com/watch?v=OdVkEOzdCPw
- Extends hit-stop to finishing blows, boss defeats and the player's own defeat. Pairs the freeze with flash, shake and brief slow motion, then returns to normal speed for more impact.

**GuiltyGearXrd's Art Style: The X Factor Between 2D and 3D** (Junya C. Motomura, Arc System Works, GDC 2015) [opened]
Slides: https://www.ggxrd.com/Motomura_Junya_GuiltyGearXrd.pdf
Talk: https://www.youtube.com/watch?v=yhGjCzxJV3E
- Makes 3D read as anime by switching off interpolation and posing every frame by hand. Distorts the mesh and scales limbs for perspective, controls light per character, and avoids physics simulation.

### Frame data

**Frame Data Patterns that ALL Game Designers Should Know** (Celia Wagar, CritPoints, 2023) [opened]
https://critpoints.net/2023/02/20/frame-data-patterns-that-game-designers-should-know/
- Defines startup, active, recovery, hitstun, blockstun and frame advantage. Useful logic for deciding who can act next in a believable exchange.

**The Fighting Game Glossary: Hitstop** (Infil) [opened]
https://glossary.infil.net/?t=Hitstop
- Concise definition: a brief pause on contact that sits outside startup, active and recovery. More hit-stop frames make a strike feel heavier. The full glossary covers most other combat terms.

### Choreography and staging

**How To Direct A Fight Scene | Part 1** (Howard Wimshurst) [opened]
https://www.youtube.com/watch?v=uHvc-ETRR0o
- Compares camera setups. Side-on gives the clearest silhouettes; one fighter near and one far adds involvement and intensity; a Dutch tilt shows who has the upper hand.

**How To Animate A Fight Scene** (Howard Wimshurst) [opened]
https://www.youtube.com/watch?v=xgK05-L3tGk
- One fighter against many with a rotating camera. Set the ground plane and hero angles first, animate opponents one at a time, and let each move's momentum feed the next.

### Biomechanics (open access)

**A Systematic Review of Dynamic Forces and Kinematic Indicators of Front and Roundhouse Kicks across Varied Conditions and Participant Experience** (Vagner et al., *Sports*, 2023) [opened]
https://www.mdpi.com/2075-4663/11/8/141
- Front kicks hit harder (47–120% more impact force); roundhouse kicks move faster (foot velocity 44–48% higher in trained groups). Animation takeaway: play front kicks as heavy pushes and roundhouses as fast whips.

**Taekwondo Kicks at the Center of Biomechanical Research: Systematic Review** (Yılmaz & Ateş, *Kinesiology*, 2025) [opened]
https://ojs.srce.hr/kinesiology/article/view/37198
- Reviews 86 studies. Roundhouse (dollyo) has the most rotation, side kick (yeop) uses body mass, and front kick (ap) transfers energy from hip to foot in sequence.

**Impact Force and Velocities for Kicking Strikes in Combat Sports: A Literature Review** (Corcoran et al., *Sports*, 2024) [index only]
https://pmc.ncbi.nlm.nih.gov/articles/PMC10974023
- Reviews kick velocities, impact forces, what determines them, injury potential, and the limits of the measuring devices.

### Academic theses

**Elements of Realism for Animated Fight Sequences** (Collin Ladd, MFA thesis, SCAD) [index only]
https://scad.lunaimaging.com/luna/servlet/detail/SCAD~3~3~3882~6043:Elements-of-Realism-for-Animated-Fi
- Separates photographic realism from timing realism in live fight reference, so each can be adjusted independently to make action feel visceral or comedic.

**Lutas em cinema de animação** (*Fights in Animated Film*; Ana Sofia Araújo Alves, Master's thesis, Universidade Católica Portuguesa, 2011, Portuguese) [index only]
https://ciencia.ucp.pt/en/studentTheses/lutas-em-cinema-de-anima%C3%A7%C3%A3o/
- Studies narrative structure, rhythm and technique in five fights, including Naruto vs. Sasuke, Final Fantasy VII: Advent Children and Kung Fu Panda, then applies the findings in a short film.

**Animation of a High-Definition 2D Fighting Game Character** (Tuula Rantala, thesis, Kajaani University of Applied Sciences) [index only]
https://core.ac.uk/download/38089441.pdf
- Applies timing and spacing principles to fighting-game animation and compares 2D workflows. Finds that 3D assistance cannot replace sound 2D fundamentals.

---

## 4. Frame-by-Frame Study Archives & Video Breakdowns

### Archives

**Sakugabooru, "fighting" tag** [opened]
https://www.sakugabooru.com/post?tags=fighting
- About 44,000 tagged clips. Combine tags such as `smears`, `impact_frames`, `debris`, `background_animation` and animator names. The tag set itself is a ready-made labeling vocabulary. Clips belong to their rights holders.

### Written breakdowns

**Animation Study: Yasunori Miyazawa, When the Body Moves First** (yohan, Sakuga Blog, 2026) [opened]
https://blog.sakugabooru.com/2026/12/20/animation-study-yasunori-miyazawa-when-the-body-moves-first/
- Treats timing (how often drawings change) and spacing (distance between poses) as independent controls. Abruptness comes from breaking an expected motion, not from speed alone.

**Animation Study: Mitsuo Iso, How the World Comes Into View** (yohan, Sakuga Blog, 2026) [opened]
https://blog.sakugabooru.com/2026/12/01/animation-study-mitsuo-iso-how-the-world-comes-into-view/
- Weight comes from the order of change: torso turns first, arms follow late. Debris reads as a powerful force when grouped into one silhouette that swells and then breaks apart.

**An Introduction to Framerate Modulation** (Wave Motion Cannon, 2016) [opened]
https://wavemotioncannon.com/2016/12/31/an-introduction-to-framerate-modulation/
- Explains 1s, 2s and 3s at 24 fps with examples. Holding a drawing longer at contact strengthens a hit, and evenly spaced motion on 1s can look weightless.

**Animation and Subjectivity: Towards a Theory of Framerate Modulation** (Matteo Watzky, Animétudes, 2020) [opened]
https://animetudes.com/2020/05/17/animation-and-subjectivity-towards-a-theory-of-framerate-modulation/
- Distinguishes timing (which positions, how many drawings) from modulation (changing the drawing rate), and explains why time in animation is constructed, not recorded.

**A Subtle Art with Visceral Power** (Animation Obsessive, 2023) [opened]
https://animationobsessive.substack.com/p/a-subtle-art-with-visceral-power
- History of mixed frame rates, from Disney shorts to Yasuo Otsuka: 1s to stress a thrown axe's speed, 3s to stress a giant's scale.

**The Kanada Style Now** (Matteo Watzky, Animétudes, 2021) [opened]
https://animetudes.com/2021/07/09/the-kanada-style-now/
- Compares snappy, angular Kanada-school timing with the more fluid approach of Yutaka Nakamura and Shingo Yamashita, and shows how effects and choreography merged into one action style.

**Current Trends in Action Animation: Hiroto Nagata and Ryûki Hashimoto** (Matteo Watzky, Animétudes, 2021) [opened]
https://animetudes.com/2021/08/07/current-trends-in-action-animation-hiroto-nagata-and-ryuki-hashimoto/
- Frames modern action around fluidity, simplification/deformation and overload. Shows that motion held on 3s can still vary its rhythm through spacing.

**Sakuga Expresso: My Hero Academia** (Matteo Watzky, Full Frontal, 2020) [opened]
https://fullfrontal.moe/sakuga-expresso-5-my-hero-academia/
- Single-cut study of Yutaka Nakamura: mostly 1s and 2s, a near-still figure against a rushing background to convey speed, and a switch between heavy smears and fine detail.

**Animation Platforms: Yoshiyama Yū, *Tropical Rouge! Pretty Cure*, and Sakuga as New Media** (Tai, 2024, academic article) [opened]
https://gwern.net/doc/anime/2024-tai.pdf
- Examines how impact frames and effects are designed to be paused and studied, and how Sakugabooru shaped that practice.

**Analysing the Sakuga Technique in the Animation of Mob Psycho 100 (2016)** (Hazmi & Abd Rahman, *International Journal of Art and Design*, 2024) [opened]
https://ir.uitm.edu.my/id/eprint/97425/
- Academic study of what makes the series' action scenes effective, using Thomas Lamarre's animetism as its framework.

### Video breakdowns

**The Undisputed Master of Fight Scenes and Action Animation (Analysis): Yutaka Nakamura** (Howard Wimshurst) [opened]
https://www.youtube.com/watch?v=2nAga9s8aRg
- Three reusable rules: contrast of speed (slow figure, rushing ground), contrast of scale (tiny figure, enormous force), and "proximity tension" (skimming very close to a surface).

**The Genius Behind Naruto's Fight Scene Animations: Norio Matsumoto** (Howard Wimshurst) [opened]
https://www.youtube.com/watch?v=i6Z9m_0-DVo
- Pose-by-pose study: body leads and hand trails, wide stance drives power from the ground, the punch pose is pushed past contact, and each fight carries a small story of shifting advantage.

**Yutaka Nakamura and Studio Bones | Animator Spotlight** (The Canipa Effect) [opened]
https://www.youtube.com/watch?v=-dLg25vU7ME
- Career overview with clips, covering Jeet Kune Do-based choreography in Cowboy Bebop, low-angle framing, and the origin of his cube-shaped debris.

**The Animation of Guilty Gear Xrd & Dragon Ball FighterZ** (Dan Floyd, New Frame Plus) [opened]
https://www.youtube.com/watch?v=kZsboyfs-L4
- Clear explanation of limited animation in 3D: stepped keys with no interpolation, chosen hold lengths, partial-body holds with moving hair or cloth, and deliberate imperfection.

---

## Using These Together

### Where the sources disagree

| Question | One view | The other | Suggested default |
|---|---|---|---|
| Timestamps in prompts | BytePlus says exact seconds are unreliable on Seedance 2.0 | Alibaba recommends them for Wan; the Higgsfield creator uses 0.5 s beats on Kling | Set per model: ordered shots on Seedance, timestamps on Wan, test on Kling |
| Multi-angle character sheets | BytePlus says they cause identity drift; use a headshot plus a full-body image | The Higgsfield creator relies on them | Follow the documentation for your model |
| Prompt detail | Alibaba says more detail improves quality | ANIMACT links longer prompts to more dropped actions | Be precise, but keep each clip to a few actions |

### Rules to seed a system prompt

These are a synthesis of the sources above, not quotations.

1. Establish the space and both fighters' positions before the first strike.
2. Give each clip one main beat: anticipation, strike, impact or reaction.
3. Name the attacker, the limb, the target, the direction and the visible result.
4. Lead with hips and torso; let arms, hair and cloth arrive late.
5. Vary the drawing rate: 1s for speed, 2s as a baseline, 3s or holds for weight and key poses.
6. At contact: extreme pose, brief hold, optional impact frame, then a fast release.
7. Show speed and power through contrast, not constant motion or camera shake.
8. Use one motivated camera move per shot, and keep silhouettes readable.
9. Carry momentum and damage into the next shot.
10. Check every output for missing contact, swapped identities and extra limbs.

**Converting frame data:** most fighting games run at 60 fps. Multiply by 0.4 for 24 fps, so 10 game frames is 4 film frames. Treat the result as a starting point.

### Practical notes

- **RAG:** store one rule per chunk with tags such as `timing`, `impact`, `camera`, `pipeline` and `model-specific`. Date the model guides, which go stale quickly.
- **Video models:** most hosted models output continuous frames, so "animate on 3s" is a style request, not a guarantee. For exact timing, hold or drop frames in editing.
- **Rights:** public access is not a training license. Check terms before fine-tuning on clips, books or articles; linking and summarizing is the lower-risk route.

### Checked and left out

- **Capcom "SF Seminar" frame-data columns:** an excellent official source, but the site returned a 503 maintenance page.
- **Dustloop "GGST/Attack Attributes":** the page returned a 404.
- **Sakuga-42M dataset paper (arXiv 2405.07425):** withdrawn; arXiv removed it over a licensing issue.
- **Punch biomechanics:** no review was solid enough to include, so the biomechanics entries cover kicks only.
