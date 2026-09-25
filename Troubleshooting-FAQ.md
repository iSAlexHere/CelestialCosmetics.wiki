# Troubleshooting & FAQ

## The plugin won't load

- **Wrong server software:** you need **Paper 1.20+** (or a fork), not Spigot or CraftBukkit.
- **Java too old:** you need **Java 17+** (`java -version`).
- **Missing dependencies:** PlaceholderAPI and LuckPerms are **required**.
- **Library download failed:** the first start needs internet to download the database libraries. Look for a download error in the console.

## Placeholders show as raw text

- Install **PlaceholderAPI**, and `/papi ecloud download` any external expansion you reference (for example `Player` for `%player_level%`).
- Check a placeholder on its own with `/papi parse <player> %celestial_tag%`.
- In TAB, keep placeholder support on.

## Rank plate problems

**The offset (`:offset_-40:`) shows literally in TAB.** Use `%celestial_rank_tab%` in TAB, not `%celestial_rank%`. See [The Rank System](Rank-System#offsets-itemsadder-vs-nexo-and-oraxen).

**TAB shows `<glyph:...>` or `<shift:...>` as text with Oraxen.** Turn on `minimessage-support: true` in TAB's `config.yml` and use the `_tab` placeholders. See [ItemsAdder, Nexo & Oraxen](Resource-Pack-Plugins#oraxen).

**The plate appears on the wrong side of the name in TAB.** One of your glyphs uses a right-to-left character (Hebrew, Arabic, Syriac...), which makes Minecraft lay the line out right-to-left. Give those glyphs left-to-right characters. The [Rank Badge Forge](Web-Tools#rank-badge-forge) has a **Replace them** button for its own projects.

**The rank text shifts when I equip an effect.** Keep the `&r` reset in `rank-display.template`: `'&f{effect}{background}&r{offset}&f{text}&f'`.

**A long rank (MANAGER) overflows its plate.** Give that group a wider background and its own `offset` in `rank-backgrounds.yml` > `defaults`, and restrict narrow backgrounds to short ranks with `ranks:`. See [Rank Backgrounds](Rank-Backgrounds).

**Prefixes still show old glyphs after changing pack plugin.** Run `/cosmetics reload`: online players who have the plugin's prefix get it rebuilt. Others are updated when they join. Use `debug-log: true` under `rank-display` to see exactly what each prefix is built from.

**1.8 players see broken ranks.** Turn on the [legacy fallback](Legacy-Clients) and use the relational placeholders.

## Glyphs show as boxes or nothing

- The player needs your resource pack (ItemsAdder, Nexo or Oraxen) loaded.
- The glyph id in `{glyph:id}` must exist in the active plugin. Check `glyph-provider` in `config.yml` and what auto-detect picked in the [Web Panel](Web-Panel) (**Settings > General**).
- Configs from before 4.27.12 with raw characters: run `/cosmetics glyphs migrate`.

## Text effects don't animate

- Text effects come from a core shader in your resource pack. Without it, the colors show as normal colors.
- **With Oraxen:** an animated glyph makes Oraxen generate its own text shader, which overwrites yours. Keep all Oraxen glyphs static.
- If you converted a pack, make sure the shader pack kept its `pack.mcmeta` and version overlays. The [Pack Converter](Web-Tools#pack-converter) keeps them whole.

## Custom icons don't show with Nexo or Oraxen

On 1.21.4+ Nexo and Oraxen give items their own `item_model`, so a plain `custom-model-data` number doesn't match their items. Use `custom-item: <id>` instead. With Oraxen, icons shown by number need `model_data_float: true` and `generate_predicates: true` in Oraxen's `settings.yml`. See [Custom item icons](Resource-Pack-Plugins#custom-item-icons).

## `/oraxen inventory` doesn't show all my items

Oraxen makes one category per item **file name**, so two files with the same name in different folders hide each other. Give every item file a unique name (the Pack Converter does this since 4.27.17).

## Glow shows white or no color

The glow color comes from the player's **scoreboard team**, which TAB also manages. Install **[PacketEvents](https://modrinth.com/plugin/packetevents)**: the plugin then repaints the color on TAB's own team packets without taking the team over (console: `Glow: PacketEvents hook active`). If it's still inconsistent, use the `tagprefix` order in [Glows](Glows#making-it-reliable-on-every-tab-config). You can't see your own glow in first person; check with F5.

## The overhead nametag doesn't show my hex Name Color

A client limit: the nametag above a head can only use the 16 legacy colors. Use `%celestial_namecolor_legacy%` in TAB's `tagprefix`. See [Placeholders](Placeholders-Reference#celestial_namecolor_legacy-and-the-overhead-nametag).

## No join or leave message shows

Working as intended. [Join Messages](Join-Messages) and [Leave Messages](Leave-Messages) are opt-in: a player with nothing equipped joins and leaves silently.

## Crates

**No hologram above my crate block.** Holograms are built in since 4.27.11 (no FancyHolograms). Check `crate-holograms.enabled`, that the crate doesn't set `hologram.enabled: false`, and that the block is linked (`/cosmetics crate blocks`). See [Crate Holograms](Crate-Holograms#troubleshooting).

**Two holograms on one crate.** Old FancyHolograms crate holograms are removed automatically on the first start of 4.27.11+. If you still see one, delete the `celestialcrate_*` holograms in FancyHolograms by hand.

**My crate never shows as "Limited".** At least one reward needs a `stock:` cap, or force it with `hologram.limited: true`.

**The chance in the lore isn't a real percentage.** Since 4.27.0 the lore shows each reward's weight exactly as typed; the real draw uses its share of the total. See [Crates](Crates#odds).

**Crate announcements don't reach players.** They need `celestial.cosmetics.crate.broadcast` (default: everyone). Check you haven't negated it for a group.

## Purchases say "unavailable"

Your `economy-mode` couldn't start: Vault or the economy plugin is missing, EdDungeons or PinnaPrison wasn't found, the currency id doesn't exist, or the balance placeholder doesn't resolve. The console says which. See [Economy Integration](Economy-Integration).

## Cosmetics don't sync across my network

Every server needs `storage.type: mysql` pointing at the **same** database, and identical cosmetic files. Check the console for a MySQL connection error. See [Network Sync](Network-Sync).

## The web panel can't connect

Check `web.enabled: true`, that the token matches `/cosmetics web token`, and that the server can make outbound connections. Each server needs its **own** token: if you copied `config.yml` from another server, run `/cosmetics web token regenerate` on the copy. See [Web Panel](Web-Panel#troubleshooting).

## Messages are in the wrong language

Set `language:` in `config.yml` (`en`, `es`, `fr`, `ro`, `de`, `pt` or your own file) and reload. See [Languages & Translations](Translations).

## A category is missing from the menu

Check `categories-enabled` in `config.yml` and the category button's `enabled` under `menu.categories`.

## Claiming an item only works sometimes

Another plugin is probably cancelling the right-click (a combat plugin treating clicks as swings). CelestialCosmetics handles claims at the earliest priority; make sure you're up to date.

---

Back to [Home](Home)
