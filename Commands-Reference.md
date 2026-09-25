# Commands Reference

Base command: `/cosmetics` (aliases `/cosmetic`, `/ccos`). Run `/cosmetics help` in-game for this list in your language: players only see their own commands, admins see all of them.

## Player commands

Permission `celestial.cosmetics.use` (default: everyone).

| Command | Description |
|---|---|
| `/cosmetics` | Open the cosmetics menu |
| `/cosmetics crates` | Open the crates menu |
| `/cosmetics ah` (or `auction`) | Open the Auction House |
| `/cosmetics sell <type> <id> [price]` | Sell one of your cosmetics on the Auction House (without a price you're asked in chat) |
| `/cosmetics search [text]` | Search your cosmetics by name (without text you're asked in chat) |
| `/cosmetics daily` | Show when your daily crate keys are ready |
| `/cosmetics help [crate]` | Show the command list, or the crate commands |
| `/cosmetics crate open <crate>` | Open a crate with a key, or pay for it |
| `/cosmetics crate preview <crate>` | Show a crate's rewards |

## Admin commands

Permission `celestial.cosmetics.admin` (default: op).

| Command | Description |
|---|---|
| `/cosmetics admin` | Open the admin menu to create cosmetics |
| `/cosmetics give <player> <type> <id> [amount]` | Add cosmetic copies to a player's vault |
| `/cosmetics givevoucher <player> <type> <id> [amount]` | Give a cosmetic as a tradeable, claimable item |
| `/cosmetics set <player> <type> <id>` | Equip a cosmetic on a player |
| `/cosmetics clear <player> <type>` | Unequip a player's cosmetic of that type |
| `/cosmetics extract <player> <type> <id>` | Take a cosmetic out of a player's vault as an item |
| `/cosmetics reload` | Reload every config file |
| `/cosmetics web token [regenerate]` | Show or regenerate the [web panel](Web-Panel) token |
| `/cosmetics glyphs migrate` | Convert raw glyph characters in the configs to `{glyph:id}` tokens |

## Crate admin commands

| Command | Description |
|---|---|
| `/cosmetics crate givekey <player> <crate> [amount]` | Give crate keys |
| `/cosmetics crate enable <crate> <7d12h\|always>` | Open a crate for a while, or forever |
| `/cosmetics crate disable <crate>` | Close a crate |
| `/cosmetics crate setblock <crate> [world x y z]` | Link a block to a crate |
| `/cosmetics crate removeblock` | Unlink a crate block (right-click it after) |
| `/cosmetics crate blocks` | List every linked crate block |
| `/cosmetics crate pity <player> <crate> [reset]` | Show or reset a player's pity counter |
| `/cosmetics crate resetstock <crate> [type] [id]` | Reset a crate's stock and winners |
| `/cosmetics crate removewinner <crate> <type> <id> <player>...` | Remove winners so their stock is available again |

## Types (`<type>`)

`tag` · `rebirth` · `customstat1` · `customstat2` · `customstat3` · `generalstats` · `namecolor` · `rankcolor` · `rankbg` · `chatcolor` · `emoji` · `glow` · `joinmessage` · `leavemessage` · `chatemoji` · `set`

## Notes

- Every command tab-completes: types, ids, crates, sub-commands and player names in the right position.
- A command with missing or wrong arguments shows just its own usage line, for example `Usage: /cosmetics crate givekey <player> <crate> [amount] - Gives crate keys to a player`.
- `/cosmetics crate` with no arguments shows the crate help.
- A player typing an unknown sub-command gets the help list.

## CelestialChat commands

See [CelestialChat](CelestialChat#commands-and-permissions): `/celestialchat reload` and `/channel`.

---

Next: [Permissions Reference](Permissions-Reference)
