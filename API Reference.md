# LibSearch API Reference

Every public function of LibSearch 1.3.0: what it takes, what it returns, and what happens when something goes wrong. For an overview and the search window, see the [README](README.md).

## Contents

- **Start here**: [Setup](#setup) · [Which search to use](#which-search-to-use)
- **Searching**: [Quick search](#quick-search) · [Index](#index) · [Search all saved variables](#search-all-saved-variables)
- **Single texts**: [Similarity](#libsearchsimilarityquery-text) · [HasSimilarWord](#libsearchhassimilarwordtext-term)
- **Saved variables**: [Finding and reading them](#finding-and-reading-saved-variables)
- **Jobs**: [Cancel and RunJob](#jobs)
- **Window**: [LibSearch.UI](#window)
- **Reference**: [How matching works](#how-matching-works) · [Helpers](#helpers) · [Constants](#constants) · [Internal names](#internal-names)
- **Example**: [A complete addon](#a-complete-addon)
- [Version history](#version-history)

## Setup

Add the library to your manifest:

```
## DependsOn: LibSearch>=10300
```

| Needed for | Lowest version |
| --- | --- |
| `LibSearch(SV, "query")` | `10300` |
| Index, `Similarity`, `Cancel` | `10200` |

Everything is in the global table `LibSearch`. Use it from your own `EVENT_ADD_ON_LOADED` onwards; with `DependsOn`, LibSearch has finished loading by then.

Function names are called with a dot (`LibSearch.CreateIndex`), index methods with a colon (`index:Search`).

## Which search to use

| You want to | Use | Accepts typos | Result order |
| --- | --- | --- | --- |
| Search one table now and then | [`LibSearch(source, query)`](#quick-search) | Yes | Best first |
| Search the same list often, such as on every key press | [`LibSearch.CreateIndex`](#index) | Yes | Best first |
| Search the saved variables of all addons | [`LibSearch.Search`](#search-all-saved-variables) | Only with `similar = true` | By addon, then by key |
| Compare a query with one text | [`LibSearch.Similarity`](#libsearchsimilarityquery-text) | Yes | - |

The quick search and the index return an entry even when only some words of the query match, with a lower score. `LibSearch.Search` needs every word to match.

---

## Quick search

### `LibSearch(source, query, options, onDone)`

Searches the keys and values of one table. Nothing has to be prepared: the table is read as it is now, in full, on every call. `LibSearch.Query` is the same function.

```lua
local results, total, err = LibSearch(SV, "mothr sorow", { limit = 5 })

for _, result in ipairs(results) do
    d(result.pathText, result.value, result.score) -- "builds > 1 > set", "Mother's Sorrow", 0.60
end
```

**Parameters**

| Name | Type | Meaning |
| --- | --- | --- |
| `source` | table or string | The table you got from `ZO_SavedVars`, any other table, or the global name of a loaded saved variable (case sensitive). |
| `query` | string | The words to look for. |
| `options` | table, optional | See below. May be left out even when `onDone` is given: `LibSearch(SV, "query", onDone)`. |
| `onDone` | function, optional | `function(results, total, err)`. With it, the work is spread over frames. |

| Option | Default | Meaning |
| --- | --- | --- |
| `limit` | 50 | Most results to return. |
| `minScore` | 0.25 | Lowest score to return. |

**Returns**

- Without `onDone`: `results, total, err`.
- With `onDone`: a handle for [`LibSearch.Cancel`](#libsearchcanceljob), or `nil` when there is nothing to search (empty query or an error). In that case `onDone` has already been called.

`results` is always a list, never nil. `total` counts all matches, including those beyond `limit`. `err` is nil when all went well.

**Fields of a result**

| Field | Type | Meaning |
| --- | --- | --- |
| `key` | any | The key of the entry. |
| `value` | any | The value. When `isTable` is true, the number of entries in that table. |
| `isTable` | boolean | True when the entry is a table. |
| `score` | number | How close the match is, 0 to 1. |
| `path` | list | The keys that lead to the entry, the entry's own key last. |
| `pathText` | string | The same as text: `builds > 1 > set`. |
| `parent` | table | The table that holds the entry. |

> `parent` is the real table, not a copy. Use it to read the fields next to a match. Changing it changes the saved variable.

**Errors**

| `err` | Cause |
| --- | --- |
| `there is no saved variable named '...'` | No global table has that name. The addon is not loaded or the name is misspelled. |
| `expected a saved variable or its name, got ...` | `source` is neither a table nor a string. |
| `this table hides its data; ...` | The table's metatable uses a function for `__index`. Pass the global name instead. |
| Any other text | A Lua error during a search with `onDone`. Without `onDone` such an error is raised normally. |

An empty query is not an error: you get an empty list and 0.

**Good to know**

- A query word may also match the path, so `builds sorrow` finds a "Sorrow" inside `builds`. At least one word must match the entry itself.
- With the table from `ZO_SavedVars`, paths start at your own data. With a global name they start at the top: `Default > @name > $AccountWide > builds > ...`. The global name itself is not in the path.
- Only the first 2000 bytes of a value are searched.

**Spread over frames**

```lua
local search = LibSearch("SomeAddon_SV", "mothr sorow", { limit = 5 }, function(results, total, err)
    if err then d(err) return end
    d(total .. " found")
end)

-- Stops it early; onDone is then not called
LibSearch.Cancel(search)
```

---

## Index

An index keeps a list of the words in your items, so a query does not have to read every item again. Make one per list and keep it. Do not build it again for each search.

### `LibSearch.CreateIndex(options)`

Returns a new, empty index.

| Option | Meaning |
| --- | --- |
| `fields` | List of item fields to search. Each is a name, or `{ "name", weight = 0.5 }`. The weight is 1 unless given. |
| `text` | `function(item)` that returns the text to search. Used instead of `fields`. |

Neither is needed when the items are plain strings. With table items, give one of them: otherwise nothing can be found.

A match in a field with weight 0.5 counts half. Use weights from 0 to 1; a higher one gives scores above 1.

List the main field first. The first field that has a value is used to sort equal scores, and its length counts in the score.

```lua
-- Search two fields, "name" before "note"
local index = LibSearch.CreateIndex({ fields = { "name", { "note", weight = 0.5 } } })

-- Or build the text yourself
local index = LibSearch.CreateIndex({ text = function(item) return item.name .. " " .. item.zone end })

-- Plain strings need no options
local index = LibSearch.CreateIndex()
index:Add(1, "Fire Rune")
```

### `index:Add(id, item)`

Adds an entry, or replaces the one with the same id. `id` can be any value that works as a table key. Returns nothing. Raises an error when `id` or `item` is nil.

The text is read at this moment. Call `Add` again after changing an item. The index keeps the item itself, not a copy.

### `index:AddMany(items, onDone)`

Adds every `id = item` pair of a table, spread over frames so that a large list does not freeze the game. Returns a handle for [`LibSearch.Cancel`](#libsearchcanceljob).

`onDone(err, elapsedMs)` is optional. `err` is nil when everything was added. Without `onDone`, an error is raised.

You can search while it runs, but only find what has been added so far. Entries already added stay when you cancel.

### `index:Search(query, options)`

Returns `results, total`, best match first.

| Option | Default | Meaning |
| --- | --- | --- |
| `limit` | 50 | Most results to return. |
| `minScore` | 0.25 | Lowest score to return. |
| `filter` | none | `function(item, id)`. Return `false` to leave the entry out. Returning nil keeps it. |

| Result field | Meaning |
| --- | --- |
| `id` | The id you added it with. |
| `item` | Your own item. |
| `score` | How close the match is, 0 to 1. |

`total` counts all matches that passed `minScore` and `filter`, including those beyond `limit`. An empty query returns an empty list and 0. Equal scores are sorted A to Z.

```lua
index:Add(101, { name = "Mother's Sorrow", note = "light armor, critical" })
index:Add(102, { name = "Burning Spellweave", note = "light armor, spell damage" })

local results, total = index:Search("mothr sorow", {
    limit = 20,
    filter = function(item) return not item.hidden end,
})
d(results[1].id, results[1].item.name, results[1].score) -- 101, "Mother's Sorrow", 0.625
```

### Other index methods

| Method | Returns | What it does |
| --- | --- | --- |
| `index:Get(id)` | item or nil | The item with that id. |
| `index:Count()` | number | How many entries there are. |
| `index:Remove(id)` | boolean | Removes an entry. False when the id was not there. |
| `index:Clear()` | nothing | Removes everything. Fields and weights stay. |

After many removals the index rebuilds itself from the items that are left, and reads their text again.

---

## Single texts

### `LibSearch.Similarity(query, text)`

Returns how similar a text is to a query, 0 to 1. This is the score `index:Search` gives with one field, without needing an index. Returns 0 when either one is nil or has no words. For many texts, use an index.

```lua
LibSearch.Similarity("mothr", "Mother")            -- 0.625
LibSearch.Similarity("mother", "Mother's Sorrow")  -- 0.95
```

### `LibSearch.HasSimilarWord(text, term)`

Returns true when a word of `text` is spelled almost like `term`, within the [typos allowed](#typos). It does not look for parts of words, and is always false for terms that allow no typos. Both must be lower case; see `LibSearch.Lower`.

Note the order: the text comes first here.

---

## Search all saved variables

### `LibSearch.Search(query, options, onDone, onProgress)`

Searches the saved variables of every loaded addon, always spread over frames. Nothing is changed, and the results are copies.

```lua
local search = LibSearch.Search("rebar width", { mode = "all" }, function(result)
    if result.error then d(result.error) end
    for _, group in ipairs(result.groups) do
        d(group.name .. ": " .. group.count .. " matches")
        for _, row in ipairs(group.rows) do
            d(LibSearch.PathToString(group.name, row.path), row.value)
        end
    end
end)
```

**Parameters**

| Name | Type | Meaning |
| --- | --- | --- |
| `query` | string | Words that must all match. Use `"quotes"` for a phrase. |
| `options` | table or string, optional | See below. A string is taken as the mode. |
| `onDone` | function | `function(result)`, called once at the end. Required. |
| `onProgress` | function, optional | `function(done, total)`, called while the search runs: saved variables finished so far, and how many there are. |

| Option | Default | Meaning |
| --- | --- | --- |
| `mode` | `"all"` | What to search, see below. |
| `similar` | `false` | True also accepts misspelled words, in texts of up to 300 bytes. |
| `names` | all found | Search only these, such as `{ "SomeAddon_SV" }`. Names that are not loaded are skipped. |
| `maxRows` | 2000 | Most rows to keep. Further matches are only counted. |

| Mode | Searches |
| --- | --- |
| `"all"` | Keys, values and the names of the saved variables. |
| `"keys"` | Keys only. |
| `"values"` | Values only. |
| `"names"` | Names of the saved variables only. |

Every word must match the entry or the path to it, which includes the saved variable's name. At least one must match the entry itself, or in `"values"` mode, its value.

**Returns** a handle for [`LibSearch.Cancel`](#libsearchcanceljob). With an empty query it returns nil, after calling `onDone` with an empty result.

**Fields of `result`**

| Field | Meaning |
| --- | --- |
| `groups` | One group per saved variable with a match, see below. |
| `total` | Number of matching entries. |
| `shown` | Number of rows kept, at most `maxRows`. |
| `entries` | Number of entries looked at. |
| `elapsedMs` | Working time in milliseconds, without the time between frames. |
| `error` | Error text, or nil. The groups found before the error are still there. |
| `query` | The query you gave. |

**Fields of a group**

| Field | Meaning |
| --- | --- |
| `name` | Global name of the saved variable. |
| `nameHit` | True when that name itself matches. Always false in the modes `"keys"` and `"values"`. |
| `count` | Number of matching entries. It can be 0 when only the name matches. |
| `rows` | The matches. There can be fewer than `count` once `maxRows` is reached. |

**Fields of a row**

| Field | Meaning |
| --- | --- |
| `path` | List of keys that lead to the entry. |
| `key` | The last key of the path. |
| `isTable` | True when the entry is a table. |
| `value` | The value, or the number of entries when `isTable` is true. |

---

## Finding and reading saved variables

The game has no function that lists saved variables. LibSearch recognises them by layout (`Default`, `@account`, ...), by common names such as `..._SV`, and from a list of known ones. It can miss an unusual one, or list an ordinary data table by mistake.

| Function | Returns | What it does |
| --- | --- | --- |
| `LibSearch.GetSavedVariables(rescan)` | list of names | Global names of all saved variables found, A to Z. The list is kept after the first call; pass `true` to look again. Do not change the returned list. |
| `LibSearch.AddName(name)` | boolean | Adds a global table the scan missed. False when there is none with that name. The player's LibSearch settings remember it. |
| `LibSearch.RemoveName(name)` | boolean | Undoes `AddName`. The data is not touched. False when the name was not added by hand. |
| `LibSearch.Resolve(name, path)` | any or nil | Follows a path from a saved variable to its current value. Nil when it no longer exists. |
| `LibSearch.PathToString(name, path)` | string | A path as text: `SomeAddon_SV > Default > @name > width`. |

> `Resolve` returns the real table when the path leads to one. Do not change tables that belong to another addon.

```lua
-- Get the current value of a row found earlier
local value = LibSearch.Resolve(group.name, row.path)
```

---

## Jobs

Everything that is spread over frames runs as a job. All jobs of all addons share about 8 ms per frame and take turns. Starting one does not stop another.

### `LibSearch.Cancel(job)`

Stops a job. Its callbacks are not called any more. Returns true when it was still running. Does nothing and returns false when it has finished or `job` is nil, so you don't need to check first.

```lua
-- A new search replaces the previous one
LibSearch.Cancel(running)
running = LibSearch(SV, text, onDone)
```

### `LibSearch.RunJob(work, onDone, onFrame)`

Runs your own function spread over frames. Returns a handle for `LibSearch.Cancel`.

| Parameter | Meaning |
| --- | --- |
| `work` | `function()` that does the work. It must call `coroutine.yield()` often, for example after each item. Without that it runs in one go. |
| `onDone` | `function(err, elapsedMs)`. Required. `err` is nil, or the text of the error that stopped the work. |
| `onFrame` | `function()`, optional. Called after each frame in which the job worked and did not finish. |

```lua
local sum = 0
LibSearch.RunJob(function()
    for i = 1, 100000 do
        sum = sum + i
        coroutine.yield()
    end
end, function(err, elapsedMs)
    d(err or string.format("%d in %d ms", sum, elapsedMs))
end)
```

---

## Window

| Function | What it does |
| --- | --- |
| `LibSearch.UI.Show(query)` | Opens the window and shows the cursor. With a query it also searches. |
| `LibSearch.UI.Hide()` | Closes it. |
| `LibSearch.UI.Toggle()` | Opens or closes it. |
| `LibSearch.UI.SetScale(scale)` | Sets the text size, 0.6 to 2.5, rounded to 0.1. Returns the size that was set. |

This is the player's own window and text size. Change them only when the player asks for it.

The other functions in `LibSearch.UI` are internal.

---

## How matching works

This applies to the quick search, the index and `Similarity`. `LibSearch.Search` has no scores: it looks for the exact text of each word, anywhere in a key or value.

### Words

- Upper and lower case, colour codes, grammar suffixes (`^M`), `'s` and word order make no difference. Other apostrophes are dropped and join the letters around them.
- All other punctuation separates words. Quotes therefore have no effect here; phrases work only in `LibSearch.Search`.

### Score of one word

Each word of the query gets the score of the word in the entry that fits best:

| Match | Score | Example |
| --- | --- | --- |
| Exact word | 1 | `sorrow` in "Sorrow": 1 |
| Beginning of a word | 0.8 to 0.95 | `moth` in "Mother": 0.9 |
| Part of a word | 0.6 to 0.75 | `other` in "Mother": 0.725 |
| Word with typos | below 0.75 | `mothr` for "Mother": 0.625 |

The more of the word is covered, or the fewer typos for its length, the higher the score. A query word of one letter only matches the beginning of words.

### Typos

| Query word | Typos allowed |
| --- | --- |
| 1 or 2 letters, or only digits | 0 |
| 3 to 5 letters | 1 |
| 6 letters or more | 2 |

- A typo is a wrong, missing or extra letter. Two swapped letters count as one.
- The first or the last letter must be right.
- Numbers accept no typos, but can match in part: `12` finds `123`, `124` does not.
- Lengths are counted in bytes. Accented and non-Latin letters take more than one, so a typo in such a letter can count as more than one.

### Score of an entry

The score is the average over the words of the query, where a word that is not found counts 0. An entry with more words than the query loses up to 10%, so "Sorrow" ranks above "Mother's Sorrow" for the query `sorrow`.

A higher `minScore` leaves out weak matches; 0.4 to 0.5 is a good start for names.

---

## Helpers

Small functions the library uses itself.

| Function | Returns |
| --- | --- |
| `LibSearch.Lower(text)` | The text in lower case, using the game's `zo_strlower`. |
| `LibSearch.ParseQuery(text)` | List of the words and `"quoted phrases"` of a query, in lower case. Phrases come first. |
| `LibSearch.ValueToString(value)` | The value as text. Whole numbers are written without decimals or exponent. |
| `LibSearch.SortedKeys(tbl)` | List of the table's keys: numbers first, then the rest as text. |
| `LibSearch.CountEntries(tbl)` | Number of entries, including those with text keys. |

## Constants

| Name | Value | Meaning |
| --- | --- | --- |
| `LibSearch.name` | `"LibSearch"` | |
| `LibSearch.version` | `"1.3.0"` | Version as text. |
| `LibSearch.versionNumber` | `10300` | Version as a number, the same as `AddOnVersion`. |
| `LibSearch.MAX_ROWS` | `2000` | Default for `maxRows`. |
| `LibSearch.DEFAULT_LIMIT` | `50` | Default for `limit`. |
| `LibSearch.MIN_SCORE` | `0.25` | Default for `minScore`. |

All addons share these. Do not change them; pass options instead.

## Internal names

Do not use these, as they can change without notice: `LibSearch.sv`, `LibSearch.Text`, every `LibSearch.UI` function not listed above, the fields of an index, and `index:AddWords`, `index:BuildWordText` and `index:SimilarWords`.

---

## A complete addon

Set Finder finds item sets by name, even misspelled ones. It gets the sets from LibESQL and searches them with LibSearch. For an example of the quick search, see [LibSearch_Example_Notes](../LibSearch_Example_Notes/LibSearch_Example_Notes.lua).

`SetFinder.addon`

```
## Title: Set Finder
## Author: YourName
## Version: 1.0.0
## AddOnVersion: 1
## APIVersion: 101051 101052
## DependsOn: LibSearch>=10200 LibESQL>=10100

SetFinder.lua
```

`SetFinder.lua`

```lua
local ADDON = "SetFinder"
local index          -- the LibSearch index; nil until the first search
local ready = false  -- true once every set is in the index

-- Step 1: build the index.
-- This runs once, at the first search, so players who never search don't pay
-- for it. onReady is called when the index can be used.
local function BuildIndex(onReady)
    index = LibSearch.CreateIndex({
        fields = {
            "name",                           -- counts fully
            { "set_type", weight = 0.5 },     -- counts half
        },
    })

    -- Get the sets from LibESQL. Async means it works over several frames and
    -- calls the function when it has the rows. The data can come from anywhere;
    -- a plain Lua table works just as well.
    LibESQL.QueryAsync("SELECT id, name, set_type, max_equipped FROM sets", function(res, err)
        if not res then
            -- The query failed. Clearing index lets the next search try again.
            index = nil
            d("SetFinder: " .. err)
            return
        end

        -- AddMany wants a table of id = item, so use the set id as the key
        local items = {}
        for _, set in ipairs(LibESQL.ToObjects(res)) do
            items[set.id] = set
        end

        -- Add them all, spread over frames so the game doesn't freeze.
        -- addError is nil when everything was added.
        index:AddMany(items, function(addError)
            if addError then
                index = nil
                d("SetFinder: " .. addError)
                return
            end
            ready = true
            onReady()
        end)
    end)
end

-- Step 2: search the index and print the best matches.
-- text is what the player typed. setType limits the search to one type of
-- set, such as "monster"; nil searches all of them.
local function FindSets(text, setType)
    local results, total = index:Search(text, {
        limit = 5,       -- return only the best 5
        minScore = 0.4,  -- leave out weak matches (0 to 1, normally 0.25)
        -- Called for each match. Return false to leave it out.
        filter = function(set)
            return setType == nil or set.set_type == setType
        end,
    })

    if total == 0 then
        d("No sets found for: " .. text)
        return
    end

    -- total counts every match, #results only the ones returned
    d(string.format("%d found, best %d:", total, #results))
    for _, result in ipairs(results) do
        -- The score goes from 0 to 1, so times 100 makes it a percentage
        d(string.format("%d%%  %s (%s)", result.score * 100,
            result.item.name, result.item.set_type or "unknown"))
    end
end

-- Step 3: the chat commands. Returns the function that handles one command:
--   /findset mothr sorow      searches every set
--   /findmonster blodspawn    searches monster sets only
local function Command(setType)
    return function(text)
        if text == "" then
            d("Type part of a set name, for example: /findset mothr sorow")
        elseif ready then
            -- The index is built: search right away
            FindSets(text, setType)
        elseif index then
            -- The index exists but is still being filled
            d("SetFinder is still loading, try again in a moment.")
        else
            -- First search: build the index, then search
            BuildIndex(function() FindSets(text, setType) end)
        end
    end
end

-- Start-up: the game fires this event once for every addon it loads
EVENT_MANAGER:RegisterForEvent(ADDON, EVENT_ADD_ON_LOADED, function(_, name)
    if name ~= ADDON then return end -- another addon, not this one
    EVENT_MANAGER:UnregisterForEvent(ADDON, EVENT_ADD_ON_LOADED)
    SLASH_COMMANDS["/findset"] = Command(nil)
    SLASH_COMMANDS["/findmonster"] = Command("monster")
end)
```

## Version history

- **1.3.0**: added `LibSearch(SV, "query")`.
- **1.2.0**: starting a search no longer cancels the previous one. `LibSearch.CancelSearch()` was replaced by `LibSearch.Cancel(search)`.
- **1.1.0**: the second parameter of `LibSearch.Search` was a mode string. That still works.
