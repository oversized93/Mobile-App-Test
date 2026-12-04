# Build "Fairway Resort" — a mobile golf-course tycoon game in Unity

You are building a complete, playable mobile game in Unity. This document is the full specification. It is a port of an existing, finished HTML5/Three.js game (~17,000 lines, 400+ build iterations) into Unity, so every system below is already proven — the numbers are tuned, not placeholders. Implement them as given unless a number is physically impossible in Unity, in which case tell me which one and why.

Read this entire document before writing code. Then build in the milestone order at the bottom.

---

## 1. THE GAME IN ONE PARAGRAPH

The player owns a tropical island. They sculpt and paint terrain, carve golf holes with a guided wizard, place decor and facilities, and buy more land as they can afford it. Once holes exist, AI golfers arrive on their own, walk the holes, hit real physics shots, react emotionally to what happens to them, pay green fees, and complain about bad design. The player watches the resort run itself from an orbiting camera, and can also drop in and *play their own course* as a real round of golf with a drag-back shot mechanic. There is a daily tournament, a star rating, a membership economy, weather, and a day/night cycle. It is a management sim with a real golf game inside it. Tone: bright, clean, low-poly, sunny, readable at phone size.

The reference touchstone is **GolfTopia**. Visual language: chunky terraced terrain, saturated greens, clean flat-shaded geometry, stylized not realistic.

---

## 2. TARGET & TECH CONSTRAINTS

- **Unity 6 LTS**, **Universal Render Pipeline (URP)**, forward renderer.
- **Target: iOS and Android phones and tablets. Landscape orientation.** This is the primary target, not an afterthought — budget for it from day one.
- **Performance budget (hard requirement, measured on an iPhone-class device at 60fps):**
  - ≤ 150 draw calls in the overworld view
  - ≤ 500k triangles on screen
  - ≤ 3,000 instanced props visible
  - The existing game hits 108 calls / 430k tris / 2,572 instances. Beat it or match it.
- **Everything foliage, rock, and prop must be GPU-instanced or batched.** Never one GameObject per tree. Use `Graphics.RenderMeshInstanced` or a custom instanced renderer with per-instance color. A 192×128 island will have thousands of props.
- Use **C# Jobs + Burst** for the per-frame NPC update loop and the terrain mesh rebuild. Do not use ECS/DOTS for gameplay structure — keep normal MonoBehaviours for systems, Jobs only for the hot loops.
- **No external asset store dependencies.** Generate meshes procedurally or use simple primitives. Art is low-poly and flat-shaded; it can be code-generated.
- Mobile input only: single-finger drag, tap, two-finger pinch/rotate. No mouse-only interactions. Every touch target ≥ 44pt.
- Target download size under 100MB.

---

## 3. ARCHITECTURE PILLARS (violate these and the game breaks)

These five rules came out of 400 builds of hard-won experience. Treat them as inviolable.

1. **ONE SIMULATOR POWERS EVERYTHING.** There is exactly one ball-physics implementation. The player's shots, the AI golfers' shots, the background difficulty-rating simulations, and the exhibition round all call the same `SimulateShot` code path. Never fork the physics for AI. The AI golfers' scores are produced by *actually running the physics headlessly*, not by rolling dice. A `simMode` flag suppresses human-facing side effects (sound, particles, stroke counters, hole ceremony) while the simulator runs off-screen. If you ever find yourself writing a second, "approximate" physics path for NPCs, stop and reuse the real one.

2. **TERRAIN HEIGHT IS DERIVED, PLUS A SCULPT LAYER.** Heights are never stored as the source of truth. They are *computed* from (a) seeded noise, (b) the painted terrain type per cell, and (c) a sparse player-sculpt delta map. Regenerating heights from the saved grid must produce an identical result. This keeps saves tiny and means painting fairway automatically flattens the ground.

3. **SAVES STRIP DERIVED DATA.** Anything that can be recomputed (the heightmap, the albedo texture, mesh data, NPC state) is never written to disk. Save only: the terrain grid, the sculpt deltas, hole records, decor placements, and the resort's economic state.

4. **THE SIM FEEDS THE DESIGN.** When an AI golfer suffers on a hole — hits water, goes out of bounds, loses their temper — they pin a geolocated complaint marker at the exact cell where it happened. The player taps it to read and dismiss it. The simulation is the player's design feedback loop. This is the heart of the game.

5. **NAVIGATION IS THE DEFAULT TOOL.** The hand/pan tool is always what's selected on entry. Nothing paints, places, or destroys until the player deliberately arms a brush. Arming a brush and tapping the same brush again disarms it back to hand.

---

## 4. CORE DATA MODEL

```csharp
// Terrain types — the entire surface vocabulary.
public enum TerrainType {
    Grass = 0,    // wild base turf
    Fairway = 1,
    Green = 2,
    Rough = 3,
    Sand = 4,
    Water = 5,
    Tree = 6,
    Tee = 7,
    OOB = 8,      // out of bounds, hard island frame
    Path = 9      // walkways; NPCs route along these
}

public class Course {
    public string name;
    public int cols, rows;              // 192 x 128 for generated islands
    public int border;                  // OOB frame thickness, 2 cells
    public TerrainType[,] grid;
    public Dictionary<int, float> sculpt; // key = r * cols + c, value = height delta
    public List<HoleRecord> holes;
    public List<DecorItem> decor;
    public List<Complaint> complaints;  // max 12, FIFO
    public ParcelGrid parcels;
    public int entranceCol, entranceRow;
    public int terrainRev;              // bumped on every edit; invalidates cached ratings
    public Dictionary<int, HoleStats> holeStats;
    // NOT serialized: float[,] heights — always regenerated
}

public class HoleRecord {
    public int id;
    public string name;                 // defaults to "Hole {id}"
    public int par;
    public Vector2Int tee, pin;
    public List<Vector2Int> waypoints;  // dogleg control points
    public bool open = true;            // closed holes earn nothing and spawn no golfers
    public SimDifficulty simDiff;       // cached star rating + the terrainRev it was measured at
}

public class ResortState {
    public float coins;
    public int members;
    public float worldClock;            // minutes; 1440 = one day. Persistent across sessions.
    public Dictionary<string, bool> amenities;
    public string feePolicy;            // "budget" | "standard" | "premium"
    public Ledger ledger;               // today's and yesterday's income/expenses
    public float feesEarned, tipsEarned, stallSales, purseEarned;
    public BestRound bestRound;
    public int tourneyStreak;
    public List<TourneyResult> tourneyHistory;
}
```

**Grid-to-world mapping:** one cell = **32 world units** (`CELL = 32`). Cell `(c, r)` centers at world `((c + 0.5) * 32, height, (r + 0.5) * 32)`. The game uses Y-up; the terrain grid's `r` maps to world Z.

**Distance units:** 1 golf yard = **3 world units**. A 230-yard drive travels 690 world units ≈ 21.5 cells.

---

## 5. TERRAIN GENERATION

### 5.1 Island shape

Generated islands are **192 × 128 cells** (6,144 × 4,096 world units) with a 2-cell OOB frame.

Carve an **elliptical coastline** so the landmass fills the rectangle instead of floating as a circle in the sea:

```
erx = cols/2 - frame - 3
ery = rows/2 - frame - 3
r(θ) = wobble(θ) * (erx * ery) / sqrt((ery*cos θ)² + (erx*sin θ)²)
```

`wobble(θ)` is the sum of 6 seeded harmonics (`amplitude`, `phase` each from a hash of the seed), giving an organic bay-and-headland coast. Cells outside `r(θ)` are Water; the outer frame is OOB.

The generator takes sliders the player sets at new-game: `seed`, `water` (inland ponds), `hills` (height amplitude multiplier), `trees`, `rocks`, `roundness`, `grass`. Plus a **biome** choice — Meadows / Autumn / Links — which only retints foliage and ground color and reshapes canopy density. **Biomes never change playable surfaces.**

**A newly generated island has ZERO holes and ZERO painted surfaces.** It is a blank, huge, beautiful island with one unlocked parcel. This is critical and was a specific player request: you start with an enormous empty canvas and one corner of it is yours.

### 5.2 Heightmap (`GenerateHeights`)

Compute in this exact order:

1. **Control grid of seeded noise.** Sample every 15 cells. Two octaves:
   `ctrl = (hash(c, r) * 85 + hash(c*2.7, r*2.7) * 28) * hillAmplitude`
   where `hash(x,y) = frac(sin(x*12.9898 + y*78.233 + seed) * 43758.5453) * 2 - 1`.
2. **Bilinear interpolate** the control grid up to full resolution using smoothstep easing `t*t*(3-2t)`.
3. **Flatten by surface type** (this is why painting reshapes terrain):
   - Tee, Green: `height *= 0.1`
   - Fairway: `height *= 0.35`
   - Path: `height *= 0.28`
4. **Crown the greens.** For each Green cell, ring-scan outward to radius 3 to find the distance `d` to the nearest non-Green cell, then `height += (min(d,4) - 1) * 1.4`. This makes greens gently domed so putts break realistically.
5. **Water sits at 0.**
6. **Apply a 2.2 floor** to all land. (The ocean plane sits at -1.4 and its waves displace upward; without this floor, wave crests streak through valley cells.)
7. **Terrace everything except greens and sand.** Step height 20:
   ```
   stepBase = floor(q / 20) * 20
   frac     = (q - stepBase) / 20
   lip      = frac < 0.68 ? 0 : (frac - 0.68) / 0.32
   height   = max(2.2, stepBase + lip*lip*20)
   ```
   This produces the signature flat plateaus with short steep lips. **Apply the 2.2 floor AFTER terracing** — quantizing first folds low ground back to sea level.
   Greens skip terracing (it would flatten the crown away). Sand dips into a bowl: `max(q * 0.4 - 6, -1.1)`.
8. **Composite the sculpt layer last.** For each entry in `course.sculpt`, `height[r,c] = max(2.2, height[r,c] + delta)`. Water cells refuse sculpting. Deltas clamp to ±44 (about two terraces each way). Zeroed entries are pruned from the dictionary so saves stay sparse.

**Slope sampling** (used by both ball physics and the green-reading UI) is a central difference over one cell in each direction, returning a downhill vector:
```
slope.x = -(heightAt(x + CELL, z) - heightAt(x - CELL, z)) / (2 * CELL)
slope.z = -(heightAt(x, z + CELL) - heightAt(x, z - CELL)) / (2 * CELL)
```

### 5.3 Terrain mesh & material

- Build one mesh for the whole course: a vertex grid of `(cols+1) × (rows+1)`, vertex-colored, flat-shaded (hard normals per triangle — this is essential to the look).
- Bake a **ground albedo texture** painted procedurally at a few pixels per cell, containing:
  - base color per terrain type
  - chamfered/soft edges where regions meet
  - **diagonal mow stripes** on fairway and green (alternate light/dark bands at ~45°, 2-cell period — not an axis-aligned checkerboard, which reads as a bug)
  - a lighter "first cut" semi-rough band hugging every mowed surface
  - sand speckle, water shoreline gradient
  - a **dusk wash** (`rgba(18,26,34,0.34)`) over every cell in a parcel the player does not own yet
- When the player paints, **patch only the affected cells** in the albedo texture and only the affected vertices in the mesh. Never rebuild the whole thing mid-stroke. Full rebuild only at stroke end.
- Material: URP Lit, metallic 0, smoothness driven by weather (see §12).

### 5.4 Water

A separate subdivided plane at Y = -1.4 with a custom shader: two scrolling ripple layers, a depth-faded shoreline, and a `uNight` uniform. **Subdivide it (≈24×16) — a single quad z-fights at distance.** Set the camera's **near plane to 4, not 1** — at a 4,600-unit camera distance, a near plane of 1 gives ~1.3 units of depth resolution and the sea punches through the 1.4-unit land/sea gap in visible stripes. This bug cost a full debugging cycle; don't reintroduce it.

---

## 6. CAMERA

Single orbit camera over the island.

- Pivot point on the ground, orbiting at `distance` (default 2,600; range ~400 to ~5,000), `pitch` (default 50°, clamp ~20°–80°), `yaw` (free).
- One-finger drag = pan the pivot (with clamping to island bounds + margin).
- Two-finger pinch = dolly distance. Two-finger twist = yaw.
- Smoothly interpolate toward targets — never snap.
- **A camera jump on any frame is a bug.** The existing game has an automated test asserting max per-frame pivot movement stays under ~1.7 units during normal play, including when the camera switches which golfer it's following. Write the equivalent test.
- Modes: free orbit (overworld), follow-golfer (tracks a selected AI golfer; any manual pan breaks the follow), hole flyover (sweeps tee → waypoints → pin over ~2.5s + distance, then restores the exact prior camera state; any touch cancels it and leaves the camera where it is), and play mode (behind-ball view).

---

## 7. BUILD MODE — THE EDITOR THE PLAYER USES

### 7.1 Tool rail

A collapsible left rail with icon buttons. Parent groups open a flyout of sub-tools:

| Group | Tools |
|---|---|
| MOVE | hand (default) |
| LAND | Fairway, Green, Rough, Sand |
| NATURE | Water, Trees |
| PATHS | Path |
| SCULPT | Raise, Lower |
| DECOR | Bench, Flowers, Kiosk, Drinks Stall, Cart, Arch, Windmill, Lighthouse, Gazebo, Statue, Clubhouse, Grandstand |
| HOLES | New Hole wizard |
| ERASE | erase |
| BRUSH | size picker: 1, 3, 5, 7, 9, 11 |

Terrain painting is **free** — sculpting is the core creative fantasy. Decor costs money and is the sink.

**Decor prices:** bench 25, flowers 10, kiosk 150, stall 150, cart 75, arch 200, windmill 300, lighthouse 400, gazebo 120, clubhouse 500, statue 250, grandstand 350. Erasing refunds half.

### 7.2 Painting behavior

- Drag paints continuously with the selected brush size, tracking cell-to-cell so fast drags don't leave gaps.
- The whole stroke is **one undo entry** (store the previous value of each cell on first touch within the stroke; 20-deep undo stack).
- Painting outside an owned parcel does not paint — it pops the buy offer for that parcel instead.
- A **long-press with the hand tool is an eyedropper** that arms the brush matching the tapped cell.
- Live ghost preview of the brush footprint under the finger.

### 7.3 Sculpt brushes

Raise and Lower apply a smooth falloff dab: full strength (~6 units) at the center cell, tapering to zero at the brush radius edge. Each dab accumulates into `course.sculpt` via the clamped helper. Water cells refuse. After the stroke, regenerate heights and rebuild the mesh.

### 7.4 Parcels — the pacing gate

The island is divided into a **4 × 4 grid of 16 parcels**. The player starts owning exactly **one** (the one containing the entrance).

- Price for the next parcel: `round(750 * 1.45^(parcelsBought))`. So 750, 1088, 1577, 2287, …
- Unowned parcels render under the dusk wash and show a dashed property line.
- When the player can afford the next parcel, a nudge toast appears and price tags surface over adjacent unowned parcels. **The price tag is itself a tap-to-buy button.**
- Buying lifts the wash, fires three confetti bursts, and expands the paintable area.
- The minimap shows a territory layer (owned vs not).

### 7.5 Hole wizard

A guided multi-step flow, because free-form hole authoring is too hard on a phone.

1. **Place tee** — tap a cell. Refuses Water and OOB with a clear message.
2. **Shape** — tap to add dogleg waypoints; drag existing ones to adjust. Waypoints *may* cross water (that's a design choice — a forced carry).
3. **Place pin** — same dry-land guard as the tee.
4. **Confirm** — the wizard carves the hole.

During the shape step, render a **translucent ghost ribbon** (alpha ~0.22) previewing exactly what will be carved, including tee and green discs. Only for new holes, not when editing an existing one.

**Carve order matters.** On confirm:
1. Paint the **tee pad** (radius 2.2 disc of Tee) and the **green** (radius 2.8 disc of Green) **FIRST**.
2. *Then* paint the fairway ribbon: radius 2.6 discs stepped along each segment at intervals of `length * 1.6`.
3. The ribbon only overwrites **wild** cells (Grass, Rough, Tree) — it will not eat the pads or anything the player deliberately placed. (If you paint the ribbon first, the wild-only rule means the pads get zero cells — this exact bug happened.)
4. Pave a **2-cell-wide L-shaped path stub** from the nearest existing Path cell to the tee, so the hole connects to the walkway network. Skip if the gap is ≤ 9 cells.
5. Refuse the whole operation if any part falls outside owned parcels.

Editing an existing hole reopens the wizard on the shape step with the hole preloaded; confirming **replaces it in place**, preserving its id, name, stats, and play records. Cancelling must leave everything untouched (including a hole's closed/open state and custom name).

### 7.6 Hole inspector card

Tapping a hole's marker opens a card: name (tappable to rename, 18 char max), par, difficulty stars, measured sim average, recent scores, and buttons for **Flyover**, **Edit**, **Test Play**, **Delete**, plus an open/closed toggle. Closed holes earn nothing and spawn no golfers.

### 7.7 Difficulty rating (measured, not guessed)

Every hole's star rating (1–5) is produced by **running the real physics simulator** over the hole several times in the background with wind zeroed (so today's weather doesn't bake into a permanent rating) and reading the resulting average score. Cache the result against `terrainRev`; when the player edits terrain, invalidate and requeue the measurement. Drain the queue at ~2 sims/second so it never hitches the frame.

The measured difficulty drives the green fee: `fee = 3 + 2 * stars`.

---

## 8. GOLF PHYSICS — THE SIMULATOR

This is the single most important system. It serves the player, the AI, and the rating engine.

### 8.1 Clubs

| Club | maxPower | launch | airMin | max yards |
|---|---|---|---|---|
| Driver | 500 | 780 | 0.15 | 230 |
| 3 Wood | 420 | 680 | 0.18 | 195 |
| 5 Iron | 340 | 500 | 0.20 | 160 |
| 7 Iron | 260 | 420 | 0.22 | 120 |
| P Wedge | 180 | 560 | 0.15 | 80 |
| Putter | 120 | 0 | 999 | 40 |

`launch` is vertical velocity; `airMin` is the minimum fraction of power that goes airborne. Gravity = **304** units/s². (Tuned for a 15% slower, 20% higher arc than real-scale — it reads better on a small screen.)

### 8.2 Per-step integration (fixed sub-steps, ~1/60s)

In order each step:
1. Apply gravity to vertical velocity if airborne.
2. **Wind:** `velocity += windDirection * windSpeed * 1.0 * heightBoost * dt` — wind affects airborne balls far more than rolling ones.
3. **Curl/draw-fade:** `velocity += perpendicular * curl * 120 * dt`.
4. Integrate position.
5. Sample ground height; if the ball's Y drops to/below it, land (bounce with damping, or plug).
6. **Rolling friction by surface** (velocity multiplier per step):
   - Grass 0.97, Fairway 0.985, Green 0.992, Rough 0.94, Sand 0.88, Tree 0.5 (heavy stop), Tee 0.985, Path 0.97
   - Water 0 → stop + penalty stroke. OOB 0 → reset + penalty stroke.
7. **Slope acceleration:** `velocity += downhillSlope * slopeGain * dt`, where `slopeGain = 420` on Green and lower elsewhere. This is what makes putts break.
8. **Static hold:** below a threshold velocity the ball settles instead of creeping forever — `(1 - friction) * 0.8 * holdMultiplier`.

### 8.3 Headless simulation

`SimulateShot(from, direction, powerPct, clubIndex)` snapshots ball state, strokes, trail, and wind; sets `simMode = true`; runs the loop with a 1,800-step guard; and returns `{ landingPosition, terrainType, holed, penalties }`, then restores the snapshot exactly. `SimulateRound(hole)` chains shots with a simple AI aim policy to produce a full score. **The AI golfers' scores come from this. Not from a dice roll.** (A statistical fallback exists only for when a sim throws.)

### 8.4 Wind

A single global wind `{ speed (1–13 mph), angle }`. It random-walks: every 20 game-minutes, `angle += random(-0.25, 0.25)` and `speed += random(-1.25, 1.25) + gust`, clamped 0–13, where `gust = rainIntensity * 1.6` — so storms arrive with wind rather than on a still day. Wind visibly drives: ball flight, tree canopy sway, flag direction, rain slant, sprinkler drift, and the seagulls' orbit. A HUD chip shows speed and an 8-way direction arrow.

---

## 9. PLAYER ROUND MODE

The player can play their own course for real.

### 9.1 Shot mechanic (two-stage, touch-first)

1. **Aim:** drag the target crosshair anywhere on the course. A dotted aim line and predicted carry arc preview the shot. Club auto-selects by distance; the player can override.
2. **TAKE SHOT** arms drag-back mode.
3. **Drag back** from the ball like pulling a slingshot — distance sets power, shown as a filling bar with a virtual ball at the finger.
4. **Release** fires. An accuracy sweep determines deviation: a needle sweeps a colored arc (green center → yellow → red edges); where it lands when you release sets the push/pull. Beyond 0.66 off-center, the shot visibly misses with a "Pulled Left!" / "Pushed Right!" callout.

**On the green the player is locked to the putter** and uses a shorter drag-back with a sweeping accuracy arc.

### 9.2 Green reading

While the ball rests on a green, overlay a grid of small **downhill arrows** across the putting surface between ball and cup. Each arrow points along the real slope vector from the heightmap, with length and opacity scaling with steepness, plus a gentle shimmer pulse. Cells flatter than a 0.004 gradient draw nothing. This is read off the *same* slope function the physics uses — never a separate approximation.

### 9.3 Round flow

- A **Play Round** chip in the overworld tees off the whole course in one tap. It turns gold with a trophy icon and pulses when a tournament is live.
- Holing out shows a card with the score; **Next Hole ▶** chains straight into the next open hole (in id order), carrying a running scorecard.
- Finishing the last hole produces a **scorecard card**: per-hole chips colored by result (under par green `#3f7a3a`, par `#42525e`, bogey `#8a6a30`, worse `#8e3f30`), the best under-par hole starred. Tap anywhere to dismiss.
- Full rounds compete against a persisted **personal best** (compared relative to par). Beating it fires a delayed celebration toast + fireworks ~2.6s after the round ends, and adds a 🏅 Best round line to the finances panel.
- The player's scores post to the live tournament leaderboard under the name "You".
- When the player's ball comes to rest, **nearby AI golfers react** — the nearest non-idle golfer within 28 units does a greeting hop; named golfers add a thought bubble: "Nice shot, boss!" (+4 mood), or if within 10 units, "FORE!! That nearly hit me!" (−6 mood).

---

## 10. AMBIENT SIMULATION — THE AI GOLFERS

This is what makes the resort feel alive, and it is the system most worth getting right.

### 10.1 Population

- **Walkers**: ambient crowd wandering the path network. Count = `min(24, 4 + members / 3)`. A young resort feels quiet; a big one bustles.
- **Playing groups**: for each open hole, spawn a **pair** of named golfers that walk the hole's route (tee → waypoints → pin). At 30+ members, spawn **foursomes** instead.
- Named golfers get procedural names (e.g. "Ace Watson", "Birdie Chen", "Chip Alvarez", "Divot Dan"), a skill rating (driver skill and putter skill, 1–4), and a tier.

### 10.2 Tiers

Each golfer is `basic`, `silver`, or `gold`, assigned by a stable hash of `(holeId, groupOffset, index)` so it's deterministic. Base split is one third each. Clubhouse upgrades upsell: **Grand Clubhouse** converts half the basics to silver; **Resort Lodge** converts half the silvers to gold. (Verified progression: 32/32/32 → 16/48/32 → 16/22/58.)

- **Gold pays 2× green fees** and 2× at concession stalls. **Silver pays 1.5×.**
- Gold golfers carry visibly gold bags (per-instance color on the bag instanced mesh).
- Gold share also lifts the tournament purse: `premiumMultiplier = 1 + 0.3 * goldShare`.

### 10.3 Behavior loop

Each golfer walks their route, pausing at each waypoint to take a swing. On each strike:
- Play a **swing animation** (skinned, see §10.5) and a club-strike sound whose volume falls off with distance from the camera pivot (silent beyond 700 units).
- Spawn a **ball flight**: a sprite/billboard following an arc toward the next waypoint (with scatter), with a **tracking ground shadow** underneath that shrinks and fades as the ball climbs. Putts (under 20 units) skip the shadow and roll flat.
- Flights curve: every golfer draws or fades a little, weaker players curve more, and the global crosswind adds a consistent drift so all flights on a breezy day lean the same way.
- Landing resolves by surface: **water → splash ring**, **sand → plugged lie with a grit puff (no hops)**, **green → a low trickle that settles beside the pin**, **anything else → two damped hops**.
- Approach shots inside ~4.5 units of the cup draw an "Ooh!" popup over the pin, and applause if a tournament is live (10s cooldown).
- Golfers having a bad round sometimes get a **lip-out**: the ball races to the cup, curls around it, slides past, sits for a beat, then the tap-in drops.
- Holing out: a **sparkle wink over the cup** plus a soft double tock-tock rattle if the camera is within 420 units (2.5s global cooldown so a busy course isn't a drum kit). Then the fee is banked, a floating `+$N` popup rises (stacked if several land together), and a score callout appears: ACE!! / Eagle! / Birdie! / Par / Bogey / +N, color-coded.
- Rounds under par leave a **caddie tip** (+2, or +4 for eagle-or-better).

### 10.4 Mood, thoughts, and complaints

Every named golfer keeps a rolling log of the last **6 thoughts**, each with a text string and a mood delta.

```
mood = clamp(50 + Σ(thought.delta * 0.8), 5, 95)
```

Thoughts fire from real events: finding water, a brutal carry, a great hole, waiting too long at a tee, rain, the green fee being steep (premium policy) or great value (budget policy).

- **Mood ≤ 25 triggers a freakout**: a visible tantrum animation on the spot. Venting clears their head (mood recovers) but it goes on the record.
- Water/OOB penalties and freakouts **pin a complaint marker at the exact cell** where it happened: amber for hazard gripes, red for tantrums. The marker shows the golfer's name and their words ("Lost my ball in the water here", "This carry is brutal — splash!", "Knocked one out of bounds here"). **Tapping reads and clears it.** Unread markers age out after ~3 game-hours. Cap 12.
- **Heater streaks**: a golfer scoring well repeatedly gets a 🔥 on their nameplate and in the roster at 2+ in a row.
- Average golfer mood feeds the resort's star rating.

### 10.5 Golfer rendering

- The ambient **crowd stays instanced** (static meshes, per-instance color for shirt/bag).
- **Named golfers upgrade to skinned, animated characters** with Idle / Walk / Swing states. Walk animation speed scales with actual glide speed. A strike re-triggers Swing from mid-coil. When a golfer is skinned, their instanced stand-in is parked (scaled to zero) rather than deleted.
- In Unity: use a single rigged humanoid with an Animator Controller (Idle ↔ Walk by speed parameter, Swing as a triggered one-shot). Keep the skinned count low (named golfers only, ~8–16 max) and everything else instanced.

### 10.6 Secondary life

- **Golf carts** drive the path loop and honk when passing close to a pedestrian (8s cooldown).
- Golfers **queue at the tee** with proper spacing, facing the right way, and browse at concession counters.
- Golfers **stop to look at the water** if their ball went in.
- Vendors (kiosks, stalls) keep daily and lifetime sales books with an hourly histogram; tapping one opens a stats card.
- Rain makes some golfers quit mid-round — a clubhouse and gazebo/bench shelters reduce the quit chance.
- **Maintenance drones**: 1 to 3 (scaling with hole count) hovering saucers patrol the island. Smoothstepped travel legs with a climb hump and banking tilt between fairway/green/rough/path/grass stops, then a gentle bob and slow idle spin while inspecting, with a pulsing teal **turf-scan ring** projected on the ground beneath them (hidden in transit). Their underglow brightens into a headlight after dark, and they emit a low hum that swells as the camera gets near (silent beyond 260 units).
- **Seagulls** orbit with wind-biased paths. **Sprinklers** run on fairways between 5:30 and 7:30 AM with wind-drifted spray.

---

## 11. ECONOMY

### 11.1 Income

- **Green fees** — the main engine. `paid = round((3 + 2 * holeStars) * tierMultiplier * feePolicyMultiplier)`, then the resort collects `paid * clubhouseFeeMultiplier`.
  - tierMultiplier: gold 2, silver 1.5, basic 1
  - feePolicyMultiplier: premium 1.4, standard 1, budget 0.7
  - clubhouseFeeMultiplier: `1 + (Grand Clubhouse ? 0.1 : 0) + (Resort Lodge ? 0.2 : 0)`
- **Caddie tips** on under-par rounds (tracked separately for the finance panel).
- **Concession sales** at kiosks and stalls, scaled by tier.
- **Membership dues**: passive `members * 0.03` coins/second.
- **Tournament purses** (see §13).

### 11.2 Expenses

Daily upkeep charged at midnight rollover:
```
upkeep = (holes * 25) + floor(totalDecorValue * 0.04) + Σ(amenity upkeep)
```

### 11.3 Membership

```
memberCapacity = policyK * (5 + holes*4 + amenityMemberBoosts + floor(totalDecorValue / 100))
policyK = premium ? 0.8 : budget ? 1.15 : 1.0
```
Members drift toward capacity at **one member per game-hour** so growth feels earned. Crossing 25 / 50 / 100 / 200 / 400 fires a fanfare, a toast, and a golden burst at the entrance gate.

### 11.4 Amenities

| Amenity | Cost | Members | Fee boost | Upkeep/day | Requires |
|---|---|---|---|---|---|
| Clubhouse | 200 | +10 | — | 5 | — |
| Grand Clubhouse | 1,500 | +20 | +10% | 15 | Clubhouse |
| Resort Lodge | 6,000 | +40 | +20% | 35 | Grand Clubhouse |

The Clubhouse also lets golfers wait out rain instead of leaving.

### 11.5 Green-fee policy

Three pills in the finances panel: **Budget** (×0.7 fees, +15% member draw), **Standard**, **Premium** (×1.4 fees, −20% member draw). Persisted. Golfers occasionally comment on the rates at the cup.

### 11.6 Finances panel

Opens from the balance chip. Shows today's and yesterday's income/expenses, upkeep breakdown, lifetime fees (with tip share) / stall sales / purses, 🏅 best round, clubhouse bonus, tournament streak, and the fee policy pills. **Size the card to its actual content** — conditional rows must be measured, not assumed.

### 11.7 Star rating

```
rating  = min(2.5, holes * 0.4)
        + min(1.0, distinctDifficultyTiers * 0.35)
        + min(1.0, totalDecorValue / 1000)
        + (hasKioskOrStall ? 0.5 : 0)
        + (GrandClubhouse ? 0.25 : 0) + (ResortLodge ? 0.25 : 0)
        + min(1.0, averageGolferMood / 100)
→ clamp 0–5, round to nearest half
```
Displayed permanently as gold stars in the top bar. Crossing 3 and 5 stars celebrates once each. The rating multiplies tournament purses.

---

## 12. WEATHER & DAY/NIGHT

### 12.1 Clock

`worldClock` in minutes, 1440 per day, persistent across sessions. The HUD shows "Day N  H:MM AM/PM".

### 12.2 Lighting

```
dayW0 = 0.5 + 0.5 * cos((hour - 13) / 24 * 2π)
dayW  = clamp01((dayW0 - 0.2) / 0.7)    // compresses so night lands by ~21:00
gold  = exp(-(hour-7)²/2) + exp(-(hour-19)²/2)   // golden hour bumps
```
Directional light intensity `(0.55 + 0.75*dayW) * (1 - rain*0.45)`; hemisphere `(0.5 + 0.4*dayW) * (1 - rain*0.2)`. Sun/moon positions arc on the same clock. Stars fade in at night.

Night dressing driven by `darkK = max(0, 1 - dayW * 1.6)`: tee signs brighten, greens get a soft glow, lamp posts light warm pools on the ground, clubhouse windows glow, drone underglow brightens, water darkens.

### 12.3 Rain

A **deterministic oscillator** so the forecast is real, not random: `wetness(t) = sin(t * 0.011) + sin(t * 0.0073)`, thresholded into a rain envelope 0–1. Because it's deterministic you can scan forward to find the next crossing and show a genuine "rain in 45m" HUD chip.

While raining:
- 240 instanced rain streaks respawning around the camera pivot, slanted by wind (`drift = cos/sin(windAngle) * windSpeed * 9`, with matching lean rotation).
- Expanding **puddle rings** popping on the ground.
- Turf darkens (`terrainColor *= 1 - rain*0.18`) and gets wetter-looking (lower roughness).
- **Thunder + a double sky-flash** once as each shower sets in.
- Some golfers quit; a clubhouse keeps them.
- A rainbow sprite after the shower passes.

**Dew**: a morning sheen around 6:30 AM lowers terrain roughness independently of rain: `roughness = 0.95 - 0.23 * max(dew, rain)`.

---

## 13. TOURNAMENTS

- A daily event runs **noon to 3 PM** game time (minutes 720–900), only if the course has holes.
- Every round finished in that window posts to a leaderboard keyed by golfer name, scored as **average relative to par** so mixed hole counts compare fairly. The player posts under "You".
- A banner at the top rotates through the top three every 2.6s. **Tapping it opens a full standings card** — up to 8 entries, gold/silver/bronze medals on the podium, round counts, red/green scoring, the player's row highlighted in gold. Tap anywhere to dismiss.
- At 3 PM the event closes and awards: best average-to-par with at least 2 rounds qualifies (falls back to anyone if nobody qualifies).
  ```
  purse = round((40 + 2*members) * (0.6 + rating*0.2) * streakMultiplier * premiumMultiplier)
  ```
  `streakMultiplier` rewards consecutive days with a real event (+8% per day, capped at 10 days). A dead event resets the streak.
- The champion **celebrates on the spot** — hop, glow, a thought bubble ("I'm the champion!"), fireworks. If the player wins, bigger fireworks.
- Champions go into a hall-of-fame list (last 3 shown in the roster panel).

---

## 14. AUDIO

Everything is **procedurally synthesized** — no audio files. In Unity, generate the buffers at runtime with `AudioClip.Create` and `OnAudioFilterRead`, or build the equivalent with a small synth layer. Lazily initialize on first touch (mobile blocks audio until a user gesture). One master gain, one mute toggle.

- **Wind bed**: looping pink-ish noise through a lowpass (420Hz, Q 0.4) with an LFO (0.09Hz, ±180Hz) sweeping the cutoff.
- **Rain**: the same noise buffer through a 1,400Hz highpass, gain ramped to the rain envelope.
- **Birdsong / gull cries / frog croaks**: short scheduled synth chirps, time-of-day appropriate (frogs at night, gulls near the coast).
- **Thunder**: filtered noise burst with a long decay.
- **Club strike**: a short tock. Volume falls with distance from the camera pivot, silent beyond 700 units. Also used (quieter, doubled with a 110ms echo) for the cup rattle.
- **Cart honk**, **applause** (tournament, with cooldown), **fanfare** (aces, milestones, champions).
- **Drone hum**: two detuned sawtooths (82Hz and 82×1.007 for a slow beat shimmer) through a 240Hz lowpass, gain ramped every 300ms toward `0.16 * (1 - nearestDroneDistance/260)`, silent beyond 260 units.

---

## 15. UI / HUD

All UI is screen-space, scaled for phone, **safe-area aware** (notches and home indicators).

**Top bar:** resort name (tap to rename) · gold star rating · "N holes • N facilities" · balance chip (tap → finances) · daily net chip (▲/▼ with today's delta) · game clock chip · golfer roster chip (⛳ count, tap → roster panel) · undo · close.

**Left:** collapsible build rail (§7.1).
**Right:** camera controls (pitch up/down, rotate left/right, recenter).
**Bottom-left:** minimap toggle, audio toggle.
**Contextual:** weather chip with forecast and wind arrow, tee-off countdown chip, Play Round chip, tournament banner, hole inspector card, golfer inspector card, buy-parcel offer, complaint markers, toasts.

**First-run coach overlay**: 4 short lines explaining pan, the build rail, the hole wizard, and that golfers arrive on their own. Dismissed by any tap; never shown again.

**Readability rule:** this is a phone game. Chips are pill-shaped with a soft gradient and dark outline. Text ≥ 11pt. Never stack more than two panels; when a top panel is open, the bottom chips drop to the screen edge.

---

## 16. SAVE SYSTEM

- Versioned JSON in `Application.persistentDataPath`. Every save blob is `{ version: int, data: {...} }` so migrations are possible.
- Four separate keys: `course`, `resort`, `player`, `settings`.
- **Strip derived data before writing** (heights especially — thousands of floats of pure noise that regenerate identically).
- Load must be defensive: if the course grid is missing, the wrong size, or structurally broken, fall back to a fresh starter island rather than crashing. Accept any structurally sound parcel grid shape (don't hard-code 4×4 in the validator — older saves may differ).
- Autosave at end of every edit stroke, every purchase, and every hole-out.

---

## 17. TESTING (build this as you go, not at the end)

Write Unity PlayMode tests covering, at minimum:
1. **Device matrix**: boot and run on phone, tablet, and desktop aspect ratios with **zero exceptions logged**.
2. **Camera stability**: max per-frame pivot delta ≤ ~1.7 units during normal play including golfer-follow switches.
3. **Hole edit flow**: cancelling the wizard leaves the hole untouched; editing preserves id/name/closed-state; reshaping actually changes the geometry.
4. **Land flow**: afford → nudge toast → tap price tag → offer → buy → parcel owned, correct price charged, next price correct.
5. **Round flow**: Play Round → chain through holes → scorecard shows correct per-hole scores → personal best persists.
6. **Parcel economy**: on a fresh 16-parcel island, offering and buying the parcel north of the entrance charges 750 and sets the next price to 1,088.
7. **Veteran save**: load a mature resort, advance the clock several game-hours, assert complaints accumulate and sims run without errors.

Run the whole suite every few features. The existing game runs it every ~4 builds and it has caught real regressions every time.

---

## 18. BUILD ORDER

Do not try to build this all at once. Ship each milestone as something runnable.

**M1 — Terrain foundation.** Grid data model, height generation (all 8 steps), flat-shaded vertex-colored mesh, albedo texture bake, water plane, orbit camera with touch controls. Acceptance: you can pan and pinch around a generated 192×128 island at 60fps on a phone.

**M2 — Painting.** Tool rail, brushes with sizes, stroke-based undo, incremental mesh/texture patching, decor placement with costs. Acceptance: you can paint a fairway and see the ground flatten under it in real time.

**M3 — Golf physics.** The ball, clubs, friction, slope, wind, the headless simulator. Acceptance: `SimulateShot` from a tee lands plausibly and `SimulateRound` returns a believable score.

**M4 — Holes.** The wizard, carve logic in the right order, path stubs, dry-land guards, ghost preview, hole cards, measured difficulty ratings. Acceptance: you can carve a hole and it looks and measures like a golf hole.

**M5 — Play mode.** Drag-back shot, accuracy arc, putting, green reading, hole chaining, scorecard, personal bests. Acceptance: you can play your own course as a round of golf.

**M6 — Ambient life.** NPC routes, walkers, instanced crowd, skinned named golfers, ball flights with shadows, landing resolution, moods, thoughts, complaints, hole-out ceremony. Acceptance: leave the game running for five minutes and the resort feels alive without you.

**M7 — Economy.** Fees, tiers, amenities, membership, upkeep, ledger, fee policy, star rating, finances panel. Acceptance: the resort makes and loses money for comprehensible reasons.

**M8 — Land expansion.** Parcels, dusk wash, property lines, tap-to-buy tags, minimap territory, price ladder. Acceptance: money is spent on growth and growth gates design.

**M9 — Atmosphere.** Day/night, weather, rain, thunder, dew, sprinklers, gulls, drones, lamps, night glow, full procedural audio bed. Acceptance: a timelapse of one in-game day is worth watching.

**M10 — Events & polish.** Tournaments, leaderboard card, champions, milestones, fireworks, coach overlay, save migrations, full test suite green, performance pass to budget.

---

## 19. NON-GOALS — do not build these

- Multiplayer or any networking.
- Monetization, ads, IAP, analytics.
- Realistic PBR graphics, photo-real grass, or ray tracing.
- A character creator or deep cosmetic customization.
- Procedural quest/story systems.
- Anything that requires a server.

---

## 20. HOW I WANT YOU TO WORK

- **Ask before inventing.** If something here is ambiguous, ask one specific question rather than guessing and building the wrong thing.
- **Build in the milestone order** and get each one actually running on device before moving on.
- **Keep the architecture pillars in §3.** Especially the one-simulator rule — the moment the AI gets its own fake physics, the game stops being honest and the design-feedback loop dies.
- **Profile on a real phone, not the editor.** The editor will lie to you about instancing.
- **Tell me what you skipped.** If you ship a milestone with something stubbed, say so explicitly in your summary instead of letting me find it.
- Comment the *why*, not the *what*. The tuning numbers in this doc have reasons behind them; where you can infer the reason, write it down.

Start with M1. Show me the island.
