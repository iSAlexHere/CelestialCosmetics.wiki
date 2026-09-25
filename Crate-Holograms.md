# Crate Holograms

Every linked [crate block](Crates#physical-crate-blocks) gets a floating hologram above it, with a **rotating preview** of the rewards inside and the current reward's icon spinning underneath.

Since 4.27.11 holograms are **built in**: they're drawn with Minecraft's own display entities, so **no hologram plugin is needed** (FancyHolograms is no longer used). On the first start after updating, old FancyHolograms crate holograms (`celestialcrate_*`) are deleted automatically so no crate shows two.

Hologram entities are never saved into the world: they appear when the crate's chunk loads and go away with it, so a crash or a removed crate can't leave duplicates behind.

## Global settings (`config.yml`)

```yaml
crate-holograms:
  enabled: true
  height-offset: 1.6          # blocks above the block's center
  billboard: CENTER           # FIXED, VERTICAL, HORIZONTAL or CENTER (always faces the player)
  text-alignment: CENTER      # LEFT, CENTER or RIGHT
  text-shadow: true
  see-through: false          # true = visible through blocks
  background: NONE            # NONE (Minecraft's dark box), TRANSPARENT (no box) or a hex like '1A1030'
  scale: 1.0
  visibility-distance: 0.0    # 0 = default render distance
  rotation-interval: 3        # seconds per reward; 0 = no rotation
  reward-item:                # the current reward's icon under the text
    enabled: true
    offset: -0.35
    scale: 0.5
    billboard: VERTICAL       # used when spin is off
    spin: true                # turns smoothly on itself (animated by the client)
    spin-speed: 90            # degrees per second
  preview-sample:             # holograms are seen by everyone, so previews use this sample
    name: Player
    rank: Member
    value: '25'
  lines-normal:
  - '&f&l{crate}'
  - '&7Cosmetics Crate &8({rewards} rewards)'
  - ''
  - '&#F0F0BC&lYOU COULD WIN'
  - '{reward_preview}'
  - '&8{reward_type} &7» {reward}'
  lines-limited:
  - '&f&l{crate}'
  - '&c&lLIMITED &7Cosmetics Crate'
  - ''
  - '&#F0F0BC&lYOU COULD WIN'
  - '{reward_preview}'
  - '&8{reward_type} &7» {reward}'
```

## Line tokens

| Token | Replaced with |
|---|---|
| `{crate}` | the crate's display name |
| `{reward}` | the current reward's name |
| `{reward_type}` | its type (Tag, Set...) |
| `{reward_preview}` | how it looks: a tag, a colored name, a styled stat, or a Set's full chat line with every effect |
| `{rewards}` | how many rewards the crate has |
| `{price}` | the crate's price |

Glyph tokens (`{glyph:id}`, `{shift:n}`) work in hologram lines too, see [ItemsAdder, Nexo & Oraxen](Resource-Pack-Plugins).

## Rotating preview

Every `rotation-interval` seconds the hologram moves on to the crate's next reward, going through all of them in a shuffled order. Every block of the same crate shows the same reward at the same time. The icon under the text changes with it.

Previews use `preview-sample`: the sample player name (name colors, join messages), the rank name, and the value shown by every stat.

## Normal vs Limited

A crate shows `lines-limited` when any reward has a `stock` cap, otherwise `lines-normal`. Force it either way per crate:

```yaml
crates:
  celestial:
    hologram:
      limited: true     # force Limited or Normal
      enabled: false    # no hologram for this crate
```

## A crate's own hologram

*Since 4.27.9.*

`crates.<id>.hologram.lines` replaces the shared lines for that crate only:

```yaml
crates:
  celestial:
    hologram:
      lines:
      - '&#F5F5B4&l✦ &#F0F0BC&lCELESTIAL CRATE &#F5F5B4&l✦'
      - '&7{rewards} exclusive rewards inside'
      - '&#F5F5B4-----------------------------'
      - '&#F0F0BC&lYOU COULD WIN'
      - '{reward}'
      - '{reward_preview}'
      - '&#F5F5B4-----------------------------'
      - '&eRight-click &7to open &8• &eLeft-click &7to preview'
      - '&7Price: &f{price}'
```

## Web panel

- **Settings > Advanced > Crate holograms**: every global option, including rotation, the floating icon, spin and the preview sample, with the list of tokens.
- **Crate editor > Hologram**: turn the hologram on or off for that crate and edit its own lines. Empty = the shared design.

## Troubleshooting

- `crate-holograms.enabled` must be `true`, and the crate must not have `hologram.enabled: false`.
- The block must be linked: `/cosmetics crate blocks` lists them. Blocks declared in `crates.<id>.blocks` are linked after a restart or reload.
- The hologram sits `height-offset` blocks above the block's center.
- Colors in the reward preview come from text effects in your resource pack; without the pack they show as plain colors.

---

Next: [Daily Rewards](Daily-Rewards)
