# Tech tree editor

Plan a research tree by hand, like a flow chart. One HTML file, on a computer or a phone. It holds no tree of its own.

**Computer or phone:** open https://villanorse.github.io/se-tech-tree-editor/. You can also download `docs/index.html` and double-click it (Chrome or Edge). **Open** picks a tree file, **Save** (Ctrl+S) writes it.

**Phone:** after the first visit the page also opens without a connection. Get the tree file onto the phone (for example through Google
Drive), then ☰ > **Open**. **Save** opens the share sheet where that works, else it downloads the file; on Android
the shared file is named `….json.txt`, which **Open** accepts.

**Help** lists the touch, mouse and key actions. The browser keeps its own copy as you work, but a phone or browser can
throw that away: only a saved file is safe.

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
