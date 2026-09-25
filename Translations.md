# Languages & Translations

Every player-facing string in CelestialCosmetics comes from config: menu titles, buttons, lore, crate text, command replies, help lines and the admin wizard. Nothing is hardcoded.

## Choosing a language

*Since 4.27.3.*

```yaml
# config.yml
language: en
```

Bundled languages:

| Code | Language |
|---|---|
| `en` | English |
| `es` | Spanish |
| `fr` | French |
| `ro` | Romanian |
| `de` | German |
| `pt` | Portuguese |

Each one is its own file in `languages/` (`messages_en.yml`, `messages_es.yml`...). Change `language:` and run `/cosmetics reload`, or pick it in the [Web Panel](Web-Panel) under **Settings > General**. The panel's **Messages** page edits whichever language is active.

An unknown language code falls back to English with a warning in the console.

## Adding your own language

1. Copy `languages/messages_en.yml` to, for example, `languages/messages_it.yml`.
2. Translate the values, keeping `&` / `&#RRGGBB` codes and `{tokens}` in place.
3. Set `language: it` and reload.

Any key missing from your file falls back to English, and keys added by later updates are filled in automatically (in English) so nothing shows up blank.

## What lives where

**`languages/messages_<code>.yml`** holds every sentence: base messages, trade and Auction House text, crate messages, cosmetic descriptions and lore templates (`menu-lore.*`), command replies and help lines (`cli.*`), and the admin wizard prompts (`wizard.*`).

**`config.yml`** holds menu **titles** and **button names**: the category buttons (`menu.categories.<type>.name`), Auction House, Crates and Search buttons, admin buttons and navigation (Back, Previous, Next, Unequip, Unequip All). Translate those too for a complete translation.

## Type labels: one key, everywhere

A category's name ("Chat Color", "Rank Effect"...) appears in many places: crate reward lore, trade items, the Auction House, the actions menu, the wizard and descriptions (`{type}`, `{type_lower}`, `{type_upper}`). One map drives all of them:

```yaml
messages:
  type-labels:
    tag: Tags
    rebirth: Rebirth Color
    customstat1: Custom Stat 1
    customstat2: Custom Stat 2
    customstat3: Custom Stat 3
    generalstats: General Stats
    namecolor: Name Color
    rankcolor: Rank Effect
    rankbg: Rank Background
    chatcolor: Chat Color
    emoji: Emojis
    glow: Glow
    joinmessage: Join Message
    leavemessage: Leave Message
    chatemoji: Chat Emoji
    set: Cosmetic Set
```

Keep it in sync with the matching `menu.categories.<type>.name` in `config.yml`. A missing key falls back to the built-in English name.

## Help lines

*Since 4.27.5.*

`/cosmetics help` builds its list from `cli.help.<command>` (one description per command) plus `help-header`, `help-crate-header`, `help-line`, `help-footer` and `usage`. A command used with missing or wrong arguments shows just its own usage line.

## Multi-line crate messages

*Since 4.27.6.*

`crate-won`, `crate-duplicate`, `crate-pity-triggered` and `crate-broadcast` accept either one line or a **list of lines** (a framed block). Start a line with `<center>` to center it in chat. `{crate}` becomes the crate's name as a clickable link to its rewards preview, with the hover text from `crate-click-hover`. See [Crates](Crates#crate-messages).

## Two-state buttons

The actions menu's Equip button shows one of two labels depending on state, so it's translated in the language file instead of `config.yml`: `actions-equip-button-equip` / `actions-equip-button-equipped`.

## Small standalone strings

| Key | Used for |
|---|---|
| `chatcolor-preview-sample` | Sample text shown after a Chat Color in previews |
| `full-set-label` | Fills `{full_type}` for a Set in Limited Edition text |
| `none-label` | Shown in a category's lore when nothing is equipped |
| `cleared-all` | Sent after "Unequip All" |
| `limited-edition-date-format` / `limited-edition-month-format` | Date formats of the Limited Edition lore (Java date patterns) |

## What isn't translated by the language file

Cosmetic **content** (names such as "Elrond" or "Sparkle Entrance" in `cosmetics/*.yml`) and crate names in `crates.yml` are your own content. Edit those files to translate them.

## Checklist for a full translation

1. Pick a bundled language, or create `messages_<code>.yml`.
2. Translate every menu title and button `name:` in `config.yml` (`menu.*`, `auction.menu.*`, `admin-menu.*`, `crates-menu.*`, `search-menu.*`).
3. Fill in `messages.type-labels` to match `menu.categories.<type>.name`.
4. Keep `{category}` in `menu.category-title` so submenus name their category.
5. `/cosmetics reload` and click through every menu once.

---

Next: [Network Sync](Network-Sync)
