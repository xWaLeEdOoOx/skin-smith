## Skin-Smith

**A lightweight skin engine for Open WebUI.** Feed it any [Theme Designer Pro](https://github.com/silentoplayz/theme-designer-pro-presets) theme JSON, and Skin-Smith reproduces the Studio's full result as Open WebUI Custom CSS: the theme's palette, accents, manual overrides, its gradient in every mode, the structural layer that lets Open WebUI's panels show the theme through, and its custom CSS scoped to the mode it belongs to — applied cleanly for every user, persisted across restarts, from a single readable, self-contained function file. Keep your themes in the built-in library and switch between them anytime. **Pure CSS — no server, no frameworks, no runtime** — and **no theme baked into the file**: the themes come from TDP's JSON, a source many of us already know and love.

> **v0.25.0 — the Skin-Smith Library.** The gallery gains a second source, curated in-repo: twelve classic looks from the open-source community — Catppuccin, Tokyo Night, One Dark, GitHub, Dracula, Nord, Solarized, Rosé Pine, Everforest, Monokai, SynthWave '84, Gruvbox — seeded from popularity data, not invented, each a faithful reinterpretation that credits its original project. Skins carry **categories** (pastel, classic, warm, retro, neon …) and the gallery grows a category chip row. Same one small file — the library is data, not code, and everything keeps working offline. Update the function, **Apply & Save**.

> **v0.24.0 — the gallery.** The `/skin` page grows a **Gallery** tab beside the Library: browse Theme Designer Pro's 36 themes as cards — a swatch per mode, gradient / CSS / overrides badges, search and filters — then **Preview** any of them or drop it straight into your library with **Get into library**. A source picker is built in from day one (TDP's catalog is the first source; our own library follows), and the Source card takes any theme JSON URL through **Import from link**. The network is entirely optional — Apply & Save, persistence and the engine work fully offline, and no theme is ever baked into the file. Same one small file — update the function, **Apply & Save**.

> **v0.23.0 — the previewer carries no runtime.** The `/skin` preview is the sandboxed mock UI alone — TDP's mock without its Canvas FX engine — so the preview shows exactly what the CSS ships: palette, gradients, structural layer, custom CSS. The applied skin was never affected: themes convert the same way, byte for byte. Same one small file — update the function, **Apply & Save**.

> **v0.22.0 — the converter is re-synced to TDP v1.28.0.** The gradient, structural and custom-CSS math is now TDP's shipping generator ported verbatim, so a theme converts the way the Studio produces it. Gradient strength fades each stop toward the page's own background, the gradient animates with the gentle drift the Studio's does, and the structural layer knows Open WebUI 0.14.0's new DOM — the full-screen Settings page, the message input, the file editor. Manual overrides are parsed the way TDP parses them, so a malformed one can't sneak anything into the CSS. Same one small file — update the function, **Apply & Save**.

> **v0.21.0 — the theme drives Open WebUI's base color scale.** The palette now sets the base scale (`--app-base-0` … `--app-base-1000`, seeded by `--app-bg` / `--app-fg`) that Open WebUI's own UI reads, so the theme's colors land directly on its panels — the Studio result, held. Lightness stays readable at every slider position, and a user's own Theme Colors (Settings > General) win over the palette. Same one small file — update the function, **Apply & Save**.

> **v0.9.5 — your theme now feels the way the Studio preview feels.** Every mode — Dark, Light, OLED, Her — gets its own background. The gradient fills the page and Open WebUI's panels no longer hide it; the sidebar takes a matching tint, and your bubbles, highlights and accents all land in the theme's own colours. Your theme's custom CSS applies in the mode it belongs to, and all of it survives restarts. Same one small file, nothing new to install — update the function, **Apply & Save**.

> **v0.8.4.** New in this line: a **Theme Manager** — save up to 12 themes in a library, pick and apply any of them, all **persisted across Open WebUI restarts**; a **security update** (every state endpoint is admin-gated server-side, with token-revocation checks); and a full **UI/UX overhaul** of the `/skin` page. The conversion engine is proven; please report issues.

## Why I made this

[Theme Designer Pro](https://github.com/silentoplayz/theme-designer-pro-presets) is brilliant — and, like any full-featured extension, it carries a lot of runtime (SSE, Web Workers, Canvas FX, fonts, scripts) to get there. I wanted the **Studio's result** on my Open WebUI with **one small file**: Skin-Smith is the TDP generator reproduced in one file — palette, accents, manual overrides, per-mode gradients, the structural layer that lets Open WebUI's panels show the theme through, the tints, and custom CSS scoped to its mode — loaded as Open WebUI Custom CSS, applied to every user. Skin-Smith is the engine; TDP is the paint.

Skin-Smith is made **with love for the Theme Designer Pro team's work**. Every line of palette, accent, and gradient math is ported **verbatim** from their official code, with their documentation shipped alongside — and, as the MIT License asks, their notice (TDP `LICENSE`, (c) 2026 silentoplayz) is embedded in the file and shipped in this repo. We deliberately ship **no CSS library of our own** — the one exception is an Indigo sample draft that lights up the preview generator. The themes should come from the masters. The previewer is a sandboxed mock too, with no runtime of its own — it shows the CSS result and nothing else. Make your theme here:

**🎨 Theme Designer Pro Studio → https://silentoplayz.github.io/theme-designer-pro-presets/studio/**

Export the theme JSON, paste it into Skin-Smith, and your theme is live.

## What Skin-Smith extracts

From the TDP theme JSON, Skin-Smith emits, per mode (Dark / Light / OLED / Her), CSS scoped to Open WebUI's real mode classes — `.dark`, `.light`, `.her`, and the OLED inline true-black marker:

- **Palette** — the mode's hue, chroma and lightness drive Open WebUI's whole base scale (`--app-base-0` … `--app-base-1000`, seeded by `--app-bg` / `--app-fg`) and the gray ramp (`--color-gray-50` … `--color-gray-950`) that reads it. TDP's math, verbatim. A user's own Theme Colors (Settings > General) win over the palette — the base scale yields to them; accents and manual overrides keep applying.
- **Accent** — the mode's accent becomes `--tdp-accent` plus its two derived accents. Verbatim.
- **Manual overrides** — the mode's `manualOverrides` block, verbatim.
- **Custom CSS** — auto-scoped to the mode the way TDP scopes it: `:root` and `html` blocks are rewritten to the parent selector so they actually apply, `@keyframes` are hoisted out of the scoped block, and a theme with `autoScope: false` passes through raw.
- **Gradient** — every mode gets **its own**: linear (angle), radial (shape, size, position), **conic** (`conic-gradient(from Xdeg, …)`), and mesh (points, spread, background) — stops fade toward the page's own background by intensity, and animation drifts the gradient at the mode's own speed.
- **Structural layer** — the body and sidebar base colours (reading the base scale), and for gradient modes the clearing of Open WebUI's opaque panels so the gradient is visible: app shell, main, nav, sticky bars, background utilities and the full-screen Settings page, with the chat overlay, sidebar and settings tabs tinted with the gradient's base colour. The guard list keeps buttons, links, inputs, labels, spans, your own message bubble, rounded controls and the message input intact.
- **OLED** — true-black palette overrides, scoped to Open WebUI's OLED marker; plain Dark never leaks true-black.

In the JSON, two things carry no effect in Skin-Smith, and we say so honestly:

- `--tdp-hue` / `--tdp-chroma` are emitted for TDP Canvas FX interop. Skin-Smith ships no canvas runtime, so they are inert.
- Radii, blur, spacing, font size, transition and transparency sliders are TDP **designer UI valves** — they are not export fields. What they produce arrives as overrides, manual overrides or custom CSS, which are already emitted.

## Install

**Open WebUI ≥ 0.13.4 required** — the floor follows Theme Designer Pro (TDP requires ≥ 0.13.4). Works on **SQLite** and **PostgreSQL** — persistence confirmed in the field on both.

- **Manual:** right-click your username → **Admin Panel → Functions** → **Import JSON** and Upload the function JSON (`skin-smith.json`) → **Save**.
- **One-click:** Click **Get** in the Open-WebUI Community Post and point it to your server → **Save**.

## Use

1. Make your theme in the [TDP Studio](https://silentoplayz.github.io/theme-designer-pro-presets/studio/) and export its JSON.
2. Sign in as an **admin** and open `http://<open-webui host>/skin` — Skin-Smith's converter page.
3. **Theme Manager:** name the theme and hit **Save as new** — it lands in the library (up to 12). Pick any saved theme from the dropdown to load it back, **Update slot** to overwrite, **Delete slot** to remove. The library **and** the applied theme are persisted across Open WebUI restarts. With a saved slot selected, **Export JSON** downloads `<slot name>.json` — the theme source the slot stores, every field, and **Upload JSON** reads a `.json` back into the editor.
4. Paste/upload the JSON (or hit **Load sample**), switch Dark / Light / OLED / Her to preview it live.
5. **Apply & Save** — the CSS is served as `/static/custom.css` for all users, persisted across restarts (function meta, with a direct DB fallback for builds where the functions model module is broken). Requires an **admin session**. **Restore default** clears it back to Open WebUI's own default.

## A note on running Skin-Smith together with Theme Designer Pro

Running Skin-Smith **and** Theme Designer Pro at the same time is redundant: both inject theme CSS, and the two effects can stack or conflict. We made our best effort to comply with TDP's shared-asset coexistence contract (their registry, their route, composed by order), and coexistence is technically safe — but for a clean result, **use one or the other**. Skin-Smith is built for people who want to run the TDP theme engine as lightly as possible — especially on older machines like mine.

## Links

- **GitHub repo:** https://github.com/xWaLeEdOoOx/skin-smith
- **Releases (download `skin-smith.py` + changelog):** https://github.com/xWaLeEdOoOx/skin-smith/releases
- **Open-WebUI Post:** https://openwebui.com/posts/c6c37581-8954-435a-9b3f-51504d368835

*Skin-Smith: Made by Waleed Kh. Tolbah (AKA xWaLeEdOoOx), released with respect and gratitude to the Theme Designer Pro team.*

*Portions of Skin-Smith are based on or inspired by Theme Designer Pro by @G30 / silentoplayz. Used and adapted with permission under the MIT License.*
