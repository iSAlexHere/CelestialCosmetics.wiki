# The Rank System

CelestialCosmetics can draw each player's rank as a **layered plate** in chat, TAB and nametags: a background image, tinted by a color or text effect, with the rank's name drawn on top. It's also written as a `prefix.<weight>` node in LuckPerms, so any plugin that reads prefixes can show it.

> The plate uses resource-pack glyphs from **ItemsAdder, Nexo or Oraxen** (see [ItemsAdder, Nexo & Oraxen](Resource-Pack-Plugins)). Without a pack plugin, a plain template that colors the rank name works too, see [Simple mode](#simple-mode).

## The layers

The prefix is built from `rank-display.template` in `config.yml`:

```
&f{effect}{background}&r{offset}&f{text}&f
```

| Token | What it is | Chosen by |
|---|---|---|
| `{effect}` | a color or text-effect code that **tints the background** | the player equips a **Rank Effect** (`rankcolor`) |
| `{background}` | the plate image behind the rank | the player equips a **Rank Background** (`rankbg`), else the group's default |
| `&r` | a reset so the effect doesn't reach the text | fixed |
| `{offset}` | a negative space that moves the text back onto the plate | per group, or per background |
| `{text}` | the rank's name image (for example an `OWNER` glyph) | fixed per LuckPerms group |
| `{rank}` | the rank's plain `name` | fixed per LuckPerms group |

So the player picks a **background** and, separately, an **effect** that recolors it; the rank's **text** is fixed; the **offset** slides the text onto the plate.

The background always takes the effect's color. With Nexo and Oraxen it's drawn as a colorable glyph (`<glyph:id:colorable>`), so an animated text effect animates the plate too.

## General settings (`config.yml`)

Since 4.26.1 these live in `config.yml` under `rank-display`, so updates can add new options to them.

```yaml
rank-display:
  weight: 200                      # LuckPerms prefix weight, above your normal rank prefixes
  apply-on-join: false             # give every mapped rank its plate on join
  debug-log: false                 # log how each prefix is built (codepoints)
  template: '&f{effect}{background}&r{offset}&f{text}&f'
  offset-format-chat: ':offset_{n}:'       # ItemsAdder only
  offset-format-tab: '%img_offset_{n}%'    # ItemsAdder only
  luckperms-prefix-variant: chat   # which form goes into the LuckPerms prefix: chat or tab
  offset: ''                       # fallback offset for every group
  default-effect: ''               # used when no effect is equipped
  default-background: ''           # used when a group has no background
  legacy-fallback:                 # see Legacy Clients
    enabled: false
```

## Each group's plate (`rank-backgrounds.yml` > `defaults`)

Each LuckPerms group gets its name, text glyph, default background and offset in `cosmetics/rank-backgrounds.yml`, under `defaults:`:

```yaml
rank-backgrounds:
  defaults:
    owner:
      name: Owner                    # plain name ({rank}, %celestial_rankname%)
      text: '{glyph:owner_text}'     # the rank name image
      background: '{glyph:owner_bg}' # default plate when nothing is equipped
      offset: '-33'                  # moves the text onto this plate
    default:
      name: Member
      text: '{glyph:member_text}'
      background: '{glyph:member_bg}'
      offset: '-39'
```

Write glyphs as `{glyph:id}` tokens (the glyph's id in your pack plugin). They become the right form for ItemsAdder, Nexo or Oraxen automatically. Raw characters from older configs still work, and `/cosmetics glyphs migrate` converts them to tokens. See [ItemsAdder, Nexo & Oraxen](Resource-Pack-Plugins).

A group not listed under `defaults:` gets no plate.

## How each layer resolves

- **Effect**: the equipped Rank Effect's `value`, else `rank-display.default-effect`.
- **Background**: the equipped Rank Background (if its `ranks:` list allows the group), else the group's `background`, else `rank-display.default-background`.
- **Offset**: the equipped background's own `offset` (if it sets one), else the group's `offset`, else `rank-display.offset`.
- **Text**: the group's `text`; if blank, its plain `name`, so something always shows.

## Offsets: ItemsAdder vs Nexo and Oraxen

You only store a **number**. The plugin writes it in the right form:

| Pack plugin | Chat (`%celestial_rank%`) | TAB (`%celestial_rank_tab%`) |
|---|---|---|
| ItemsAdder | `:offset_-33:` | `%img_offset_-33%` |
| Nexo | `<shift:-33>` | `<shift:-33>` |
| Oraxen | `<shift:-33>` | plain MiniMessage with the shift characters |

That's why there are two placeholders: use `%celestial_rank%` in chat and `%celestial_rank_tab%` in TAB.

## Rank Effects (`rankcolors.yml`)

```yaml
rank-color:
  colors:
    gold:
      display: '&6Gold'
      value: '&6'                # or a text-effect hex like &#F0F000
      icon: GOLD_INGOT
      permission: celestial.cosmetics.rankcolor.gold
```

## Keeping LuckPerms prefixes up to date

The plate is stored in LuckPerms and rebuilt whenever the player changes their effect or background. Since 4.27.13, on join (and for everyone online after a reload or a glyph migration) a player who already has the plugin's prefix gets it rewritten if it no longer matches, for example after switching pack plugin or editing offsets. Players who never had it only get one with `apply-on-join: true`.

## Simple mode

No pack plugin? Use a template that just colors the rank name:

```yaml
# config.yml
rank-display:
  template: '{effect}[{rank}]&r '

# cosmetics/rank-backgrounds.yml
rank-backgrounds:
  defaults:
    owner: { name: Owner }
    default: { name: Member }

# cosmetics/rankcolors.yml
rank-color:
  colors:
    gold: { display: '&6Gold', value: '&6', icon: GOLD_INGOT }
```

The player equips an effect (a color) that recolors their rank name.

## Placeholders

| Placeholder | Returns |
|---|---|
| `%celestial_rank%` | the full plate, **chat** form |
| `%celestial_rank_tab%` | the full plate, **TAB** form |
| `%rel_celestial_rank%` / `%rel_celestial_rank_tab%` | the plate as **this viewer** should see it (plate or plain text) |
| `%celestial_rank_self%` / `%celestial_rank_tab_self%` | the player's own rank as **their** client can show it |
| `%celestial_rankname%` | the plain rank name |
| `%celestial_rankcolor%` | the equipped effect code |
| `%celestial_rankbg%` | the equipped background glyph |

The relational and `_self` forms matter only with the legacy fallback on. See [Legacy Clients](Legacy-Clients).

## Designing plates

The **[Rank Badge Forge](Web-Tools#rank-badge-forge)** in the web panel designs backgrounds and rank text, previews them live and exports a ready resource pack for ItemsAdder, Nexo or Oraxen, plus the matching `rank-backgrounds.yml`.

## Tips

- Keep `&r` in the template, or the effect (especially a text-effect hex) also changes the text.
- Size each group's background to its text, then tune its `offset` once.
- Leave `apply-on-join: false` while you're still filling in glyphs.
- Turn on `debug-log` to see exactly which characters each prefix is built from.

---

Next: [Rank Backgrounds](Rank-Backgrounds)
