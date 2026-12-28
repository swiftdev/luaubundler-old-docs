---
description: A macro that marks the end of a debug-only block of code.
---

# LBN\_DEBUG\_GUARD\_END

**A macro that marks the end of a debug-only block of code.**

`LBN_DEBUG_GUARD_END` is used to close a block started by `LBN_DEBUG_GUARD`. It has no effect by itself, but signals the bundler where the debug block ends.

**Parameters:**\
_&#x4E;one_ — this macro does not accept arguments.

**Example usage:**

```
LBN_DEBUG_GUARD

print("Debug information")
print("More debug logs")

LBN_DEBUG_GUARD_END
```

**Behavior:**

* Bundler includes the code between `LBN_DEBUG_GUARD` and `LBN_DEBUG_GUARD_END` if debug mode is enabled.
* Bundler removes all code inside this block if debug mode is disabled.
