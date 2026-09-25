# Web Panel

The web panel at **[cosmetics.araaxyss.com](https://cosmetics.araaxyss.com)** manages your server from the browser: cosmetics, crates, messages, players, settings and analytics. It writes the same config files you'd edit by hand, and reloads the plugin for you.

## How it connects

The plugin opens **one outbound connection** to the panel relay and identifies itself with the server's own token. That means:

- no port forwarding, no server IP, no reverse proxy;
- nothing to configure except the token;
- the connection is re-established on its own after restarts.

```yaml
# config.yml
web:
  enabled: true
  token: ''      # generated on first start
```

## Connecting a server

1. Sign in (or create an account) at [cosmetics.araaxyss.com](https://cosmetics.araaxyss.com).
2. In-game or from the console, run:
   ```
   /cosmetics web token
   ```
3. Paste the token into the panel. Done.

To revoke access, run `/cosmetics web token regenerate` (or use **Settings > Web panel**). The old token stops working immediately; paste the new one on your devices.

**Each server has its own token.** On a network, connect each server separately and never copy `web.token` between servers: two servers with the same token would fight over the connection. You can add several servers to one account and switch between them.

## What's in it

| Page | What you can do |
|---|---|
| **Overview** | Server status, cosmetic counts per category, quick actions and shortcuts to the tools |
| **Cosmetics** | One card per category; add, edit and delete cosmetics with live previews, a text-effect picker with animated previews, the glyph picker, the custom item field and, for General Stats, the stat slots editor |
| **Crates** | Create and edit crates: rewards with their real chances and stock, pity, price and currency, announcements (multi-line blocks), custom menu backgrounds, hologram on/off and its own lines |
| **Players** | Each player's vault and Auction House listings; give cosmetics (to the vault or as a voucher item) and crate keys |
| **Messages** | Edit every message of the active language |
| **Settings** | General (language, glyph provider and glyph migration, storage, categories, stats, set preview, default colors), Economy & Auction, Rank (plate, LuckPerms groups with plate previews, legacy fallback, CelestialChat download), Advanced (menus, buttons, custom backgrounds, crate holograms), Web panel (token) |
| **Analytics** | Most-owned cosmetics, top collectors, wins per crate with their share, recent limited wins, all shown with their real colors and effects |
| **Guides** | Setup guides, a placeholder reference and the [CelestialChat](CelestialChat) guide |
| **Changelog** | Every version's changes |

Previews draw glyph tokens with the real glyph images from your pack (ItemsAdder, Nexo or Oraxen), so what you see matches the game.

## Tools

The panel also hosts three tools, described in [Web Tools](Web-Tools):

- **Rank Badge Forge**: design rank plates and export a resource pack (needs an account, no server).
- **Icon Forge**: recolor an icon into a whole batch (no account).
- **Pack Converter**: convert a resource pack between ItemsAdder, Oraxen and Nexo (no account).

## Offline servers

If the server is offline, the panel shows one notice and retries on its own (5s, 10s, 20s, then every 30s), connecting as soon as the server is back. While connected, a restart shows "Server offline, reconnecting" in the top bar and you stay on the page.

## Troubleshooting

- **"Could not connect":** check `web.enabled: true`, that the token matches `/cosmetics web token`, and that the server can reach the internet (outbound HTTPS/WSS).
- **Changes don't show in-game:** the panel reloads the plugin after saving; if you edited files by hand at the same time, run `/cosmetics reload`.
- **Wrong server after copying configs:** regenerate the token on the copy.

---

Next: [Web Tools](Web-Tools)
