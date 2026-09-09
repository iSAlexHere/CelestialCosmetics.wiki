# Commands Reference

Base command: `/cosmetics` (aliases: `/cosmetic`, `/ccos`)

| Command | Permission | Description |
|---|---|---|
| `/cosmetics` | `celestial.cosmetics.use` | Open the cosmetics vault |
| `/cosmetics search [query]` | `celestial.cosmetics.use` | Search cosmetics across every category. With no query, prompts you to type one in chat |
| `/cosmetics daily` | `celestial.cosmetics.use` | Show your remaining cooldown for every daily-login crate |
| `/cosmetics admin` | `celestial.cosmetics.admin` | Open the admin cosmetic-creation menu |
| `/cosmetics crates` | `celestial.cosmetics.use` | Open the crates browse menu |
| `/cosmetics crate open <crate>` | `celestial.cosmetics.use` | Open a crate (uses a key automatically if you have one) |
| `/cosmetics crate givekey <player> <crate> [amount]` | `celestial.cosmetics.admin` | Give crate keys |
| `/cosmetics crate enable <crate> <duration\|always>` | `celestial.cosmetics.admin` | Open a seasonal crate for a set time, or permanently |
| `/cosmetics crate disable <crate>` | `celestial.cosmetics.admin` | Close a seasonal crate |
| `/cosmetics crate setblock <crate> [world x y z]` | `celestial.cosmetics.admin` | Link a world block to a crate |
| `/cosmetics crate removeblock [world x y z]` | `celestial.cosmetics.admin` | Unlink a world block |
| `/cosmetics crate blocks` | `celestial.cosmetics.admin` | List every linked crate block |
| `/cosmetics crate pity <player> <crate> [reset]` | `celestial.cosmetics.admin` | Check (or reset) a player's pity counter for a crate |
| `/cosmetics crate resetstock <crate> [type] [id]` | `celestial.cosmetics.admin` | Reopen a crate's limited-stock rewards (all, or just one) and clear their "Won by" list, without touching anyone's vault |
| `/cosmetics crate removewinner <crate> <type> <id> <player>...` | `celestial.cosmetics.admin` | Remove one or more specific winners from a reward's "Won by" list, freeing 1 unit of stock per name removed |
| `/cosmetics ah` (alias: `/cosmetics auction`) | `celestial.cosmetics.use` | Open the Auction House |
| `/cosmetics sell <type> <id> [price]` | `celestial.cosmetics.use` | List an owned cosmetic for sale |
| `/cosmetics give <player> <type> <id> [amount]` | `celestial.cosmetics.admin` | Add copies directly to a player's vault |
| `/cosmetics givevoucher <player> <type> <id> [amount]` | `celestial.cosmetics.admin` | Give a physical, claimable voucher item instead (see [Vault & Trading](Vault-and-Trading.md#giving-vouchers-directly)) |
| `/cosmetics set <player> <type> <id>` | `celestial.cosmetics.admin` | Force-equip a cosmetic |
| `/cosmetics extract <player> <type> <id>` | `celestial.cosmetics.admin` | Extract an owned copy as a physical item |
| `/cosmetics clear <player> <type>` | `celestial.cosmetics.admin` | Unequip a category |
| `/cosmetics reload` | `celestial.cosmetics.admin` | Reload all configuration files |

## Cosmetic Types (used as `<type>` in commands)

`tag` · `rebirth` · `customstat1` · `customstat2` · `customstat3` · `namecolor` · `rankcolor` · `rankbg` · `chatcolor` · `emoji` · `glow` · `joinmessage` · `leavemessage` · `chatemoji` · `set`

## Player Commands vs. Admin Commands

- **Player** (`celestial.cosmetics.use`, default `true`): opening menus, `search`, `daily`, `crate open`, `ah`, `sell`.
- **Admin** (`celestial.cosmetics.admin`, default `op`): everything that targets another player or edits state, meaning `give`, `givevoucher`, `set`, `extract`, `clear`, `reload`, and all `crate` sub-commands except `open`.

Every command and sub-command tab-completes fully, for players and admins alike: `<type>` and `<id>` on `give`/`givevoucher`/`set`/`clear`/`extract`/`sell`, the right sub-command tree for `crate` (including `<crate>` ids and player names at the right position), and player names everywhere one is expected.

---

Next: [Permissions Reference](Permissions-Reference.md)
