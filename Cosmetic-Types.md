# Cosmetic Types

CelestialCosmetics has **16 categories**: 15 cosmetic types plus [Sets](Sets), which bundle them. Each one has its own file and can be turned on or off in `config.yml` under `categories-enabled`. A disabled category is hidden everywhere and its placeholder returns nothing.

| Type | `<type>` id | What it does | Placeholder | Page |
|---|---|---|---|---|
| Tag | `tag` | A tag next to the name | `%celestial_tag%` | this page |
| Rebirth Color | `rebirth` | Styles a rebirth/prestige number | `%celestial_rebirth%` | [Stats](Stats) |
| Custom Stat 1/2/3 | `customstat1` / `2` / `3` | Styles any number from any placeholder | `%celestial_customstat1%`... | [Stats](Stats) |
| General Stats | `generalstats` | Several stats, each with its own style, in one piece | `%celestial_generalstats%` | [Stats](Stats) |
| Name Color | `namecolor` | Colors the player's name | `%celestial_namecolor%` | this page |
| Rank Effect | `rankcolor` | The color or text effect of the rank plate | `%celestial_rankcolor%` | [Rank System](Rank-System) |
| Rank Background | `rankbg` | The plate image behind the rank | `%celestial_rankbg%` | [Rank Backgrounds](Rank-Backgrounds) |
| Chat Color | `chatcolor` | Colors the player's messages | `%celestial_chatcolor%` | this page |
| Emoji | `emoji` | A symbol shown after the tag | `%celestial_emoji%` | this page |
| Glow | `glow` | A colored glowing outline | `%celestial_glow%` | [Glows](Glows) |
| Join Message | `joinmessage` | A custom join broadcast | | [Join Messages](Join-Messages) |
| Leave Message | `leavemessage` | A custom leave broadcast | | [Leave Messages](Leave-Messages) |
| Chat Emoji | `chatemoji` | `:shortcode:` symbols typed in chat | | [Chat Emojis](Chat-Emojis) |
| Set | `set` | A bundle of cosmetics equipped together | `%celestial_set%` | [Sets](Sets) |

Every cosmetic is a real, **stackable, ownable** item. See [Vault & Trading](Vault-and-Trading). Any cosmetic can also be made a [Limited Edition](Limited-Editions).

## Tags

```yaml
# cosmetics/tags.yml
tags:
  fire:
    display: '&#FF4500Fire'                  # shown in menus
    value: '&7[&#FF4500&lFIRE&7]'           # shown in chat
    icon: BLAZE_POWDER
    permission: celestial.cosmetics.tag.fire
```

## Name Color

Falls back to `namecolor-default` in `config.yml` when nothing is equipped.

```yaml
# cosmetics/namecolors.yml
name-colors:
  gold:
    display: '&6Gold'
    value: '&6'
    icon: GOLD_INGOT
```

For overhead nametags use `%celestial_namecolor_legacy%`, which rounds the color to one of the 16 legacy colors. See [Placeholders](Placeholders-Reference#celestial_namecolor_legacy-and-the-overhead-nametag).

## Chat Color

Falls back to `chatcolor-default`.

```yaml
# cosmetics/chatcolors.yml
chat-colors:
  aqua:
    display: '&bAqua'
    value: '&b'
    icon: LIGHT_BLUE_DYE
```

## Emoji

A symbol shown after the name. `%celestial_emoji%` adds a space before it. `value` can be any character: a vanilla symbol, or a resource-pack glyph written as a `{glyph:id}` token (see [ItemsAdder, Nexo & Oraxen](Resource-Pack-Plugins)).

```yaml
# cosmetics/emojis.yml
emojis:
  heart:
    display: '&cHeart'
    value: '❤'
    icon: RED_DYE
```

## Text effects

Many default cosmetics use hex colors in reserved ranges such as `&#F0F0xx`, `&#F5F5xx`, `&#FAFAxx` or `&#FCFCxx`. A resource pack with a text-effect core shader turns those colors into animations (shake, wave, rainbow, outline...). Without such a pack they show as ordinary colors, so nothing breaks.

## Icons: materials, heads, model data and custom items

Every `icon:` takes a vanilla `Material`, or `PLAYER_HEAD` plus a `texture:` (a base64 **Value** from a head database).

Any cosmetic can also set its own model:

```yaml
tags:
  dragon:
    display: '&#fc6c00Dragon'
    value: '&#fc0000&l[&#fc6c00&lDRAGON&#fc0000&l]'
    icon: PAPER
    custom-model-data: 100234    # a model number from your resource pack
    # or
    custom-item: dragon_icon     # an item id from Nexo, Oraxen or ItemsAdder
```

- `custom-model-data` sets the model number on the vanilla `icon` material. This is how ItemsAdder items are usually referenced.
- `custom-item` <sup>(since 4.27.17)</sup> copies the look of an item from your pack plugin (its material, `item_model` and model data), keeping the cosmetic's own name and lore. This is what makes custom icons work with **Nexo and Oraxen**, which give items their own `item_model` on 1.21.4+ instead of a number. Write `ruby` to use whichever plugin is installed, or `nexo:ruby`, `oraxen:ruby`, `itemsadder:namespace:ruby` to pick one. See [ItemsAdder, Nexo & Oraxen](Resource-Pack-Plugins#custom-item-icons).

The model applies everywhere that cosmetic is drawn: the vault, crate previews and wins, withdrawn items and Auction House listings. Menu **buttons** have their own `custom-model-data` / `custom-item`, see [GUI Customization](GUI-Customization).

## Rank restrictions

Any cosmetic can carry a `ranks:` list. It's a strict allow-list checked before anything else: only those LuckPerms groups can equip it, even if another player owns a copy or has a wildcard permission.

```yaml
ranks: [owner, admin]
```

## Descriptions

Any cosmetic can replace the default lore with its own `description:` list. Tokens: `{display}`, `{type}`, `{type_lower}`, `{full_type}`, `{limited_edition}`, `{owners}`, `{release_date}`, `{release_month}`.

## Unified lore

*Since 4.26.1.*

Every cosmetic uses the same lore layout everywhere (menu, withdrawn item, trade screen, crate preview): its type, the description, a live preview line, a Set's components, and a **Statistics** box with the owner count and, if a `release-date` is set, its age. The lines come from `menu-lore.*` in the language file.

---

Next: [Stats](Stats)
