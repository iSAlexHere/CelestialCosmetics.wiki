# Search

With hundreds of cosmetics spread across 16 categories, scrolling to find one gets slow. **Search** finds cosmetics across every category from a single menu.

## Using it

```
/cosmetics search <query>        Open the results menu directly
/cosmetics search                Prompt for the term in chat, then open the results
```

- With a query on the command line, the results menu opens immediately. The query can contain spaces (`/cosmetics search dragon tag`).
- With no query, the plugin asks you to **type the term in chat** (type `cancel` to abort), the same flow the Auction House uses for entering a sell price.

## What it matches

The search scans **every category** and returns the cosmetics **you have access to** (owned copies, rank permissions or a set) whose **display name or id** contains your term. [Limited Edition](Limited-Editions) cosmetics are always included, even if you don't own them, so players can discover them.

- **Case-insensitive** and matches **anywhere** in the text (a substring, not just a prefix).
- Color codes are ignored, so you search the readable name: searching `gold` finds `&#fcd700Gold` without needing the hex.
- Results are paginated when there are many matches.

From the results menu you interact with each cosmetic exactly as you would in its normal category menu (equip it, preview it, etc.), subject to the same ownership and permission rules. See [Vault & Trading](Vault-and-Trading).

## Customizing the menu

The search menu's title and empty-state text are configurable under `search-menu` (title supports `{query}`):

```yaml
# config.yml
search-menu:
  slot: 53                 # the Search button on the main menu
  material: COMPASS
  name: '&#F5F537&lSearch'
  title: '&8Search: &f{query}'
  empty:
    enabled: true
    material: GRAY_DYE
    custom-item: ''        # or a Nexo/Oraxen/ItemsAdder item id
    name: '&7No matches for &f{query}'
```

Layout, icons, and slots follow the same rules as every other menu. See [GUI Customization](GUI-Customization).

---

Next: [GUI Customization](GUI-Customization)
