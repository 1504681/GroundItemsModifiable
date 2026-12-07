# Ground Items Modifiable

![Ground items stacked on a tile with tier boxes and a value total](docs/screenshot.png)

A fork of RuneLite's built-in Ground Items plugin with three additions:

- **Tile fill and outline you control.** Mark the whole tile or just a circle in its centre. Tiles can use the item's colour or one custom colour for the outline and the fill, with separate opacity and outline width. One polygon per tile; the highlighted item on a tile decides its colour.
- **Rename ground items.** Hold the hotkey (ALT by default), right-click an item and pick **Rename**. The custom name is used on the ground, in the right-click menu and when matching your highlight/hidden lists. **Reset name** or an empty rename restores the real name. Hotkey + right-click also offers **Renames > Export to clipboard** and **Import from clipboard** (or `::exportrenames` / `::importrenames` in chat); import merges into what you have. `*` works as a wildcard (`Grimy *=Herb`). With **Group doses and charges** on, renaming `Prayer potion(4)` to `PPot` covers every dose, and each item keeps its real dose: `PPot(3)`, `PPot(2)`, on the ground and in the menu.
- **Item icons on the ground.** Every ground item label gets its icon drawn next to it, on by default. **Icons only until hovered** strips the ground down to icons; put the mouse on an item (when the game offers Take on it) or hold the hotkey and that tile's names, prices and total appear.
  **Always expanded from tier** (High by default) keeps valuable items named even then, so nothing worth picking up hides as a bare icon:

  | Not hovered: the Elder maul (Insane tier) keeps its name | Hovered: the whole pile expands |
  |---|---|
  | <img src="docs/always-expanded-idle.png" width="380"> | <img src="docs/always-expanded-hovered.png" width="380"> |
- **Ring and bar despawn timers.** Set *Despawn timer* to **Ring** (drains clockwise around the icon) or **Bar** (a thin bar under the icon and name that shrinks from the right). Under a configurable number of seconds both pulse in a colour of your choice, faster in the last five seconds. **Show timer** can hide any timer until the item is public or pulsing, or until fewer than N ticks remain; holding the hotkey always shows every timer.
- **Tile value total.** When two or more items share a tile, one extra line above the stack shows their summed value, coloured by your value tiers.

Everything else (highlight/hidden lists, value tiers, lootbeams, despawn timers, ownership filter, menu recolouring, per-item colours) works as in the original plugin. On first start the plugin copies all of your Ground Items settings (highlight and hidden lists, colours, value tiers, everything) and turns the built-in Ground Items plugin off, so it picks up where that one left off. Switching the built-in plugin back on turns this one off; **Replace built-in Ground Items**, in the last settings section (its title shows the version), disables that. `::importgrounditems` in chat copies the built-in settings again, replacing what is set here.

## Settings

Item lists

| Setting | Default | What it does |
|---|---|---|
| Highlighted if noted | empty | Items highlighted only when they drop noted, same format as Highlighted items (`Logs, Grimy *, Coal>50`) |
| Hidden if not noted | empty | Items hidden only when they drop unnoted, whatever the stack is worth; the noted drop follows the normal rules |
| Insane / High / Medium / Low value items | empty | Items always treated as that value tier, whatever their price: tier colour, box, shimmer, lootbeam, notification; never hidden by value |

The panel is grouped into sections: Item lists, Ground overlay, Colours and value tiers, Tile highlight, Despawn timer, Renames, Right-click menu, Lootbeams, Notifications, Hotkey. Settings carried over from Ground Items behave as they did there. The ones this fork adds:

Ground overlay

| Setting | Default | What it does |
|---|---|---|
| Stack size format | x 3 | `Prayer potion(4) x 3`, `Prayer potion(4) (3)`, or hidden |
| Show item icons | on | Icon next to the name on the ground |
| Icon size | 16 px | Icon height |
| Icons only until hovered | off | Only icons on the ground; a tile expands while the game offers Take on it, or while the hotkey is held |
| Icon scale | 100 % | 30–300 %: size of collapsed icons (icons-only mode) with their box and timer; below 100 % the stack number stays readable |
| Expanded scale | 100 % | 30–300 %: size of rows showing names, and of the tile total; below 100 % text uses the small font instead of shrinking |
| Stay expanded after hover | 1000 ms | A hovered tile stays expanded this long after the mouse leaves, unless another tile is hovered |
| Always expanded from tier | High | In icons-only mode, items above this tier always show name and price |
| Stack size next to icon | Number only | Collapsed icons show `1,000` right after the icon; can follow the names format or be off |
| Icon box from tier | Low | Tier-coloured box around icons of items worth at least this tier; with the ring timer its border is the timer |
| Box highlighted items | on | Highlight-list items get a box in their highlight colour even below that tier |
| Box covers | Icon and name | What the box goes around when names show: icon only, icon and name in one rectangle, or name only (also boxes names with icons off) |
| Shimmer from tier | High | Tier boxes of items worth at least this tier pulse and get a light sweep |
| Shimmer highlighted items | off | Highlight-list items shimmer whatever they are worth |
| Tile value total | on | Total line above tiles with 2+ items |
| Total minimum value | 0 | Hide totals below this value |
| Order like the menu | on | Rows stack in right-click menu order; the top row is what left-click Take picks up |

Box theme

| Setting | Default | What it does |
|---|---|---|
| Theme | Classic | Classic (original look), OSRS (stone gradient, notched corners, bold text), Minimal (dark rows, tier stripe), Neon (dark boxes, glowing borders), Pastel (soft colours, pill shape), or Custom |

Custom theme (collapsed; only used when Theme is Custom)

| Setting | Default | What it does |
|---|---|---|
| Corners, Box style, Fill, Fill colour, Border, Glow from tier, Icon backing, Text, Palette | Classic look | Individual choices for the Custom theme |

Tile highlight

| Setting | Default | What it does |
|---|---|---|
| Highlight tiles | off | Draw tiles under ground items |
| Shape | Whole tile | Outline the whole tile, or draw a circle in its middle |
| Draw under NPCs and players | on | NPCs and players stay on top of tile highlights |
| Circle size | 40 % | Circle diameter relative to the tile width |
| Highlighted items only | off | Only tiles of highlighted and value-tier items |
| ...or worth at least | Off | With highlighted-only on, also tiles of items worth at least this tier |
| Outline colour | Item colour | Item colour or custom colour |
| Custom outline colour | white | Used when outline colour is custom |
| Outline width | 2 px | 0 removes the outline |
| Fill colour | Item colour | Item colour, custom colour or no fill |
| Item colour fill opacity | 50 | 0–255, applies to item-colour fill |
| Custom fill colour | black, 50 alpha | Used when fill colour is custom |

Despawn timer

| Setting | Default | What it does |
|---|---|---|
| Despawn timer | Off | Off, pie, ring, bar, ticks or seconds |
| Show timer | Always | Always, public or pulsing only, or under N ticks left |
| Show timer under | 100 ticks | Threshold for the under-N-ticks mode |
| Pulse under | 15 s | Ring and bar pulse with this much time left, 0 disables |
| Pulse colour | red | Colour while pulsing |
| Ring / bar thickness | 2 px | Thickness of the ring or bar |
| Bar width | Icon and name | Bar spans icon and name, or just the icon |
| Public marker on bar | on | Yellow tick on the bar where your drop becomes visible to others |

Renames and menu

| Setting | Default | What it does |
|---|---|---|
| Group doses and charges | on | `(4)`, `(3)`... suffixes share one rename, each keeps its real dose |
| Item renames | empty | Your renames as `Real name=Custom name` lines, written by the Rename menu |
| Custom names in menu | on | Use renamed items in the right-click menu too |

Bonus

| Setting | Default | What it does |
|---|---|---|
| Herb sack: highlight grimy herbs | on | While any herb sack is in your inventory, unnoted grimy herbs are highlighted; a herb hidden by exact name stays hidden |
| Seed box: highlight seeds | on | While a seed box is in your inventory, seeds are highlighted |

## Changelog

- 1.17.0: Hidden if not noted list; a list per value tier (Insane, High, Medium, Low value items) to treat any item as that tier (#3)
- 1.16.1: scaling below 100 % no longer shrinks text into a blur: icons, boxes and timers shrink, text is drawn at pixel size (small font from 80 % down); non-whole scales above 100 % are smoothed; Icons only until hovered moved above the scale settings
- 1.16.0: Box covers setting replaces Box wraps name: icon only, icon and name, or name only
- 1.15.1: seeds highlighted while you carry a seed box
- 1.15.0: Bonus section; grimy herbs highlighted while you carry a herb sack
- 1.14.0: Highlighted if noted list; `::whyshown` prints why nearby items are not hidden
- 1.13.2: fix Box highlighted items also boxing items only coloured by a value tier, in the highlight colour
- 1.13.1: optional shimmer for highlighted items
- 1.13.0: highlighted items get a box in their highlight colour, even below the box tier
- 1.12.4: a fresh drop's row waits for its icon (up to 1 s), so name, icon and box appear together
- 1.12.3: icons are requested the moment an item drops; while one is still loading its row shows the name instead of an empty icon slot
- 1.12.2: fix lag with many players around while tiles are highlighted: only actors standing over a highlighted tile are cut out of it
- 1.12.1: Custom theme options moved to their own collapsed section
- 1.12.0: icon scale and expanded scale, 30–300 %
- 1.11.0: box themes (Classic, OSRS, Minimal, Neon, Pastel, or Custom); piles stay expanded for a configurable delay after the mouse leaves; item sprites centred in their box; pile menu order survives unreadable tiles and fresh drops
- 1.10.2: piles keep the menu order they showed on hover, so Custom Menu Swaps priorities stick after the mouse leaves
- 1.10.1: always expanded from tier defaults to High
- 1.10.0: rows follow the right-click menu order (top row = left-click Take); "Always expanded from tier" keeps valuable items named in icons-only mode
- 1.9.3: icon box from tier defaults to Low
- 1.9.2: tighter stacking: each row is only as tall as its icon or name, box and visible bar, with a 2 px gap
- 1.9.1: collapsed icons line up in one column; row spacing leaves room for tier boxes and timer bars so rows no longer overlap
- 1.9.0: collapsed icons show just the number (`1,000`), expanded names keep `x 1,000`; boxed items draw their name in the box colour
- 1.8.0: tier box wraps the name when names show; shimmer on tier boxes from a chosen tier
- 1.7.0: tile highlights drawn under NPCs and players; tier box around valuable item icons, doubling as the ring timer; tiles for highlighted or tier items; stack size can be hidden
- 1.6.1: fix icons-only tiles not expanding on hover in the main world; version shown as the last settings section
- 1.6.0: icons-only tiles expand when the game offers Take on one of their items, replacing the pixel hover area
- 1.5.1: icons-only tiles stay open a moment after the mouse leaves and use a wider area to stay open, so edges cannot flicker
- 1.5.0: bar timer marks where a drop goes public
- 1.4.2: icons-only hover area covers both the collapsed and expanded layout, so it no longer flickers at its edge
- 1.4.1: icons-only hover area is about four times larger and includes the ground tile
- 1.4.0: turns the built-in Ground Items plugin off when this one is on (and the other way round); `::importgrounditems` re-copies its settings
- 1.3.2: icons-only mode shows the stack size next to the icon
- 1.3.1: settings regrouped into themed sections (overlay, colours, tiles, timer, renames, menu, lootbeams, notifications, hotkey)
- 1.3.0: icons-only mode with hover to expand, bar width setting (icon only)
- 1.2.0: bar despawn timer, "Show timer" visibility rule (always / public or pulsing / under N ticks)
- 1.1.2: grouped renames keep the item's real dose ("Ovl (2)" stays a 2-dose) on the ground and in the right-click menu
- 1.1.1: stack size shown as "x 3" instead of "(3)", with a format setting
- 1.1.0: rename export/import via clipboard, wildcard renames, dose grouping, ring despawn timer with pulse, tile value totals, circle tile marks
- 1.0.0: initial release
