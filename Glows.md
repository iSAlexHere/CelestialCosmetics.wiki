# Glows

A **Glow** wraps the player in a colored glowing outline, the same effect as a Glowing potion (visible through walls), but in a color you choose. It's a full cosmetic type: owned in the vault, equipped from `/cosmetics`, and it stays on until unequipped.

## The Legacy-Color Limit

Minecraft renders entity glow using **team colors**, and teams only accept the **16 legacy colors** (the dye/wool ones). **Hex codes do not work here.** The `value:` field must be the exact name of a Bukkit `ChatColor`:

```
BLACK, DARK_BLUE, DARK_GREEN, DARK_AQUA, DARK_RED, DARK_PURPLE, GOLD,
GRAY, DARK_GRAY, BLUE, GREEN, AQUA, RED, LIGHT_PURPLE, YELLOW, WHITE
```

## Configuration (`cosmetics/glows.yml`)

```yaml
glows:
  aqua:
    display: "&bAqua Glow"                 # shown in menus
    value: "AQUA"                          # EXACT ChatColor name, never a hex
    icon: PRISMARINE_CRYSTALS
    permission: celestial.cosmetics.glow.aqua
  red:
    display: "&cRed Glow"
    value: "RED"
    icon: REDSTONE
    permission: celestial.cosmetics.glow.red
```

The default file ships one entry for each of the 16 legacy colors.

| Field | Required | Meaning |
|---|---|---|
| `display` | yes | Name shown in menus |
| `value` | yes | The legacy `ChatColor` name used for the outline |
| `icon` | yes | Menu icon material (or `PLAYER_HEAD` + `texture:`) |
| `permission` | no | Defaults to `celestial.cosmetics.glow.<id>` |

## Equipping

- **Players:** open `/cosmetics`, pick the Glow category, click a glow you own.
- **Admins:** `/cosmetics set <player> glow <id>` force-equips it; `/cosmetics clear <player> glow` removes it.

Equipping applies the outline immediately; clearing removes it immediately. The glow re-applies automatically on rejoin while equipped.

## Placeholder

```
%celestial_glow%   ->   the display name of the equipped glow (empty if none)
```

## Glow + TAB (PacketEvents)

The glow color comes from the player's **scoreboard team**, and nametag plugins like **TAB** manage that same team. A player can only be in one team, so without help TAB overrides the color and the glow turns **white**.

**Fix:** install **[PacketEvents](https://modrinth.com/plugin/packetevents)**. When present, the plugin intercepts outgoing team packets and forces the glow color even while TAB runs (console shows `Glow: PacketEvents hook active`), **without ever touching who owns the team**. TAB keeps full control of the player's actual team membership (sorting, collision, nametag, rank badge/prefix all keep working exactly as TAB set them up); we only repaint the color field on the packets TAB itself sends. Without PacketEvents, the plugin falls back to putting the player in its own team directly. This still colors the glow, but on a server running TAB it costs the player their TAB-managed badge/prefix while glowing, since a player can only be in one team.

Glow color changes apply **instantly** to every already-connected viewer, with no need to reconnect to see a new color.

> Because glow and nametag share the team color, coloring the glow can also color the player's nametag. That's a Minecraft limitation, not a bug.

### Making it reliable on every TAB config

PacketEvents is the fix, but how reliably it repaints the color can depend on what else is in TAB's `groups.yml`. This exact combination was confirmed **not** to keep the glow color reliable, even with PacketEvents installed:

```yaml
# TAB groups.yml - confirmed unreliable, even with PacketEvents installed
_DEFAULT_:
  tabprefix: '%celestial_rank_tab% '
  tagprefix: '%celestial_rank_tab% %celestial_namecolor_legacy%'
  customtabname: "%celestial_namecolor%%player%"
```

Swapping `tagprefix` to put `%celestial_namecolor%` **first**, ahead of `%celestial_rank_tab%`, and dropping the `_legacy` variant there, fixed it in every case:

```yaml
# TAB groups.yml - confirmed reliable
_DEFAULT_:
  tabprefix: '%celestial_rank_tab% '
  customtabname: "%celestial_namecolor%%player%"
  tagprefix: '%celestial_namecolor%%celestial_rank_tab% '
```

Apply the same `tagprefix` order to every group in `groups.yml`, not just `_DEFAULT_`.

Note this uses the full-hex `%celestial_namecolor%` in `tagprefix`, not `%celestial_namecolor_legacy%`. That means the Name Color itself still won't render correctly on the overhead nametag (see the legacy-color limit on [Placeholders Reference](Placeholders-Reference#celestial_namecolor_legacy-and-the-overhead-nametag) if that matters to you), but its presence there, in that order, is what makes the glow color hold reliably.

## Notes

- **You can't see your own glow** in first person, so check from another player or third person (F5).
- Glows can have a per-group default with `rank-defaults` in `config.yml` (see [Configuration Files](Configuration-Files#rank-defaults)), so members have one before unlocking their own.
- PacketEvents also powers the client-version check of the [legacy fallback](Legacy-Clients).

---

Next: [Join Messages](Join-Messages)
