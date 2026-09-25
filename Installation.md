# Installation

## Requirements

- **Paper 1.20 to 1.21.x** (or a fork such as Purpur or Pufferfish) running **Java 17+**. See [Compatibility](Compatibility).
- **[PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/)** and **[LuckPerms](https://luckperms.net/)** (required).
- Optional: MySQL/MariaDB, [PacketEvents](https://modrinth.com/plugin/packetevents), a currency plugin, ItemsAdder / Nexo / Oraxen, TAB, [CelestialChat](CelestialChat).

## Steps

1. Put `CelestialCosmetics-<version>.jar` in `plugins/`, next to PlaceholderAPI and LuckPerms.
2. Start the server once. The files are generated in `plugins/CelestialCosmetics/`.
3. Pick your language (`language:` in `config.yml`, see [Languages & Translations](Translations)) and your economy (see [Economy Integration](Economy-Integration)).
4. Apply changes with `/cosmetics reload` or a restart.

> The first start needs **internet** to download the database libraries (HikariCP and the SQLite/MySQL drivers). Paper's library loader downloads them once and caches them.

## What ships by default

A fresh install comes with a curated set of **110 cosmetics per category**, **110 General Stats** styles (rebirth + player level, one per text effect) plus a `default_rainbow` style used for anyone with nothing equipped, a Set for every effect, and two example crates (`celestial` and `starter`). Delete or edit whatever you don't want: cosmetic files are yours and an update never re-adds entries you removed.

Many defaults use **text effects**: colors such as `&#F0F000` that a resource-pack core shader turns into animations. Without such a pack they show as normal colors.

## Updating

1. Stop the server, replace the jar, start it again.
2. New options are added to your `config.yml` and language files automatically, with their comments, and a `.bak` copy is kept. See [Configuration Files](Configuration-Files#automatic-migration).
3. Read the changelog at [cosmetics.araaxyss.com/changelog](https://cosmetics.araaxyss.com/changelog).

Back up `plugins/CelestialCosmetics/` before any update anyway.

## Network install (MySQL)

1. Install the plugin on every server.
2. On each one, set `storage.type: mysql` pointing at the **same** database.
3. Keep the config files identical across servers.

Full guide: **[Network Sync](Network-Sync)**.

## First look

- `/cosmetics`: open the menu
- `/cosmetics help`: every command you can use
- `/cosmetics admin`: the in-game creation wizard ([Admin Tools](Admin-Tools))
- `/cosmetics give <player> <type> <id>`: grant a cosmetic
- `/cosmetics web token`: the token to connect the [Web Panel](Web-Panel)

## Recommended chat and TAB wiring

- **Chat:** use [CelestialChat](CelestialChat), or add the placeholders to your own chat format: `%celestial_generalstats%`, `%celestial_tag%`, `%rel_celestial_rank%` (or `%celestial_rank%`), `%celestial_namecolor%`, `%celestial_emoji%`, `%celestial_chatcolor%`.
- **TAB:** `tabprefix: '%celestial_rank_tab% '` (or the relational `%rel_celestial_rank_tab%`) and `customtabname: '%celestial_namecolor%%player%'`.

See [Placeholders](Placeholders-Reference).

---

Next: [Quick Start](Quick-Start)
