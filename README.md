# VoidOS-Mobile Branding

Custom branding assets for the Void Syndicate GrapheneOS fork.

## Structure

```
branding/
├── bootanimation/     # Boot animation frames (PNG sequence)
├── wallpapers/        # System wallpapers (OLED-optimized)
├── overlays/          # Runtime Resource Overlays (RROs)
│   └── VoidOSTheme/   # System theme overlay (accent colors, etc.)
├── sounds/
│   ├── notifications/ # Notification sounds
│   ├── ringtones/     # Ringtone audio
│   └── ui/            # UI interaction sounds
└── README.md
```

## Color Palette

| Name | Hex | Usage |
|------|-----|-------|
| Void Black | `#0a0a0a` | Primary background (OLED true black) |
| Deep Purple | `#1a0033` | Secondary background, cards |
| Void Cyan | `#00fff7` | Primary accent, highlights |
| Neon Red | `#ff003c` | Warnings, alerts, destructive actions |
| Ghost White | `#e0e0e0` | Primary text |
| Dim Gray | `#666666` | Secondary text |
| Void Purple | `#6600cc` | Buttons, interactive elements |

## Boot Animation Spec
- Format: Android `bootanimation.zip` (PNG frames in `desc.txt` format)
- Resolution: 1440x3120 (Pixel 7 Pro native)
- Theme: Void glitch/digital materialisation sequence
- Duration: ~3-5 seconds loop until boot complete

## Wallpaper Spec
- Format: PNG, OLED-optimized (true black backgrounds)
- Resolution: 1440x3120 minimum
- Variants: 10+ void-themed designs
- Style: Deep purple nebulae, glitch art, circuit patterns, digital void

## Overlay Spec
- System accent colors via RRO (Runtime Resource Overlay)
- Material You color overrides
- Settings app branding text
