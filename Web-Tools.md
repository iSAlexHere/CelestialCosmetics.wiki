# Web Tools

Three tools on [cosmetics.araaxyss.com](https://cosmetics.araaxyss.com), in the **Tools** menu. None of them needs a connected server.

| Tool | Account needed | What it does |
|---|---|---|
| [Rank Badge Forge](#rank-badge-forge) | yes (projects are saved) | Design rank plates and export a resource pack plus config |
| [Icon Forge](#icon-forge) | no | Recolor one icon into a whole batch |
| [Pack Converter](#pack-converter) | no | Convert a resource pack between ItemsAdder, Oraxen and Nexo |

## Rank Badge Forge

Design each rank's **background plate** and **rank text**, preview them live, and export everything ready to install.

**Target plugin:** pick ItemsAdder, Nexo or Oraxen when you start a project, or switch any time from the top bar.

**Editor:**
- Paint the plate: solid, gradient or mixed fills, bevel and text shadow, or build it from an uploaded image.
- Rank text with quick-insert symbols (★ ♥ ✓ ⚡ ◆).
- A built-in Minecraft item icon picker, or upload any image as an icon; "large icon" mode for icons up to 128x128.
- Full mode: a design becomes its rank's automatic default (`rank-backgrounds.defaults`).

**Generators:**
- **Random backgrounds**: type a list of ranks, pick one configuration, generate a batch for every rank.
- **Full badges from a rank list**: one full background + text + config per rank name.
- Light / Random / Dark brightness and Off / On / Random bevel and shadow controls.

**Export:** a zip with the images and:

| Target | Glyph config | Config for CelestialCosmetics |
|---|---|---|
| ItemsAdder | `font_images.yml` for `configs/<namespace>/` | `rank-backgrounds.yml` entries |
| Nexo | `glyphs/<namespace>.yml` for `plugins/Nexo/glyphs` | `rank-backgrounds.yml` with `{glyph:id}` tokens |
| Oraxen | `glyphs/<namespace>.yml` for `plugins/Oraxen/glyphs` (or drop the zip in `plugins/Oraxen/pack/uploads`) | `rank-backgrounds.yml` with `{glyph:id}` tokens |

Each export has a README with the install steps.

**Safe characters:** new glyphs only get characters from left-to-right alphabets, and a registry across your projects makes sure the same character is never used twice. Projects with an old right-to-left character show a warning with a **Replace them** button.

**Export scale** only changes the PNG resolution; the in-game glyph height stays correct.

## Icon Forge

Upload one icon and recolor it into a whole batch of color variants, for example one icon per text effect or per rank. Pixels are never resized or smoothed: every output keeps the exact shape of the original, only the colors change, with a brightness control. Runs entirely in the browser.

## Pack Converter

Move a resource pack between **ItemsAdder, Oraxen and Nexo**. It runs entirely in your browser: nothing is uploaded to a server and no account is needed.

**Steps:**
1. **Source:** upload the plugin folder as a zip (for example the whole `plugins/ItemsAdder` folder) or a finished resource pack. The source plugin is detected automatically.
2. **Target:** pick the plugin you're moving to.
3. **Download:** a zip laid out like that plugin's own folder, ready to merge into `plugins/`, with a comparison of what was converted.

**What's converted:**
- **Items:** material, name, lore, model or textures (with their parent), custom model data. When converting from ItemsAdder, model data numbers are read from ItemsAdder's `storage/items_ids_cache.yml` (zip the whole `plugins/ItemsAdder` folder), so menus that show icons by number keep working.
- **Glyphs / font images:** texture, height, ascent, character, font, permission, chat placeholders and tab completion.
- **Every pack file**, placed where the target expects it: all five ItemsAdder folder layouts, Oraxen's `pack/textures` and `pack/models`, Nexo's `external_packs`, Oraxen's `pack/uploads`.
- **Whole packs and overlays** (packs inside Nexo's `external_packs` or Oraxen's `uploads`, and a plain pack's version overlays) are kept whole with their `pack.mcmeta`, so packs that ship one file per Minecraft version, like core shaders for text effects, keep working.
- Every item file gets its own name (`chatcolor/chatcolor.yml`), because Oraxen and Nexo make one inventory category per item file name.

**Every download includes:**
- a **README**: where each file goes and what to run;
- a **REPORT**: what wasn't carried over (mechanics, behaviours, furniture, blocks, recipes and other plugin-specific settings), renamed ids, glyphs Minecraft would reject and missing textures.

**Converting to Oraxen on 1.21.4+:** if your menus show icons by model data number, set `model_data_float: true` and `generate_predicates: true` in Oraxen's `settings.yml` (the README explains it), or use `custom-item` instead. See [ItemsAdder, Nexo & Oraxen](Resource-Pack-Plugins#oraxen-settings-worth-checking).

A protected (encrypted) ItemsAdder `generated.zip` can't be read; upload the plugin folder instead.

---

Next: [CelestialChat](CelestialChat)
