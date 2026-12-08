# 07 — 1:1 NYC Financial District Sims-Like Game on Otherside ODK

This blueprint maps out a concrete **4–6 block, true 1:1 scale New York City Financial District** slice designed for a **Sims-style life-sim** built in **Unreal Engine 5.5 (Blueprint-only Otherside ODK v10)** using **NYC Open Data + OpenStreetMap (OSM)** for real-world geometry and **City Sample** static meshes/materials for street-level fidelity.

---

## 1. Why This Exact Slice Works for ODK

- **No C++ / No Cesium / No MassAI:** ODK forbids custom C++ code and precompiled plugins ([01-otherside-odk-architecture.md](./01-otherside-odk-architecture.md)). Streaming Google Maps via Cesium (`cesium-native`) or importing City Sample’s C++ `MassCrowd`/`RuleProcessor` is not possible—and ripping Google Maps photogrammetry violates Google ToS.
- **Legal 1:1 NYC Data:**
  1. **NYC Open Data — *NYC 3D Model by Community District* (`MN 01`):** Official `.3dm` / CityGML building footprints, setbacks, roof geometry, and true skyscraper heights for Lower Manhattan.
  2. **OpenStreetMap (OSM):** Exact 1:1 street widths, sidewalks, crosswalks, plazas, and subway entrance coordinates.
  3. **City Sample (Harvested Static Meshes & PBR Materials Only):** Crisp street furniture, facades, scaffolding, curbs, traffic lights, and props—strictly optimized to ODK’s **≤ 2048×2048 ORM** texture rules.
- **Compact High-Density Footprint:** Lower Manhattan’s historic narrow streets pack offices, apartments, parks, transit, and shops into roughly **350m × 400m**, fitting cleanly inside ODK’s Mod download budget and **GTX 1080 / 8 GB RAM / 4 GB VRAM** baseline.

---

## 2. The 1:1 Playable Footprint (6-Block Core + Outer Rings)

### Playable Core Bounds (~350m × 400m)
- **West Edge:** **Broadway** (Trinity Church & Bowling Green corridor)
- **East Edge:** **William Street**
- **North Edge:** **Pine Street**
- **South Edge:** **Beaver Street / Bowling Green**

### Block-by-Block Layout & Sims Venues

| Block / Zone | Real-World NYC Footprint | Landmarks & Street Vibe | Sims Gameplay Role |
| :--- | :--- | :--- | :--- |
| **1. Wall & Broad Plaza** *(Central Hub)* | Intersection of **Wall St & Broad St** (north to Pine St, east to Nassau/William) | **Federal Hall** steps (`26 Wall St`), **NYSE** facade (`11 Wall St`), **23 Wall St**, pedestrianized cobblestone/bollard plaza | **Player Spawn & Social Hub:** Subway stair spawns, outdoor café tables, street cart vendors (`ODK v10 NPC Stations`), social/emote hangout |
| **2. The Exchange & Trading Tower** | **Wall St to Exchange Pl**, between **Broad St & Broadway / New St** | **New York Stock Exchange** block + towering stone/glass canyons | **Career / Work Venue:** Enterable lobby & trading floor mini-loop; clock in for timed work shifts (earns In-Game Cash / optional `$APE` perks) |
| **3. Broad–Exchange Residential Canyon** | **Exchange Pl to Beaver St**, between **Broad St & William St** | **20 Exchange Place** & historic converted FiDi office-to-residential towers | **Player Apartments (Housing & Build/Buy):** Lobby elevator doors warp/load players into their **Instanced Apartment** (layout saved in ODK Persistence) |
| **4. Broadway & Trinity Corridor** | **Broadway** from **Pine St down to Exchange Alley / Bowling Green** | **Trinity Church** looking straight down Wall St; yellow cab corridor on Broadway | **Drivable Transit & Street Retail:** Street-level **FiDi Bodega / Deli** (*Hunger*), **Coffee Bar** (*Energy*), and **Replicated Vehicles** [Experimental] yellow cabs on Broadway |
| **5. Pine & William Wellness / Gym Block** | **Pine St to Wall St**, between **Nassau St & William St** | Subway entrances, sleek modern corporate lobbies, narrow alley storefronts | **Hygiene & Fitness Hub:** Luxury **FiDi Athletic Club** (showers, locker room, treadmills restoring *Hygiene* & *Fitness/Fun*) |
| **6. Bowling Green Park** *(South Anchor)* | Foot of **Broadway & Whitehall / Beaver St** | **Bowling Green** fenced oval park, fountain, trees, benches (near Charging Bull) | **Park & Relaxation:** Outdoor benches, chess/reading spots, fountain ambience, NPC dog-walkers & commuters (*Fun / Social / Comfort*) |

### Surrounding Visual Rings (Non-Interior)
- **Ring 2 — Mid-Ring Manhattan (300m–600m outward):** Keep real **NYC 3D Model (`MN 01`)** building shells along Fulton St, Liberty St, Pearl St, and Battery Park with simple box collision and clean glass/limestone trim-sheet materials.
- **Ring 3 — Distant NYC Skyline Vista:** Merge One WTC, Midtown, Brooklyn Bridge/DUMBO, and Jersey City silhouettes into a few ultra-low-poly background meshes (**zero collision**, minimal materials) so penthouse windows and street corridors look authentically NYC at virtually zero FPS cost.

---

## 3. 1:1 Asset Pipeline (Blender → ODK Boneyard Template)

1. **Extract 1:1 Layout in Blender:**
   - Set Blender Scene **Unit Scale = `1.0` (Meters)**.
   - Import **NYC Open Data `MN 01`** (convert `.3dm` or CityGML to `.FBX`/`.OBJ`) + **OSM** street/sidewalk/park polygons via Blender-GIS / Blosm.
   - Split exports cleanly into: `Tier1_Streets`, `Tier1_BuildingShells`, `Tier2_MidRing`, and `Tier3_SkylineVista`.
2. **Harvest Street-Level Props from City Sample:**
   - Open City Sample in vanilla UE5 and migrate/export **only clean Static Meshes, Materials, and Textures** (no maps, no C++ Blueprints, no `MassAI` assets).
   - Prioritize: modular sidewalk slabs, curbs, fire hydrants, NYC-style streetlights/traffic signals, newsstands, scaffolding, concrete planters, lobby revolving doors, and interior office/apartment furniture.
   - Downscale any 4K/8K textures to **≤ 2048×2048** and pack grayscale roughness/metallic/AO into **ORM** textures ([01-otherside-odk-architecture.md](./01-otherside-odk-architecture.md#L51-L57)).
3. **Import at True 1:1 Scale in ODK (UE 5.5):**
   - Start from the **ODK Boneyard Template** ([02-odk-systems-and-blueprints.md](./02-odk-systems-and-blueprints.md#L16-L28)).
   - Verify imported FBX scale (`1 Blender meter = 100 Unreal units`) against a real reference width (e.g., standard NYC sidewalk/lane width and 2.8m–3.2m interior ceiling height so 1m–2m Otherside avatars feel properly 1:1).

---

## 4. Mapping Sims Gameplay onto ODK v10 Blueprints

### A. Motives, Career & Wallet (`BPMC_SimPlayerState`)
- Attach a Blueprint Actor Component to the player character/controller managing **6 Motives** (`0–100`):
  - **Energy** (bed, coffee cart, power nap)
  - **Hunger** (bodega, deli counter, apartment kitchen)
  - **Hygiene** (gym/apartment shower, sink)
  - **Fun** (bowling/arcade lounge, TV, park fountain, social emotes)
  - **Social** (chatting/emoting near other players or ODK NPCs)
  - **Comfort** (seating, upgraded apartment furniture)
- **Performance Rule:** Decay motives on a **2–5 second Timer** (never per-frame `Event Tick`).
- **Save State (`ODK Persistence`):** Store motives, cash (`SimCash` / `NYC_Credits`), career rank, and owned furniture inventory in a compact JSON object via `ReadJsonObjectValue` / World-scoped keys ([02-odk-systems-and-blueprints.md](./02-odk-systems-and-blueprints.md#L47-L53)).

### B. Interactive Furniture & City Props (`BP_SimInteractable`)
- Use **ODK Interaction** for context-aware prompts (`"Order Espresso (-$8, +25 Energy)"`, `"Clock In (Trading Desk)"`, `"Take Shower"`).
- **Network Budget Rule:**
  - For **shared world objects** (café chairs, gym treadmills, plaza benches), inherit from `AMorpheusActor` and replicate lightweight state (`bIsOccupied`, `OccupyingPlayer`) with **`OnRep` callbacks** rather than heavy `NetMulticast` RPCs.
  - Trigger sit/type/eat animations via **`BPMC_ODK_EmotesComponent`** / animation montages.

### C. Instanced High-Rise Apartments & Build/Buy Mode
- Why **Instanced / Elevator-Entered Apartments** beat physical street-level apartments for massive multiplayer:
  - Everyone can own a 1:1 FiDi studio or penthouse at **20 Exchange Place** without running out of street plots or blowing up foreground network actor budgets (`NumInLOD0`).
- **How It Works:**
  1. Player interacts with the **20 Exchange Pl Lobby Elevator** (`ODK Interaction`).
  2. Client fades/teleports to a dedicated off-grid **Apartment Box Interior** (or client-local room instance positioned safely away from street level, e.g., at `Z = +30000` inside a sealed skybox/window view of the Tier 3 skyline).
  3. On entry, read the player’s **ODK Persistence** layout JSON (`[{ ItemID, GridX, GridY, Z, Yaw }, ...]`) and spawn their furniture locally—zero Morpheus replication overhead!
  4. **Build/Buy Toggle:** Grid-snapped placement raycast in Blueprints deducting cash and updating the Persistence JSON immediately.

### D. Living Street Crowds & Traffic (Replacing MassAI)
- **Pedestrians & Venue Staff:** Use **ODK v10 NPCs** (`BPM_ODK_NPCSingleton`, `BP_ODK_NPCSpawner_Base`, and **`NPC Stations`**) to place:
  - Coffee cart vendor & deli clerk (fixed station + wave/emote reactions)
  - Suited traders walking Wall St ↔ Broad St waypoints
  - Park visitors in Bowling Green
- **Street Traffic:** Place **ODK v10 Replicated Vehicles [Experimental]** sparingly along **Broadway** and **Beaver St** (keep the Wall & Broad core pedestrianized just like real NYC!).

### E. Sims HUD & Optional `$APE` Overlay (`WBP_Example_HUD`)
- Extend `WBP_Example_HUD` with:
  - Bottom-docked **Motive Bars** + **24h NYC Day/Night Clock** + **Cash Counter**
  - **Interaction Queue / Action Progress Bar** (e.g., 5s espresso animation or 30s trading shift)
  - **Build/Buy Catalog Drawer** (enabled inside your apartment)
  - Optional **`BPFL_ODK_WebBrowser`** kiosk/ATM in the Financial District linking to Glyph / ApeChain for `$APE` cosmetics, penthouse deeds, or collectibles ([05-economy-apecoin-and-deed-resources.md](./05-economy-apecoin-and-deed-resources.md)).

---

## 5. Suggested MVP Build Order (Vertical Slice First)

1. **Whitebox 1 Intersection (`Wall & Broad`):** Import NYC `MN 01` + OSM for just the 4 corner blocks around **Wall St & Broad St** into the **ODK Boneyard Template**; verify 1:1 avatar scale and frame rate in PIE.
2. **Dress Street Level:** Swap ground-floor facades/sidewalks on that 1 intersection with harvested **City Sample** meshes (≤ 2048×2048 ORM textures) + add Tier 3 skyline silhouettes.
3. **Wire 3 Core Sims Interactions:** Add `BPMC_SimPlayerState` (Energy, Hunger, Hygiene, Cash) + **Coffee Cart**, **Trading Desk Job**, and **Public Bench** using `ODK Interaction` + `ODK Persistence` + `WBP_Example_HUD`.
4. **Add Instanced Apartment + Build/Buy:** Wire the **20 Exchange Pl** elevator warp into a 1-room customizable apartment backed by Persistence JSON.
5. **Populate & Expand:** Add **ODK v10 NPC Stations**, expand outward to **Bowling Green**, **Trinity/Broadway**, and the **Pine St Gym**, then `Upload Content` to test as a live Otherside Mod.
