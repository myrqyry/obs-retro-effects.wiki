# Getting started

1. Back up your OBS configuration, existing Retro Effects binary and complete data directory, including any custom shaders, fonts and locale files.
2. Obtain or build the public fork for your exact OBS version and platform. The original upstream releases do not contain these fork additions.
3. Close OBS before replacing the module and its matching resources. Do not install the fork and upstream simultaneously; they use the same plugin ID.
4. Restart OBS, add a Retro Effects filter to a test source and verify the effect before using it in Program. The real FFmpeg codec path requires the optional build enabled.

Continue to the [feature guide](https://github.com/myrqyry/obs-retro-effects/wiki/Feature-Guide), or check [troubleshooting](https://github.com/myrqyry/obs-retro-effects/wiki/Troubleshooting).

---

Documented against [public source 65a3249](https://github.com/myrqyry/obs-retro-effects/tree/65a32490b610a262681a60b02e3ba08954f72c75) (checked 2026-12-12). For current build requirements, consult the [repository README](https://github.com/myrqyry/obs-retro-effects/blob/main/README.md).
