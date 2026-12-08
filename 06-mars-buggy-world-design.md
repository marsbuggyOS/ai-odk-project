# 06 — Custom World & Economy Design for `Mars_Buggy` (Koda #8312 + 15 Deeds)

This blueprint turns **Koda #8312** and your **15 Otherdeed Expanded** plots into one cohesive, high-detail **Unreal Engine 5.5 ODK exploration & economy game** (no MML required).

---

## 1. World Concept: *"The Whale Sanctuary & The 15 Shards"*

Because your 15 Deeds span **all 5 Otherside Sediments** and **12 distinct Environments**—plus two iconic Artifacts (**Whale Statue** on `#28484` and **Rugged Shovel** on `#6581`)—your world naturally forms a hand-crafted **4-Region Island Archipelago / Valley** centered around an ancient Sanctuary.

### Central Safe Hub: **The Whale Statue Ruins** (Deeds `#28484` T5 Ruins + `#907` Ruins)
- **Visual Identity:** Sunken *Chemical Goo* / *Biogenic Swamp* temple ruins anchored by a towering, moss-draped **Whale Statue** (`#28484`).
- **NPC Guide (`ODK v10 NPC Station`):** **Koda #8312** (*Jade Carapace, Cape Of Eternal Burning, Occams Razor, KodaPendant, Petrified Core*) stands at the Whale Altar as the **Keeper of the Burn**.
- **Gameplay Function:**
  - Safe extraction & banking point (turns **Unsecured Hauls** into persisted inventory).
  - **Refining Bench & Crafting Forge** (spend your 13 Deed resources).
  - **ApeChain / Glyph Terminal** (`BPFL_ODK_WebBrowser`) for `$APE` relic minting, permits, and trading.

### Region 1 (South/East): **The Glow-Marsh & Mycelium Hollow** (`#78328`, `#82450`, `#5824`, `#27343`)
- **Biomes:** *Mycelium* (`#78328` — featuring a giant fallen **Goliath** skull/memorial honoring your Deed's `Goliath Kills: 1`!), *Sludge* (`#82450`), *Mallow* (`#5824`), and *Bog* (`#27343` T5) beneath shimmering *Rainbow Atmos* skies.
- **Resources to Find:** **Whisper, Lumileaf, Mallo, Kinsoul, Bonestone, Petrified**.
- **Exploration Hook:** Quiet, dreamy glowing mushrooms and bioluminescent trails; gentle climbing and root-**Grinding** paths; hidden lore tablets tucked behind waterfalls and hollow mushroom caps.

### Region 2 (West): **The Infinite Sands & Veldan Spires** (`#11702`, `#47287`, `#8801`, `#7334`)
- **Biomes:** Tier-5 *Sands* dunes (`#11702`), golden *Veldan* plains (`#47287` — your 4-resource powerhouse!), towering crystal *Spires* (`#8801`), and wind-carved *Wastes* (`#7334` T4) under *Infinite Expanse* horizons.
- **Resources to Find:** **Psychosilk, Petrified, Lunarian, Brimstone, Whisper, Spikeweed, Nether, Kinsoul**.
- **Exploration Hook:** High verticality! Launch off crystal **Spires** using **ODK Gliding** to spot buried ruins in the dunes and glide onto floating *Infinite Expanse* rock arches.

### Region 3 (North — High-Risk / High-Reward): **The Obsidian & Crimson Caldera** (`#6581`, `#15959`, `#50074`, `#23120`, `#99364`)
- **Biomes:** Tier-5 *Obsidian* cliffs (`#6581`) and *Sulfuric* vents (`#23120`) meeting *Cosmic Dream* (`#99364` *Crimson*) rifts.
- **Resources to Find:** High-tier **Bonestone, Lunarian, Psychosilk, Moldium, Kinsoul, Nether, Whisper**.
- **Signature Secret (`#6581` Artifact):** Hidden deep inside an Obsidian chamber (sealed behind a **Chaos Destruction** wall using `M2Extras_Chaos`) lies the **Shrine of the Rugged Shovel**—unlocking the ability to dig up **Buried Relic Caches** anywhere in the world!
- **Tension Mechanic:** Resources gathered inside the Caldera count as **Unsecured Haul** until carried back to the Whale Statue Hub (inspired by *Into the Drift*).

---

## 2. How Your 13 Deed Resources + Koda #8312 Power the Economy

### Resource Gathering (Exploration-Driven)
Instead of generic rocks, players discover authentic named nodes matching your Deeds:
- **Tier 1–3 Natural Nodes (Wander & Harvest):**
  - *Organic/Glow:* **Lumileaf**, **Mallo**, **Spikeweed**, **Psychosilk**, **Whisper**
  - *Mineral/Stone:* **Petrified** *(matches Koda #8312's Core!)*, **Bonestone**, **Luster**, **Lunarian**
  - *Volatile/Rare:* **Brimstone**, **Moldium**, **Kinsoul**, **Nether**
- **Excavation Nodes (Unlocked via the Rugged Shovel):** Faint glowing ripples in the *Sands*, *Bog*, and *Ruins* that can only be dug up once you discover/craft the **Shovel**.

### Crafting Progression (Pure Exploration Upgrades)
Players spend gathered Deed resources at the **Whale Sanctuary Forge** (tracked via **ODK Persistence**):
1. **Petrified Compass** (*Petrified + Luster + Whisper*) — Enhances HUD pulse & spatial audio range to detect hidden Artifacts and buried caches.
2. **Ember-Weave Glider** (*Psychosilk + Mallo + Brimstone*, themed after *Cape Of Eternal Burning*) — Upgrades **Gliding** speed, lift, and stamina to reach high *Spires* and floating *Cosmic Dream* outcrops.
3. **Razor Resonance Key** (*Bonestone + Nether + Moldium*, themed after *Occams Razor*) — Shatters **Chaos Destruction** sealed ruin walls guarding deep vaults.
4. **Koda's Pendant Charm** (*Kinsoul + Lunarian + Lumileaf*) — Boosts harvest yield & lets you carry larger **Unsecured Hauls** out of the Caldera.

---

## 3. ApeCoin ($APE) Economy Integration

Keeping day-to-day wandering and crafting **gas-free** in Unreal + **ODK Persistence**, while settling high-value economic actions in **$APE** on **ApeChain** via **Glyph + `BPFL_ODK_WebBrowser`**:

1. **Buried Artifact Minting (`$APE` Sink):**
   - Explorers who uncover rare **Artifact Fragments** (e.g., miniature *Whale Totems*, *Goliath Bone Relics*, *Obsidian Shovel Badges*) can bring them + refined Deed resources to the Whale Altar and pay a small **`$APE` refining/minting fee** to mint an on-chain **ApeChain ERC-1155 Relic** (tradeable on OpenSea/ApeChain).
2. **Expedition Permits & Cosmetics (`$APE` Storefront):**
   - Optional `$APE` purchases in the browser overlay for cosmetic glider trails (*Eternal Burning* embers, *Rainbow Atmos* ribbons), custom scanner chimes, or **Deep Caldera Permits** (higher Tier-3 spawn rates / reduced extraction tax).
3. **Deed & Koda Owner Perks (`ODK Token Gating`):**
   - **Any Otherdeed Expanded holder:** +15% resource yield in matching biome zones & access to the Cartographer's Overlook.
   - **Koda holder (or Koda #8312):** Free **Caldera Vault** access + reduced `$APE` refining fees at the Whale Altar.
4. **Discovery Bounties (`$APE` Pool):**
   - A portion of `$APE` fees funds rotating **First-Finder / Weekly Codex Bounties** (e.g., first players to excavate all 15 Deed Monuments or solve the Goliath Ridge riddle earn `$APE` payouts).

---

## 4. Suggested MVP Build Order (Inside `ODK Boneyard Template`)

1. **Whitebox the 4-Zone Map (UE5.5 Landscape):** Place Whale Statue Hub in the center + 3 surrounding biome wings (~500m x 500m total so landmarks are always visible).
2. **Wire Core Exploration Loop:** `BP_DeedResourceNode` (`ODK Interaction` + Niagara glow + spatial audio) -> **ODK Persistence** inventory (`ReadJsonObjectValue` / `ReadIntValue`) -> `WBP_Example_HUD` resource & discovery tracker.
3. **Add Traversal & Secrets:** Configure **Gliding** off *Spires*, **Grinding** along *Mycelium/Root* tendrils, and 2–3 **Chaos Destruction** walls (`M2Extras_Chaos`).
4. **Place Koda #8312 NPC & Crafting Bench:** Add `BP_ODK_NPCSpawner_Base` / `NPC Station` at the Whale Statue + Blueprint crafting bench upgrading Compass, Glider, and Keys.
5. **Connect `$APE` & Token Gating:** Wire `Token Gating` for Koda/Otherdeed perks and `BPFL_ODK_WebBrowser` to your ApeChain ERC-1155 / Glyph minting page.
