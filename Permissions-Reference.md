# Permissions Reference

| Permission | Default | Description |
|---|---|---|
| `celestial.cosmetics.use` | everyone | `/cosmetics` and every player menu and command (vault, crates, Auction House, search, daily, help) |
| `celestial.cosmetics.admin` | op | Every admin command, `/cosmetics admin`, crate management, reload, web token, glyph migration |
| `celestial.cosmetics.crate.broadcast` | everyone | Receives crate win and "now open" announcements. Sent directly to players with this permission (not through `bukkit.broadcast.user`), so a locked-down permission setup can't hide them by accident |
| `celestial.cosmetics.<type>.<id>` | nobody | **Unlimited, non-tradeable** access to one cosmetic |

## Per-cosmetic permissions

Every cosmetic has a node:

```
celestial.cosmetics.<type>.<id>
```

Examples:

```
celestial.cosmetics.tag.fire
celestial.cosmetics.rebirth.classic
celestial.cosmetics.customstat1.rankup_simple
celestial.cosmetics.generalstats.default_rainbow
celestial.cosmetics.namecolor.gold
celestial.cosmetics.chatcolor.aqua
celestial.cosmetics.rankcolor.gold          # rank effect
celestial.cosmetics.rankbg.owner_plate      # rank background
celestial.cosmetics.emoji.heart
celestial.cosmetics.glow.aqua
celestial.cosmetics.joinmessage.royal
celestial.cosmetics.leavemessage.fade
celestial.cosmetics.chatemoji.smile
celestial.cosmetics.set.rainbow
```

Override it with an explicit `permission:` on the cosmetic. Wildcards such as `celestial.cosmetics.chatemoji.*` work with LuckPerms.

## Two kinds of access

- **Vault copy** (crates, `/cosmetics give`, trades, Auction House): a real, stackable, **tradeable and sellable** copy.
- **Permission** (granted to a group): **unlimited** use, but it **can't** be withdrawn, traded or sold.

```
/lp group vip permission set celestial.cosmetics.set.rainbow true
```

Use permissions for rank perks and `/cosmetics give` when the player should receive a real item. See [Vault & Trading](Vault-and-Trading).

A **Set** grants access to all of its components while the player has access to the set.

## Rank restrictions

A cosmetic with a `ranks:` list can only be equipped by those LuckPerms groups, even by players who own a copy or have a wildcard permission. It's checked before anything else. See [Cosmetic Types](Cosmetic-Types#rank-restrictions) and [Rank Backgrounds](Rank-Backgrounds).

## Chat Emojis

A chat emoji is never equipped: its permission (or an owned copy) is a straight on/off gate. See [Chat Emojis](Chat-Emojis).

## CelestialChat

CelestialChat's permissions (`celestialchat.admin`, `celestialchat.color`, `celestialchat.color.hex`, `celestialchat.item`, `celestialchat.bypass.*`, channel permissions) are listed on the [CelestialChat](CelestialChat#commands-and-permissions) page.

---

Next: [Placeholders Reference](Placeholders-Reference)
