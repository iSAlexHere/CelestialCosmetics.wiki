# CelestialChat

**CelestialChat** is the companion chat formatter made for CelestialCosmetics. It renders every `%celestial_*%` placeholder per LuckPerms group, and it understands the per-viewer `%rel_celestial_rank%`, so players on an old client or without the resource pack see a plain-text rank in chat instead of a broken glyph.

Current version: **1.0.3**. Download it from the web panel: **Guides > CelestialChat**, the sidebar, or **Settings > Rank**.

## Install

1. Put `CelestialChat-1.0.3.jar` in `plugins/`.
2. Remove or disable your old chat formatter (LPC, EssentialsChat formatting...). CelestialChat owns the final chat line.
3. Restart. The files are generated in `plugins/CelestialChat/`.
4. Edit `chat.yml` and apply with `/celestialchat reload`.

| | |
|---|---|
| Server | Paper 1.20 to 1.21.x, Java 17+ |
| Soft dependencies | LuckPerms, PlaceholderAPI, CelestialCosmetics, ItemsAdder / Nexo / Oraxen. None are required: without LuckPerms everyone gets the default format, without PlaceholderAPI `%...%` stays as text. |

## Files

```
config.yml     listener priority, anti-spam filters, [item], channels toggle, Discord relay
chat.yml       the chat format per LuckPerms group, plus "default"
channels.yml   chat channels: radius, permission, optional format
messages.yml   every message the plugin sends
```

## Chat formats (`chat.yml`)

One format per LuckPerms group. For each player the first match wins: their primary group, then the nearest parent group (through LuckPerms inheritance) with a format, then `default`.

```yaml
formats:
  default: '%celestial_generalstats% %celestial_tag% %rel_celestial_rank%  %celestial_namecolor%{name}%celestial_emoji%&8» %celestial_chatcolor%{message}'
  groups:
    vip: '{prefix} &6{name} &8» &f{message}'
```

Legacy codes (`&c`, `&#fc6c00`) and MiniMessage tags (`<red>`, `<gradient:...>`) work in the same string. `{message}` is inserted last and never parsed as MiniMessage, so players can't inject formatting; colors in messages are controlled by permissions.

| Token | Meaning |
|---|---|
| `{name}` / `{player}` | the player's name |
| `{message}` | the message |
| `{prefix}` / `{suffix}` | the highest LuckPerms prefix / suffix |
| `{prefixes}` / `{suffixes}` | every inherited prefix / suffix, highest first |
| `{world}` | the player's world |
| `{channel}` | the channel's display name |
| `%anything%` | any PlaceholderAPI placeholder, resolved in up to 4 passes (so a placeholder inside another one's value still resolves) |
| `<glyph:id>` | a glyph from ItemsAdder, Nexo or Oraxen |

With **Nexo** or **Oraxen** installed, CelestialChat uses their own `<glyph:id[:colorable]>` and `<shift:n>` tags, so glyphs render in the right font and a colorable rank background takes the rank effect. Nexo is used if both are installed. A player with color permission keeps their chat emojis: colors are applied to the text pieces only.

## Channels (`channels.yml`)

```yaml
channels:
  global:
    display-name: '&7G'
    radius: 0                # 0 = server-wide
    permission: ''           # empty = everyone
    default: true
  local:
    display-name: '&aL'
    radius: 100
    format: '&8[&aL&8] &7{prefix}&f{name}&7: &f{message}'
  staff:
    display-name: '&cS'
    permission: celestialchat.channel.staff
    format: '&8[&cSTAFF&8] &c{name}&7: &c{message}'
```

Players switch with `/channel <name>` (alias `/ch`); `/channel` alone lists theirs. A channel's own `format` replaces `chat.yml`. Turn channels off with `channels.enabled: false` in `config.yml`.

## Anti-spam and [item] (`config.yml`)

```yaml
chat:
  cooldown-seconds: 1.5
  caps-filter: { enabled: true, min-length: 8, max-percentage: 60 }
  flood-filter: { enabled: true, max-repeated-chars: 6 }
  item-placeholder: { enabled: true, trigger: '[item]' }
```

`[item]` shows the held item as a hoverable component, including the real ItemsAdder / Nexo / Oraxen id for custom items.

## Discord relay

```yaml
discord:
  enabled: false
  webhook-url: ''
  message-format: '**{name}**: {message}'
  relay-channels: ['global']     # empty = all channels
```

## Placeholders

| Placeholder | Returns |
|---|---|
| `%celestialchat_channel%` | the player's current channel id |
| `%celestialchat_channel_display%` | its display name |
| `%celestialchat_channel_<id>%` | `true` / `false`: whether the player is in that channel |
| `%celestialchat_cooldown%` | seconds left on the chat cooldown |

## Commands and permissions

| Command / permission | Default | Meaning |
|---|---|---|
| `/celestialchat reload` (`/cchat`, `/cc`) | op | `celestialchat.admin`: reload every file |
| `/channel [name]` (`/ch`) | everyone | `celestialchat.channel.use`: switch or list channels |
| `celestialchat.color` | nobody | `&` color codes in messages |
| `celestialchat.color.hex` | nobody | `&#RRGGBB` colors in messages |
| `celestialchat.item` | everyone | use `[item]` |
| `celestialchat.bypass.cooldown` / `.caps` / `.flood` | op | skip each filter |
| a channel's own `permission` | | access to that channel; `celestialchat.channel.*` grants all |

## With CelestialCosmetics

- Use `%rel_celestial_rank%` (not `%celestial_rank%`) so each reader sees the plate or the text rank as their client allows. See [Legacy Clients](Legacy-Clients).
- `%celestial_generalstats%` shows every stat of the player's General Stats cosmetic in one piece, which is why the default format uses it.
- Chat emojis keep working: CelestialCosmetics turns `:shortcode:` into its glyph before CelestialChat formats the line (CelestialChat listens at `listener-priority: HIGH`).
- CelestialChat never sends join or leave messages: those are [Join Message](Join-Messages) and [Leave Message](Leave-Messages) cosmetics.
- Messages typed into a CelestialCosmetics prompt (auction price, search, admin wizard) are never formatted or filtered.
- If another plugin that edits messages (emoji or censor plugin) doesn't show its changes, raise `listener-priority` to `HIGHEST`.

---

Next: [Commands Reference](Commands-Reference)
