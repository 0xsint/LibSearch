# LibSearch

A search library for Elder Scrolls Online addons. It finds similar names even when the query is misspelled, and it can search the saved variables of every loaded addon.

- **Quick search**: `LibSearch(SV, "query")` searches a saved variable, or any other table, in one line.
- **Index**: give it your addon's data, and each query returns the most similar entries, best first.
- **Saved variable search**: looks through the keys and values saved by all loaded addons. It is read-only and has its own window.

Addon authors: every function is described in the [API Reference](API%20Reference.md).

## Installation

Put the `LibSearch` folder in your `AddOns` folder, next to your other addons, and enable it in the game's addon list. It needs no other libraries.

If you only installed LibSearch because another addon needs it, there is nothing else to do.

## The search window

Type `/libsearch` or `/svs` to open it, or set a key under Controls > LibSearch.

1. Type one or more words and press Enter.
2. The left list shows the saved variables that contain a match, and the right list shows the matches.
3. Left-click a table to look inside it, or a value to show it in full at the bottom, where you can copy it. Right-click a match to open the table around it.

Every word must match the entry or the path leading to it, so `rebar width` finds `width` inside `RebarVars`. Use `"quotes"` for a phrase. If nothing matches exactly, the window looks again for similar words. The buttons under the search box limit the search to keys, values or saved variable names.

Nothing in this window changes saved data. Drag the window edges to resize it.

| Command | What it does |
| --- | --- |
| `/libsearch` or `/svs` | Opens or closes the window. |
| `/svs some words` | Opens the window and searches. |
| `/svsize 1.2` | Sets the text size, 0.6 to 2.5. The `A-` and `A+` buttons do the same. |
| `/svsadd GlobalName` | Adds a saved variable that was not found by itself. Use the name after `## SavedVariables:` in that addon's manifest. |
| `/svsremove GlobalName` | Undoes `/svsadd`. The data is not touched. |

## For addon authors

Add this to your manifest:

```
## DependsOn: LibSearch>=10300
```

### Search a saved variable

```lua
-- SV is the table you got from ZO_SavedVars:NewAccountWide(...) or a similar
-- function. The name of any loaded saved variable works too, as text.
local results, total, err = LibSearch(SV, "mothr sorow")

-- Best match first
for _, result in ipairs(results) do
    -- pathText shows where it is, for example: builds > 3 > set
    d(result.pathText, result.value, result.score)
end
```

This reads the whole table each time. For large tables, pass a function as the last argument to [spread the work over frames](API%20Reference.md#quick-search).

### Search a list often

```lua
-- Build the index once and keep it. A match in "note" counts half.
local index = LibSearch.CreateIndex({ fields = { "name", { "note", weight = 0.5 } } })
index:Add(101, { name = "Mother's Sorrow", note = "light armor, critical" })
index:Add(102, { name = "Burning Spellweave", note = "light armor, spell damage" })

local results, total = index:Search("mothr sorow", { limit = 20 })
d(results[1].item.name) -- "Mother's Sorrow"
```

### Where to go next

- [Which search to use](API%20Reference.md#which-search-to-use)
- [How matching and scores work](API%20Reference.md#how-matching-works)
- [Search the saved variables of all addons](API%20Reference.md#search-all-saved-variables)
- [A complete addon with an index](API%20Reference.md#a-complete-addon)
- [LibSearch_Example_Notes](../LibSearch_Example_Notes/LibSearch_Example_Notes.lua), a small addon that uses the quick search

## Limits

- Only enabled, loaded addons can be searched. The game does not let an addon read the files of disabled ones.
- The data shown is what is in memory now. It can be newer than the file on disk, which is written on `/reloadui` or logout.
- The game has no list of saved variables, so LibSearch recognises them by layout and name. It can miss an unusual one, which you can add with `/svsadd`, or list an ordinary data table by mistake.
- A search of all saved variables keeps the first 2000 matches and only counts the rest.
