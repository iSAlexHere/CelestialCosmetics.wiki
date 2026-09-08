<p align="center">
  <img src="https://raw.githubusercontent.com/iSAlexHere/CelestialCosmetics/main/CelestialCosmeticsNoBorder.png" alt="CelestialCosmetics" width="100%">
</p>

# CelestialCosmetics Wiki

Welcome to the complete documentation for **CelestialCosmetics**, a full cosmetics **economy** for Paper networks: tags, colors, emojis, glows, a layered rank-styling system, join messages, chat emojis, sets, player trading, an Auction House, a complete crate system, and **MySQL cross-server sync**, all wrapped in a 100% configurable GUI.

> The plugin is a premium resource, get it on **[BuiltByBit](https://builtbybit.com/resources/celestialcosmetics.119733)**. This wiki is the source of truth for setup and configuration.

## 📖 Table of Contents

### Getting Started
- [Installation](Installation)
- [Quick Start](Quick-Start)
- [Compatibility](Compatibility)
- [Configuration Files](Configuration-Files)
- [Network Sync (MySQL)](Network-Sync)

### Cosmetics
- [Cosmetic Types](Cosmetic-Types)
- [The Rank System](Rank-System): effect + background + text, per rank
- [Rank Backgrounds](Rank-Backgrounds)
- [Glows](Glows)
- [Join Messages](Join-Messages) · [Leave Messages](Leave-Messages)
- [Chat Emojis](Chat-Emojis)
- [Sets](Sets)

### Economy & Items
- [Vault & Trading](Vault-and-Trading)
- [Auction House](Auction-House)
- [Crates](Crates) · [Daily Rewards](Daily-Rewards)
- [Economy Integration](Economy-Integration)
- [Search](Search)

### Customization & Admin
- [GUI Customization](GUI-Customization)
- [Translations](Translations): every button, title and lore line is 100% translatable
- [Admin Tools](Admin-Tools)

### Reference
- [Commands](Commands-Reference)
- [Permissions](Permissions-Reference)
- [Placeholders](Placeholders-Reference)
- [Troubleshooting & FAQ](Troubleshooting-FAQ)

---

## What is CelestialCosmetics?

Most cosmetics plugins are a menu that flips a boolean permission on. CelestialCosmetics is built differently: every cosmetic is a real, **stackable, ownable item**. Players hold multiple copies, trade them, sell them on a live Auction House, or win them from crates with real global stock limits and server-wide broadcasts for unique prizes.

With **MySQL storage**, a player's whole cosmetic profile, including owned cosmetics, equipped looks, vault, pity and daily progress, follows them across every server on your network.

## Compatibility at a glance

| | |
|---|---|
| **Server** | Paper **1.20 – 1.21.x** (+ Purpur, Pufferfish) |
| **Java** | **17+** |
| **Clients** | any version via ViaVersion / ViaBackwards |
| **Required** | PlaceholderAPI, LuckPerms |
| **Optional** | MySQL (network), PacketEvents (glow+TAB), FancyHolograms (crate labels), a currency plugin, ItemsAdder/Oraxen/Nexo |

See [Compatibility](Compatibility) for details. Bukkit/Spigot are **not** supported, Paper only.
