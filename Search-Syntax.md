As in most search engines, typing plain text will leave the engine to understand what you are looking for, by perform a smart search. And, most of the times, that is all you need. But there are situations were you may want to make more specific searches. For example, typing _"banana"_ will find any item with _"banana"_ in it's name, but typing _"armor"_ will find both items that have _"armor"_ in their name, as well any item in the armor category.

Understanding this syntax will allow you to make more specific searches:

## Search Operators
| Operators | Description |
|---------- |-------------|
| `not`¹, `!`, `~`  | Negates a search. For example, `!q:epic` will find all items that are **NOT** epic. |
| `or`¹, `\|`| Joins two searches. Typing `q:epic or t:weapon` will find all items that are either epic **OR** weapons. |
| `and`¹, `&`       | Intersects two searches. For instance, `q:epic and t:weapon` will find all items that are epic **AND** weapons. |
| `>`, `<`, `<=`, `=>` | Performs comparisons on numerical searches. For example, typing `lvl: >30` will find all items with level **HIGHER** than 30. |

> ¹ localized according to game client

## Keywords
| Term          | Description |
|---------------|-------------|
| `soulbound`¹  | Soulbound items. |
| `bop`         | Bind on pickup items. |
| `bou`         | Bind on use items. |
| `boe`         | Bind on equip items. |
| `boq`         | Quest bound items. |

> ¹ localized according to game client

## Specific Searching
| Command                     | Description                          | Example |
|-----------------------------|--------------------------------------|---------|
| `e:[expansion]`, `expac:[expansion]`, `expansion:[expansion]` | Finds items from specific expansion | `e:shadowlands` finds Shadowlands items |
| `l:[level]`, `lvl:[level]`, `ilvl:[level]`, `level:[level]` | Finds items by level | `l:30` finds all level 30 items |
| `n:[name]`, `name:[name]` | Finds items by name | `n:muffins` finds items with names containing "muffins" |
| `q:[quality]`, `quality:[quality]` | Finds items by quality | `q:epic` finds all epic items |
| `r:[level]`, `req:[level]`, `rl:[level]`, `reqlvl:[level]` | Finds items with specific required level | `r:20` finds items requiring level 20 |
| `s:[slot]`, `slot:[slot]` | Finds items by equipment slot | `slot:head` finds all head slot items |
| `set:[set]` | Finds items in an equipment set | `set:fire` finds items in sets with "fire" in their name |
| `t:[search]`, `type:[search]` | Finds items by type or subtype | `t:weapon` finds all weapons |
| `tt:[search]`, `tip:[search]`, `tooltip:[search]` | Searches item tooltips | `tt:binds` finds items with binding effects |
