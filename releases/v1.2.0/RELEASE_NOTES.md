# Jarvis v1.2.0 (Phase 3A — Floating 3D Avatars Quality Test)

Native Android app **Jarvis** (`com.sandeep.jarvisx`), developed by **Sandeep sir**.
Signed with the same fixed release key so it installs right over `v1.1.0`.

## What's new in Phase 3A
- **Real-3D OpenGL ES 2.0 Avatar Engine:** transparent background (no circle, no box, no badge around characters), custom GLSL shaders with directional lighting, Blinn-Phong specular highlight, **Fresnel rim glow**, soft floating shadow disc, blinking, animated ears/mouths, and squash & stretch synced to live voice audio
- **First 4 quality-test avatars** (remaining 29 will be added after your approval):
  1. **Orb** — 3D dot-hologram Fibonacci sphere with scanning band on Thinking
  2. **Cat** — pointed ears that perk on Listening, glowing inner ears, blinking eyes, whiskers, animated mouth
  3. **Droid** — capsule head, side ear-pods, antenna, curved dark visor, LED eyes, 3-bar audio voice mouth
  4. **Ghost** — scalloped wavy floating skirt, stubby arms, expressive blinking eyes, animated mouth
- **Avatar Picker & Floating Bubble screen** (from Settings or top icon on Home): 1 live interactive 3D preview with Standby/Listening/Thinking/Speaking test buttons, cached offscreen PNG thumbnails, Color Wheel picker, overlay permission button, and size slider (40–80 dp, default 48 dp)
- **Foreground FloatingAvatarService:** hovers over other apps, survives app close, drag anywhere, smooth edge snap, saves position, tap to start/stop voice, long-press menu (Open App / Hide), auto-hides while Jarvis itself is open
- Cleaned up Phase 2 deprecation warnings and added display cutout padding

## SHA-256
`4031ff5eac4e1853f59639f5b1daaa09316b8a3fbffab47c95ed53fa6f5fb063`
