# Rank Backgrounds

A **Rank Background** is the plate image drawn behind the rank text (see [The Rank System](Rank-System)). It's a full cosmetic type (`rankbg`): owned in the vault, equipped from `/cosmetics`, and restrictable per rank.

The equipped [Rank Effect](Rank-System) tints the background, so the **same** background looks different with each effect. Keep backgrounds **light or greyscale** if you want effects to recolor them cleanly.

## Configuration (`cosmetics/rank-backgrounds.yml`)

```yaml
rank-backgrounds:
  owner_plate:
    display: '&fOwner Plate'
    value: '{glyph:owner_plate}'   # the background glyph
    ranks: [owner]                 # optional: only these groups may use it
    offset: -35                    # optional: its own text offset
    icon: ITEM_FRAME
    permission: celestial.cosmetics.rankbg.owner_plate
  wide_plate:
    display: '&fWide Plate'
    value: '{glyph:wide_plate}'
    ranks: [manager, srmod]
    icon: WHITE_BANNER

  defaults:                        # each group's own default plate, see Rank System
    owner:
      name: Owner
      text: '{glyph:owner_text}'
      background: '{glyph:owner_bg}'
      offset: '-33'
```

| Field | Meaning |
|---|---|
| `display` | name shown in the menu |
| `value` | the background glyph, preferably a `{glyph:id}` token |
| `ranks` | *(optional)* LuckPerms groups allowed to use it |
| `offset` | *(optional)* text offset for this background, overriding the group's own |
| `icon` | menu icon (Material, `PLAYER_HEAD` + `texture:`, `custom-model-data` or `custom-item`) |
| `permission` | defaults to `celestial.cosmetics.rankbg.<id>` |

`defaults` is a reserved key, not a cosmetic: it holds each group's name, text, default background and offset.

## Per-rank restriction

Backgrounds are sized to a rank's text, so a narrow plate won't fit a long rank like **MANAGER**. The `ranks:` list controls who can use each one:

- **Empty or missing**: every rank may use it.
- **With ranks**: it's **hidden in the menu** for other ranks, **can't be equipped** by them, and is **never shown** even if it was equipped before a rank change.

## Per-background offset

A wider or narrower plate needs a different offset to center the text. Set `offset:` on the background and it's used instead of the group's `offset` while that background is equipped. Leave it out (or `0`) to use the group's.

## Resolution order

```
equipped background (if its ranks allow the group)  ->  the group's default background  ->  rank-display.default-background
```

## Equipping and giving

- **Players:** `/cosmetics`, then Rank Background, then click one you own.
- **Admins:** `/cosmetics give <player> rankbg <id>` (a real, tradeable copy) or `/cosmetics set <player> rankbg <id>` (force-equip).

Backgrounds are earned like any other cosmetic: from [Crates](Crates), given by an admin, or granted by permission.

## Creating backgrounds

Draw them yourself in your pack plugin, or design them in the **[Rank Badge Forge](Web-Tools#rank-badge-forge)**: it generates the plate images, the glyph config for ItemsAdder, Nexo or Oraxen, and the `rank-backgrounds.yml` entries with `{glyph:id}` tokens.

---

Next: [Glows](Glows)
