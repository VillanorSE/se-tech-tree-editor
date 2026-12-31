# Tech tree editor

Plan a research tree by hand, like a flow chart. One HTML file, on a computer or a phone. It holds no tree of its own.

**Computer or phone:** open https://villanorse.github.io/se-tech-tree-editor/. You can also download `docs/index.html` and double-click it (Chrome or Edge). **Open** picks a tree file, **Save** (Ctrl+S) writes it.

**Phone:** after the first visit the page also opens without a connection. Get the tree file onto the phone (for example through Google
Drive), then ☰ > **Open** (`.json` or `.json.txt`).

**Save on a phone** depends on the browser; **Help** says which way it uses.
- **A, it can write files:** Save writes back into the file you opened, after one permission question, and reads it back
  to check. If that fails it says so and keeps the tree on the phone.
- **B, it cannot:** Save keeps the tree in the browser on the phone, and the page opens with it next time.

**Send file** makes a file through the share sheet (on Android named `….json.txt`) or a download. The browser can lose
its copy, so make one now and then; the status line shows when the last one was made.

**Touch:** to move a card, hold it until it lifts, or tap it first and then just drag it. To set what a card needs, tap
it, tap **Needs**, tap each thing it needs, then **Done**. **With a mouse** you can also drag a line from a card's top
edge to what it needs, or from its bottom edge to what it leads to.

**Help** lists all touch, mouse and key actions.

**Cards:** kinds with "upgrade", "improve" or "bonus" in the name, and "other", draw as small squares; kinds with
"drawing", "blueprint" or "special" as drafting cards; the rest as wide unlock cards. "Card shape" overrides it.

## File format (`formatVersion` 1, UTF-8 JSON)

```
{ "formatVersion": 1,
  "id": "tree_…",              unique id of this tree
  "name": "…", "author": "…",
  "editedAt": "ISO date",      used to spot a newer browser copy
  "settings": { "kinds": [], "owners": [], "tiers": [] },   editable lists; tiers run top to bottom
  "tabs":  [ { "id", "name", "tierLines": true } ],         in display order
  "cards": [ card ],
  "links": [ { "id", "type": "needs" | "excludes", "from": cardId, "to": cardId } ] }
```

| Card field | Meaning |
|---|---|
| `id`, `tab` | stable unique id; id of its tab |
| `x`, `y` | top left of the card's 220 x 120 space on the canvas; a tier band is 220 high |
| `name`, `note` | title; what it does |
| `kind`, `owner`, `tier` | text, normally one of the `settings` lists; may be empty |
| `cost` | number of points, or `null` when not set |
| `blocks`, `stats` | lists of text: blocks unlocked (free text or block ID); stat changes |
| `state` | `idea`, `decided` or `built` |
| `requires` | `all` or `any`: how several parents count |
| `size` | `""` (shape follows the kind), `wide` or `small`; may be missing |
| `color`, `picture` | `#rrggbb` or empty; `data:image/…;base64,…` or empty |

`needs` means `to` needs `from` (parent to child); there are no loops. `excludes` means only one of the two can be
taken; its direction means nothing. Ids stay the same through edits and saves; a pasted card gets a new one.
