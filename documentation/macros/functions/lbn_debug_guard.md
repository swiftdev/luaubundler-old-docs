---
description: A macro that marks the start of a debug-only block of code.
---

# LBN\_DEBUG\_GUARD

`LBN_DEBUG_GUARD` is a compile-time macro that tells the bundler to include the code between it and `LBN_DEBUG_GUARD_END` only if the `-d` debug flag is present. If debug mode is off, the code inside this block is completely removed from the output.

**Parameters:**\
_&#x4E;one_ — this macro does not accept arguments.

**Example usage:**

```
LBN_DEBUG_GUARD

print("Debug information")
print("More debug logs")

LBN_DEBUG_GUARD_END
```

**Output with debug flag (`-d`):**

```
print("Debug information")
print("More debug logs")
```

**Output without debug flag:**

```
-- debug code removed
```

**Usage:**\
Useful for including debug logs, profiling tools, or development-only code that should not appear in production builds.

***
