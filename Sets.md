# Sets

A **Set** bundles cosmetics from several categories into one item that equips (or unequips) all of them at once.

## Configuration (`cosmetics/sets.yml`)

```yaml
sets:
  rainbow:
    display: '&#fc0000R&#fc6c00a&#fcd700i&#6cfc00n&#0fe56cb&#398eeeo&#8b00ffw &fSet'
    icon: PRISMARINE_CRYSTALS
    permission: celestial.cosmetics.set.rainbow
    cosmetics:
      tag: rainbow
      generalstats: rainbow
      rebirth: rainbow
      customstat1: rainbow
      namecolor: rainbow
      chatcolor: rainbow
      rankcolor: rainbow
      emoji: rainbow
      glow: aqua
      joinmessage: rainbow
      leavemessage: fade
      chatemoji: angel
```

`cosmetics:` maps each category to the **id** of a cosmetic in that category's file. Any category can be included (`tag`, `rebirth`, `customstat1/2/3`, `generalstats`, `namecolor`, `chatcolor`, `rankcolor`, `rankbg`, `emoji`, `glow`, `joinmessage`, `leavemessage`, `chatemoji`), and a set can be as small as two cosmetics.

## How access works

A player only needs the **set**. Owning a copy (or having the set's permission) makes every component usable, without unlocking each one separately.

## Equipping and unequipping

- Equipping a set applies every component at once (a Rank Effect or Background also updates the LuckPerms prefix).
- Changing one component by hand (for example just the tag) marks the set as no longer active; the other components stay as they were.
- **Unequip** on a set clears every component that still matches it.

## Set preview line

Wherever a set is shown (menu lore, crate rewards, holograms), a sample chat line previews the whole look with the viewer's own name. Its layout is `set-preview-format` in `config.yml` <sup>(since 4.27.4)</sup>, also editable in the [Web Panel](Web-Panel) under **Settings > General**:

```yaml
set-preview-format: '{generalstats} {tag} {rankcolor} {namecolor} {emoji} &8» {chatcolor}'
```

| Token | Renders |
|---|---|
| `{tag}`, `{emoji}`, `{glow}` | that component |
| `{rebirth}`, `{customstat1}`, `{customstat2}`, `{customstat3}`, `{generalstats}` | the styled stat, with a sample value |
| `{namecolor}` | the color plus the player name |
| `{rankcolor}` | the effect plus the rank name |
| `{rankbg}` | the background |
| `{chatcolor}` | the color plus a sample message |
| `{joinmessage}`, `{leavemessage}`, `{chatemoji}` | that component |
| `{name}`, `{message}` | the raw player name and sample message |

A token whose category is disabled, or that the set doesn't include, shows nothing, so no gaps are left.

## Sets are stackable and tradeable

Sets follow the same [vault rules](Vault-and-Trading) as any other cosmetic: own several copies, withdraw one as an item, trade it, or sell the whole set on the [Auction House](Auction-House).

## Default sets

The default install has a Set for every text effect, each bundling that effect's tag, stats, colors, emoji and General Stats, plus a glow, a leave message and a chat emoji. They're the main rewards of the default `celestial` crate.

---

Next: [Limited Editions](Limited-Editions)
