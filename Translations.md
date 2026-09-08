# Translations

Every player-facing string in CelestialCosmetics, from menu titles and button names to lore, crate text, command responses, and the admin wizard, is config-driven. Nothing is hardcoded in a way that can't be overridden. This page is the map of *where* to translate what.

## The two files that matter

**`messages.yml`** holds every sentence: base messages, trade/Auction House text, crate text, cosmetic descriptions, command responses (`cli.*`), and the admin creation wizard's prompts (`wizard.*`).

**`config.yml`** holds every menu *title* and *button name*: category names, the Auction House/Crates/Search buttons, admin buttons, and navigation (Back/Previous/Next/Unequip/Unequip All).

Both are reloadable with `/cosmetics reload`, so no restart is needed to see a translation change.

## Type labels: one key, everywhere <sup>(since 4.18.0)</sup>

A category's display name, like "Chat Color" or "Rank Effect", shows up in a lot more places than just its own menu button: crate reward lore, trade item lore, the Auction House, the actions menu, the admin wizard, and cosmetic descriptions (`{type}`, `{type_lower}`, `{type_upper}`). Rather than hunting all of those down individually, `messages.yml` has one dedicated map that drives all of them at once:

```yaml
messages:
  type-labels:
    tag: Tags
    rebirth: Rebirth Color
    customstat1: Custom Stat 1
    customstat2: Custom Stat 2
    customstat3: Custom Stat 3
    namecolor: Name Paint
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

Change a type's name here once, and it updates **everywhere** that type is mentioned. Keep it in sync with the matching `menu.categories.<type>.name` in `config.yml`, so the category button and everywhere else agree. Before 4.18.0 these two could drift apart because most of this map didn't exist yet (only `namecolor` and `set` had entries), so a type's name could show correctly on its category button but fall back to the English default everywhere else.

> **Upgrading from before 4.18.0?** Check that all 15 keys above are present in your `messages.yml`. Any missing key silently falls back to the plugin's built-in English name for that type.

## Two-state buttons

A handful of buttons show one of **two** different labels depending on state, which a single static `name:` field in `config.yml` can't represent. These live in `messages.yml` instead:

| Button | Keys |
|---|---|
| Equip (actions menu) | `actions-equip-button-equip` / `actions-equip-button-equipped` |

## Small standalone strings <sup>(since 4.18.0)</sup>

A few short pieces of text used to be hardcoded in Java with no config key backing them at all. They're now in `messages.yml`:

| Key | Used for |
|---|---|
| `chatcolor-preview-sample` | The sample text shown after a Chat Color in previews (menus, crate rewards) |
| `full-set-label` | Fills `{full_type}` for a Set-type limited/unique crate reward, instead of the type label |
| `none-label` | Shown in a category's lore (`{selected}`) when nothing is equipped |
| `cleared-all` | Sent after clicking "Unequip All" |

## What stays untranslated by default

The actual cosmetic *content*, names like "Dragon" or "Dubstep Wobble" inside `cosmetics/*.yml`, is separate from the UI chrome above, and isn't touched by a UI translation pass unless you edit those files too.

## Checklist for a full translation

1. Translate every value in `messages.yml`, keeping `&`/`&#RRGGBB` color codes and `{placeholder}` tokens exactly where they are.
2. Translate every menu title/button `name:` in `config.yml` (`menu.*`, `auction.menu.*`, `admin-menu.*`, `crates-menu.*`, `search-menu.*`).
3. Fill in all 15 entries of `messages.type-labels`, matching `menu.categories.<type>.name`.
4. Set `menu.category-title` to include the `{category}` token (e.g. `"MyServer » {category}"`) so the submenu title actually names the category you're in.
5. `/cosmetics reload` and click through every menu once to catch anything missed.

---

Next: [GUI Customization](GUI-Customization.md)
