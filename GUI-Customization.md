# GUI Customization

Every menu (the main menu, category browsers, the actions menu, the Auction House, Crates and Search) is built from config. Any button can be **moved**, **restyled** or **hidden**, and any menu can get a resource-pack background.

## The core pattern

Almost every button follows the same structure:

```yaml
some.button.path:
  enabled: true            # false = hidden, and its slot does nothing
  slot: 22                 # checked against the menu's real size
  material: GRAY_DYE
  custom-model-data: 0     # a model number from your pack
  custom-item: ''          # or a Nexo/Oraxen/ItemsAdder item id (since 4.27.17)
  name: '&7Some Text'
  lore:
    - '&8An extra line'
  texture: 'eyJ0...'       # only with material: PLAYER_HEAD
```

`enabled: false` hides the item and disables its click, because the same slot is used to draw the button and to detect the click. A `slot` that doesn't fit the menu falls back to a default position instead of throwing an error.

For `custom-item` see [ItemsAdder, Nexo & Oraxen](Resource-Pack-Plugins#custom-item-icons). It's the way to show Nexo and Oraxen items on 1.21.4+.

## Main menu (`config.yml` > `menu`)

```yaml
menu:
  main-title: CelestialCosmetics
  main-size: 54
  filler:
    enabled: true
    material: RED_STAINED_GLASS_PANE
    name: ' '
  categories:
    tag:
      slot: 19
      material: PAPER
      custom-model-data: 10384
      name: '&#F5F56E&lTags'
    generalstats:
      slot: 41
      material: NETHER_STAR
      name: '&#F5F537&lGeneral Stats'
    # ...one entry per category
  empty:
    enabled: false
    material: GRAY_DYE
    name: '&7You don''t own any of these yet'
```

Each category button supports `enabled: false`. To hide a category from **everything** (menus, placeholders, crates), use `categories-enabled` instead.

The Auction House, Crates and Search buttons are configured under `auction.menu`, `crates-menu` and `search-menu`, with the same fields.

## Category submenus

```yaml
menu:
  category-size: 54
  category-title: 'CelestialCosmetics &7» &f{category}'
  content-slots: []          # [] = automatic layout, or exact slots: [10, 11, 12, ...]
  buttons:
    back:     { slot: 45, material: PAPER, name: '&e« Back' }
    previous: { slot: 48, material: PAPER, name: '&ePrevious page' }
    next:     { slot: 50, material: PAPER, name: '&eNext page' }
    clear:    { slot: 49, material: PAPER, name: '&cUnequip' }
```

`content-slots` controls where cosmetics appear **and** how many fit per page, so you can match any menu texture.

## Unequip All

A main-menu button that clears every category at once, including an active Set's pieces and the Rank Effect, Background and Glow cleanup:

```yaml
menu:
  buttons:
    clear-all:
      enabled: true
      slot: 49
      material: BARRIER
      name: '&cUnequip All'
```

Its lore is `menu-lore.clear-all-hint` in the language file.

## The actions menu (Equip / Withdraw / Auction)

Opened when a player clicks a cosmetic in their vault.

```yaml
actions-menu:
  title: '{cosmetic}'
  size: 27
menu:
  actions-buttons:
    item:     { slot: 13 }
    equip:    { slot: 11 }
    withdraw: { enabled: true, slot: 15, name: '&6&lWITHDRAW' }
    auction:  { enabled: true, slot: 20, name: '&#F5F537&lAUCTION' }
    back:     { slot: 22, name: '&e« Back' }
```

> `equip` has no `name:` because it shows one of two labels (Equip / Equipped). Those are `actions-equip-button-equip` and `actions-equip-button-equipped` in the language file.

## Confirmation menus

Shared by "confirm Auction House purchase" and "confirm paying to open a crate":

```yaml
menu:
  confirm-buttons:
    item:    { slot: 13 }
    confirm: { slot: 11, name: '&a&lCONFIRM' }
    cancel:  { slot: 15, name: '&c&lCANCEL' }
```

## Crates menu and rewards preview

```yaml
crates-menu:
  slot: 13                       # the Crates button on the main menu
  material: ENDER_CHEST
  name: '&#F5F537&lCrates'
  title: '&8Crates'
  pay-title: '&8Open crate?'
  show-odds: true
  sold-out-material: GRAY_DYE
  sold-out-custom-model-data: 0
  sold-out-custom-item: ''
  winners-show-date: true
  winners-show-open-number: true
  winners-color-by-cosmetic: true
menu:
  preview-buttons:
    previous: { slot: 46, name: '&ePrevious page' }
    open-key: { slot: 48, name: '&#F0F444&lOpen with Key' }
    buy:      { slot: 50, name: '&#F5F537&lBuy & Open' }
    next:     { slot: 52, name: '&eNext page' }
```

## Admin menu

```yaml
admin-menu:
  title: '&8Cosmetics &7» &cAdmin'
  size: 27
  create:
    tag: { slot: 10 }
    # ...one "create" button per category
  reload:
    slot: 25
    material: COMPARATOR
    name: '&6Reload config'
```

## Custom menu backgrounds

Any of the plugin's menus can show a resource-pack image as its background, drawn in the menu title:

```yaml
custom-guis:
  main-menu:       { image: '', offset: 0, text: '' }
  category-menu:   { image: '', offset: 0, text: '' }
  admin-menu:      { image: '', offset: 0, text: '' }
  auction-menu:    { image: '', offset: 0, text: '' }
  auction-confirm: { image: '', offset: 0, text: '' }
  search-menu:     { image: '', offset: 0, text: '' }
  actions-menu:    { image: '', offset: 0, text: '' }
  crates-list:     { image: '', offset: 0, text: '' }
```

- `image`: the glyph id of the background in your pack plugin (ItemsAdder, Nexo or Oraxen), sized to cover the inventory. Empty = plain chest look.
- `offset`: moves it into place (pixels, negative = left). Tune it in-game until the image lines up.
- `text`: optional title drawn on top of the image.

Each crate has its own `custom-gui` and `custom-gui-preview`, see [Crates](Crates#custom-menu-backgrounds). All of these are editable in the [Web Panel](Web-Panel) under **Settings > Advanced**.

For fully custom menus, also turn off the filler (`menu.filler.enabled: false`) and give each button a `custom-model-data` or `custom-item`.

## Lore text

Every static lore line (category descriptions, "You own Nx", "Click to equip", the Statistics box...) lives in the language file under `menu-lore`:

```yaml
messages:
  menu-lore:
    category:
      - '&7Selected: {selected}'
      - '&7Unlocked: &f{unlocked}&7/&f{total}'
      - ''
      - '&eClick to open'
    cosmetic-owned:
      - '&b| &7You own: &#F5F537{quantity}x'
    cosmetic-access-only:
      - '&b| &7Access granted by your rank or a set'
```

---

Next: [Admin Tools](Admin-Tools)
