# Crates

A complete crate system: weighted rewards, keys, seasonal events, globally limited rewards, pity, server-wide announcements, physical crate blocks and [built-in holograms](Crate-Holograms).

## Crate types

| Type | `always-open` | Behavior |
|---|---|---|
| **Simple crate** | `true` | Always available. Usually opened with a key or by paying. |
| **Seasonal crate** | `false` | Closed by default. An admin opens it for a limited time (or permanently) for events. |

## Configuration (`crates.yml`)

```yaml
crates:
  celestial:
    display: '&#F0F43CCelestial Crate'
    icon: ENDER_CHEST
    price: 0                 # 0 = keys only, no paid opening
    currency: credits        # optional, a different currency for this crate
    always-open: false       # seasonal: an admin controls the open window
    pity-threshold: 40       # optional, see Pity
    key-icon:                # optional, the look of this crate's keys
      material: TRIPWIRE_HOOK
      name: '&#F0F43CCelestial Key'
      custom-model-data: 0
      custom-item: ''        # or a Nexo/Oraxen/ItemsAdder item id
    rewards:
      - type: set
        id: rainbow
        weight: 1
        stock: 1             # only 1 copy will EVER be won on the server
        broadcast: true      # announce server-wide when someone wins it
        pity: true           # counts for the pity guarantee
      - type: set
        id: aurora
        weight: 2
        stock: 3
        broadcast: true
      - 'set:metallic:2:5'   # shorthand: type:id:weight:stock
      - 'tag:red_shake:8'    # shorthand without stock = unlimited
    announce:
      interval: 300          # seconds between announcements while open
      messages: [...]        # see Crate messages
    hologram:
      lines: [...]           # see Crate Holograms
    blocks:
      - { world: world, x: 100, y: 65, z: 200 }

  starter:
    display: '&7Starter Crate'
    icon: CHEST
    price: 250
    always-open: true
    rewards:
      - 'chatcolor:fire:10'
      - 'emoji:rainbow:15'
```

### Reward formats

- **Shorthand:** `'type:id:weight'` or `'type:id:weight:stock'`
- **Map:** supports every option (`stock`, `broadcast`, `pity`)

Any cosmetic type can be a reward, including `generalstats` and `set`.

## Odds

*Changed in 4.27.0.*

Every open draws **exactly one** reward from a fairly weighted pool: a reward's real chance is its `weight` divided by the total weight of the rewards still available. The crate lore shows each reward's weight **exactly as typed** (a weight of `250` reads "Chance: 250%"), so you control what players see; the real draw still uses the true share behind the scenes. Sold-out rewards leave the pool.

> "Independent rolls" were removed in 4.27.0. A crate always gives one reward per open.

## Global stock

`stock: N` makes a reward **limited across the whole server** (or network). Once N copies have been won (claimed atomically, so two simultaneous opens can never both win the last copy), it leaves the pool and shows **SOLD OUT** in the preview. Omit `stock` for unlimited rewards.

`broadcast: true` announces the win server-wide the first time a player wins it.

The rewards preview lists who won each limited reward, optionally with the date and the open number (see [Limited Editions](Limited-Editions#crate-winners-list)).

### Resetting stock

```
/cosmetics crate resetstock <crate>               reset every reward of that crate
/cosmetics crate resetstock <crate> <type> <id>   reset one reward
/cosmetics crate removewinner <crate> <type> <id> <player> [player2...]
```

`resetstock` clears the counter and the "Won by" list. `removewinner` removes specific names and frees 1 unit of stock per name. Neither ever removes a cosmetic a player already received.

## Pity

Flag rare rewards with `pity: true` and give the crate a `pity-threshold`. If a player opens the crate that many times **in a row without any pity reward**, the next open is **guaranteed** to give one (picked among the pity rewards by weight). The counter is per player per crate and resets whenever a pity reward is won.

```
/cosmetics crate pity <player> <crate>          show a player's counter
/cosmetics crate pity <player> <crate> reset    reset it
```

## Daily keys

Any crate can give keys on login on a cooldown (`daily: true`, `daily-keys`, `daily-cooldown-hours`). See **[Daily Rewards](Daily-Rewards)**.

## Opening a crate

- **With a key:** uses 1 key.
- **By paying:** only if `price > 0`; always asks for confirmation first.
- A **roulette animation** spins and slows down onto the prize. The reward is granted before the animation starts, so closing the menu never loses it. A player can only run one open at a time, so an open can't be triggered twice.

Every win adds a real, stackable copy to the vault. Duplicates are extra copies to keep, trade or sell.

## Rewards preview

Shift-click a crate in the menu, left-click a crate block, click the crate name in a chat message, or run `/cosmetics crate preview <crate>`:

- every reward with its chance
- stock left for limited rewards and who won them
- a full preview line for Sets, built with the viewer's own name
- **Open with Key** and **Buy & Open** buttons

## Crate messages

Announcements (`announce.messages`) and the `crate-won`, `crate-duplicate`, `crate-pity-triggered` and `crate-broadcast` messages <sup>(since 4.27.6)</sup> can be a single line or a **block of lines**:

```yaml
announce:
  interval: 300
  messages:
  - - '&#F5F5B4-----------------------------------------------------'
    - '<center>&#F0F0BC&l✦ &l{crate} &#F0F0BC&l✦'
    - '<center>&fis &a&lOPEN &7({time} left)'
    - '<center>&7Click the crate name to see its rewards'
    - '&#F5F5B4-----------------------------------------------------'
```

- One announcement is picked at random every `interval` seconds while the crate is open.
- `<center>` at the start of a line centers it in chat (measured per character, bold included).
- `{crate}` becomes the crate's name as a **clickable link** that opens its rewards preview, with the hover text `crate-click-hover`.
- `{time}` and `{price}` also work in announcements.

Win messages live in the [language file](Translations#multi-line-crate-messages). Announcements go to players with `celestial.cosmetics.crate.broadcast` (default: everyone).

## Keys

Keys are physical, tradeable items tied to one crate. Right-click a key to open its crate.

```
/cosmetics crate givekey <player> <crate> [amount]
```

Their look comes from `crates.<id>.key-icon` (`material`, `name`, `lore`, `custom-model-data`, `custom-item`, `texture`). `%celestial_keys_<crate>%` shows how many a player holds.

## Seasonal crates

```
/cosmetics crate enable <crate> <7d|12h30m|always>
/cosmetics crate disable <crate>
```

Durations combine `d`, `h`, `m` and `s` (`3d12h`, `90m`). The open state and remaining time survive restarts, and announcements resume on their own.

## Physical crate blocks

Link any block (chest, ender chest, a Nexo/Oraxen/ItemsAdder block...) to a crate:

```
/cosmetics crate setblock <crate>                        then right-click the block
/cosmetics crate setblock <crate> <world> <x> <y> <z>    direct, works from console
/cosmetics crate removeblock                             then right-click the block
/cosmetics crate blocks                                  list every linked block
```

- **Right-click** opens the crate, **left-click** opens the preview.
- Linked blocks **can't be broken** until unlinked.
- A [hologram](Crate-Holograms) appears above each linked block.

Blocks can also be declared in `crates.yml` and are linked on every start and reload:

```yaml
crates:
  celestial:
    blocks:
      - { world: world, x: 100, y: 65, z: 200 }
      - 'world;-50;70;12'
```

This only adds links: removing an entry doesn't unlink the block; use `removeblock` for that.

## Custom menu backgrounds

A crate's own menus can use a resource-pack background image:

```yaml
crates:
  celestial:
    custom-gui:              # the pay-confirm menu
      image: crate_menu_bg   # glyph / font image name
      offset: -88
      text: '&f&lCelestial Crate'
    custom-gui-preview:      # the 54-slot rewards preview
      image: crate_preview_bg
      offset: -88
```

See [GUI Customization](GUI-Customization#custom-menu-backgrounds).

## Commands

```
/cosmetics crates                                            open the crates menu
/cosmetics crate open <crate>                                open a crate (key or pay)
/cosmetics crate preview <crate>                             show its rewards
/cosmetics crate givekey <player> <crate> [amount]           give keys
/cosmetics crate enable <crate> <7d12h|always>               open a seasonal crate
/cosmetics crate disable <crate>                             close it
/cosmetics crate setblock <crate> [world x y z]              link a block
/cosmetics crate removeblock                                 unlink a block
/cosmetics crate blocks                                      list linked blocks
/cosmetics crate pity <player> <crate> [reset]               show or reset pity
/cosmetics crate resetstock <crate> [type] [id]              reset stock and winners
/cosmetics crate removewinner <crate> <type> <id> <player>...  remove winners
/cosmetics daily                                             daily key cooldowns
/cosmetics help crate                                        this list in-game
```

Crates can also be created and edited in the [Web Panel](Web-Panel): rewards with their real chances, announcements, menu backgrounds and the hologram. Blocks are linked in-game or in `crates.yml`.

---

Next: [Crate Holograms](Crate-Holograms)
