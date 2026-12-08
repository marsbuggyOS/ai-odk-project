# Otherside ODK Exploration Game — Research & Reference Hub

This workspace contains a curated reference library for building a detailed, non-MML exploration game using the **Yuga Labs Otherside Development Kit (ODK)** in **Unreal Engine 5.5** (Blueprint-only / MSquared Morpheus architecture).

## Reference Files

1. **[01-otherside-odk-architecture.md](./research/01-otherside-odk-architecture.md)** — Engine architecture, building detailed worlds **without MML**, Unreal Engine vs. Morpheus networking differences, LOD/crowd rendering, actor pooling, and asset/performance rules.
2. **[02-odk-systems-and-blueprints.md](./research/02-odk-systems-and-blueprints.md)** — Setup & publishing workflow (`Upload Content` -> Mod -> Launch), ODK Plugin modules (`ODK Interaction`, `Persistence`, `Token Gating`, `Movement Modes`, `World Travel`), UI/HUD (`WBP_Example_HUD`), ODK v10 features (NPCs, Replicated Vehicles, Chaos Destruction), and Blueprint API references.
3. **[03-otherside-lore-and-world.md](./research/03-otherside-lore-and-world.md)** — Otherside ecosystem (Koda Nexus, *Into the Drift*, ApeChain, Glyph), Otherdeed Expanded taxonomy (5 Sediments, 29 Environments, 4 Resources, Artifacts, Maras), Kodas, and a template to record your specific Koda & Deed traits.
4. **[04-exploration-game-ideas.md](./research/04-exploration-game-ideas.md)** — Four exploration/discovery game concepts tailored to ODK v10 + a practical UE5 Blueprint architecture blueprint for building a "wandering around, exploring, and finding things" game.
5. **[05-economy-apecoin-and-deed-resources.md](./research/05-economy-apecoin-and-deed-resources.md)** — Designing and wiring an **ApeCoin ($APE) + Deed Resource** economy in ODK (off-chain UE5 Persistence + on-chain ApeChain/Glyph overlay + exploration-first loops).
6. **[06-mars-buggy-world-design.md](./research/06-mars-buggy-world-design.md)** — Custom world, biome map, resource loop, and `$APE` economy built specifically around **Koda #8312** and your **15 Otherdeed Expanded** plots.
7. **[07-nyc-fidi-1to1-sims-odk.md](./research/07-nyc-fidi-1to1-sims-odk.md)** — Concrete 1:1 scale **NYC Financial District** (Wall St / Broad St / Bowling Green) Sims-like game architecture for ODK v10 using NYC Open Data (`MN 01`), OSM, and harvested City Sample assets.

## Official External Portals

- **ODK Documentation:** `https://docs.otherside.xyz` *(Tip: append `.md` to ODK doc page URLs to view raw Markdown)*
- **ODK v10 Blueprint API Index:** `https://odk-blueprints.o7e.dev/v10`
- **MSquared (M²) Platform Docs:** `https://docs.msquared.io`
- **Otherside Main Portal / Avatar Intake:** `https://www.otherside.xyz` / `https://otherside.xyz/avatars/intake-request`

## Note on Your OpenSea Holdings (`Mars_Buggy`)

- Your OpenSea links (`opensea.io/Mars_Buggy/holdings/items?view=grid&collectionSlugs=otherside-koda` and `otherdeed-expanded`) are dynamic client-side pages behind OpenSea's web app, so their live token IDs and traits could not be read automatically without a browser session.
- Once you paste your **Koda ID / traits** and **Otherdeed Expanded IDs** (Environment, Sediment, Resources, Artifacts, Tier), record them in [03-otherside-lore-and-world.md](./research/03-otherside-lore-and-world.md) so we can theme biomes, shrines, collectibles, and Token-Gated Easter eggs directly around your assets.
