# Changelog

All notable changes to Skin-Smith, newest first. The version number lives in the
function docstring of `skin-smith.py` (`version:`).

## v0.25.0 — 2026-12-17

- **The Skin-Smith Library.** A second gallery source, curated in-repo under
  `library/`: twelve classic looks from the open-source community —
  Catppuccin, Tokyo Night, One Dark, GitHub, Dracula, Nord, Solarized,
  Rosé Pine, Everforest, Monokai, SynthWave '84, Gruvbox — seeded from
  popularity data (Zed's install counts, OpenCode's built-ins, the VS Code
  staples), not invented. Each skin is a faithful reinterpretation authored in
  the Theme Designer Pro theme schema, credits its original project, and runs
  through the same converter as every other theme. Pure CSS — never a runtime.
- **Categories.** Skins carry categories (pastel, night, classic, warm, retro,
  neon, …); the gallery grows a category chip row built from whichever source
  is loaded — Theme Designer Pro's catalog simply has none, so the row hides.
- **Still one file, still optional.** The library is data, not code: the
  source picker reads its raw catalog URL, the engine is untouched by it, and
  everything — Apply & Save, persistence, the converter, the gate — keeps
  working fully offline. Add a skin by PR; no new server routes, no new
  dependencies, no theme baked into the file.

## v0.24.0 — 2026-12-17

- **Gallery.** The `/skin` page grows a **Gallery** tab beside the Library. It
  reads a theme manifest and lists the themes as cards — name, author, version,
  description, a swatch per mode (computed through the same converter that
  applies the theme), and badges for gradient / custom CSS / overrides — with
  search and filters. Cards are metadata only; the theme JSON is fetched only
  when you click. **Preview** loads a theme into the editor and previews it in
  every mode; **Get into library** saves it as a new slot (the existing name and
  cap rules apply) and opens it in the editor, where the usual loop — mix, edit,
  save as new, export JSON — takes over.
- **Source picker.** The gallery reads a list of `{name, catalogUrl}` sources,
  and ships with Theme Designer Pro's catalog (36 themes, credited to @G30 /
  silentoplayz, MIT). Every later source — our own library included — is one
  entry away; the engine does not change.
- **Import from link.** The Source card gains a URL field: paste any theme JSON
  URL and it loads into the editor. Fetches are client-side and https-only; a
  host that blocks cross-origin reads simply fails with a status chip that
  points at Upload JSON.
- **Network is optional.** The gallery and import are opt-in readers. Apply &
  Save, persistence, the converter and the admin gate work fully offline; a
  failed catalog fetch is a status chip, never a page error. No theme is baked
  into the file — it stays the one self-contained function.

## v0.23.0 — 2026-12-17

- **The previewer carries no runtime.** The `/skin` preview is the sandboxed
  mock UI alone: the Canvas FX engine, its canvas element and the script feed
  that animated behind the mock are out of the file. What you preview is what
  ships — palette, gradients, the structural layer, custom CSS, nothing
  animated behind the panels. The applied skin was never affected: Canvas FX
  was always out of the CSS scope, and themes convert byte for byte as before.

## v0.22.0 — 2026-12-16

- **The converter is re-synced to TDP v1.28.0's shipping generator.** The
  gradient, structural and custom-CSS math is now a verbatim port of what TDP
  itself ships, so a theme converts the way the Studio produces it. Skin-Smith's
  selectors stay as they are: Open WebUI marks the theme with classes on
  `<html>` and never sets `data-theme`, so the field-verified `.dark` / `.light`
  / `.her` + OLED-marker selectors remain — TDP's `data-theme` and system-mode
  output never match in Open WebUI, so it is deliberately not adopted. (Surfaces
  stays a separate feature, 5.4.)
- **Gradient strength is a color-mix now.** TDP retired the old grey-mix: each
  stop fades toward what lies behind it — the page's own background the mode
  paints `<body>` with — by `color-mix(in oklab, …)`, so 100% strength leaves the
  color as picked and lower strengths melt into the page. The chat-overlay and
  sidebar tints fade with it.
- **The gradient animates the way TDP's does.** Animation moves the gradient
  around the layout you set — direction swings 20°, centers drift 6% — through
  custom properties registered with `@property`, so it never pans past the page;
  a browser without `@property` shows the gradient still.
- **The structural layer is updated for Open WebUI 0.14.0's DOM.** The
  transparency clear now knows the `bg-base-*` utilities, the full-screen
  Settings page, the rounded controls and message input (which keep their fill),
  the file-code editor, and the Settings visibility guard; the sidebar base is
  `#sidebar:not(.h-full)`, the settings-tab container takes the sidebar's base,
  and the body and sidebar bases read `--color-base-*` (the base scale), as
  TDP's mode table does.
- **Manual overrides are parsed the way TDP parses them.** Comments, strings,
  braces and unclosed parentheses are handled, several declarations on one line
  split on top-level `;`, a duplicate `!important` is stripped, and only a bare
  custom-property name is accepted — so a malformed or hostile override cannot
  smuggle anything into the CSS.
- **Custom CSS rewriting is token-aware.** `:root` / `html` inside comments,
  strings and `url()` tokens are left untouched (TDP's `rewriteSelectors`), and
  the default gradient strength is TDP's 100.
- **One deliberate divergence:** the structural clear no longer empties
  `.message-content` — TDP v1.28.0 doesn't, so Skin-Smith matches it.

## v0.21.0 — 2026-12-16

- **The base is held.** Open WebUI's newer builds color their UI from a base
  scale: the `base-*` utilities read `--app-base-0` … `--app-base-1000`, mixed
  from two seeds, `--app-bg` / `--app-fg`. The converter now emits TDP's base
  scale per mode — a verbatim port of `baseScaleVars` from TDP v1.28.0's
  shipping generator: the ramp gives 50 to 950, the ends follow it the way
  Open WebUI mixes them from its seeds, and in Dark the dark end is the
  background 60% toward black. `--color-gray-*` is re-pointed to
  `var(--app-base-*)`, so theme CSS that reads the gray ramp keeps the theme's
  colors. A TDP theme now drives Open WebUI's own UI colors directly — the
  Studio result, held on the newer Open WebUI builds that retired the old
  default themes and Her.
- **Readable Lightness.** The palette uses TDP's `rampLightness` ramp
  (`RAMP_LIGHTEST` / `RAMP_SPAN` / `RAMP_RISE`): up to the 20% default the
  Lightness slider slides the whole ramp, as it always has; above it, step 50
  stays put and the rest close in on it, so text keeps its distance from the
  background — Dark's background rises to at most 0.45, Light's text falls to
  at most about 0.31, and nothing runs together at the ends.
- **A user's own Theme Colors win.** When a user sets their own colors in
  Settings > General, Open WebUI writes `--app-bg` / `--app-fg` inline on
  `<html>`; the theme's base scale now yields to them
  (`:not([style*="--app-bg"])` — TDP's `ownColorsYield`). Accents and manual
  overrides keep applying, palette on or off.
- **Palette-off behavior change.** With the palette off, the converter emits no
  base scale at all — TDP's behavior — so Open WebUI's own colors, a user's
  Theme Colors included, apply. The previous converter emitted a default grey
  ramp; accents and manual overrides still emit (accents grey with the palette
  off, as TDP generates them).
- **Step-name overrides set the base scale.** A manual override of
  `--color-gray-900` now emits as `--app-base-900` (TDP's `baseStepName`),
  setting the scale itself — the way TDP's own generator names them.
- **OLED's true black flows through the whole scale.** The true-black overrides
  land on the ramp before the scale is built, so `--app-bg` / `--app-base-900`
  / `--app-base-1000` stay black. The OLED marker selector only exists on
  0.13.4 (OLED retired in 0.13.5); the block stays for that version and never
  matches elsewhere.
- **Re-synced against TDP v1.28.0.** The palette port is re-synced to TDP's
  shipping generator (`event-function/theme_designer_pro_event.py`, v1.28.0):
  `getVariablesMap`, `baseScaleVars`, `rampLightness`, `rampStepColor`,
  `accentVars`, `baseStepName`, `ownColorsYield` are verbatim ports, proven
  output-identical to TDP's own functions on all four modes of the real export
  fixture (parity + emission-structure + palette-off + preview-compatibility
  battery). `--tdp-hue` / `--tdp-chroma` stay emitted — TDP v1.28.0 dropped
  them, the Studio preview still reads them, and Skin-Smith keeps them for
  theme CSS that reads them (inert).
- **Preview: same shape, compatible content.** `previewFeed` still hands
  `buildMockSrcdoc` the same object; with the palette off it fills the default
  grey ramp with the mode's step overrides applied, as TDP's designer preview
  does, so the mock UI keeps its colors. The gray re-point resolves inside the
  preview's own `:root`.
- Untouched: the gradient math (its re-sync is recorded for a later pass), the
  preview engine, the page's element-ID contract, the admin gate, the
  persistence layer, the exact success message, and the shared-asset registry
  block — content-verified identical to TDP v1.28.0.

## v0.10.2 — 2026-12-14

- **The floor follows Theme Designer Pro.** `required_open_webui_version` is
  now **0.13.4** — TDP's floor (their event function requires 0.13.4), and
  Skin-Smith sets its required version to match, so both engines ask for the
  same Open WebUI base. Older Open WebUI versions are not supported; the
  0.11.x / 0.12.x support claims end here.
- **Docs aligned.** README and OI-README state the floor in the present tense,
  and the compatibility matrix (roadmap 3.4) lands in the README: the
  field-verified environments — SQLite and PostgreSQL, both checked for apply,
  library, restart survival and the admin gate.
- Nothing else moves: the converter math stays verbatim, the shared-asset
  registry block stays byte-identical to TDP, and the page's element-ID
  contract, the admin gate, the persistence layer and the exact success message
  are untouched. The `skin-smith.py` diff is the two docstring lines.

## v0.10.1 — 2026-11-15

- **Export JSON.** With a saved slot selected in the library, **Export JSON**
  downloads the slot's stored theme JSON as `<slot name>.json` — the theme
  source itself, every field, byte-for-byte. The slot name is sanitized for
  filename safety (`\ / : * ? " < > |` → `_`). Purely client-side: no new route,
  no gate, no persistence change. A slot stores its JSON at **Save as new** /
  **Update slot**, and **Upload JSON** already reads a `.json` back into the
  editor, so the loop closes: slot → `.json` file → editor → slot. **Proven on
  the real export fixture: upload → slot → export is byte-identical** (405,244
  chars).
- **The non-admin load never crashes.** The applied-chip writer guards a missing
  `#applied` (the client gate swaps the body before the 403 slots-fetch catch
  runs), so a non-admin load shows zero page errors; the server's 403 on a
  non-admin slots fetch is the gate working as designed.

## v0.9.9 — 2026-11-05

- **User text cannot carry the `SKINSMITH-START` / `SKINSMITH-END` markers**
  (B6). The served `/static/custom.css` is wrapped in those markers, and the
  shared-asset registry composes every loader's block **by the markers** — so a
  theme whose custom CSS, manual overrides, palette overrides or name contains a
  marker string would close the injected block early, letting the rest of it
  escape the wrapper and collide with another loader's block. Any `SKINSMITH-`
  in user-supplied text is neutralized to `SKINSMITH_` before it enters the CSS:
  not a marker, legal inside a CSS comment, an identifier and a custom-property
  value, and the user's own rules survive intact. Comment delimiters in the
  theme **name** are stripped too, so a name can't close the header comment
  early.
- Converter-side sanitization only: the shared-asset registry block stays
  byte-identical to TDP, the converter math is verbatim, the preview engine is
  untouched, and the page's element-ID contract, the admin gate, the persistence
  layer and the exact success message are untouched. **Proven against the user's
  real everyday export: the emitted CSS is byte-identical** (`80e1973e5b044a95`,
  14771 chars) — a theme without markers converts exactly as before.

## v0.9.8 — 2026-11-05

- **The converter clamps theme values the way TDP clamps them** (ported from the
  generator's `_MODE_NUM_BOUNDS` / `_num` / `_toFiniteNumber` / `_cssTok`,
  `theme_designer_pro_event.py` L9085–9121). A theme JSON that never passed
  through TDP's designer used to reach the CSS as written: a non-numeric
  `gradientAngle` emitted `linear-gradient(abcdeg, …)` (invalid CSS), an
  out-of-range `h` / `c` / `l` / intensity / radial position / speed emitted its
  own value, a junk `gradientType` / `gradientRadialShape` / `gradientRadialSize`
  fell through, a `url()` mesh background landed in the CSS, and non-string
  `customCSS` / `manualOverrides` were coerced into `[object Object]`. Every
  present field now takes **TDP's default** when it is out of range or the wrong
  type — bounds `h [0,360]`, `c [0,150]`, `l [0,100]`, `gradientAngle [0,360]`,
  `gradientIntensity [0,100]`, `gradientRadialPosX/Y [0,100]`,
  `gradientAnimationSpeed [2,30]` (TDP's note: speed 0 freezes a 3×-zoomed
  gradient instead of animating it), enums `linear|radial|conic|mesh`,
  `circle|ellipse`, and the four radial sizes. TDP's `_toFiniteNumber` rule is
  kept: `null` and `''` are **unset**, never zero — TDP's recorded bug is a theme
  serialized with nulls becoming 0deg angle and intensity 0, flattening every
  gradient stop to grey. The raw preset-file aliases (`type` / `angle` /
  `intensity` / `speed` / `radialShape` / …) go through the same bounds, so an
  alias cannot smuggle an invalid value past.
- **Only present keys are touched**, so Skin-Smith's own mode fallbacks (missing
  `oled` = dark with `l=0`, missing `her` = light, `manualOverrides` text without
  `manualOverridesEnabled` = enabled, accent not `#rrggbb` = generated) stay
  exactly as they are. **Proven against the user's real everyday export: the
  emitted CSS is byte-identical before and after** (`80e1973e5b044a95`, 14771
  chars) — studio.js exports are already clamped by TDP's designer, so this pass
  is a no-op for them.
- Converter-only: the preview engine is verbatim, and the converter math, the
  shared-asset registry block, the page's element-ID contract, the admin gate,
  the persistence layer and the exact success message are untouched.

## v0.9.5 — 2026-11-03

- **Conic gradients are real `conic-gradient()`s.** The theme JSON admits the
  `conic` gradient type; TDP's own generator emits
  `conic-gradient(from Xdeg, stops)`. Skin-Smith fell conic through to
  `linear-gradient`, so a conic theme shipped the wrong shape. The converter
  now emits the real conic — same stops, same intensity math, angle default
  135 — matching what TDP serves. The preview engine is untouched (TDP math
  verbatim); the emitted CSS is now TDP-faithful for conic themes.

## v0.9.4 — 2026-11-03

- **`autoScope: false` verified end-to-end** (the raw pass-through TDP ships):
  a theme that turns auto-scoping off emits its custom CSS **raw**, with
  `:root` rewritten to `:is(selector)` and every other rule left exactly as
  written — including an `html` block, which TDP's raw branch deliberately
  does not rewrite (the user opted out of scoping). The path shipped with
  v0.9.1; this version pins it with explicit assertions: raw text outside any
  scope wrapper, `:root` → `:is(.her)`, `html` verbatim, and the scoped-mode
  check that no bare `html` block survives the scoped transform.
- No emission change: the converter math, the shared-asset registry block,
  the page's element-ID contract, the admin gate, the persistence layer and
  the exact success message are untouched.

## v0.9.3 — 2026-11-03

- **The gradient is now visible.** Open WebUI paints opaque panels
  (`.app`, `main`, every `bg-gray-*` utility, message content, sticky bars,
  the chat overlay) on top of the page, so a scoped gradient sat **hidden**
  behind them. Skin-Smith now emits TDP's structural layer: the body and
  sidebar base colour for every mode, and for modes with a gradient the full
  transparency clear — `.app` cleared with `position: relative`, `main`,
  `.app > div`, the `bg-gray-*` utilities (with TDP's guard list: buttons,
  links, inputs, labels, spans and the user's own message bubble keep their
  backgrounds), `.message-content`, `nav` and sticky bars — plus the gradient
  section's own extras: Open WebUI's `body::before` removed, the chat overlay
  and the sidebar tinted with the gradient's base colour (the darkest stop),
  sidebar blur. TDP's designer/auth selectors are dropped (Skin-Smith has no
  designer page).
- Emission-only change: the converter math, the shared-asset registry block,
  the page's element-ID contract, the admin gate, the persistence layer and
  the exact success message are untouched.

## v0.9.2 — 2026-11-03

- **Every mode gets its own gradient.** The theme JSON carries a full gradient
  per mode (type, angle, stops, intensity, animation, radial geometry, mesh
  points), and the preview has always shown the active mode's. The emitted CSS
  used to ship only the first enabled mode's gradient, on a bare `body` — so
  Light, Her and OLED users saw the dark theme's background. Gradients are now
  scoped to Open WebUI's real classes: `.dark body`, `.light body`, `.her body`,
  and the OLED inline true-black marker (never `.dark`), emitted in dark →
  light → oled → her order so `.her body` wins when `<html>` carries `.her` plus
  `.light`. One shared `@keyframes` is emitted once. Pages with no mode class
  keep Open WebUI's own background.

## v0.9.1 — 2026-11-03

- **Custom CSS now scopes exactly as TDP does.** A theme whose custom CSS starts
  with `:root` (the common case) used to ship **inert** CSS: wrapping it inside a
  mode block compiles to `.dark :root` / `.dark html`, which never matches. TDP's
  generator maps `:root` and `html` to `&` (the parent selector) and hoists
  `@keyframes` out of the scoped block; `autoScope: false` emits the text raw
  with `:root` rewritten to `:is(selector)`. All three paths are ported, so the
  theme's variables and animation keyframes now apply.
- Emission-only change: the converter math, the shared-asset registry block, the
  page's element-ID contract, the admin gate, the persistence layer and the exact
  success message are untouched.

## v0.8.4 — 2026-11-03

- **Theme Manager** (new in the 0.8 line): up to 12 themes stored in the function
  meta key `tdp_slots`; a dropdown on `/skin` with full CRUD — Save as new,
  Update slot, Delete slot. Applying a saved theme reuses `/skin/save`, so the
  admin gate, persistence, and the exact success message are unchanged. The
  library **and** the applied theme survive Open WebUI restarts.
- **Security**: `GET /skin/slots` is gated by the same admin gate as the slot
  writes and `/skin/save` — the theme library has no unauthenticated read path.
  `/skin/css` (the engine's own CSS output) stays public by design, as
  `/static/custom.css` is served to every user.
- **UI/UX overhaul** of the `/skin` page (frosted slate): design tokens in
  `:root`, sticky glass top bar with the applied-theme chip, Library / Source /
  Preview cards, segmented mode tabs in the preview header, one unified button
  family, styled select, mono editor, full-width layout, `box-sizing` fix so the
  editor never overflows its card, `prefers-reduced-motion` and
  `prefers-reduced-transparency` fallbacks.
- **Feel**: the status chip is a state chip (neutral while saving, green
  success, red failure, 160ms slide-in); `Apply & Save` shows a saving state and
  restores; `Ctrl+Enter` / `Cmd+Enter` applies the current JSON; the preview
  cross-fades on every re-render; empty-library message in the applied chip; an
  `n / 12` library counter that turns red at the cap.
- **Compatibility**: floor lowered to **Open WebUI 0.11.0** (field-confirmed), so
  more installs can run Skin-Smith.
- Persistence confirmed in the field on **PostgreSQL** and **SQLite**.

## v0.7.1 — 2026-11-02

- OLED scoped to its real fingerprint:
  `html[style*='--color-gray-800: #101010']`. Open WebUI sets the true-black
  variables inline on `<html>` only for OLED Dark, so riding OLED on `.dark` no
  longer leaks the true-black palette into plain Dark. Light and Her unchanged.

## v0.6.14 — 2026-11-02

- Mode blocks scope to Open WebUI's real `<html>` classes (`.dark` / `.light` /
  `.her`). Open WebUI never sets a `data-theme` attribute, so the Light / OLED /
  Her blocks never matched and only Dark applied. The preview keeps TDP's own
  `data-theme` convention, unchanged.

## v0.6.13 — 2026-11-02

- Revocation hardening: when Open WebUI's `is_valid_token` helper **raises**
  (missing/inactive account, DB error) the gate denies, matching Open WebUI.
  Reported by the TDP author.
- TDP's MIT `LICENSE` added to the repo, with the notice embedded in
  `skin-smith.py`.

## v0.6.12 — 2026-11-02

- Revocation check in the gate's JWT path: `open_webui.utils.auth.is_valid_token`
  is probed after decoding, so a revoked admin token (session stamp change,
  password change, Redis revocation) is denied immediately. Builds without the
  revocation system fall through to the role check.

## v0.6.11 — 2026-11-02

- Temporary `/skin/debug` route removed (the gate confirmed in the field).

## v0.6.10 — 2026-11-02

- Gate aligned with Open WebUI's current auth: the session cookie is named
  `token` (Secure-flagged, so absent on http), the official
  `get_optional_verified_user_from_request` probe is used, the env secret is
  `WEBUI_SECRET_KEY`, and the page sends `Authorization: Bearer` from
  `localStorage.token`.

## v0.6.9 — 2026-11-02

- Server gate accepts the session cookie **or** `Authorization: Bearer`; the
  `/skin` page is gated client-side by role, and its fetches carry the bearer
  token.

## v0.6.8 — 2026-11-02

- The admin gate for `/skin/save` (Apply & Save and Restore default) added,
  after the TDP authors' private report. Non-admin POSTs get
  `Not allowed. Admin session required.` with 403.

## v0.6.6 — 2026-11-02

- Route re-registration fix: `_ensure_pages` always removes the `/skin*` routes
  and inserts fresh `Route` objects before the SPA catch-all, so pasting a new
  function version takes effect immediately (Starlette binds dispatch at
  construction — mutating an existing endpoint is a no-op).

## Earlier

The first line (v0.1 → v0.6.7) built the converter (TDP math ported verbatim),
the `/skin` page, the previewer, persistence via function meta with a direct DB
fallback, and `/static/custom.css` serving. See the commit history for the
step-by-step.
