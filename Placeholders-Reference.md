# Placeholders Reference

CelestialCosmetics registers a PlaceholderAPI expansion with the identifier `celestial`.

## Cosmetics

| Placeholder | Returns |
|---|---|
| `%celestial_tag%` | Equipped Tag (empty if none) |
| `%celestial_emoji%` | Equipped Emoji, with a space before it (empty if none) |
| `%celestial_namecolor%` | Equipped Name Color code (else `namecolor-default`) |
| `%celestial_namecolor_legacy%` | The same, rounded to the nearest of the 16 legacy colors, see [below](#celestial_namecolor_legacy-and-the-overhead-nametag) |
| `%celestial_chatcolor%` | Equipped Chat Color code (else `chatcolor-default`) |
| `%celestial_rebirth%` | Styled rebirth value (else the default style, else the raw value) |
| `%celestial_customstat1%` / `2` / `3` | Styled Custom Stat values, same logic |
| `%celestial_generalstats%` | Equipped General Stats cosmetic, every slot styled and joined (else `general-stats-default-style`) |
| `%celestial_glow%` | Equipped Glow color name |
| `%celestial_set%` | Active Set's display name |
| `%celestial_keys_<crate>%` | Keys the player holds for that crate, e.g. `%celestial_keys_celestial%` |

A disabled category returns an empty value. [Rank defaults](Configuration-Files#rank-defaults) are applied automatically.

## Rank

| Placeholder | Returns |
|---|---|
| `%celestial_rank%` | The full rank plate, **chat** form. Always the plate. |
| `%celestial_rank_tab%` | The full rank plate, **TAB** form. Always the plate. |
| `%celestial_rank_self%` | The player's own rank as **their** client can show it: the plate, or the text fallback |
| `%celestial_rank_tab_self%` | The same, TAB form |
| `%celestial_rankname%` | The plain rank name (the group's `name`) |
| `%celestial_rankcolor%` | The equipped Rank Effect code |
| `%celestial_rankbg%` | The equipped Rank Background glyph |

## Relational (per viewer)

| Placeholder | Returns |
|---|---|
| `%rel_celestial_rank%` | The target's rank as **this viewer** should see it (chat form) |
| `%rel_celestial_rank_tab%` | The same, TAB form |
| `%rel_celestial_rank_reversed%` | Like `%rel_celestial_rank%` with viewer and target swapped, for plugins that pass them the other way |
| `%rel_celestial_rank_tab_reversed%` | TAB form of the reversed variant |

The relational and `_self` forms only differ from the plain ones when `rank-display.legacy-fallback.enabled` is `true`. See [Legacy Clients](Legacy-Clients) for which one to use where.

## Chat format example

```yaml
"%celestial_generalstats% %celestial_tag% %rel_celestial_rank% %celestial_namecolor%{name}%celestial_emoji% &8» %celestial_chatcolor%{message}"
```

Put `%celestial_namecolor%` **immediately** before the name: legacy color codes don't reset on their own, so the name could inherit a color from whatever came before.

## TAB

```yaml
# TAB groups.yml
_DEFAULT_:
  tabprefix: '%celestial_rank_tab% '
  customtabname: '%celestial_namecolor%%player%'
  tagprefix: '%celestial_namecolor%%celestial_rank_tab% '
```

- Use the `_tab` forms in TAB. With ItemsAdder they use the `%img_offset%` form of the offset.
- With the legacy fallback on, use `%rel_celestial_rank_tab%` instead.
- With **Oraxen**, turn on `minimessage-support: true` in TAB's config: the `_tab` placeholders return MiniMessage. See [ItemsAdder, Nexo & Oraxen](Resource-Pack-Plugins#oraxen).
- Keep TAB's placeholder support on so placeholders inside cosmetic values resolve.

The `tagprefix` order above (name color first) is the one confirmed to keep [glow](Glows#making-it-reliable-on-every-tab-config) colors reliable.

### `%celestial_namecolor_legacy%` and the overhead nametag

The nametag above a player's head can only use one of the **16 legacy colors**, a client limit that applies whatever plugin builds it. A hex `%celestial_namecolor%` there silently shows no color. `%celestial_namecolor_legacy%` rounds the Name Color to the closest legacy color, so it's safe anywhere a scoreboard team color is involved. Everywhere else (chat, tab list, menus) keep the full-color `%celestial_namecolor%`.

## Placeholders and glyphs inside cosmetic values

`tag`, `emoji`, `namecolor`, `chatcolor`, `rankcolor`, `rankbg`, the stats and the rank placeholders resolve any PlaceholderAPI placeholder written inside a cosmetic's `value:` (or a stat's `prefix:` / `suffix:`), and turn `{glyph:id}` / `{shift:n}` tokens into the active pack plugin's form. So an ItemsAdder `%img_offset_-40%` or a glyph token inside a tag works even if your chat plugin doesn't support nested placeholders.

```yaml
tags:
  aligned:
    display: '&6Aligned Tag'
    value: '{shift:15}[&6TAG&f]{shift:-15}'
    icon: NAME_TAG
```

If an embedded placeholder still shows as text, test it on its own with `/papi parse <player> %placeholder%`.

## CelestialChat placeholders

`%celestialchat_channel%`, `%celestialchat_channel_display%`, `%celestialchat_channel_<id>%` and `%celestialchat_cooldown%`. See [CelestialChat](CelestialChat#placeholders).

---

Next: [Troubleshooting & FAQ](Troubleshooting-FAQ)
