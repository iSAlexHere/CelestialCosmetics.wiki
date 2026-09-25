<p align="center">
  <img src="https://raw.githubusercontent.com/iSAlexHere/CelestialCosmetics/main/CelestialCosmeticsNoBorder.png" alt="CelestialCosmetics" width="100%">
</p>

# CelestialCosmetics Wiki

The documentation for **CelestialCosmetics 4.27**, a full cosmetics **economy** for Paper servers and networks: tags, stats, colors, emojis, glows, a layered rank display, join and leave messages, chat emojis, sets, Limited Editions, player trading, an Auction House, a complete crate system with built-in holograms, MySQL cross-server sync and a web panel, all in a 100% configurable GUI and 6 languages.

> CelestialCosmetics is a premium resource, available on **[BuiltByBit](https://builtbybit.com/resources/celestialcosmetics.119733)**. The web panel, its tools and the full changelog are at **[cosmetics.araaxyss.com](https://cosmetics.araaxyss.com)**.

## Table of Contents

### Getting Started
- [Installation](Installation)
- [Quick Start](Quick-Start)
- [Compatibility](Compatibility)
- [Configuration Files](Configuration-Files)
- [Languages & Translations](Translations)
- [Network Sync (MySQL)](Network-Sync)

### Cosmetics
- [Cosmetic Types](Cosmetic-Types): all 16 categories
- [Stats: Rebirth, Custom Stats, General Stats](Stats)
- [The Rank System](Rank-System): effect + background + text, per rank
- [Rank Backgrounds](Rank-Backgrounds)
- [Glows](Glows)
- [Join Messages](Join-Messages) and [Leave Messages](Leave-Messages)
- [Chat Emojis](Chat-Emojis)
- [Sets](Sets)
- [Limited Editions](Limited-Editions)

### Resource Packs & Clients
- [ItemsAdder, Nexo & Oraxen](Resource-Pack-Plugins): glyphs, `{glyph:id}` tokens, custom item icons
- [Legacy Clients (1.8 to 1.15)](Legacy-Clients)

### Economy & Crates
- [Vault & Trading](Vault-and-Trading)
- [Auction House](Auction-House)
- [Crates](Crates)
- [Crate Holograms](Crate-Holograms)
- [Daily Rewards](Daily-Rewards)
- [Economy Integration](Economy-Integration)
- [Search](Search)

### Customization & Admin
- [GUI Customization](GUI-Customization)
- [Admin Tools](Admin-Tools)
- [Web Panel](Web-Panel)
- [Web Tools: Rank Badge Forge, Icon Forge, Pack Converter](Web-Tools)
- [CelestialChat](CelestialChat): the companion chat plugin

### Reference
- [Commands](Commands-Reference)
- [Permissions](Permissions-Reference)
- [Placeholders](Placeholders-Reference)
- [Troubleshooting & FAQ](Troubleshooting-FAQ)

---

## What is CelestialCosmetics?

Most cosmetics plugins are a menu that flips a permission on. In CelestialCosmetics every cosmetic is a real, **stackable, ownable item**. Players hold several copies, withdraw them as items, trade them, sell them on a live Auction House, or win them from crates with real global stock limits and server-wide announcements for rare prizes.

With **MySQL storage**, a player's whole cosmetic profile (owned cosmetics, equipped looks, vault, pity and daily progress) follows them across every server on your network.

## Highlights

- **16 cosmetic categories**, including a layered rank display (effect + background + rank text) that works in chat, TAB and nametags.
- **Crates** with weighted rewards, pity, global stock, seasonal open windows, daily keys, physical crate blocks and **built-in holograms** with a rotating reward preview (no hologram plugin needed).
- **ItemsAdder, Nexo and Oraxen** support through one set of provider-neutral glyph tokens, so switching pack plugins needs no config changes.
- **Web panel**: edit cosmetics, crates, messages and settings from the browser, see analytics, and use the Rank Badge Forge, Icon Forge and Pack Converter tools.
- **6 languages** out of the box: English, Spanish, French, Romanian, German and Portuguese.

## Compatibility at a glance

| | |
|---|---|
| **Server** | Paper **1.20 to 1.21.x** (plus forks such as Purpur and Pufferfish) |
| **Java** | **17+** |
| **Clients** | any version through ViaVersion / ViaBackwards, with a plain-text rank fallback for 1.8 to 1.15 |
| **Required** | PlaceholderAPI, LuckPerms |
| **Optional** | MySQL/MariaDB, PacketEvents, a currency plugin, ItemsAdder / Nexo / Oraxen, TAB, CelestialChat |

See [Compatibility](Compatibility) for details. Spigot and CraftBukkit are **not** supported.
