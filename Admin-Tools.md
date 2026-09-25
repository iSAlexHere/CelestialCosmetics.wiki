# Admin Tools

## The in-game creation wizard

`/cosmetics admin` (needs `celestial.cosmetics.admin`) opens a menu with one button per category. Clicking one starts a guided **chat wizard**:

1. **id**: internal identifier (lowercase, no spaces)
2. **display**: the name shown in menus (`&` and `&#RRGGBB` colors work)
3. **value** (or **prefix / text / suffix** for stats, or **components** for Sets)
4. **icon**: a material name, or `hand` to use the item you're holding

Type `cancel` at any point to stop. Every step is checked: duplicate ids, invalid materials and missing set components are rejected with a clear message.

When you finish, the cosmetic is written to the right file and loaded immediately. The menu also has a **Reload** button.

For bigger edits (General Stats slots, crate rewards, custom items, text effects) the [Web Panel](Web-Panel) is easier.

## Managing player cosmetics

```
/cosmetics give <player> <type> <id> [amount]         add copies to a player's vault (default 1)
/cosmetics givevoucher <player> <type> <id> [amount]  give a claimable item instead
/cosmetics set <player> <type> <id>                   force-equip (ignores ownership)
/cosmetics extract <player> <type> <id>               take one owned copy out as an item
/cosmetics clear <player> <type>                      unequip a category
```

`give` stacks: running it twice gives 2 copies. It refuses a [Limited Edition](Limited-Editions) that has reached its owner cap. The [Web Panel](Web-Panel) **Players** page shows each player's vault and Auction House listings, and can give cosmetics (to the vault or as a voucher item) and crate keys.

## Managing crates

See the [crate command list](Crates#commands) for keys, seasonal windows, blocks, pity, stock and winners.

## Resource-pack glyphs

```
/cosmetics glyphs migrate
```

Converts raw glyph characters in your configs into `{glyph:id}` tokens for the active pack plugin, after backing up every config file. See [ItemsAdder, Nexo & Oraxen](Resource-Pack-Plugins#converting-old-configs).

## Web panel token

```
/cosmetics web token              show this server's token
/cosmetics web token regenerate   make a new one (the old one stops working)
```

See [Web Panel](Web-Panel).

## Reloading

```
/cosmetics reload
```

Reloads every config and language file and re-checks every cosmetic and crate reference. Broken references are logged instead of crashing the plugin. Rank prefixes of online players are refreshed if they changed.

## Help

`/cosmetics help` lists every command with its arguments and what it does; players only see their own commands, admins see all of them. `/cosmetics help crate` lists the crate commands.

---

Next: [Web Panel](Web-Panel)
