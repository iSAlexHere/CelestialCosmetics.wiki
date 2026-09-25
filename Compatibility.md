# Compatibility

## Server

| | |
|---|---|
| **Software** | **Paper 1.20 to 1.21.x** and its forks (Purpur, Pufferfish...) |
| **Java** | **17 or newer** (Java 21 works too) |
| **Spigot / CraftBukkit** | Not supported |

CelestialCosmetics uses the **Paper API** (for example Paper's async chat event), so it needs Paper or a Paper fork. It is compiled against the 1.20 API and Java 17, which lets it load on everything from 1.20 up to the latest 1.21.x.

## Clients

Players can join from **any client version** with **[ViaVersion](https://www.spigotmc.org/resources/viaversion.19254/)** (and **ViaBackwards** for older clients) on the server.

Clients older than 1.16 can't draw hex colors or resource-pack glyphs, so the rank plate would look broken for them. Turn on the **legacy fallback** and those players see a plain-text rank such as `[Owner]` instead. See [Legacy Clients](Legacy-Clients).

## Required plugins

| Plugin | Why |
|---|---|
| [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) | Every `%celestial_*%` placeholder, and the source placeholders of the stats |
| [LuckPerms](https://luckperms.net/) | Rank detection and the rank prefix |

## Optional plugins

| Plugin | Enables |
|---|---|
| **MySQL / MariaDB** | Cross-server sync, see [Network Sync](Network-Sync) |
| [PacketEvents](https://modrinth.com/plugin/packetevents) | Colored [Glows](Glows) that survive TAB's nametag teams, and the client-version check of the [legacy fallback](Legacy-Clients) |
| Vault, EdDungeons, PinnaPrison or any currency plugin | Auction House and paid crates, see [Economy Integration](Economy-Integration) |
| ItemsAdder, Nexo or Oraxen | Rank plates, chat emojis, menu backgrounds and custom item icons, see [ItemsAdder, Nexo & Oraxen](Resource-Pack-Plugins) |
| TAB | Rank display in the tab list and nametags through `%celestial_rank_tab%` |
| [CelestialChat](CelestialChat) | A chat formatter made for these placeholders, including the per-viewer rank |

> **FancyHolograms is no longer needed.** Since 4.27.11 crate holograms are built in, drawn with Minecraft's own display entities. See [Crate Holograms](Crate-Holograms).

## Java note

Minecraft 1.20 to 1.20.4 runs on **Java 17**; 1.20.5+ and 1.21 run on **Java 21**. Because the plugin targets Java 17, it loads on **both**.

---

Next: [Configuration Files](Configuration-Files)
