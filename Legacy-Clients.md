# Legacy Clients (1.8 to 1.15)

The rank plate is made of resource-pack glyphs, hex colors and text-effect codes. Clients older than 1.16 can't draw hex colors, and a player without the resource pack can't draw glyphs, so for them the plate shows as boxes or garbage.

The **legacy fallback** shows those players a plain-text rank instead, such as `[Owner]`, while everyone else keeps seeing the plate.

## Turning it on

```yaml
# config.yml
rank-display:
  legacy-fallback:
    enabled: false               # off by default: nothing changes until you turn it on
    min-version: '1.16'          # clients older than this get the text rank
    require-resource-pack: true  # players who declined or failed the pack get it too
    default-color: '&7'
    template: '{color}[{rank}]&r '
```

Also editable in the [Web Panel](Web-Panel) under **Settings > Rank**.

| Setting | Meaning |
|---|---|
| `enabled` | Master switch. Off, every rank placeholder returns the plate for everyone. |
| `min-version` | Clients older than this version see the text rank. Needs **PacketEvents** to read the client version; without it this check is skipped. |
| `require-resource-pack` | Players who declined or failed the server resource pack see the text rank. CelestialCosmetics doesn't send a pack itself; it only watches the pack status sent by whatever does (ItemsAdder, Nexo, Oraxen, server.properties). |
| `default-color` | Color of the text rank. |
| `template` | Layout: `{color}` and `{rank}` (the group's `name`). |

Per group, you can override the color or the whole layout in `rank-backgrounds.yml`:

```yaml
rank-backgrounds:
  defaults:
    owner:
      name: Owner
      legacy-color: '&4'
      legacy-text: '{color}&l[OWNER]&r '
```

## Which placeholder to use where

The important detail: the **viewer's** client decides what they can see, not the rank owner's. Pick the placeholder by who looks at it.

| Placeholder | Who decides | Use it for |
|---|---|---|
| `%celestial_rank%` / `%celestial_rank_tab%` | nobody: always the plate | anything shared by everyone (LuckPerms prefix, plugins without relational support) |
| `%rel_celestial_rank%` / `%rel_celestial_rank_tab%` | **each viewer** | tab list entries, nametags, chat lines: one player's rank seen by others |
| `%celestial_rank_self%` / `%celestial_rank_tab_self%` | **the player themselves** | things only that player sees: a scoreboard line, a personal hologram |
| `%rel_celestial_rank_reversed%` / `%rel_celestial_rank_tab_reversed%` | each viewer, arguments swapped | consumers that pass viewer and target the other way around |

A plain `%celestial_rank%` can't depend on one client, because one value is sent to everyone. Before 4.27.15 that made a 1.8 player's rank show as text to everybody; now the plain forms always give the plate and the relational and `_self` forms choose.

## TAB setup

```yaml
# TAB groups.yml
_DEFAULT_:
  tabprefix: '%rel_celestial_rank_tab% '
  tagprefix: '%celestial_namecolor%%rel_celestial_rank_tab% '
  customtabname: '%celestial_namecolor%%player%'
```

For a scoreboard line showing the player's own rank, use `%celestial_rank_tab_self%`: relational placeholders don't work on scoreboards.

## Chat

[CelestialChat](CelestialChat) understands `%rel_celestial_rank%`, so each reader sees the plate or the text rank as their client allows. With other chat plugins, the plugin also swaps the plate for the text version in chat messages sent to legacy viewers, as long as the chat line contains the plate unchanged.

---

Next: [Vault & Trading](Vault-and-Trading)
