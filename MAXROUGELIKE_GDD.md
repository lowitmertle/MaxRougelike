# MAXROUGELIKE — GAME DESIGN DOCUMENT (GDD) & CONTEXT FILE
Drop this file in the repository root as `MAXROUGELIKE_GDD.md` so any Antigravity agent can read it alongside `AGENT_LOG.md` with zero prior chat context.

---

## 1. Project Identity & Scope
- **Title:** MaxRougelike (local HTML/JS browser game in repo folder)
- **Branding / Stamps:** `MAXTEL 2026` (never use `WABI-SABI 2026` or `TEAM STEFAN 2026` stamps in this game)
- **Reference Only:** Team Stefan Pokédex HTML is strictly a UI/CRT/holo/inspect reference. Do **not** merge its peer roster into MaxRougelike.
- **Continuity Protocol:** Agents must read `AGENT_LOG.md` first, update **Done / In Progress / Next Up / Decisions & Quirks** per milestone and before hitting quota, and mirror any locked balance changes into this GDD.
- **Trainers & Pairings:**
  - **Marcel** — Salamence | Stamp: `MAXTEL 2026` / `CERTIFIED MENACE` | Sign-off: `Happy Holidays` | Note: High-altitude menace taking scenic routes through boss fights with script-held backups and stubbornness.
  - **Maxine** — Dragonite | Stamp: `MAXTEL 2026` / `UNSTOPPABLE CO-OP` | Sign-off: `Happy Holidays` | Note: Cozy powerhouse on paper, showing up with bandaged wings, eyebags, and zero chill about carrying the party.

---

## 2. Folder, Asset & Audio Rules
- **Local assets expected in repo folder:** `images/`, `gifs/`, `trainer sprites/` (verify exact filenames/casing locally; no external asset re-fetching).
- **Trainer sprites:** `{MARCEL|MAXINE}_{DEFAULT|TALKING|CONFUSED}.png` plus bust/pose variations (`trainercard_bust*` where present).
- **Naming override:** Rename `Oranguru` → `Instruct` across UI, labels, data, and tooltips (guard legacy fallback paths).
- **GIF roster ingestion:** Register all Pokémon present in `gifs/`; treat `f` or alternate variants as random roll variations of that species.
- **Audio safety:** Audio folder may **not** exist yet. Keep Web Audio synth SFX fallbacks (including a card-shuffle sound on discard-and-draw) and guard optional MP3 cry/BGM paths so missing files never break or spam 404s.
- **Backgrounds:** Do **not** use repeating tileset backgrounds. Use clean layered CSS gradient/SVG biome backdrops with matching lighting tints (forest, cove, cave, volcano, night city).

---

## 3. Visual Direction & Theme Parity
- **No TCG card frames:** Replace hand/pile TCG borders with sprite/cropped-art tokens + clean role/type glyphs.
- **Light / Dark mode toggle:** Support both modes cleanly; ensure menus, modals, and cards actually switch surfaces in Light Mode (no stuck dark menu cards).
- **HUD & Layout:**
  - 3×3 flattened green oval arena, row-based `z-index` depth sorting, drag-and-drop ally formation (col 2 = `FRONT` for `Physical`; `Special` fires ranged).
  - Attack Points = `💥` inside Pokémon nameplates; Berry PP = `🍓`.
  - Hover stat/info popup anchored **directly above** the hovered Pokémon (viewport-clamped so it never clips off the arena edges).
  - Multiplier / damage-formula bar placed **below** the hand so hover-enlarged tokens never cover it.
  - Uncapped run consumables + hoverable active-relic/buff dock.
  - Right-docked **Instants / Temp Buff** tray (`THIS TURN`, `NEXT TURN`, `N TURNS`) with hover tooltips showing exact duration & modifiers.
  - Top-of-arena companion bust tip callouts (interactive on item hover, low PP, boss intros, camp beats).
  - In-world status badges: `BUFF`, `PERK`, `DR`, `BLOCK` + red outline & pulsing aura on `ENRAGED` enemies.
  - Balatro-style juice: hitstop/screen-shake, floating damage/mult popups, burst particles, staggered draw reveal, riffle/stack shuffle animation, optional `1×`/`2×` speed toggle.

---

## 4. Final Item Taxonomy & Visual Sheen (4 Tiers)
Deprecate the old separate 10-species "Prism Relics" Full-Art lock system so naming never collides with the `PRISM` aura/stone.

| Category | Tag | Visual Finish | Duration / Scope | Consumed? |
| :--- | :---: | :--- | :--- | :---: |
| **Consumables** | `[CONSUMABLE]` | Matte / flat border | One-shot immediate effect (target ally or party) | Yes |
| **Instants** | `[INSTANT]` | Matte + turn pill (`THIS TURN` / `NEXT TURN` / `N TURNS`) | Temporary buff in right-docked tray | Yes |
| **Perks** | `[PERK]` | Metallic gold/teal sheen | Passive bonus for the entire run (Active Dock) | No |
| **Relics** | `[RELIC]` | Shimmer border | Balatro-style global party Joker (**max 3 pre-run**, **uncapped in-run**, stackable `×2`/`×3`) | No |

### Initial Item Roster
- **Consumables (`[CONSUMABLE]` — Matte; never label as `[USE]`):**
  - `Berry Juice` 🧃 — Restore `+2 🍓 PP` to all active allies.
  - `Quick Revive` 💊 — Revive 1 fainted ally at `50%` HP (**Ends Turn**).
- **Instants (`[INSTANT]` — Matte + Turn Pill):**
  - `Lucky Coin` 🪙 — `+1` extra coin flip (`NEXT TURN`).
  - `Double-Flip Mint` 🎲 — `2×` coin-flip rounds (`NEXT TURN`, 6 flips).
  - `Smoke Screen` 💨 — Party `BLOCK` (`1T`, negate next hit).
  - `Guard Spec` 🛡️ — `+35% DR` to front-row allies (`THIS TURN`).
  - `Focus Lens` 🎯 — Next attack ignores `50%` DEF/SP.DEF + `+20%` crit (`THIS TURN`).
- **Perks (`[PERK]` — Metallic Sheen):**
  - `Coin Purse` 💰 — `+1` bonus coin flip every Boss/E5 encounter.
  - `Berry Pouch` 🧺 — `+1` max `🍓 PP` on all active allies.
  - `Stone Chisel` ⛏️ — `+20%` wild Aura spawn rate in Chance Encounters.
  - `Tactician Badge` 🎖️ — `+15%` DMG on type-advantaged attacks.
  - `Scavenger Ring` 💍 — `+30%` PokéCoins from wave clears & boss drops.
  - `Glass Cannon Core` 🔮 — `+0.35×` global DMG mult, `-15%` ally max HP.
- **Relics (`[RELIC]` — Shimmer Border, 1 per Ally):**
  - `Leftovers` 🍎 — Heal `8%` max HP at end of every turn.
  - `Focus Sash` 🎗️ — Survive a fatal hit at `1 HP` (once per encounter).
  - `Choice Band` 🎀 — `+1.35×` Physical DMG (`ATK` moves only).
  - `Choice Specs` 👓 — `+1.35×` Special DMG (`SP.ATK` moves only).
  - `Rocky Helmet` 🪖 — Reflect `20%` of contact/physical damage taken.
  - `Eviolite` 💎 — `+1.35×` DEF & SP.DEF if `evoStage < maxStage`.

---

## 5. Core Combat Loop (3-Coin AP + PP)
- **Attack cards removed:** Attacks are no longer drawn as cards.
- **Turn-start flip (Manual):** Flip **3 coins** inside a blurred full-screen overlay with each target Pokémon's sprite/name anchored above its coin to award Attack Points (`💥`).
- **Turn-start flip (Autobattle ON):** Dock/compact the 3-coin flip animation into the **top-right corner** of the screen (no full-screen blur or input lock) so combat flows uninterrupted while still showing `💥` AP rolls.
- **Executing attacks:** Click an ally's attack action to spend `1 💥` + Berry `🍓` PP.
- **Double-Flip Mint:** Rolls `2×` coin-flip rounds (6 total flips) at the start of next turn.
- **Tooltip accuracy:** Audit every item description so turn-ending effects (e.g., **Quick Revive**) are explicitly stated.
- **KO & End states:** Auto-swap next living bench ally on KO (resync active IDs/hand; check Ditto/Instruct/Revive edge cases); clear `ranchTimers` on tab switch; add Defeat & Victory screens.

---

## 6. Wild Pool, Collectibles, Dungeons, Onboarding & Shop
- **Wild pool vs. ownership:** Remove the 22-mon core roster split. All `GIF_CATALOG` Pokémon (~900) are **wild-encounterable & catchable** across Campaign, Endless, and Chance Encounters—**not** pre-owned at start.
- **Collectibles & locked masking:** Include a dedicated **Aura Stones** tray in Collectibles separate from Pokémon and items. Locked Pokémon, Consumables, Instants, Perks, Relics, and Aura Stones still display their **name**, with their **description/effect** masked as `???` until first-seen/unlocked.
- **User creation screen:**
  1. Choose trainer (`Marcel` or `Maxine`).
  2. Choose preset starter pool (`Fire`, `Water`, `Grass`) containing **Basic (`evoStage === 1`) Pokémon only** + basic Consumables/Instants.
- **Multi-Dungeon Campaign:** Escalating sequential dungeons (Forest → Cove → Cave → Volcano → Night City); fixed cadence per dungeon: **E1 = 1 enemy**, **E5 = Dungeon Boss (enraged + adds)**.
- **Shop:** Sells only **locked** Pokémon (respecting `evoLineId` gates), Consumables, Instants, Perks, and Relics for PokéCoins.

---

## 7. Stats, Types, Berries & Evolution Lines
- **Canon typing & berries:** Use original Pokémon types and a full type chart; rename/recategorize berries by type with emoji + plain-English effect text (e.g., Water = `💧`, Fire = `🔥`, Grass = `🍃`; no TCG berry art).
- **Stat-driven combat:** Every Pokémon has `HP`, `ATK`, `DEF`, `SP.DEF`, and `Physical` / `Special` move typing.
- **Hover stat window:** Show compact stats on hover, e.g.: `100HP | SP.DEF 1.5x | DEF 1.25x | ATK 1.5x`, plus the active aura name if present.
- **Leveling & Ranch sync:** Award XP on clears/bosses synced between Campaign and **Ranch** (`localStorage`).
- **Evolution-line gate:** Track `evoLineId` + `evoStage`. Block **Ranch capture** and **Shop purchase** if the player owns any member of that line at `>=` the target's stage (e.g., owning Bulbasaur blocks Ivysaur/Venusaur).

### Evolution & Mega Multipliers Table
| Line Type / State | Multiplier Rule | Notes |
| :--- | :--- | :--- |
| **No evolution (standalone)** | `2.0x` on primary trait(s) | Baseline power for single-stage species |
| **Multi-stage evo line** | Linear progression (`2x/2` → `2x/1` intent) | Document exact tier weights in `AGENT_LOG.md` so stats stay balanced |
| **Mega toggle** | `2.5x` boost | **Max 1 Mega per run** across the entire party |

---

## 8. Auras, Visual Outlines, Aura Stones & Evolution Cutscene
- **Chance-encounter only:** Wild Pokémon can roll normal or one of 12 auras; **only capturable in chance encounters**. **Defeating** any aura Pokémon also drops 1 matching **Aura Stone**.
- **Visual aura rendering:** Draw a colored aura outline/glow around the Pokémon sprite matching its aura color, and include the **aura name** inside the hover stat/info window.
- **Capture & strip rule:** Capturing an aura Pokémon **strips the aura** from the caught unit (no double-dipping) and drops 1 matching **Aura Stone**.
- **5-slot stone tray:** Each Pokémon has **5 stone slots** below its health card. Empty slots render a greyed placeholder stone (`🪨`); slotted stones display their aura emoji and apply their effect.

### Aura & Aura Stone Reference Table
| Aura / Stone | Emoji | Outline / Tint Hint | Primary Effect | Multiplier / Value |
| :--- | :---: | :--- | :--- | :--- |
| **PRISM** | 🌈 | Iridescent / rainbow | Crit / mult splash | `1.35x` dmg, `+15%` crit |
| **BLAZING** | 🔥 | Fiery orange-red | Burn DoT on hit | `1.30x` Fire/ATK, `10%` max-HP burn |
| **ETHEREAL** | 👻 | Spectral violet-cyan | Phase / dodge chance | `1.30x` Sp.ATK, `20%` evade |
| **CHAINING** | ⛓️ | Electric-steel cyan | Arcs to adjacent foe | `1.20x` dmg, `40%` splash |
| **VOLTAIC** | ⚡ | Bright amber-yellow | Extra AP / speed edge | `1.25x` dmg, `+1` bonus AP chance |
| **GLACIAL** | ❄️ | Ice blue | Slow / guard trim | `1.25x` dmg, `-20%` foe ATK (1t) |
| **VENOMOUS** | ☠️ | Toxic purple-green | Stacking poison | `1.20x` dmg, `+2` poison stacks |
| **SOLAR** | ☀️ | Radiant gold | Life-siphon on attack | `1.25x` dmg, heal `15%` dealt |
| **VOID** | 🕳️ | Deep indigo-black | DEF/SP.DEF pierce | `1.30x` dmg, ignores `50%` armor |
| **MIRROR** | 🪞 | Silver-chrome | Partial counter-reflect | `1.20x` dmg, reflect `25%` taken |
| **GILDED** | ✨ | Warm metallic gold | Bonus PokéCoins | `1.20x` dmg, `+25%` coins |
| **TEMPEST** | 🌪️ | Storm teal-slate | Multi-hit / recoil-lite | `1.35x` dmg, `5%` self-chip |

- **Stacking & Hover Math:** Instants, Consumables, Perks, Relics (same type on same ally), and Aura Stones all stack (`×2`, `×3`, etc.) with combined math shown on hover tooltips, `#statHoverCard`, `#deckPokeInspector`, and `#ranchInspector`. Smoke Screen stacks negate 1 enemy hit per stack. Aura Stone caps: `burnPct ≤ 30%`, `splash ≤ 95%`, `slowPct ≤ 55%`, `evade ≤ 65%`, `pierce ≤ 85%`.
- **Relic Stacking (Global Balatro Jokers):** Relics buff the entire party (`max 3` starting pre-run, **uncapped in-run**). Duplicates stack (`choice_band`/`choice_specs`: `1.35^N`, `leftovers`: `8%×N` HP/turn capped `50%`, `rocky_helmet`: `20%×N` reflect capped `80%`, `focus_sash`: `N` lethal saves/wave, `eviolite`: `1.35^N` DEF/SP.DEF).

### Evolution Sequence VFX (`playEvolutionCutscene`)
1. **Anticipation & Focus:** Backdrop blur/dim spotlights the evolving Pokémon + rising Web Audio tension chime.
2. **Silhouette Flash Cycle:** Accelerating white silhouette swap (`brightness(0) invert(1)`) between old and new sprites behind a starburst cone.
3. **Climax Flash & Shake:** Full-screen white-gold radial burst (`mix-blend-mode: screen`), hitstop, screen shake, radial sparkle/shard explosion, and evolving fanfare chord.
4. **Reveal & Stat Pop:** Hold on new sprite with golden shine sweep, `OLD evolved into NEW!`, and animated stat/multiplier deltas. Support click/Space skip after climax and clean up all DOM/timers on close.