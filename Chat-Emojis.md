# Chat Emojis

**Chat Emojis** let players type a `:shortcode:` in chat and have it replaced with a glyph, normally a custom glyph from your resource pack.

They are the one cosmetic type that is **never equipped**. Having access to one lets a player use it in any message, as many times as they like, together with any others they own.

## How it works

1. A player types a message with shortcodes, for example `gg :fire: nice run :star:`.
2. For each shortcode, the plugin checks whether the player has access to that emoji.
3. Ones they have are replaced with the emoji's glyph. Ones they don't are **left exactly as typed**, with no error.

## Live suggestions

*Since 4.24.0.*

Type the start of a shortcode, for example `:sm`, and press **Tab**: the vanilla suggestion popup lists every matching emoji the player has access to. Picking one fills in the rest, closing colon included.

## Configuration (`cosmetics/chatemojis.yml`)

```yaml
chat-emojis:
  smile:
    display: '&eSmile'               # name in the menu
    shortcode: ':smile:'             # what the player types
    value: '{glyph:smile}'           # the glyph it becomes
    icon: YELLOW_DYE
    permission: celestial.cosmetics.chatemoji.smile
  heart:
    display: '&cHeart'
    shortcode: ':heart:'
    value: '{glyph:heart}'
    icon: RED_DYE
```

| Field | Required | Meaning |
|---|---|---|
| `display` | yes | Name shown in the menu |
| `shortcode` | yes | The text a player types, for example `:fire:` |
| `value` | yes | The replacement: a `{glyph:id}` token or a raw character from your pack |
| `icon` | yes | Menu icon (Material, `PLAYER_HEAD` + `texture:`, `custom-model-data` or `custom-item`) |
| `permission` | no | Defaults to `celestial.cosmetics.chatemoji.<id>` |

`{glyph:id}` tokens work with ItemsAdder, Nexo and Oraxen alike. With Nexo and Oraxen the plugin draws the real glyph itself, so it shows correctly in any chat plugin. Emojis keep their own colors. See [ItemsAdder, Nexo & Oraxen](Resource-Pack-Plugins).

## Granting access

Chat emojis are usually handed out by **permission**, straight to a rank:

```
/lp group vip permission set celestial.cosmetics.chatemoji.fire true
/lp group vip permission set celestial.cosmetics.chatemoji.* true
```

You can also give a real, tradeable copy with `/cosmetics give <player> chatemoji <id>`, for example as a crate reward. See [Permissions](Permissions-Reference) and [Vault & Trading](Vault-and-Trading).

## With other chat plugins

The shortcodes are replaced before the chat line is formatted, so they work with [CelestialChat](CelestialChat) and most chat formatters. If another plugin formats chat before CelestialCosmetics sees the message, raise that plugin's priority setting so it runs later.

## Requirements

A chat emoji only looks like an emoji if the glyph exists in the player's resource pack (ItemsAdder, Nexo or Oraxen). Without the pack, players see the raw character, often a box.

---

Next: [Sets](Sets)
