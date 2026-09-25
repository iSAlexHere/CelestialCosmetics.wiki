# Configuration Files

CelestialCosmetics splits its configuration across **several files in folders** instead of one giant `config.yml`, so each concern stays isolated even with hundreds of cosmetics.

Everything lives in `plugins/CelestialCosmetics/` and is merged into one configuration in memory at startup, so files can reference each other (a set in `sets.yml` pointing at a tag from `tags.yml`) with no extra syntax.

```
plugins/CelestialCosmetics/
├── config.yml
├── crates.yml
├── languages/
│   ├── messages_en.yml
│   ├── messages_es.yml
│   ├── messages_fr.yml
│   ├── messages_ro.yml
│   ├── messages_de.yml
│   └── messages_pt.yml
└── cosmetics/
    ├── tags.yml
    ├── rebirth.yml
    ├── customstat1.yml / customstat2.yml / customstat3.yml
    ├── generalstats.yml
    ├── namecolors.yml
    ├── chatcolors.yml
    ├── rankcolors.yml
    ├── rank-backgrounds.yml
    ├── emojis.yml
    ├── glows.yml
    ├── joinmessages.yml
    ├── leavemessages.yml
    ├── chatemojis.yml
    └── sets.yml
```

| File | Contains |
|---|---|
| `config.yml` | General settings: language, glyph provider, storage, economy, category toggles, menus, crate holograms, the `rank-display` settings, stats sources, the web panel token |
| `crates.yml` | Every crate: rewards, pity, daily keys, announcements, blocks, per-crate hologram |
| `languages/messages_<code>.yml` | Every player and console message, lore templates and help lines, one file per language. See [Languages & Translations](Translations) |
| `cosmetics/tags.yml` | Tags |
| `cosmetics/rebirth.yml` | Rebirth styles |
| `cosmetics/customstat1.yml` / `2` / `3` | The three Custom Stat slots, see [Stats](Stats) |
| `cosmetics/generalstats.yml` | General Stats styles, see [Stats](Stats) |
| `cosmetics/namecolors.yml` | Name Colors |
| `cosmetics/chatcolors.yml` | Chat Colors |
| `cosmetics/rankcolors.yml` | Rank **Effects** (`rank-color.colors`), see [Rank System](Rank-System) |
| `cosmetics/rank-backgrounds.yml` | Rank **Backgrounds**, plus each LuckPerms group's default plate under `defaults:`, see [Rank Backgrounds](Rank-Backgrounds) |
| `cosmetics/emojis.yml` | Emojis (shown after the tag) |
| `cosmetics/glows.yml` | [Glows](Glows) |
| `cosmetics/joinmessages.yml` | [Join Messages](Join-Messages) |
| `cosmetics/leavemessages.yml` | [Leave Messages](Leave-Messages) |
| `cosmetics/chatemojis.yml` | [Chat Emojis](Chat-Emojis) |
| `cosmetics/sets.yml` | [Sets](Sets) |

## Editing safely

1. Edit the files with any text editor, with the server running or stopped. Or use the [Web Panel](Web-Panel), which writes the same files.
2. Run `/cosmetics reload` (or the Reload button in `/cosmetics admin` or the panel).
3. Check the console. Broken references (a set pointing at a tag that doesn't exist) are logged at reload instead of causing errors.

## Automatic migration

These happen on startup, no action needed:

1. **Single file to multiple files.** A very old all-in-one `config.yml` is split into the files above.
2. **Flat to folders (4.15.0).** Cosmetic files that sat directly in the plugin folder are **moved** into `cosmetics/`, a plain file move that keeps comments and formatting.
3. **messages.yml to languages/ (4.27.3).** The old `messages.yml` is moved to `languages/messages_en.yml`, keeping every edit you made.
4. **Rank settings to config.yml (4.26.1).** The general rank settings moved from `cosmetics/rankcolors.yml` to the `rank-display:` section of `config.yml`, and each group's default plate moved to `rank-backgrounds.yml` under `defaults:`.
5. **New settings are added to your files.** When an update adds an option or a message, it is inserted into your own `config.yml` and language files with its default value and comment. Your values, comments and order are never changed; if an existing value would be affected, that file's update is skipped and logged. A `.bak` copy of the file is kept every time.

   Only `config.yml` and the language files are updated this way, since their keys are the plugin's own settings. `crates.yml` and `cosmetics/*.yml` are your content, so they are only written when they don't exist yet: an update never re-adds a cosmetic you deleted or touches one you customized.

Back up the plugin folder before updating anyway.

## The main `config.yml` settings

```yaml
language: en                 # en, es, fr, ro, de, pt or your own messages_<code>.yml
glyph-provider: auto         # auto, itemsadder, nexo, oraxen or none

storage:
  type: sqlite               # sqlite (one server) | mysql (network)
  file: cosmetics.db
  mysql: { host: localhost, port: 3306, database: celestialcosmetics, username: root, password: '' }

categories-enabled:          # turn whole categories on or off
  tag: true
  generalstats: true
  rankbg: true
  # ...one entry per category

economy:
  economy-mode: vault        # vault | eddungeons | pinnaprison | commands
  currency: credits

rebirth-source-placeholder: '%eddungeons_leveling_level_rebirth_formatted%'
customstat1-source-placeholder: '%player_level%'
general-stats-default-style: default_rainbow
set-preview-format: '{generalstats} {tag} {rankcolor} {namecolor} {emoji} &8» {chatcolor}'
chatcolor-default: '&f'
namecolor-default: '&f'

rank-display:                # see Rank System
  weight: 200
  template: '&f{effect}{background}&r{offset}&f{text}&f'
  legacy-fallback: { enabled: false }

crate-holograms:             # see Crate Holograms
  enabled: true

web:                         # see Web Panel
  enabled: true
  token: ''

rank-defaults: {}            # cosmetics applied per LuckPerms group when nothing is equipped
```

Where each section is explained:

- `language`: [Languages & Translations](Translations)
- `glyph-provider`, `custom-item`: [ItemsAdder, Nexo & Oraxen](Resource-Pack-Plugins)
- `storage`: [Network Sync](Network-Sync)
- `economy`: [Economy Integration](Economy-Integration)
- stats, `general-stats-*`: [Stats](Stats)
- `set-preview-format`: [Sets](Sets#set-preview-line)
- `rank-display`: [Rank System](Rank-System) and [Legacy Clients](Legacy-Clients)
- `menu`, `custom-guis`, `auction.menu`, `crates-menu`, `search-menu`: [GUI Customization](GUI-Customization)
- `crate-holograms`: [Crate Holograms](Crate-Holograms)
- `web`: [Web Panel](Web-Panel)

## Rank defaults

`rank-defaults` applies cosmetics automatically to a LuckPerms primary group when the player has nothing equipped in that category. No permission is needed.

```yaml
rank-defaults:
  vip:
    namecolor: gold
    rankbg: vip_blue
  default:
    generalstats: default_rainbow
```

## Anatomy of a cosmetic entry

Most cosmetics share this shape:

```yaml
tags:
  fire:
    display: '&#FF4500Fire'                     # name in menus
    value: '&7[&#FF4500&lFIRE&7]'              # what the placeholder returns
    icon: BLAZE_POWDER                          # Material, or PLAYER_HEAD + texture
    permission: celestial.cosmetics.tag.fire    # optional, this is the default
    description:                                # optional, replaces the lore template
      - '&fA burning tag.'
    texture: 'eyJ0ZXh0...'                      # optional, for icon: PLAYER_HEAD
    custom-model-data: 0                        # optional, a model number
    custom-item: ruby                           # optional, a Nexo/Oraxen/ItemsAdder item id
    limited-edition: 0                          # optional, see Limited Editions
    release-date: '2026-05-01'                  # optional, shows the Age line
```

Stats use `prefix` / `text` / `suffix` / `gradient` / `bold` instead of `value` (see [Stats](Stats)). Sets use `cosmetics:` (see [Sets](Sets)). Chat emojis add `shortcode:`. Rank backgrounds add `ranks:` and `offset:`.

---

Next: [Languages & Translations](Translations)
