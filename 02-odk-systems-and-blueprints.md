# 02 — ODK Systems, Blueprints & Workflow Reference

## 1. Version & Upgrade Context

| ODK Version | MSquared Version | Notable Highlights |
|---|---|---|
| **ODK v7.0** | v34 | Early World Builder baseline |
| **ODK v8.2** | v37.0.0 | Pre-UE5.5 transition |
| **ODK v9.0 – v9.4** | v38.1.2 – v38.1.3 | **Unreal Engine 5.5 migration**, UI/settings updates, token gating updates |
| **ODK v10.0** | v40.0.0 | Simplification & hardening; adds experimental **NPCs**, **Replicated Vehicles**, and **Chaos Destruction**; deprecates older Bubbles Template (moved to optional plugin) |

> **Doc Tip:** Always check both **ODK Breaking Changes** and **MSquared Platform Breaking Changes** when upgrading versions. You can browse extracted Blueprint nodes for v10 at `https://odk-blueprints.o7e.dev/v10`, and append `.md` to many `docs.otherside.xyz` URLs for raw markdown.

---

## 2. Project Lifecycle: Setup -> Test -> Publish

1. **Install Unified Otherside Launcher** from the Otherside creator dashboard and sign in with your whitelisted/creator account.
2. **Start from a Template:** Recommended starter is the **ODK Boneyard Template** (stored inside the ODK plugin/templates), which includes working examples like `ExampleMap`, pickups (`BP_ODK_PickupExample`), HUD (`WBP_Example_HUD`), and web links.
3. **Iterate & Test Locally:** Use Unreal's **Play-In-Editor (PIE)** to test traversal, interactions, UI, and triggers locally.
4. **Upload Content (Cook & Package):**
   - Click **Upload Content** in the editor toolbar.
   - Add a description and select only the **levels** you want to cook (fewer levels = faster upload; subsequent uploads skip unchanged cooked assets).
   - Authenticate in browser on first upload; monitor progress in the modal.
5. **Manage & Launch Mod:**
   - First upload creates a **Mod**; future uploads create new versions of that Mod.
   - Click **View upload in dashboard** -> **Launch (🚀)** to spin up a live playable world.
   - Worlds can be configured to transition to an **inactive** state instead of auto-deleting when a session timer ends, preserving configuration between tests.

---

## 3. Core ODK Blueprint Modules & Naming Conventions

Standard prefixes across the ODK Plugin:
- `BP_` — Blueprint Actor / Pawn / Service classes
- `BPMC_` — Blueprint Morpheus Component (networked actor components)
- `BPFL_` — Blueprint Function Library (static helper nodes)
- `BPE_` — Blueprint Enum
- `WBP_` — Widget Blueprint (UMG UI/HUD)

### Key ODK Systems for Exploration Games

#### A. ODK Interaction & Input Management
- **ODK Interaction:** Component-based interaction framework dropped onto world actors to make meshes targetable/interactable (proximity or ray/line-trace triggers + on-screen prompt bindings).
- **ODK Input Management:** Handles customizable input actions and keybindings cleanly alongside the ODK character/overlay controls.

#### B. Persistence System (Saving Discovery Progress!)
- Built on M² backend key-value storage so players keep their exploration progress across sessions:
  - **Read functions:** `ReadIntValue`, `ReadStringValue`, `ReadMultipleStringValues`, `ReadJsonObjectValue`
  - **Interest/Listeners:** `RegisterIntValueInterest`, `RegisterJsonValueInterest`
  - **Scoping:** Supports **World**-scoped persistence (only players within that specific world/instance access/modify those keys) as well as player-linked progression.
  - *Design pattern:* Pack discovered landmarks/relics into integer bitmasks or a compact JSON progress object per player so returning explorers keep every secret they found.

#### C. Collectibles, Pickups & Player Profile Overlay
- **Example Blueprint:** `BP_ODK_PickupExample` in the Boneyard template shows how in-world collectibles (coins, badges, "Feels", items) are picked up and granted.
- **Global Profile / Inventory Overlay:** Players press **`P`** or **`TAB`** to open the Chromium-embedded Otherside profile overlay (`BP_ODK_WebBrowserWorldService`, `BPFL_ODK_WebBrowser`), tracking avatars, emotes, badges, and earned items.
- **Custom HUD:** `WBP_Example_HUD` is the baseline UMG widget for adding your own compass, discovery counter, area-name banners, or clue journal.

#### D. Movement Modes (Traversal Variety)
- ODK separates locomotion into modular **Movement Modes**:
  - **Walking / Running**
  - **Gliding** (great for jumping off cliffs/ruins and spotting hidden landmarks from above)
  - **Grinding** (roots, energy rails, ancient vines, or crystal pathways)
- Extendable for custom traversal puzzles.

#### E. Token Gating (Rewarding Koda & Otherdeed Holders)
- **How Authentication Works:** Players sign in via **Glyph** (Privy-backed email/social + self-custodial wallet) and link external wallets (e.g., MetaMask) in their WebApp profile.
- **In-World Gating:** The ODK **Token Gating** module checks wallet/profile entitlements against ERC-721 / ERC-1155 contracts.
- **Use in Exploration Games:** Place collision volumes or special shrines/portals that react to holders of **Kodas**, **Otherdeed Expanded**, or specific badges—while keeping the main exploration loop open to *everyone*!
- *(If you ever launch a custom NFT collection for avatars/items, register it via `otherside.xyz/avatars/intake-request`.)*

#### F. Avatars & Emotes
- **Components:** `BPMC_ODK_AvatarComponent`, `BPMC_ODK_EmotesComponent`, `BPE_ODK_AvatarTypes`, `Replicated Capsule Component`.
- **Native Support:** BAYC, MAYC, Meebits, Moonbirds, Voyagers, and **Kodas** (Kodas and Moonbirds even have dedicated **custom Animation Blueprints** in the ODK).

#### G. ODK v10 Experimental Features
1. **NPCs:**
   - `BPM_ODK_NPCSingleton` manages NPCs across the world.
   - **NPC Spawners:** `BP_ODK_NPCSpawner_Base` (Single, Radius, and Station User variants).
   - **NPC Stations:** Waypoint movement, idle behaviors, and emote reactions—ideal for placing wandering Kodas/scholars/merchants who give clues!
   - **Worker Clients:** Server-backed or editor-configured headless worker instances driving NPCs.
2. **Replicated Vehicles:**
   - Platform-level vehicle replication (`Replicated Vehicles [Experimental]`) for traversing large open landscapes.
3. **Chaos Destruction:**
   - Requires enabling the **`M2Extras_Chaos`** plugin.
   - Enable replication on Geometry Collections and set **`Enable Abandon After Level` = `false`** so clients stay synchronized.
   - Great for crumbling ancient ruins, secret breakable walls, or falling pillars triggered by puzzles/vehicles.

#### H. World Travel & Portals
- Built-in **World Travel** & portal mechanics (demonstrated in `ExampleMap`) allow players to warp between regions or connect your world to other Otherside experiences.

#### I. Otherside Agentic API (Optional External/AI Integration)
- REST endpoints (`GET /api/agents/privy-id`, `GET /api/agents/user-data`, `GET /api/agents/chat`) using the x402 micro-payment challenge protocol (with free developer preview periods) for bots/agents interacting with live worlds like `SWAMP` or `NEXUS`.
