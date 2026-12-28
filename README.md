# OBS Shaders

Custom shaders for the [OBS ShaderFilter](https://github.com/exeldro/obs-shader-filter) plugin.
Written in HLSL-style `.effect` format.

## Structure

```
shaders/
└── <shader-name>/
    ├── <shader-name>.effect          # base / default version
    ├── <shader-name>-<variant>.effect # tweaked variants
    └── media/
        ├── preview.gif               # static or animated preview
        └── demo.mp4                  # full demo (tracked via Git LFS)
```

Each shader lives in its own folder so all variants and assets stay together.

## Shaders

Each folder under `shaders/` is one effect. `shaders/premium-pack/` holds 150 numbered effects. `shaders/_helpers/helpers.effect` is a paste reference. The plugin does not include it.

### Terminal, Background & Text Scene Shaders

Stack these by scene layer for crisp, animated coding/presentation layouts: apply a **Background** filter to your backdrop source, a **Terminal** filter to the terminal/IDE window capture, and a **Text** filter to OBS Text overlays.

| Layer | Shader | Purpose |
|-------|--------|---------|
| Terminal | [`terminal-crisp-text`](shaders/terminal-crisp-text/terminal-crisp-text.effect) | Halo-clamped 5-tap glyph sharpener and background-floor contrast stabilizer |
| Terminal | [`terminal-focus-line`](shaders/terminal-focus-line/terminal-focus-line.effect) | Active prompt/code row spotlight with subtle breathing left-gutter bar |
| Terminal | [`terminal-amber-crt`](shaders/terminal-amber-crt/terminal-amber-crt.effect) | High-legibility warm P3-amber phosphor grade with soft glyph bloom |
| Background | [`background-terminal-grid`](shaders/background-terminal-grid/background-terminal-grid.effect) | Dark-slate backdrop with aspect-correct drifting dot-and-blueprint grid |
| Background | [`background-text-matte`](shaders/background-text-matte/background-text-matte.effect) | 9-tap frosted diffusion matte and glare compression for foreground text contrast |
| Background | [`background-ambient-aurora`](shaders/background-ambient-aurora/background-ambient-aurora.effect) | Slow dark-mode aurora curtains with text-safe highlight headroom |
| Text | [`text-contrast-halo`](shaders/text-contrast-halo/text-contrast-halo.effect) | Alpha-aware dark keyline stroke, soft backing halo, and glyph brightness lift |
| Text | [`text-shimmer-sweep`](shaders/text-shimmer-sweep/text-shimmer-sweep.effect) | Glyph-masked diagonal specular sheen sweep and soft outer edge glow |
| Text | [`text-kinetic-wave`](shaders/text-kinetic-wave/text-kinetic-wave.effect) | Smooth character-wave float, drop shadow, and manual/auto typewriter caret reveal |

## Usage

1. In OBS, add a **Filter** to a source, then **User-defined shader**.
2. Load the `.effect` file from disk.
3. Leave **Override entire effect** on. A `.effect` path turns it on. The file must contain `technique Draw`.
4. Adjust the exposed uniforms in the filter panel.

A file with no `technique Draw` draws nothing.

## Validation

Run the static checks from the repo root:

```sh
python3 tools/validate_all_shaderfilter_files.py
python3 tools/validate_premium_shader_pack.py
```

## Media files

Large media (`.mp4`, `.mov`, `.gif`, etc.) are tracked with **Git LFS**.
Run `git lfs install` once before cloning or pulling assets.

## Changelog

### 2026-12-28

#### Added
- **Terminal scene shaders**: [`terminal-crisp-text`](shaders/terminal-crisp-text/terminal-crisp-text.effect) (halo-clamped glyph sharpening and background-floor contrast boost), [`terminal-focus-line`](shaders/terminal-focus-line/terminal-focus-line.effect) (active prompt/code row spotlight with breathing left-gutter indicator), and [`terminal-amber-crt`](shaders/terminal-amber-crt/terminal-amber-crt.effect) (legibility-tuned warm P3-amber phosphor grade with subtle glyph bloom).
- **Background scene shaders**: [`background-terminal-grid`](shaders/background-terminal-grid/background-terminal-grid.effect) (dark-slate backdrop with aspect-correct drifting dot-and-blueprint grid), [`background-text-matte`](shaders/background-text-matte/background-text-matte.effect) (9-tap frosted diffusion matte and glare compression for foreground text contrast), and [`background-ambient-aurora`](shaders/background-ambient-aurora/background-ambient-aurora.effect) (slow dark-mode aurora curtains with text-safe highlight headroom).
- **Text readability & animation shaders**: [`text-contrast-halo`](shaders/text-contrast-halo/text-contrast-halo.effect) (alpha-aware dark keyline stroke, soft backing halo, and glyph brightness lift), [`text-shimmer-sweep`](shaders/text-shimmer-sweep/text-shimmer-sweep.effect) (glyph-masked specular sheen sweep and soft outer edge glow), and [`text-kinetic-wave`](shaders/text-kinetic-wave/text-kinetic-wave.effect) (smooth character-wave float, drop shadow, and manual/auto typewriter caret reveal).
