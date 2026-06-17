# CYBERPUNK_SNES Palette - 32 Colors for pixel-art skill

Named palette for `scripts/palettes.py` - add to `NAMED_PALETTES` dict.

```python
"CYBERPUNK_SNES": [
    # Backgrounds / UI Chrome (5)
    (0x0A, 0x0E, 0x1A),  # BG_DEEP       - near-black midnight
    (0x11, 0x18, 0x27),  # BG_PANEL      # panel bg
    (0x1A, 0x22, 0x38),  # BG_HOVER      # hover state
    (0x2D, 0x3A, 0x5E),  # BORDER_DIM    # subtle borders
    (0x3D, 0x52, 0x80),  # BORDER_BRIGHT # focus borders

    # Neon Accents - THE LOOK (5)
    (0x00, 0xFF, 0xFF),  # NEON_CYAN     # primary - netrunning, data
    (0xFF, 0x00, 0xAF),  # NEON_MAGENTA  # secondary - combat, chrome
    (0x00, 0xFF, 0x88),  # NEON_GREEN    # success, healing, bio
    (0xFF, 0x66, 0x00),  # NEON_ORANGE   # warning, fire, exploit
    (0xFF, 0xD7, 0x00),  # NEON_GOLD     # legendaries, cosmic drops

    # Character / Chrome Tones (6)
    (0xB8, 0xC5, 0xD6),  # CHROME_SILVER # bare metal
    (0xD4, 0xA5, 0x37),  # CHROME_GOLD   # premium chrome
    (0x0D, 0x11, 0x17),  # CARBON_BLACK  # carbon fiber
    (0xE8, 0xD5, 0xC4),  # SKIN_PALE     # exposed skin
    (0xC9, 0xA6, 0x8C),  # SKIN_DARK     # darker skin tones
    (0x1A, 0x1A, 0x2E),  # DEEP_SHADOW   # outline / deep shadow

    # Text / UI (4)
    (0xE4, 0xE8, 0xF0),  # TEXT_PRIMARY  # main text
    (0x6B, 0x7B, 0x9E),  # TEXT_MUTED    # secondary text
    (0x00, 0xFF, 0xFF),  # TEXT_ACCENT   # links, numbers (alias NEON_CYAN)
    (0xFF, 0x66, 0x00),  # TEXT_WARN     # warnings (alias NEON_ORANGE)

    # Rarity Tint Overlays (10) - used at 15% color-mix on icons
    (0x5A, 0x5A, 0x5A),  # RARITY_SCRAP      # dull grey
    (0xFF, 0xFF, 0xFF),  # RARITY_COMMON     # white
    (0x00, 0xFF, 0x88),  # RARITY_UNCOMMON   # neon green (alias NEON_GREEN)
    (0x00, 0xFF, 0xFF),  # RARITY_RARE       # neon cyan (alias NEON_CYAN)
    (0xFF, 0xD7, 0x00),  # RARITY_LEGENDARY  # gold (alias NEON_GOLD)
    (0xFF, 0x00, 0xAF),  # RARITY_IMMORTAL   # magenta (alias NEON_MAGENTA)
    (0x88, 0x44, 0xFF),  # RARITY_ARCANA     # deep violet
    (0x00, 0x88, 0xFF),  # RARITY_BEYOND     # electric blue
    (0xFF, 0x44, 0xAA),  # RARITY_CELESTIAL  # hot pink
    (0xFF, 0xFF, 0xFF),  # RARITY_COSMIC     # pure white (shimmer via animation)
]

# OKLCH reference for engine/CSS integration:
# BG_DEEP:       oklch(6%  0.02 250)
# BG_PANEL:      oklch(10% 0.02 250)
# BG_HOVER:      oklch(14% 0.03 250)
# BORDER_DIM:    oklch(22% 0.04 250)
# BORDER_BRIGHT: oklch(30% 0.06 250)
# NEON_CYAN:     oklch(72% 0.22 200)
# NEON_MAGENTA:  oklch(58% 0.28 340)
# NEON_GREEN:    oklch(68% 0.20 145)
# NEON_ORANGE:   oklch(62% 0.18 45)
# NEON_GOLD:     oklch(80% 0.15 95)
# CHROME_SILVER: oklch(75% 0.02 250)
# CHROME_GOLD:   oklch(68% 0.12 85)
# CARBON_BLACK:  oklch(8%  0.01 250)
# SKIN_PALE:     oklch(85% 0.04 60)
# SKIN_DARK:     oklch(70% 0.06 55)
# TEXT_PRIMARY:  oklch(90% 0.01 250)
# TEXT_MUTED:    oklch(55% 0.04 250)
```

## Usage with pixel-art skill

```python
from pixel_art import pixel_art

# Convert a concept sketch to CYBERPUNK_SNES palette
pixel_art(
    "concept_kenji.png",
    "kenji_cyberpunk_snes.png",
    preset="snes",           # 4px blocks, adaptive 32 colors
    palette="CYBERPUNK_SNES", # our custom palette
    block=4
)

# Or use arcade preset for bolder look (8px blocks, 16 colors)
pixel_art(
    "concept_vaz.png",
    "vaz_cyberpunk_arcade.png",
    preset="arcade",
    palette="CYBERPUNK_SNES",
    block=8
)
```

## Animation Scenes (for pixel_art_video)

| Scene | Use For |
|-------|---------|
| `urban` | Rain + neon pulse - district maps, city backgrounds |
| `night` | Stars + fireflies - cyberspace / deep net scenes |
| `magic` | Sparkles + fireflies - chip install, legendary drops |
| `storm` | Rain + lightning - boss intros, combat transitions |
| `fire` | Embers + sparkles - flamethrower, explosion effects |
| `snow` | Snowflakes - cryo zones, ice-themed areas |

```python
from pixel_art_video import pixel_art_video

# Animate district map with rain + neon
pixel_art_video(
    "district_map.png",
    "district_map_animated.mp4",
    scene="urban",
    duration=8,
    fps=15,
    seed=42,
    export_gif=True,
)
```