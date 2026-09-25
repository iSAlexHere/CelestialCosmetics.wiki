# Stats: Rebirth, Custom Stats, General Stats

Stat cosmetics style a **number that comes from another plugin**: a rebirth or prestige level, a player level, a rankup, anything a PlaceholderAPI placeholder returns. The player owns and equips the **style**; the number is read live.

There are two kinds:

| Kind | Types | Source placeholder |
|---|---|---|
| **Single stat** | `rebirth`, `customstat1`, `customstat2`, `customstat3` | One per category, set in `config.yml` |
| **General Stats** | `generalstats` | Each cosmetic carries its own list of placeholders |

## Single stats: Rebirth and Custom Stat 1/2/3

Each category styles one placeholder, set in `config.yml`:

```yaml
rebirth-enabled: true
rebirth-default-style: default_rainbow
rebirth-source-placeholder: '%eddungeons_leveling_level_rebirth_formatted%'
customstat1-enabled: true
customstat1-default-style: default_rainbow
customstat1-source-placeholder: '%player_level%'
customstat2-source-placeholder: ''     # empty = shows nothing
customstat3-source-placeholder: ''
```

A style:

```yaml
# cosmetics/rebirth.yml  (customstatN.yml uses customstatN-styles)
rebirth-styles:
  classic:
    display: '&6Classic'
    icon: BLAZE_POWDER
    prefix: '&6['
    text: 'R{value}'                     # {value} = the source placeholder's value
    suffix: '&6]'
    gradient: ['#fcd700', '#6cfc00']     # optional, colors "text" letter by letter
    bold: false                          # optional
```

- `%celestial_rebirth%`, `%celestial_customstat1%`, `%celestial_customstat2%` and `%celestial_customstat3%` return the styled value.
- With nothing equipped, the `*-default-style` is used; with no default style, the raw value.
- Each slot has its own `categories-enabled.<type>` toggle, its own menu button and its own permission nodes.

Use the Custom Stat slots for a second or third progression stat next to Rebirth, for example a rankup value from another plugin.

## General Stats

*Since 4.27.0.*

A **General Stats** cosmetic styles **several stats at once**. Each cosmetic has its own list of **slots**, and every slot has its own source placeholder and its own style. The slots are rendered in order and joined into one piece.

```yaml
# cosmetics/generalstats.yml
general-stats-styles:
  default_rainbow:
    display: '&#fc0000Rainbow &7(Static)'
    icon: PRISMARINE_CRYSTALS
    slots:
    - placeholder: '%eddungeons_leveling_level_rebirth_formatted%'
      prefix: '&7['
      text: '★R{value}★'
      suffix: '&7]'
      gradient: ['#fc0000', '#fc6c00', '#fcd700', '#6cfc00', '#0fe56c', '#398eee', '#8b00ff']
    - placeholder: '%player_level%'
      prefix: '&7['
      text: '★LVL{value}★'
      suffix: '&7]'
      gradient: ['#fc0000', '#fc6c00', '#fcd700', '#6cfc00', '#0fe56c', '#398eee', '#8b00ff']
```

Renders as something like `[★R12★] [★LVL40★]` through `%celestial_generalstats%`.

```yaml
# config.yml
general-stats-default-style: default_rainbow   # used when nothing is equipped
general-stats-separator: ' '                   # between the slots
```

Why use it: one cosmetic can style every stat of your server together, so you don't need a separate category (and a separate crate reward) for each stat. The default install ships 110 General Stats styles (rebirth + player level, one per text effect), every default Set includes its matching one, and CelestialChat's default format uses `%celestial_generalstats%`.

In the [Web Panel](Web-Panel), General Stats cosmetics have a **Stat slots** editor: add or remove slots and style each one with a live preview.

## Where stats show

Put the placeholder anywhere your chat, TAB or scoreboard plugin reads PlaceholderAPI:

```yaml
"%celestial_generalstats% %celestial_tag% %celestial_rank% %celestial_namecolor%{name} &8» %celestial_chatcolor%{message}"
```

Hologram previews and crate previews use a sample value instead of a real player's stat: `crate-holograms.preview-sample.value` (default `25`).

---

Next: [The Rank System](Rank-System)
