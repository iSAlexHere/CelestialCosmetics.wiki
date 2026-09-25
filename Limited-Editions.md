# Limited Editions

A **Limited Edition** cosmetic can only ever be owned by a fixed number of **different players**. Once that many players own it, no more copies can be granted by any means: crates, `/cosmetics give`, trades or the Auction House.

## Configuration

Add `limited-edition:` to any cosmetic, in any category, in its `cosmetics/*.yml` file:

```yaml
# cosmetics/tags.yml
tags:
  founder:
    display: '&#F5F537Founder'
    value: '&7[&#F5F537&lFOUNDER&7]'
    icon: NETHER_STAR
    limited-edition: 10          # at most 10 different owners, ever
    release-date: '2026-05-01'   # optional, yyyy-MM-dd
```

| Field | Meaning |
|---|---|
| `limited-edition` | Maximum number of different owners. `0` or missing = not limited |
| `release-date` | Optional release date (`yyyy-MM-dd`). Adds an **Age** line to the lore |

## How the cap works

- The cap counts **owners**, not copies. A player who already owns it can still receive more copies (from a trade, for example); a new owner can't once the cap is reached.
- Every way of granting a copy goes through the same check, so the cap holds even with simultaneous crate opens, trades and auction purchases.
- When a player's last copy leaves (sold, traded away), the owner count drops and a spot frees up.
- Blocked grants tell the player the edition is sold out (`limited-edition-sold-out`), and `/cosmetics give` tells the admin (`cli.give-limited-edition-sold-out`).

## Lore

Limited Editions use the unified cosmetic lore with a **Statistics** box:

```
| Tags Statistics
| Owners: 7
| Age: 4mo 2w 3d 5h 12m 40s (May 1 2026)
```

The owner count and the age update live in open menus (every `menu.limited-edition-refresh-ticks`, default 20 ticks, so the age counts up by the second). Descriptions can use `{limited_edition}`, `{owners}`, `{release_date}` and `{release_month}`. Date formats come from `limited-edition-date-format` and `limited-edition-month-format` in the language file.

Limited Edition cosmetics also show up in [Search](Search) results even for players who don't own them, so they can see what exists.

## Crate winners list

In a crate's rewards preview, a limited reward lists who won it. `config.yml` controls the extras:

```yaml
crates-menu:
  winners-show-date: true           # when each winner got it
  winners-show-open-number: true    # on which open
  winners-color-by-cosmetic: true   # names in the cosmetic's own color
```

Limited Editions (a cap on owners, across the whole server) are different from crate **stock** (a cap on how many times a crate hands out a reward). You can combine both. See [Crates](Crates#global-stock).

---

Next: [ItemsAdder, Nexo & Oraxen](Resource-Pack-Plugins)
