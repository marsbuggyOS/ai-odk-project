# 01 — Otherside ODK Architecture & Building Detailed Worlds Without MML

## 1. Engine & Platform Stack

- **Otherside Development Kit (ODK)** runs on top of the **World Builder** platform (built with **MSquared / M²**) using a customized, **Blueprint-only version of Unreal Engine 5.5** (migrated in ODK v9.x; ODK v10.0 maps to MSquared v40.0.0).
- **Content Format ("Mod"):** When you publish from the ODK Unreal Editor (`Upload Content`), your project is cooked, packaged, and uploaded as a **Mod** on the Otherside dashboard. Only cooked assets are stored on the platform—keep your raw project under your own Git/Perforce source control.

---

## 2. Building Detailed Worlds Without MML

You **do not** need to write MML (Metaverse Markup Language) to build rich, detailed worlds in Otherside:

- **What MML is for:** MML is an HTML-like 3D markup language used primarily for lightweight web-first UGC, the AI-assisted *Otherside Vibe Maker*, and cross-world interoperable avatar/object definitions (`<m-character>`, etc.).
- **What Full ODK Unreal Worlds give you instead:** Because the ODK runs inside Unreal Engine 5.5, you can build your entire environment, props, terrain, and gameplay natively in Unreal using:
  - Detailed **Static Meshes** & **Skeletal Meshes** (imported from Blender/Maya/Fab/Quixel, using Unreal PBR materials)
  - **Landscapes** & **Foliage** for organic wandering terrain
  - Custom **Lighting**, **Post-Processing**, **Volumetric Fog / Sky Atmosphere**, and **Spatial Audio**
  - **Niagara VFX** (portals, wisps, dust motes, glowing clues, environmental ambience)
  - **Chaos Destruction** (experimental in ODK v10 via `M2Extras_Chaos` for breakable walls/ruins)
  - **Unreal Blueprints** for all exploration, puzzle, pickup, and HUD mechanics
- **Where MML still touches the platform (under the hood):** Player avatars (like BAYC, MAYC, Meebits, Moonbirds, Voyagers, and Kodas) are loaded dynamically at runtime via the **Carnival** renderer from token GLB/MML definitions so visitors can bring their own characters into your world—you don't have to author MML for your world geometry or gameplay.

---

## 3. Critical Differences from Native Unreal Engine

Because uploaded ODK content is dynamically loaded into a shared, prebuilt runtime client designed for massive concurrency (thousands of CCU), several native Unreal Engine rules change:

1. **Blueprint-Only (No C++ / No Custom Plugins):**
   - You **cannot** add or modify C++ source code or use bespoke precompiled C++ plugins.
   - All game logic must be built using Blueprints, Materials, Meshes, Textures, Audio, Niagara, and the pre-installed ODK/M² plugins.
   - Engine content is read-only and several Project Settings are locked/hidden.
2. **Morpheus Networking Replaces Native Unreal Networking:**
   - Standard `NetDriver` assumptions do not apply out of the box.
   - **Not all native Unreal actors can be networked.** Networked actors must inherit from Morpheus base classes (e.g., `AMorpheusActor`, `MorpheusPawnActor`; player characters inherit from `M2M_CharacterBase` -> `BP_Origin_PlayerCharacter`).
   - **RPC Object Reference Rule:** RPC arguments work similarly to standard Unreal *except* any object reference passed in an RPC must reference a **Morpheus Actor** or **Morpheus Actor Component** (not arbitrary native actors).
3. **Network Levels (Foreground / Midground / Background) & Crowd LOD:**
   - Morpheus splits players/entities by distance and concurrency budget:
     - **LOD 0 (Foreground / Nearby):** Only the local player and the closest nearby players (controlled via settings like `NumInLOD0`) run as full Unreal Render Target Actors with full skeletal meshes, collisions, and attached components.
     - **Crowd Rendering / LOD 1 (Midground/Background):** Distant players swap to lightweight instanced animated crowd members via the **Carnival** / **SkeletalCrowd** system.
   - **RPC & Replication Caveats:** `NetMulticast` RPCs only propagate to clients that have the `AMorpheusActor` in their **foreground network level**. For lightweight synced states, prefer **replicated properties + `OnRep` callbacks** (e.g., an integer/struct state driving visual swaps on clients) rather than replicating heavy sub-objects.
   - **Actor Pooling:** Morpheus heavily uses **Actor Pooling** to recycle Render Target Actors when players enter/leave LOD 0. If you pool actors in your own world, ensure clean state resets on checkout/return.
4. **Sublevels & Runtime Level Instances:**
   - Replicating actors inside sublevels or dynamically loaded runtime level instances requires server and clients to load the exact same level at the exact same transform with matching level name overrides so network path resolution stays aligned.

---

## 4. Asset, Material & Performance Guidelines

### Asset & Material Specs (Cross-World / Prop & Avatar Standards)
- **Shading Model:** Physically Based Rendering (PBR).
- **Textures:** Max resolution **2048 x 2048** (`.JPG` or `.PNG`).
  - **BaseColor (BC):** sRGB.
  - **Normal (N):** Linear.
  - **ORM (Occlusion / Roughness / Metalness):** Pack all three grayscale channels into one linear texture to cut memory & draw calls.
  - **Emissive (E):** sRGB, used sparingly for genuine glowing accents (avoid overusing expensive emissives across large scenes).
- **GLB Limits (for interoperable/runtime-loaded avatars & props):** Max 50,000 tris; hard cap 20 MB on disk (recommended < 10 MB); standard avatar height 1m–2m.

### Performance & Hardware Baselines
- **Target PC Client Spec (M² baseline):** GTX 1080 / Radeon 5700, Intel i7 / AMD Ryzen 9, 8 GB RAM, 4 GB VRAM; target smooth frame rates (30+ FPS minimum under crowd load, avoiding heavy tick logic).
- **Exploration World Optimization Tips:**
  - Keep dense detail in **static meshes, baked/lightmapped or carefully budgeted lighting, LODs, and culling distances** rather than spawning hundreds of replicating Blueprint actors.
  - Use **client-local triggers/visuals** for personal discovery items (or lightweight replicated IDs/bitmasks) so exploration scales cleanly whether 1 player or 500 players are wandering your world.
  - Useful M² debug command for crowd memory profiling: `SkeletalCrowd.Debug.DumpMemoryUsage --verbose`.
  - Check **Morpheus Inspector** in-editor to inspect network foreground/background state transitions during multiplayer testing.
