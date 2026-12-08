# 05 — Economy Design: ApeCoin ($APE) & Otherdeed Resources

This guide covers how to design and architect a player-driven **ApeCoin ($APE) + Deed Resource** economy for an **exploration & discovery game** built in the Otherside Development Kit (ODK / Unreal Engine 5.5 Blueprints).

---

## 1. How ApeCoin, ApeChain & Deed Resources Fit Together in Otherside

- **ApeChain (Arbitrum Orbit L3):** Uses **$APE** as both the native gas token and ecosystem currency for fast, low-cost on-chain transactions.
- **Glyph (`useglyph.io`):** Handles seamless onboarding (email/X login + embedded self-custodial wallet) and external wallet linking, allowing players to transact without clunky wallet popups.
- **Deed Resources (4 Core Types, Tiers 1–3, N/S/E/W):**
  - **Anima** — magical/energetic essence (*Soma* / research / scanner & relic power)
  - **Ore** — metals (tools, beacons, traversal hardware)
  - **Shard** — crystals/minerals (keys, resonance, shrine activation)
  - **Root** — organic/wood (gliders, bridges, camp structures)
  - Plus **Sediment Fragments** (from the 5 Sediments) and uncraftable **Artifacts** native to rare plots.
- **Inspiration from *Into the Drift*:**
  - **Replenishing Biome Deposits:** Nodes respawn over time and match the Deed's Environment/Sediment.
  - **Unsecured vs. Secured Hauls:** Deep-zone finds can require carrying loot back to a Sanctuary/Bench before it becomes permanently banked.
  - **Landowner / Creator Fees & Crafting Sinks:** Refining, crafting, or accessing specialized benches can charge small $APE fees or resource sinks.

---

## 2. ODK Technical Reality: Off-Chain Gameplay Speed + On-Chain $APE Settlement

On `docs.otherside.xyz`, Blueprints do **not** expose direct arbitrary Solidity RPC execution nodes inside Unreal. Instead, a clean ODK economy splits responsibilities into two synced layers:

### Layer A — Fast In-World Economy (Unreal Blueprints + ODK Persistence)
- **Resource Nodes & Pickups:** Built with `ODK Interaction` + `BP_ODK_PickupExample` patterns. Each resource type/tier is stored per-player via **ODK Persistence** (`ReadIntValue`, `ReadJsonObjectValue`, World-scoped keys).
- **Crafting Benches & Vendors:** Pure Unreal Blueprints (`WBP_Example_HUD` crafting UI) that check Persistence balances, deduct `Anima / Ore / Shard / Root`, and unlock upgrades (Glider tier, Scanner range, Vault keys) instantly with zero gas friction.
- **Token Gating (`Token Gating` module):** Checks the player's connected Glyph/external wallet for **Otherdeed Expanded**, **Koda**, or custom ERC-721/ERC-1155 items to grant in-world perks or unlock gated zones.

### Layer B — Real $APE & On-Chain Assets (ApeChain + Embedded Browser / Backend)
- **Chromium Web Overlay (`BPFL_ODK_WebBrowser` / `BP_ODK_WebBrowserWorldService`):** When a player wants to spend **$APE**, mint a rare crafted Artifact onto ApeChain, buy an Expedition Pass, or trade on a marketplace, open your ApeChain dApp (using **Glyph** + ApeChain Smart Contract Factory / ERC-1155 contracts) directly inside Otherside's built-in browser overlay.
- **Verifying On-Chain Actions Back in Unreal:** Once the player completes the $APE transaction in the overlay, your game reflects the entitlement via **Token Gating** (for minted NFTs/passes) or a signed backend/Persistence sync.

> **Important Guardrail:** Never store trust-critical $APE balances purely on the client. Keep crafting/foraging state in server-authoritative Blueprints + ODK Persistence, and handle all real $APE transfers through ApeChain smart contracts + Glyph.

---

## 3. Exploration-First Economy Loop ("Find Things, Craft Tools, Mint/Trade Rare Finds")

To keep the game feeling like **pure wandering and discovery** (not a tedious clicker grind), tie every resource and $APE interaction directly to **exploring further**:

### Step 1: Wander & Forage Naturally
Place handcrafted UE5 resource deposits in spots that match Otherside's biome logic:
- **Anima** wisps near glowing ruins, shrines, and *Biolume / Mystic* pools.
- **Ore** veins along *Volcanic / Harsh* cliff faces and caves.
- **Shard** clusters inside *Crystal / Spires* chasms and underground grottos.
- **Root** knots inside *Growth / Decay* giant trees and swamp tangles.

### Step 2: Craft Traversal & Discovery Gear (Resource Sink)
Instead of weapons/armor, players spend gathered Deed resources at Campfire/Shrine benches to craft **exploration upgrades**:
- **Root + Anima -> Glide Cloak Upgrades:** Longer glide distance to reach floating/distant islands.
- **Shard + Anima -> Resonance Compass:** Expands the spatial audio & HUD signal ping range for hidden **Artifacts**.
- **Ore + Shard -> Resonance Keys / Seismic Charges:** Opens **Chaos Destruction** cracked walls (`M2Extras_Chaos`) or sealed subterranean vaults.

### Step 3: Risk/Reward "Deep Drift" Zones (Optional Tension)
- **Safe Outer Biomes:** Peaceful wandering; anything picked up is immediately saved to your Persistence inventory.
- **Deep / Chaos Cavern Zones:** High-tier (Tier 3) resources and rare Relic Fragments spawn here, marked as **Unsecured Haul** until you escape back to a Sanctuary Beacon (inspired by *Into the Drift*).

### Step 4: How ApeCoin ($APE) Flows Without Pay-to-Win
1. **Refining & Minting Rare Relics ($APE Sink):** When explorers assemble rare Artifact Fragments found in the world, they can pay a small **$APE** mint/refining fee (via ApeChain ERC-1155 contract in the browser overlay) to mint a permanent, tradeable **Otherside Relic / Collectible** or **Badge**.
2. **Expedition Permits & Cosmetics ($APE Revenue):** Sell optional cosmetic Koda/Explorer charms, custom glider trails, or seasonal "Deep Drift" expedition passes for **$APE**.
3. **Deed-Holder Perks & Yield Synergy (`Token Gating`):**
   - Holding **any Otherdeed Expanded** unlocks a Cartographer Guild camp or small passive discovery bonus.
   - Holding a **Deed matching the active biome** (or holding a **Koda**) unlocks bonus resonance hints, reduced refining fees, or a hidden Sanctuary overlook.
4. **Community Discovery Bounties ($APE Faucet):** First explorers to complete a new zone's Codex or solve a seasonal environmental puzzle earn **$APE** rewards or rare minted Artifacts from the world's treasury pool.

---

## 4. Recommended Data Model (ODK Persistence Starter)

If you use `ReadJsonObjectValue` / `ReadIntValue` per player (World-scoped):
- `anima_count`, `ore_count`, `shard_count`, `root_count` (integers)
- `discovered_mask` (integer bitmask or JSON array of found Artifact/Landmark IDs)
- `gear_tiers` (`glider_tier`, `scanner_tier`, `key_charges`)
- `unsecured_haul` (transient server-side struct cleared on disconnect/fail, banked on reaching a Beacon)
