# Environment bible (from the manga)

> Annex to `MASTER_PRODUCTION_PLAN.md`, which wins if the two disagree. Shot numbers are 01–46. The version before 23 December 2026 is in `archive/2026-12-23_pre-master/`.

Source authority: the manga pages (see `MANGA_PANEL_ANALYSIS.md`). The earlier anime rooftop and street designs are
**superseded** (kept on disk, status `superseded`). Nothing below adds architecture that the manga contradicts. Where the
manga does not show something, it is marked *derived*.

## Locations

| ID | Location | Manga panels | Status |
|---|---|---|---|
| LOC-A | Rooftop seating corner | P01_01, P01_03, P01_05, P02_01–P02_05, P10_01–P10_09 | canon |
| LOC-B | Open rooftop (fight floor) | P02_06, P03_02, P03_04, P04_01, P04_04, P05_02, P06_01, P06_13, P07_03 | canon |
| LOC-C | Rooftop edge / neighbouring facade | P08_01, P08_02 | canon |
| LOC-D | Street below | P08_03–P08_10, P09_01–P09_08 | canon; C-01 decided, ENV-08 and ENV-09 approved |

## Recurring features (continuity specification)

**LOC-A seating corner**
- Snow-covered wooden deck of planks, slightly raised.
- Weathered wooden crates used as seats; two side by side in P10.
- A timber post at screen-left with a hanging glass lantern (warm light), and a wooden pergola beam above it.
- Strings of warm round bulbs along a low wooden rail and the beam.
- A wooden wall with a window behind the deck (P01_01, left).
- The brass kettle sits on the deck at the hero's left (P01_01, P10_01, P10_09).
- View: the rail looks out over lit high-rises to the forested Namsan hill with N Seoul Tower, which sits centre-right in P01_01 and centred in P10_09.

**LOC-B open roof**
- Wide, flat, snow-covered concrete roof.
- At the far edge, facing the tower: a low concrete upstand with a simple metal railing.
- Low concrete blocks and vent pipes at screen-left (P07_03).
- N Seoul Tower is centred behind the fighters in almost every combat wide shot (P02_06, P03_02, P04_01, P05_02, P06_01, P07_03).
- **Axis:** the hero stays screen-left and Santa screen-right, with the tower between or behind them.

**LOC-C edge / facade**
- A multi-storey building with large lit windows (P08_02).
- The concrete parapet wall bursts outward and both fighters fall through it.

**LOC-D street**
- A snowy road between lit mid-rise buildings, with street lamps (P08_04, P08_05).
- Leaning utility poles with wires, a wrecked small car and a crater after the shockwave (P09_03, P09_08).
- N Seoul Tower stays visible on the hill.

**Skyline (all locations):** N Seoul Tower lit on Namsan hill, with lit high-rise blocks. It never moves relative to the rooftop.

**Weather and light:** night with steady snowfall throughout (light in the plates, added in compositing); cool blue-grey moonlight; warm amber lantern and string lights in LOC-A only. Blue and red energy light the fighters' edges from page 2 (blue) and page 5 (both).

## Damage progression

| Story point | LOC-B state |
|---|---|
| Shots 12–23 | intact, fresh snow with footprints; the railing bends in 22 and stays bent |
| Shot 24 | slabs crack |
| Shots 25–28 | lifted slabs and rubble; in 28 the floor blows apart where the fists meet |
| Shot 29 | rubble around the box and sack |
| Shot 31 | parapet breached at LOC-C |

LOC-A is **never damaged**: shots 38–46 show it intact. LOC-D starts intact; Santa's landing breaks the road in 32, his hammer in 34, and the last punch leaves the crater of ENV-09 in 37.

## Reference plates

All ten are made, approved and locked (below). How they were derived from each other is in the archived version of this document.

## Approved plates and damage continuity (Stage 4, user-approved)

Approved: ENV-01/004, ENV-02/002, ENV-03/003, ENV-04/004, ENV-05/003, ENV-06/003, ENV-07/003, ENV-10/002 (seating-structure sheet). Model: OpenAI gpt-image-2.6-sunburst from ENV-03 on; FLUX 3.1 is the fallback.

**Two separate damage sites on the rooftop. Neither moves, disappears or heals once it appears:**

| Site | Plate | Where | From |
|---|---|---|---|
| D1, arena floor and far parapet | ENV-05 | The open combat area in front of the ENV-03/05 camera: cracked and lifted slabs, rubble and scraped snow across the arena. The far (tower-side) parapet is cracked right of centre, and the railing above it is bent there. | shot 24 to the end |
| D2, parapet breach | ENV-07 | The near, street-side parapet: the edge at bottom right of ENV-02, beside its corner, directly above the brick facade with large windows. It sits behind the ENV-03/05 camera, so it is never in frame in ENV-05. About 3 m of parapet is blown outward, with rebar exposed and the railing torn. This is the exit point of the fall to the street. | shot 31 to the end |

- **Street below D2:** the street of ENV-08 and ENV-09 runs along the brick facade. Seen from the breach, N Seoul Tower lies ahead along the street.
- **Rooftop shots from shot 24 on:** use ENV-05 (and ENV-07 for the edge), never ENV-03. D2 is visible in any shot that faces the street-side edge.
- **Street shots:** before the shockwave use ENV-08; from the shockwave on, use only ENV-09. The crater stays in the middle of the road.
- **LOC-A (ENV-06) stays undamaged.** For the whole reconciliation sequence it has:
  - a low wooden rail across the deck front (manga P10_09);
  - two crates side by side as the bench and the third crate at the lower left;
  - the lantern at the upper left, close to the camera.

  These differences from ENV-10's open front and staggered crates are accepted by the user.
- **Snowfall:** reduced in all plates, because it is animated in compositing. This replaces "heavy snowfall" above for plate generation only.
- **Building height, a cinematography constraint (user decision):** one height everywhere, **five storeys, 16 m** (director, 23 December 2026). The approved plates stay as they are, although they are not consistent: ENV-08 draws three rows of windows beside the breach and four at the far end, and ENV-07 reads taller. In shots 31 and 32, never show the full facade height from the street and the full drop from the breach in consecutive shots. The temporary mannequin set now has the same five storeys, and the fall time is real for them; shot 31 never shows the road below, and shot 32 shows the facade only from the road. Frame the fall with crops (breach and upper facade, mid-air with the facade blurred, landing at road level), so the height is implied rather than measured.

## Environment stage complete (locked)

The user has approved and locked all ten plates: ENV-01/004, ENV-02/002, ENV-03/003, ENV-04/004, ENV-05/003, ENV-06/003, ENV-07/003, ENV-08/002, ENV-09/003 and ENV-10/002. `production.json` `locked_specs` stops the engine from planning a new version of any of them. A plate is regenerated only for a critical continuity problem, and only with the user's approval.

**Street aftermath (ENV-09) continuity:**
- The crater stays in the middle of the road, as a wide trench across it.
- The leaning lamps stay where they are: one in the left foreground and two further down the street.
- The rubble field stays the same.
- The wrecked small car stays on the right side of the road, just past the crater, with its smashed windscreen and no logos.
- All of this persists unchanged through every aftermath shot.

**Choreography:** the wrecked car is a physical obstacle on the right side of the road from the shockwave on. Fighters move around it, or use it as cover or a launch point. They never pass through it, and it is never shown intact again.

**Cinematography:** the rooftop-to-street fall keeps the building-height constraint recorded above. The breach (D2) appears in every street shot that frames the upper left facade.
