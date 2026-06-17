# Cyberpunk Idle RPG — Game Design & Pixel Art Spec

**Working Title:** `NEON DRIFT` (or `TASKBAR RUNNER`, `SYSTEM SHOCK: IDLE`, `CHROME DREAMS`)
**Inspiration:** TBH Task Bar Hero — compact taskbar idle RPG, auto-battler, class/skill/item mixing, cube system, 500+ items, 10 rarity tiers
**Target:** Steam release, Free-to-Play + cosmetic/class DLC
**Platform:** Windows (taskbar overlay), Steam Deck verified

---

## Core Loop (TBH-inspired, cyberpunk reskin)

| TBH Element | Cyberpunk Reskin |
|-------------|------------------|
| Adorable pixel heroes | **Edgy chrome operatives** — netrunners, solos, fixers, techies |
| Taskbar window | **System-tray "deck" UI** — 400×60px horizontal, always-on-top |
| Auto-battle log | **Combat feed** — `[22:41] SOLO_77 crits CORPO_SEC for 2.4k (PLASMA)` |
| Classes (Priest/Hunter/Slayer) | **Archetypes** — Netrunner (hack), Solo (combat), Techie (craft), Fixer (trade) |
| Cube System (stat mods) | **CHIP SLOTS** — install firmware chips into gear (ARMOR, DECK, CHROME, IMPLANT) |
| 3 Acts × 4 difficulties | **3 DISTRICTS × 4 SECURITY LEVELS** — Combat Zone → Corpo Towers → Black Market → Deep Net |
| 500+ items, 10 rarities | **500+ CHROME/DECKS/IMPLANTS**, rarities: `SCRAP → COMMON → UNCOMMON → RARE → LEGENDARY → IMMORTAL → ARCANA → BEYOND → CELESTIAL → COSMIC` |
| Steam Market trading | **Full Steam Economy** — every chip, deck, chrome piece tradeable |

---

## Visual Direction — Pixel Art Style Guide

### Canvas & Resolution
| Asset Type | Canvas | Scale | Notes |
|------------|--------|-------|-------|
| **Character portraits (taskbar)** | 48×48 px | 1× | Fits 60px taskbar height with 6px margin |
| **Character full sprite (codex)** | 64×64 px | 1× | Idle/attack/hurt frames |
| **Enemy sprites** | 64×64 px | 1× | 4-dir not needed (side-view only) |
| **Chip/Item icons** | 24×24 px | 1× | 16×16 visible + 4px padding |
| **Taskbar UI background** | 400×60 px | 1× | 9-slice scalable |
| **District map (codex)** | 256×192 px | 1× | Isometric-ish, SNES overworld feel |
| **Fullscreen combat (optional)** | 320×180 px | 2× upscale | 16:9, integer scale to 640×360 |

### Palette — **CYBERPUNK SNES** (32 colors, adaptive quantization)

```
# Backgrounds / UI Chrome
BG_DEEP       = #0A0E1A  → oklch(6% 0.02 250)      // near-black midnight
BG_PANEL      = #111827  → oklch(10% 0.02 250)      // panel bg
BG_HOVER      = #1A2238  → oklch(14% 0.03 250)      // hover state
BORDER_DIM    = #2D3A5E  → oklch(22% 0.04 250)      // subtle borders
BORDER_BRIGHT = #3D5280  → oklch(30% 0.06 250)      // focus borders

# Neon Accents (THE LOOK)
NEON_CYAN     = #00FFFF  → oklch(72% 0.22 200)      // primary — netrunning, data
NEON_MAGENTA  = #FF00AF  → oklch(58% 0.28 340)      // secondary — combat, chrome
NEON_GREEN    = #00FF88  → oklch(68% 0.20 145)      // success, healing, bio
NEON_ORANGE   = #FF6600  → oklch(62% 0.18 45)       // warning, fire, exploit
NEON_GOLD     = #FFD700  → oklch(80% 0.15 95)        // legendaries, cosmic drops

# Character / Chrome Tones
CHROME_SILVER = #B8C5D6  → oklch(75% 0.02 250)      // bare metal
CHROME_GOLD   = #D4A537  → oklch(68% 0.12 85)        // premium chrome
CARBON_BLACK  = #0D1117  → oklch(8% 0.01 250)        // carbon fiber
SKIN_PALE     = #E8D5C4  → oklch(85% 0.04 60)        // exposed skin
SKIN_DARK     = #C9A68C  → oklch(70% 0.06 55)        // darker skin tones

# Text / UI
TEXT_PRIMARY  = #E4E8F0  → oklch(90% 0.01 250)      // main text
TEXT_MUTED    = #6B7B9E  → oklch(55% 0.04 250)      // secondary text
TEXT_ACCENT   = #00FFFF  → oklch(72% 0.22 200)      // links, numbers
TEXT_WARN     = #FF6600  → oklch(62% 0.18 45)       // warnings

# Rarity Tint Overlays (applied as color-mix 15% on item icons)
RARITY_SCRAP      = #5A5A5A   // dull grey
RARITY_COMMON     = #FFFFFF   // white
RARITY_UNCOMMON   = #00FF88   // neon green
RARITY_RARE       = #00FFFF   // neon cyan
RARITY_LEGENDARY  = #FFD700   // gold
RARITY_IMMORTAL   = #FF00AF   // magenta
RARITY_ARCANA     = #8844FF   // deep violet
RARITY_BEYOND     = #0088FF   // electric blue
RARITY_CELESTIAL  = #FF44AA   // hot pink
RARITY_COSMIC     = #FFFFFF   // pure white + animated shimmer
```

### Pixel Art Rules (Non-negotiable)
1. **No anti-aliasing** — hard edges only, `image-rendering: pixelated`
2. **Clean clusters** — no single-pixel noise, 2×2 minimum cluster
3. **Consistent light source** — top-left (classic SNES), rim light on right edges for chrome
4. **Outline discipline** — 1px dark outline (`#0A0E1A`) on characters, NO outline on UI chrome
5. **Dithering only on gradients** — sky, neon glow falloff; never on flat surfaces
6. **Palette locking** — every pixel must map to the 32-color table above (quantize post-paint)
7. **Animation frames** — idle: 4-frame breathe (0, 1, 2, 1), attack: 3-frame (windup, hit, recover)

### Archetype Visual Language

| Archetype | Silhouette Key | Chrome Palette | Signature FX |
|-----------|----------------|----------------|--------------|
| **Netrunner** | Lean, cable-dreads, floating deck | Cyan/White/Deep Navy | Data particles, hologram ripples |
| **Solo** | Bulky, shoulder pauldrons, blade | Magenta/Gold/Carbon | Impact sparks, slash trails |
| **Techie** | Tool belt, drone swarm, goggles | Green/Chrome/Orange | Repair sparkles, construct beams |
| **Fixer** | Trench coat, briefcase, contacts | Gold/Teal/White | Credit shimmer, contract glow |

---

## Character Concept Briefs (for FAL generation)

### 1. **KENJI "GHOST" ARASAKA** — Netrunner (Starter)
- **Pose:** 3/4 view, seated, deck projected from wrist, fingers dancing on hardlight keys
- **Chrome:** Neural interface dreadlocks (cyan glow), retinal HUD (scrolling hex), subdermal coolant lines (faint blue)
- **Outfit:** Lightweight synth-leather jacket, collar flared, cable-management loops
- **Palette bias:** Cyan, Deep Navy, White, Chrome Silver
- **Sprite sheets needed:** Idle (4f), Jack-in (6f), Ice-break (5f), Jack-out (3f)

### 2. **VAZ "IRON HEART" KOWALSKI** — Solo (Unlock: District 1 Boss)
- **Pose:** Standing, monomolecular katana resting on shoulder, smart-link targeting reticle in eye
- **Chrome:** Full-arm replacement (matte carbon + gold trim), dermal plating (hex pattern), sandevistan injector (neck)
- **Outfit:** Armored trench coat (tattered), tactical harness, mag-boots
- **Palette bias:** Magenta, Gold, Carbon Black, Chrome Gold
- **Sprite sheets needed:** Idle (4f), Draw (4f), Slash (5f), Sandevistan (6f), Hit (2f)

### 3. **NIX "SCRAPCODE" CHEN** — Techie (Unlock: Craft 50 items)
- **Pose:** Crouched, swarm of 3 micro-drones orbiting, multi-tool unfolded in hand
- **Chrome:** Modular forearm sockets (3 visible), optical zoom eyes (aperture animation), utility belt (glowing pouches)
- **Outfit:** Coveralls (rolled sleeves), tool bandolier, AR goggles (pushed up)
- **Palette bias:** Neon Green, Chrome Silver, Orange, Carbon
- **Sprite sheets needed:** Idle (4f), Deploy Drone (5f), Construct (6f), Repair (4f), Hack (5f)

### 4. **MAYA "FIXER" VOLEK** — Fixer (Unlock: Trade 100 items on Market)
- **Pose:** Leaning on desk, holodisplay floating, credit chip spinning between fingers
- **Chrome:** Subtle — social firmware (pupil dilation control), voice modulator (throat), memory vault (temple)
- **Outfit:** Sharp synthetic suit, kinetic lapel pin, encrypted comms earpiece
- **Palette bias:** Gold, Teal, White, Deep Navy
- **Sprite sheets needed:** Idle (4f), Negotiate (5f), Market Refresh (3f), Contract Sign (4f)

### 5. **UNIT-734 "STRAY"** — Drone Companion (Netrunner pet, Supporter Pack DLC)
- **Pose:** Floating sphere, single scanner eye (aperture), 4 articulated manipulator arms folded
- **Chrome:** Brushed titanium, cyan accent ring, modular hardpoints (3)
- **Palette bias:** White, Chrome Silver, Holographic Cyan, Deep Navy
- **Sprite sheets needed:** Idle hover (4f), Scan (3f), Assist Hack (4f), Recall (3f)

---

## Enemy / Monster Concept Briefs

| Tier | Name | Visual | Palette Bias |
|------|------|--------|--------------|
| **Scrap** | Scav Bot | Rusty box on treads, jury-rigged gun | Carbon, Scrap Grey, Orange |
| **Common** | Corpo Sec | Sleek white armor, stun baton, helmet HUD | White, Cyan, Carbon |
| **Uncommon** | Maelstrom Ganger | Chrome spikes, ripped clothes, rusty cyberarm | Magenta, Rust, Carbon |
| **Rare** | Netwatch Agent | Mirror-visor, monofilament whip, silent steps | Silver, Deep Navy, Cyan |
| **Legendary** | Adam Smasher Mini | Hulking full-body conversion, shoulder cannon | Gold, Carbon, Magenta |
| **Cosmic** | ROGUE AI CORE | Geometric floating polyhedron, reality glitch | Cosmic White, shifting iridescent |

---

## Taskbar UI Layout (400×60px)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ [Portrait 48×48]  [Name/LVL]  [HP ████████░░ 84%]  [XP ████░░░░░░░ 42%]   │
│ [Class Icon]      [ARASAKA]   [NEON GREEN BAR]      [NEON CYAN BAR]        │
│                                                                             │
│ Combat Feed:  [22:41] SOLO_77 crits CORPO_SEC for 2.4k (PLASMA)  [LOOT★]  │
│               [22:40] NETRUNNER decrypted ICE-9  [CHIP: RARE]              │
│               [22:39] TECHIE constructed CHROME_ARM  [LEGENDARY]           │
│                                                                             │
│ [DISTRICT: COMBAT ZONE ▼]  [PAUSE]  [CODEX]  [MARKET]  [SETTINGS ⚙]       │
└─────────────────────────────────────────────────────────────────────────────┘
```

- **Font:** 5×7 pixel font (custom), UI text at 1×, numbers tabular
- **Animation:** Combat feed scrolls up (1 line/sec), XP bar smooth fill, portrait idle breathe
- **Rarity flash:** Loot drop → icon pulses rarity color 3× (200ms each)

---

## District Map (Codex View) — 256×192px Isometric

```
        CORPO TOWERS (Act 2)
           ▲
           │  [SECURITY: MAXIMUM]
           │
BLACK MARKET ◄──┼──► DEEP NET (Act 3)
  (Act 1)       │     [SECURITY: EXTREME]
                │
           COMBAT ZONE (Act 0)
           [SECURITY: LOW]
```

- Animated rain overlay (urban scene)
- Neon billboards pulse (sine wave, 2s period)
- District nodes glow current rarity tier color
- Click → expand to mission list (separate panel)

---

## Chip System (Cube System Reskin)

| Slot Type | Visual | Max Chips | Example Chips |
|-----------|--------|-----------|---------------|
| **DECK** (weapon) | Rectangular card, circuit edge | 3 | `OVERCLOCK +15% SPD`, `ICE_PIERCE 40%`, `STEALTH_UPLINK` |
| **CHROME** (armor) | Hexagonal plate, mounted | 2 | `DERMAL_PLATING +200 HP`, `THERMAL_VENT -30% HEAT` |
| **IMPLANT** (accessory) | Circular, glowing core | 4 | `SANDEVISTAN 0.5s`, `KERENZIKOV AUTO-DODGE`, `TRADE_ALGO +5% VALUE` |
| **FIRMWARE** (global) | Chip die, gold pins | 1 | `AUTO_LOOT RARE+`, `OFFLINE_PROGRESS 200%`, `MARKET_SNIPE` |

- Chips drop from enemies, crafted by Techies, traded on Market
- **Chip quality** = item rarity (Scrap → Cosmic)
- **Installation** = drag chip into slot → confirmation → firmware flash animation

---

## Steam Integration Spec

| Feature | Implementation |
|---------|----------------|
| **Achievements** | 56 total (mirror TBH) — "First Jack-In", "Chrome Collector", "Market Tycoon", "District Clear: Deep Net", "Cosmic Drop" |
| **Trading Cards** | 8 cards (4 archetypes + 4 bosses), foil = animated pixel loop |
| **Market** | Every chip, deck, chrome, implant = tradeable item (Steam Item Def definitions) |
| **Leaderboards** | District clear time, Total Chrome Value, Market Profit, Offline Hours |
| **Rich Presence** | "Jacked into Combat Zone", "Crafting Legendary Deck", "Trading on Market" |
| **Cloud Save** | Full state sync (chars, chips, market listings, district progress) |

---

## Development Phases

### Phase 1 — Vertical Slice (4 weeks)
- [ ] Taskbar UI framework (Windows tray, always-on-top, DPI aware)
- [ ] 1 archetype (Netrunner) + 3 enemies + combat feed
- [ ] Chip system (3 slots, 20 chips)
- [ ] 1 district (Combat Zone) + progression
- [ ] Steam SDK init + 5 achievements
- [ ] **Art deliverable:** 5 character concepts, 10 enemy concepts, UI mockup, 20 chip icons

### Phase 2 — Content Complete (8 weeks)
- [ ] All 4 archetypes + drone companion
- [ ] 50+ enemies across 3 districts × 4 security levels
- [ ] 500+ chips/items, full rarity ladder
- [ ] Crafting (Techie), Market (Fixer), Netrunning minigame (Netrunner), Sandevistan (Solo)
- [ ] Full Steam integration (Market, Leaderboards, Cloud, Cards)
- [ ] **Art deliverable:** All sprites, animations, district maps, UI polish

### Phase 3 — Polish & Launch (4 weeks)
- [ ] Localization (16 langs, TBH parity)
- [ ] Steam Deck verification
- [ ] DLC packs (Classes, Stash, Soundtrack, Supporter)
- [ ] Review build → press → launch
- [ ] Post-launch roadmap (Seasons, New District, PvE Raids)

---

## Asset Generation Checklist (for FAL / Pixel Art Pipeline)

### Characters (5 × 4 poses × 4–6 frames = ~100 sprites)
- [ ] Kenji (Netrunner) — idle, jack-in, ice-break, jack-out
- [ ] Vaz (Solo) — idle, draw, slash, sandevistan, hit
- [ ] Nix (Techie) — idle, deploy, construct, repair, hack
- [ ] Maya (Fixer) — idle, negotiate, market, contract
- [ ] Unit-734 (Drone) — idle, scan, assist, recall

### Enemies (50+ × 2 poses × 2–3 frames = ~300 sprites)
- [ ] 5 tiers × 10 variants per district × 3 districts
- [ ] Boss variants (3 per district) — unique silhouettes

### Items / Chips (500+ icons @ 24×24 = ~500)
- [ ] Decks (80), Chrome (80), Implants (120), Firmware (20)
- [ ] Consumables (50), Crafting mats (50), Quest items (30)
- [ ] Rarity frame overlays (10) — automated overlay

### Environments/UI
- [ ] Taskbar UI (400×60) — 9-slice + states
- [ ] District map (256×192) × 3 + animated rain
- [ ] Codex panels, Market UI, Crafting UI, Settings
- [ ] Steam trading card art (8 × 460×215)

### Animation Loops (for video/GIF export)
- [ ] Character idle breathes (4f, 12fps)
- [ ] Neon pulse (background, 2s loop)
- [ ] Rain overlay (urban scene, 30f)
- [ ] Combat feed scroll demo
- [ ] Chip install firmware flash

---

## FAL Prompt Templates (copy-paste ready)

### Character Portrait (48×48)
```
pixel art character portrait, cyberpunk [ARCHETYPE], [DETAILS], 16-bit SNES style, 48x48 pixels, clean pixel clusters, no anti-aliasing, palette: [PALETTE_BIAS], top-down lighting, hard edges, transparent background
```

### Full Sprite (64×64)
```
pixel art character sprite sheet, cyberpunk [ARCHETYPE], [POSE], 16-bit SNES style, 64x64 pixels, [FRAME_COUNT] frames horizontal, clean pixel clusters, no anti-aliasing, palette: [PALETTE_BIAS], consistent lighting, transparent background
```

### Enemy Sprite (64×64)
```
pixel art enemy sprite, cyberpunk [ENEMY_TYPE], side view, 16-bit SNES style, 64x64 pixels, idle + attack frames, clean pixel clusters, no anti-aliasing, palette: [PALETTE_BIAS], threatening silhouette, transparent background
```

### Item Icon (24×24)
```
pixel art item icon, cyberpunk [CHIP_TYPE], [DESCRIPTION], 16-bit SNES style, 24x24 pixels, clean pixel clusters, no anti-aliasing, palette: [PALETTE_BIAS], centered, transparent background
```

### Taskbar UI (400×60)
```
pixel art UI mockup, cyberpunk taskbar idle RPG, 400x60 pixels, horizontal layout: character portrait left, stats center, combat feed right, neon frame, 16-bit SNES style, palette: BG_DEEP, NEON_CYAN, NEON_MAGENTA, NEON_GREEN, clean pixels, no anti-aliasing
```

### District Map (256×192)
```
pixel art isometric map, cyberpunk city districts, 256x192 pixels, 16-bit SNES style, animated rain, neon billboards, district nodes: Combat Zone, Black Market, Corpo Towers, Deep Net, palette: synthwave cyberpunk, clean pixels, no anti-aliasing
```

---

## Next Steps

1. **Configure FAL API key** in Open Design Settings → AI Providers
2. **Run concept generation** using prompts above (start with 5 character portraits)
3. **Review + iterate** on palette/cluster quality
4. **Generate sprite sheets** for approved concepts
5. **Build vertical slice** in Godot (recommended) or Unity — pixel-perfect, integer scaling only

---

*Document version 1.0 — created for NEON DRIFT vertical slice*
*Palette values in both HEX and OKLCH for CSS/engine integration*

## Provenance

Formalized by Open Design from candidate 34e75710-3aee-4491-8f27-4e04663f46b6.
