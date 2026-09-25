# ItemsAdder, Nexo & Oraxen

CelestialCosmetics works with the three big resource-pack plugins. They supply:

- **Glyphs**: rank backgrounds and rank text, emojis, chat emojis, menu backgrounds, hologram decorations.
- **Custom item icons**: textured icons for cosmetics, menu buttons and crate keys.

The same configs work with all three, so you can switch plugins without rewriting anything.

## Choosing the provider

```yaml
# config.yml
glyph-provider: auto    # auto, itemsadder, nexo, oraxen or none
```

`auto` picks **Nexo** if it's installed, then **Oraxen**, then **ItemsAdder**. The [Web Panel](Web-Panel) shows what auto-detect picked under **Settings > General > Resource pack glyphs**.

## Glyph tokens

Write glyphs in any config (cosmetic values, rank defaults, crate messages, hologram lines, menu backgrounds) as provider-neutral tokens:

| Token | Meaning |
|---|---|
| `{glyph:id}` | the glyph with that id in your pack plugin's glyph config |
| `{glyph:id:colorable}` | the same glyph, taking the color written before it |
| `{shift:n}` | move horizontally by `n` pixels (negative = left) |

The plugin turns them into each plugin's own form:

| Token | ItemsAdder | Nexo | Oraxen |
|---|---|---|---|
| `{glyph:id}` | the glyph's character | `<glyph:id>` | `<glyph:id>` |
| `{shift:-39}` | `:offset_-39:` in chat, `%img_offset_-39%` in TAB | `<shift:-39>` | `<shift:-39>` |

Rank backgrounds are always colorable, so the Rank Effect tints them. Emojis keep their own colors unless you add `:colorable`.

With Nexo and Oraxen, crate holograms, crate messages and chat emojis are turned into the real glyph by CelestialCosmetics itself, so they display correctly without relying on the pack plugin reformatting that text later.

### Converting old configs

Configs made before 4.27.12 may contain raw glyph characters copied from ItemsAdder. Convert them to tokens with:

```
/cosmetics glyphs migrate
```

It backs up every config file first, then replaces every character it can match to a glyph of the active plugin with `{glyph:id}`. Characters no glyph claims are listed and left alone; chat emoji shortcodes are never touched. The web panel has the same button in **Settings > General**.

### Glyph picker

In the web panel, the **◈** button next to text fields opens every glyph of your pack as a picture, with search and a filter per file. Click one to insert its token, tick **Colorable** for `:colorable`, or insert a `{shift:n}`. Previews in the panel draw the real glyph images, so a rank plate lines up the way it does in-game.

## ItemsAdder

- Glyphs are ItemsAdder `font_images`. The token id is the image's name.
- Rank offsets use ItemsAdder's offset images: `rank-display.offset-format-chat` (`:offset_{n}:`) and `offset-format-tab` (`%img_offset_{n}%`).
- In TAB, use `%celestial_rank_tab%` so the `%img_offset%` form is used.

## Nexo

- Glyphs are Nexo glyphs (`plugins/Nexo/glyphs`). The token id is the glyph's id.
- Offsets become `<shift:n>`, which works in chat and TAB alike.
- Nexo formats chat, TAB, titles and menus itself, so its tags render everywhere.
- The web panel reads glyph images from Nexo's generated pack, so it also works with an obfuscated pack.

## Oraxen

*Since 4.27.16.*

- Glyphs are Oraxen glyphs (`plugins/Oraxen/glyphs`). The token id is the glyph's id.
- Oraxen formats chat, titles, scoreboards and menu titles itself.
- **Oraxen doesn't format the tab list.** With Oraxen, the TAB rank placeholders (`%celestial_rank_tab%`, `%rel_celestial_rank_tab%`, `%celestial_rank_tab_self%`) return plain MiniMessage (glyph characters in their font, shifts in Oraxen's shift font). Turn on MiniMessage in TAB's `config.yml`:
  ```yaml
  minimessage-support: true
  ```

### Oraxen settings worth checking

| Oraxen setting (`plugins/Oraxen/settings.yml`) | Why |
|---|---|
| `Plugin.generation.default_configs: false` | Otherwise Oraxen recreates its example item and glyph files on every start. |
| `Pack.generation.appearance.model_data_float: true` and `generate_predicates: true` | Needed on 1.21.4+ for icons shown by **model data number** (`custom-model-data`) to keep working. Not needed if you use `custom-item`. |

Other things to know:

- **Animated glyphs replace text effects.** If any Oraxen glyph is animated, Oraxen generates its own `rendertype_text` core shader, which overwrites the text-effect shader of your pack. Keep glyphs static if you use text effects.
- **Glyph characters must not overlap.** Oraxen warns `Character 'x' claimed by both 'a' and 'b'`; give each glyph its own character. Oraxen reserves `U+E000` to `U+F7FF` for animations and `U+F800` and up for shifts.
- **Use left-to-right characters for glyphs.** Hebrew, Arabic, Syriac and similar right-to-left characters make Minecraft lay the whole line out right-to-left, so the rank plate appears on the wrong side of the name.
- **One item file per category.** `/oraxen inventory` makes one category per item file, named after the file. Two files with the same name (in different folders) hide each other, so give every item file a unique name.

## Custom item icons

*Since 4.27.17.*

Anywhere `custom-model-data` works (cosmetic icons, menu buttons, crate keys, the sold-out and no-results buttons) you can also use `custom-item`: the id of an item from your pack plugin. The icon takes that item's look (material, `item_model` and model data) and keeps its own name and lore.

```yaml
icon: PAPER
custom-item: ruby                         # whichever plugin is installed
custom-item: nexo:ruby                    # Nexo
custom-item: oraxen:ruby                  # Oraxen
custom-item: itemsadder:namespace:ruby    # ItemsAdder
```

With a plain id, Nexo is tried first, then Oraxen, then ItemsAdder.

**Why it's needed:** on 1.21.4+ Nexo and Oraxen give each item its own `item_model` instead of a number on a vanilla material, so a plain `custom-model-data` only matched ItemsAdder items. `custom-item` copies the real item.

The web panel has a **Custom item** field on every cosmetic and every menu button.

## Moving a pack between plugins

The **[Pack Converter](Web-Tools#pack-converter)** in the web panel converts a resource pack between ItemsAdder, Oraxen and Nexo in the browser: items, glyphs and every pack file, with a README of where each file goes and a REPORT of what couldn't be carried over.

---

Next: [Legacy Clients](Legacy-Clients)
