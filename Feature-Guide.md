# Feature guide

### Choose a dither mode
Use Dither's mode menu to compare Bayer, directional 2×2 patterns, quasi-random, true blue noise or genuine error diffusion (Floyd–Steinberg, Atkinson, Sierra Lite). Set integer pixel size from 1–128 px. Blue noise and GPU patterns are different from CPU error diffusion; test cost at the desired output resolution.

### Try historical compression
Retro Codec retains the original shader RPZA mode. Optional FFmpeg integration provides actual encode/decode pipelines for H.263, MPEG-4 Part 2, Cinepak, Sorenson Video 1, Microsoft Video 1, FLV1, MPEG-1 and Motion JPEG. The option is off by default; use the native codec guide to enable it. It is not a full recreation of a specific historical camera/container format.

### Add a VHS status display
The optional VCR/camcorder-style OSD is composited after the upstream tape distortion, with transport status, tape speed, channel and a simulated counter. It defaults off. Change only the OSD controls when the existing VHS look should remain intact.

### Control effects live
Every fork filter instance exposes **Enable effect** and **Disable effect** in OBS Settings → Hotkeys. Assign both to the same key for toggling or bind them independently. No default bindings are assigned; OBS saves them with the scene collection. Use a private test scene before assigning live shortcuts.

## Detailed references

- [README](https://github.com/myrqyry/obs-retro-effects/blob/65a32490b610a262681a60b02e3ba08954f72c75/README.md)
- [NATIVE CODECS](https://github.com/myrqyry/obs-retro-effects/blob/65a32490b610a262681a60b02e3ba08954f72c75/docs/NATIVE_CODECS.md)
- [SHOWCASE](https://github.com/myrqyry/obs-retro-effects/blob/65a32490b610a262681a60b02e3ba08954f72c75/docs/SHOWCASE.md)

---

Documented against [public source 65a3249](https://github.com/myrqyry/obs-retro-effects/tree/65a32490b610a262681a60b02e3ba08954f72c75) (checked 2026-12-12). For current build requirements, consult the [repository README](https://github.com/myrqyry/obs-retro-effects/blob/main/README.md).
