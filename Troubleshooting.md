# Troubleshooting

- Missing fork controls: confirm that the installed module is the public fork with matching data resources, not the upstream release.
- Real codecs unavailable: check the optional FFmpeg build and the selected version. Shader RPZA is separate.
- Unexpected performance: compare GPU dither with CPU error diffusion and reduce pixel workload where needed; verify the actual scene.
- Existing custom assets missing: restore from the complete backup; avoid blindly overwriting the data folder.
- Fork runtime validation is Linux-specific. CI build/package passes do not prove all upstream-supported runtime/platform combinations. Report fork-specific bugs to this fork, not upstream.

When reporting a problem, include version, platform, OBS/browser version if relevant, the feature used, and reproducible steps. Redact account identifiers, tokens, private file paths and signed URLs from logs.

[Report an issue](https://github.com/myrqyry/obs-retro-effects/issues)

---

Documented against [public source 65a3249](https://github.com/myrqyry/obs-retro-effects/tree/65a32490b610a262681a60b02e3ba08954f72c75) (checked 2026-12-12). For current build requirements, consult the [repository README](https://github.com/myrqyry/obs-retro-effects/blob/main/README.md).
