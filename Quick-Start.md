# Quick Start

A five-minute walkthrough to get your first cosmetics live.

## 1. Give yourself a cosmetic

```
/cosmetics give YourName tag fire
```

This adds 1 copy of the `fire` tag to your vault. Tags are defined in `cosmetics/tags.yml`, which ships with 110 ready-made entries.

## 2. Open your vault

```
/cosmetics
```

Click **Tags**, then click the Fire tag. A menu opens with three options:

- **EQUIP**: puts it on
- **WITHDRAW**: takes a copy out as a physical, tradeable item
- **AUCTION**: lists it for sale (only shown if you own a real copy)

Click **EQUIP**.

## 3. Wire it into chat

Cosmetics only show where your chat and tab plugins read the placeholders.

- **Easiest:** install **[CelestialChat](CelestialChat)**. Its default format already uses every cosmetics placeholder.
- **Your own chat plugin:** add the placeholders to its format, for example:

```yaml
"%celestial_generalstats% %celestial_tag% %celestial_rank% %celestial_namecolor%{name}%celestial_emoji% &8» %celestial_chatcolor%{message}"
```

See [Placeholders](Placeholders-Reference) for the full list and the TAB setup.

## 4. Create your own cosmetic in-game

```
/cosmetics admin
```

Click a category (for example **+ New Tag**) and answer the chat prompts: id, display name, value, icon. The cosmetic is written to the right file and loaded immediately. You can also do this from the [Web Panel](Web-Panel).

## 5. Open your first crate

```
/cosmetics crate givekey YourName starter 3
```

Open `/cosmetics crates`, click the **Starter Crate** and open it with a key to see the roulette. Link it to a block in the world with `/cosmetics crate setblock starter` and a [hologram](Crate-Holograms) appears above it. See [Crates](Crates).

## 6. Try the Auction House

```
/cosmetics give YourName tag rainbow
```

Open your vault, then Tags, then Rainbow, then **AUCTION**. Type a price in chat and the listing appears in `/cosmetics ah` for other players.

## 7. Connect the web panel (optional)

```
/cosmetics web token
```

Paste the token at [cosmetics.araaxyss.com](https://cosmetics.araaxyss.com) to manage everything from the browser. See [Web Panel](Web-Panel).

---

Next steps:
- [Cosmetic Types](Cosmetic-Types) to learn every config option
- [ItemsAdder, Nexo & Oraxen](Resource-Pack-Plugins) if you use a resource-pack plugin
- [GUI Customization](GUI-Customization) to reskin the menus
