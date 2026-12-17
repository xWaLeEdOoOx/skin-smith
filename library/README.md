# Skin-Smith Library

The curated skin library behind the **Skin-Smith Library** source in the
`/skin` gallery — classic looks from the open-source community, authored as
Skin-Smith skins.

**Data only.** Nothing here is code: `catalog.json` is the manifest the gallery
reads, and `skins/*.json` are the skins themselves, in the Theme Designer Pro
theme schema (v2.0.0). The engine (`skin-smith.py`) never changes to add or
edit a skin — the source picker is wired to this folder's raw URLs.

## What's here

| Path | What |
|---|---|
| `catalog.json` | The manifest: one entry per skin — name, description, author, version, per-mode metadata (`h`/`c`/`l`, `hasCSS`/`hasGradient`/`hasOverrides`), `categories`, `sourceProject`, `attribution`, and the `importUrl` the gallery fetches. |
| `skins/*.json` | The skins: TDP-schema theme JSONs (`name`, `version`, `author`, `description`, `dark`/`light`/`oled`/`her` mode blocks). Pure CSS by construction — palette, accents, gradient, custom CSS; never a runtime. |

## The seed set (researched, not invented)

Twelve community favourites, chosen from popularity data collected 2026-12-17
— Zed's official extension catalog install counts, OpenCode's built-in theme
list, and the VS Code Marketplace staples:

Catppuccin · Tokyo Night · One Dark · GitHub · Dracula · Nord · Solarized ·
Rosé Pine · Everforest · Monokai · SynthWave '84 · Gruvbox

Each skin is a **faithful reinterpretation**: we author our own JSON from the
original project's published palette data — these are never copies of anyone's
theme files. Every skin names its original project (`sourceProject`) and
credits it in `attribution`; all credit belongs to the original projects and
their authors.

## Authoring rules (for new skins, by PR)

1. **Schema**: TDP theme schema v2.0.0 — top-level `name`, `version`,
   `author` ("Skin-Smith Library"), `description`, and the four mode blocks
   (`dark`, `light`, `oled`, `her`). The `oled` block carries `l: 0`; the
   `her` block carries the family's signature accent.
2. **The `l` convention**: `l` is the palette ramp anchor (TDP's band: dark
   12–20, light 20–24, oled 0), *not* the raw background lightness. `h`/`c`
   come from the family's own colours; keep light-side chroma modest (≤ ~30).
3. **No runtime**: `canvasEnabled: false`, no `canvasScript` — ever. A skin's
   output is pure CSS.
4. **Gradient**: optional, authored with the skin's own colours
   (`gradientEnabled`, `gradientType: "linear"`, `gradientStops`,
   `gradientIntensity: 100`). Subtle beats loud.
5. **Attribution**: `sourceProject` + an `attribution` note in the catalog
   entry naming the original project. MIT; the inspiration is credited.
6. **Verification**: a new skin must run through the shipped converter for all
   four modes before it merges (the repo's test battery does this —
   `verify_library` style: `convert()` succeeds, per-mode `--app-bg` is a
   sane oklch, gradients and OLED marker land where expected).
7. **Catalog**: add the entry to `catalog.json` (modes mirror the skin's
   `h`/`c`/`l` and flags; `importUrl` points at the raw file on `main`).

## License

MIT, like the engine. Each skin credits its original project; nothing here
claims anyone else's work as ours.

— Skin-Smith Library, curated by xWaLeEdOoOx