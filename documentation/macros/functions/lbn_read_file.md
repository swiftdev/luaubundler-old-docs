---
description: >-
  A macro that reads a file at bundle time and embeds its contents as a Lua
  multiline string.
---

# LBN\_READ\_FILE

`LBN_READ_FILE` is a compile-time macro that replaces itself with the contents of a specified text file. The file is read during bundling, so no runtime file I/O is required.

**Parameters:**

* `Path` (required) — the relative or absolute path to the file to embed.

**Example usage:**

```
local a = LBN_READ_FILE("hi.txt")
```

**During bundling, this might expand to:**

```
local a = [[
...file contents
]]
```

**Usage:**\
Useful for embedding configuration files, text assets, or other static resources directly into the bundled output.
