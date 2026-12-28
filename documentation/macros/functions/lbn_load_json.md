---
description: >-
  A macro that loads a JSON file and converts it into a Luau table at bundle
  time.
---

# LBN\_LOAD\_JSON

#### `LBN_LOAD_JSON`

`LBN_LOAD_JSON` is a compile-time macro that reads a `.json` file and converts its contents into a Luau table during the bundling process.

Because the JSON is parsed at bundle time, the resulting table is embedded directly into the output script, eliminating the need for runtime JSON parsing.

#### Parameters

* `directory` **(required)** — Path to the JSON file.

Example usage:

```lua
local config = LBN_LOAD_JSON("./data.json")
```

If `data.json` contains:

```json
{
    "maxPlayers": 10,
    "gameName": "Example"
}
```

During bundling, it may expand to:

```lua
local config = {
    maxPlayers = 10,
    gameName = "Example"
}
```

This macro is useful for embedding configuration files, game data, or static datasets directly into your bundled scripts.
